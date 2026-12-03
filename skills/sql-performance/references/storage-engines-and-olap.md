# Storage Engines, OLTP vs. OLAP, and Specialized Indexes

Query tuning cannot overcome a mismatch between access pattern and storage layout. Use this reference when `EXPLAIN` shows the query itself is reasonable yet I/O, tail latency, or write throughput degrades—usually because of an OLTP/OLAP mix, B-tree vs. LSM-tree physics, columnar anti-patterns, poor data locality, or a 1D B-tree stretched past its limits. Grounded in *Designing Data-Intensive Applications* (2nd ed., 2026).

---

## 1. OLTP vs. OLAP Access Profiles

Operational (OLTP) and analytical (OLAP) workloads have opposite I/O physics. Running analytical scans against a row-oriented OLTP database—or issuing point updates against a columnar OLAP store—degrades performance by orders of magnitude.

| Dimension | Operational (OLTP) | Analytical (OLAP) |
| --- | --- | --- |
| **Main read pattern** | Point lookups & narrow range scans by key (few rows, many columns) | Scans & aggregations over millions–billions of rows (few columns) |
| **Main write pattern** | Frequent single-row `INSERT` / `UPDATE` / `DELETE` | Bulk ETL imports or continuous event streams |
| **Query shape & volume** | High QPS, fixed parameterized app queries, strict tail latency | Lower QPS, ad-hoc or dashboard aggregations, heavy per-query cost |
| **Data semantics** | Latest mutable state (system of record) | Append-mostly history of events (derived copy) |
| **Typical dataset size** | Gigabytes to terabytes | Terabytes to petabytes |
| **Optimal layout** | Row-oriented (B-tree or LSM-tree) | Column-oriented (ClickHouse, DuckDB, Snowflake, Parquet/ORC) |

### Why Cross-Workload Queries Break Performance
- **Analytical scans on row-oriented OLTP:** Even with secondary indexes on filter columns, a row store must read entire wide rows (often 50–100+ attributes) from disk into the buffer pool, parse every column, and discard non-matching rows. That evicts hot OLTP working sets, saturates disk bandwidth and CPU, and spikes latency for interactive users.
- **Point updates on columnar OLAP:** Columnar files store compressed values per column in strict row order. Inserting or updating one row in the middle of a sorted table would force rewriting every compressed column from that offset onward. Modern columnar engines work around this by buffering recent writes in an in-memory row-oriented buffer (log-structured ingest) and bulk-merging into immutable column files, while hiding that split behind a unified query view—yet frequent row-by-row mutations remain far more expensive than batched appends.
- **Batch OLAP vs. Real-Time Analytics vs. HTAP:**
  - *Traditional warehouses* ingest in batches and optimize for high-throughput analytical scans.
  - *Real-time / product analytics* engines (ClickHouse, Apache Pinot, Apache Druid) ingest streams continuously and optimize for low-latency aggregations embedded in user-facing products.
  - *HTAP* databases expose a single SQL interface for both workloads, but most internally pair a separate OLTP engine with a separate analytical engine; the underlying storage trade-offs still apply.
- **System of record vs. derived data:** Keep one authoritative OLTP system of record where each fact is stored once. Treat search indexes, caches, materialized views, and analytical warehouses as redundant **derived data** optimized for specific read paths—they can always be rebuilt from the source of truth.

### Quick Symptoms of Workload Mixing
- OLTP buffer-pool hit ratio drops and p99 user latency spikes whenever reports or BI dashboards run → isolate analytics onto a derived columnar store or dedicated read replica.
- Columnar warehouse ingestion stalls or creates thousands of tiny parts/files → batch writes (thousands+ rows per insert/flush) instead of single-row `INSERT`/`UPDATE` calls.

---

## 2. B-Trees vs. LSM-Trees (OLTP Storage Engines)

OLTP storage engines cluster around two designs—in-place **B-trees** and log-structured **LSM-trees**—trading off **write amplification**, **read amplification**, and **space amplification**.

| Property | B-Tree (PostgreSQL, MySQL InnoDB, SQLite) | LSM-Tree (RocksDB, Cassandra, ScyllaDB, HBase) |
| --- | --- | --- |
| **On-disk unit** | Fixed-size pages (8 KiB PG, 16 KiB InnoDB) overwritten in place | Variable-size immutable sorted segments (**SSTables**) |
| **Write path** | Append to WAL, then overwrite target page in place (random I/O) | Append to WAL + in-memory **memtable**, flush sequentially, merge via background **compaction** |
| **Crash recovery** | Replay WAL to repair incomplete page splits and torn pages | Discard unfinished SSTables; replay WAL to restore memtable |
| **Write amplification** | Higher on scattered writes (WAL + full 8–16 KiB page rewrite for small edits) | Typically lower overall (sequential compressed flushes), though compaction rewrites data across levels |
| **Read amplification** | Low and predictable (1 page per tree level, typically 3–4) | Higher (probe memtable + multiple SSTables newest→oldest); mitigated by Bloom filters |
| **Range scans** | Fast — contiguous leaf-page traversal | Slower — merge-scan across overlapping SSTables; **Bloom filters cannot help ranges** |
| **Space & reclamation** | Page fragmentation leaves mid-file holes; requires `VACUUM` / rebuild | Compacted SSTables pack tightly and compress well; deletes wait for tombstones to reach bottom level |
| **Tail-latency risk** | Checkpoint bursts, hot-page latch contention | **Compaction stalls** when write rate outpaces background merges |

### Storage Internals That Show Up in Production
- **WAL & torn-page safety:** B-tree page splits modify multiple pages at once; a crash mid-split (or non-atomic hardware page write causing a *torn page*) corrupts the tree. The append-only **write-ahead log (WAL)** makes every modification durable before pages are overwritten.
- **SSD write amplification & flash GC:** Flash drives read/write in ~4 KiB pages but erase in ~512 KiB blocks. Random B-tree page overwrites scatter valid and stale pages inside the same erase block, forcing internal SSD garbage collection (GC) that steals write bandwidth and accelerates flash wear. Sequential SSTable writes align with erase blocks and lower write amplification. (When values are much larger than keys, key-value separation compacts only keys + value pointers.)
- **Bloom filters on LSM reads:** Each SSTable pairs a sparse in-memory index with a **Bloom filter**. If any probed bit is `0`, the key is *definitely absent* (zero false negatives), eliminating disk I/O for missing-key probes. A false positive only triggers one extra block lookup without harming correctness. **Key limit:** Bloom filters cannot evaluate range predicates (`WHERE k BETWEEN a AND b`), making range scans noticeably costlier than point lookups on LSM engines.
- **Size-tiered vs. leveled compaction:**
  - *Size-tiered compaction* merges smaller SSTables into progressively larger ones: maximizes raw write throughput (fewer rewrites) at the cost of higher read amplification and large temporary disk-space spikes during merges.
  - *Leveled compaction* partitions keys into fixed-size, non-overlapping SSTables across levels (`L1`, `L2`, …): minimizes disk usage and read amplification, and excels when a small hot key set is overwritten frequently.
- **Compaction tail-latency spikes & benchmarking traps:** Under sustained heavy writes, if compaction falls behind and the memtable fills up, LSM engines (e.g., RocksDB) apply backpressure by stalling reads and writes until flushing completes. Always benchmark LSM write throughput past initial fill—writes to an empty LSM-tree appear artificially fast before compaction competes for disk bandwidth.
- **Tombstones, compliance, and snapshots:** LSM deletes append a tombstone; old values persist in deeper levels until compaction propagates the tombstone to the oldest level (delaying space reclamation and strict GDPR-style hard deletion). Conversely, immutable SSTables make zero-copy point-in-time snapshots cheap.
- **Clustered vs. Heap vs. Covering Indexes:**
  - *Clustered index* (InnoDB primary key): stores full row payloads directly in the primary B-tree; secondary indexes store PK references (extra PK lookup unless covered).
  - *Heap file* (PostgreSQL): rows live unordered in heap pages; indexes store physical tuple pointers. Updates that outgrow free space relocate the row, requiring index updates or forwarding pointers.
  - *Covering index* (`CREATE INDEX ... INCLUDE (col)`): duplicates selected columns inside the index to enable index-only scans without heap/PK hops, trading extra disk space and slower writes for faster reads.
- **In-memory OLTP note:** In-memory databases with disk WAL/snapshots outperform disk engines with ample RAM primarily because they avoid disk-format encoding/serialization overhead, not merely because they skip disk reads.

### Quick OLTP Engine Diagnostics
- **B-tree write stalls / bloat with random keys (e.g., UUIDv4):** Scattered leaf splits inflate write amplification and SSD GC → use time-ordered keys (UUIDv7, monotonic sequence) or an LSM engine for write-dominant workloads.
- **LSM p99 latency spikes under sustained ingest:** Memtable backpressure / compaction contention → check compaction I/O saturation, adjust compaction strategy (size-tiered for write-heavy, leveled for read-heavy/hot-key updates), and provision headroom for temporary merge space.

---

## 3. Column-Oriented Storage & OLAP Indexing

Columnar engines (ClickHouse, DuckDB, Snowflake, BigQuery, Apache Pinot/Druid, Parquet/ORC) split tables into row-group blocks (thousands to millions of rows, often grouped by timestamp range) and store each column contiguously within a block. Every column preserves identical row order so the *k*-th slot across columns reconstructs row *k*.

### Projection Pushdown — Why `SELECT *` Is Catastrophic
- Analytical fact tables often have 100+ columns, while a typical query references only 3–5 columns. Reading only referenced columns cuts disk I/O, object-storage egress, and decompression by 10–30x.
- **`SELECT *` destroys columnar performance:** the engine must read, decompress, and stitch every column in every scanned block. Always project only the columns needed.
- *Naming trap:* **Wide-column (column-family)** stores (Bigtable, HBase, Accumulo) are **row-oriented** on disk—they store all columns of a row together. Do not confuse them with column-oriented analytical engines. (Note: Parquet also supports nested document models via Dremel-style shredding/striping.)

### Sort-Order Primary Keys & Compression
Columnar engines cannot sort columns independently without breaking row alignment; instead, they sort **entire rows** by a chosen sort/clustering key before splitting into column blocks.

```sql
-- Anti-pattern: SELECT * defeats projection pushdown; high-cardinality UUID first ruins pruning & RLE
CREATE TABLE events_bad (event_id UUID, tenant_id LowCardinality(String), ts DateTime, ...)
ENGINE = MergeTree ORDER BY (event_id, ts);
SELECT * FROM events_bad WHERE tenant_id = 'acme' AND ts >= now() - INTERVAL 7 DAY;

-- Pattern: Lead ORDER BY with frequent filter + time range; project only needed columns
CREATE TABLE events_good (tenant_id LowCardinality(String), ts DateTime, product_id UInt32, amount Decimal(10,2), ...)
ENGINE = MergeTree ORDER BY (tenant_id, toDate(ts), product_id);
SELECT product_id, sum(amount) FROM events_good
WHERE tenant_id = 'acme' AND ts >= now() - INTERVAL 7 DAY GROUP BY product_id;
```

- **Double payoff from sort order:**
  1. **Block/granule pruning:** Per-block min/max metadata lets the engine skip blocks outside the queried range entirely.
  2. **RLE compression boost:** Grouping identical values into long contiguous runs lets run-length encoding compress billions of rows of a low-cardinality leading key down to kilobytes.
- **Diminishing returns:** Sorting benefits compression and pruning most strongly on the **1st sort key**, moderately on the 2nd–3rd, and almost not at all on trailing columns (whose values appear in effectively random order).
- **Column encodings & bitmap filtering:** Low-cardinality columns compress tightly via **dictionary encoding**, **delta/bit-packing**, and **bitmap + RLE** (with **Roaring bitmaps** switching dynamically between dense bitmaps and RLE per chunk). Aligned row order allows `WHERE product_sk = 30 AND store_sk = 3` to execute as a fast **bitwise `AND`/`OR`** directly on compressed bitmaps before touching other columns.

### Vectorized Execution vs. Query Compilation
- Classic row-at-a-time volcano execution bottlenecks on CPU when scanning millions of rows (virtual dispatch overhead, branch mispredictions, cache misses).
- Analytical engines replace it with **vectorized execution** (processing batches of column values through tight built-in operators—DuckDB, ClickHouse, Apache Arrow) or **JIT query compilation** (emitting tight machine code, e.g., via LLVM).
- Both maximize modern CPU throughput through: sequential cache-friendly memory scans, tight branch-free inner loops, multithreading + **SIMD** instructions, and **operating directly on compressed column data** without materializing decoded rows.

### Materialized Views, Data Cubes & Lakehouse Formats
- **Materialized views / OLAP cubes:** Persist precomputed `COUNT`/`SUM`/`AVG` rollups grouped by fixed dimensions to make hot dashboards instant. Trade-off: writes incur extra maintenance overhead, and cubes lose ad-hoc flexibility (they cannot answer predicates on omitted dimensions, such as `price > 100` when `price` is not a dimension). **Retain raw columnar tables for ad-hoc exploration; layer materialized views only for hot, repetitive queries.**
- **Open table formats:** Decomposed cloud warehouses separate compute engines (Trino, DuckDB, Spark) from immutable columnar files (Parquet, ORC) on object storage. Table formats (**Apache Iceberg**, **Delta Lake**) manage file manifests to add ACID transactions, row-level updates/deletes, and time travel on top of immutable files.

---

## 4. Relational vs. Document Locality & Specialized Indexes

### Embed vs. Normalize: Locality Trade-Offs
Document storage (or PostgreSQL `JSONB`) stores an entity as one contiguous blob, cutting joins and disk seeks—but only when queries match that exact boundary:

- **Embed / keep contiguous when:**
  - Queries routinely read the entire aggregate together (a small, bounded one-to-many tree).
  - User-defined list ordering matters (JSON arrays preserve arbitrary order without relational renumbering tricks).
  - Schemas are genuinely heterogeneous or externally dictated (schema-on-read avoids heavy `ALTER TABLE` migrations).
- **Normalize into relational tables when:**
  - Queries need only a small slice of a large document (loading the whole document wastes I/O and RAM).
  - Frequent small updates happen (mutating one field typically rewrites the entire document → write amplification).
  - A one-to-many child collection grows unbounded (e.g., thousands of comments or audit entries).
  - Relationships are **many-to-one or many-to-many** with shared mutable attributes (duplicating mutable text, prices, or asset URLs causes multi-document update fan-out and inconsistency; standardized IDs keep writes atomic in one place).
- **High-scale hydration pattern:** Full denormalization of fast-changing fields creates massive write fan-out. Storing only stable IDs in materialized feeds/timelines and hydrating attributes in parallel at read time scales cleanly without stale duplicates.
- **Model convergence:** Relational engines also provide physical locality (Spanner interleaved tables, Oracle cluster tables, indexed `JSONB`). Meanwhile, analytical warehouses intentionally denormalize (Star, Snowflake, One Big Table) because historical event logs rarely mutate.

### Variable-Depth Graphs & Recursive SQL
- Relational SQL assumes a fixed number of joins per query; variable-depth traversals require `WITH RECURSIVE` CTEs, which grow verbose and sluggish on deep, cyclic many-to-many graphs.
- Graph engines (with indexed incoming/outgoing edges and path patterns like Cypher `:WITHIN*0..`) traverse forward or backward from selective target vertices cleanly. Note that standard graph edges are binary: 3-way+ relationships need intermediate vertices (or relational join tables).

### When B-Trees Fail: Specialized Index Selector
Every index slows writes and consumes disk/RAM—index deliberately for observed query shapes rather than speculatively. A concatenated B-tree `(a, b)` enforces a strict 1D prefix order: it cannot serve `WHERE b = ?` alone, and it **cannot** answer simultaneous range predicates on two independent attributes (`WHERE lat BETWEEN ... AND lon BETWEEN ...`) without scanning one entire dimension.

| Query Pattern | Why B-Tree Fails | Recommended Index | Key Trade-Off |
| --- | --- | --- | --- |
| **2D/multi-D numeric or geospatial ranges** (`lat/lon` box, RGB range) | 1D linearization narrows only one axis at a time | **R-tree** (PostGIS via PG `GiST`), **Bkd-tree**, or space-filling curve + B-tree | Higher insert/rebalance cost than 1D B-tree |
| **Full-text search, JSONB / array containment** | Needs multi-term intersections across arbitrary tokens | **Inverted index** (PG `GIN`, Lucene): term → postings list / sparse bitmap (`AND`/`OR`) | Slower writes (amortize via pending list); requires analyzers for stemming/synonyms |
| **Arbitrary substring / regex** (`LIKE '%foo%'`, `~`) | Leading wildcard breaks sorted prefix lookup | **Trigram inverted index** (`pg_trgm`) on 3-char n-grams; Levenshtein automata for typos | Large disk footprint; ineffective on < 3-char patterns |
| **Semantic similarity / embeddings** (nearest neighbors by cosine/Euclidean distance) | High-dimensional proximity has no 1D total order; exact flat scan is $O(N)$ | **ANN vector indexes:** **IVF** (centroid partitions; tune `probes`) or **HNSW** (multi-layer proximity graph) | Trades slight recall loss for sub-linear speed; high RAM/build cost *(distinct from CPU vectorized execution)* |

```sql
-- PostgreSQL specialized index quick-map (choose by predicate class, never stack blindly)
CREATE INDEX idx_places_geo    ON places USING GIST (geom);                         -- 2D spatial R-tree
CREATE INDEX idx_docs_fts      ON docs   USING GIN  (to_tsvector('english', body)); -- Inverted postings bitmap
CREATE INDEX idx_users_substr  ON users  USING GIN  (name gin_trgm_ops);            -- Arbitrary '%sub%' / regex
CREATE INDEX idx_items_vec     ON items  USING HNSW (embedding vector_cosine_ops);  -- Approximate semantic NN
```

---

## 5. Fast Triage: Storage-Engine Bottleneck Matrix

Use this table when query plans look superficially reasonable yet latency, I/O, or disk footprint keeps degrading:

| Observed Symptom | Underlying Storage Cause | Concrete Fix |
| --- | --- | --- |
| OLTP p99 spikes & buffer-pool cache misses during BI/reporting jobs | Wide analytical scans on row-oriented tables load every column of every scanned row | Offload analytics to a derived columnar store or isolated read replica |
| High B-tree write IOPS, table/index bloat, rising SSD wear | Random insert keys (e.g., UUIDv4) cause scattered page splits and SSD flash GC | Switch to time-ordered PKs (UUIDv7 / sequence), tune `VACUUM`, or evaluate an LSM engine |
| Periodic LSM p99 write/read stalls under heavy sustained ingest | Memtable fills faster than background compaction can drain; backpressure stalls traffic | Provision compaction I/O headroom; use size-tiered for write-heavy or leveled for read/hot-key workloads |
| Fast LSM point lookups, unexpectedly slow `BETWEEN` range queries | Bloom filters only short-circuit exact keys; range scans must merge-read overlapping SSTables | Narrow scan key prefix, use leveled compaction, or serve range-heavy OLTP from a B-tree |
| Slow OLAP query on ClickHouse / DuckDB / Parquet despite small result | `SELECT *` defeats projection pushdown, or leading sort key misses the query's main filter | Project only required columns; reorder `ORDER BY` / clustering key to lead with primary filter + time |
| Columnar ingestion backlog, too many tiny parts, or slow `UPDATE` | Single-row writes/mutations force rewriting immutable compressed column blocks | Batch appends (thousands+ rows per flush); model mutable state in OLTP or use Iceberg/Delta merge-on-read |
| Slow hot-row updates on document / `JSONB` columns | Updating one nested field rewrites the entire document (write amplification) | Keep documents small and cohesive; normalize frequently mutated or unbounded child collections |
| High-cost index scan on 2D range, `%substring%`, or similarity search | 1D B-tree cannot narrow two independent ranges, leading wildcards, or embedding vectors | Replace with GiST/R-tree (spatial), GIN + `pg_trgm` (FTS/substring), or IVF/HNSW (vector ANN) |

