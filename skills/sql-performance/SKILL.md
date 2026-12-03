---
name: sql-performance
description: >-
  Design fast SQL schemas, indexes, joins, pagination, batch writes, and storage-engine layouts for SQLite/D1, PostgreSQL, MySQL, and columnar OLAP stores. Use when writing migrations, queries, ORMs, pagination, selecting B-tree/LSM/columnar/specialized indexes, or investigating slow SQL and full-table scans.
---

# SQL Performance

SQL abstracts *what* to fetch, not *how* the engine fetches it. Index and storage-layout design is a developer responsibility because only application code knows the real access paths. Grounded in Markus Winand's *SQL Performance Explained* and Martin Kleppmann & Chris Riccomini's *Designing Data-Intensive Applications (2nd ed.)* across SQLite/D1, PostgreSQL, MySQL, LSM stores, and columnar OLAP engines.

## Pre-Flight SQL Budget & Checklist

Verify all 7 items **before** shipping any migration, query, ORM relation, or paginated endpoint:

1. **Query count is `O(1)` per request** — Zero queries inside `for`/`map`/`Promise.all` loops. Assert `queries(N=50) === queries(N=5)` in tests.
2. **Every hot `WHERE`, `JOIN`, `ORDER BY`, and `GROUP BY` has a matching B-tree path** — Equality (`=`) columns lead, followed by at most one range (`<, >, BETWEEN`) or sort column, with zero skipped prefix columns.
3. **No predicate defeats the index** — Keep indexed columns bare (no `LOWER(col)`, `DATE(ts)`, or math without matching expression index/range rewrite), match types strictly, ban leading-wildcard `LIKE '%x'` on B-trees, and ban optional-filter `OR` "smart logic".
4. **Pagination uses keyset (seek), never deep `OFFSET`** — Deterministic `ORDER BY` ending in a unique `NOT NULL` tie-breaker (`id`), matched by an index with identical column order and directions.
5. **Project only required columns** — Never `SELECT *` on hot paths; narrow projections enable covering (index-only) scans and keep hash-join build tables in memory.
6. **Writes stay lean** — Minimize total indexes on write-heavy tables, drop redundant prefix indexes (`(a)` when `(a, b)` exists), emit minimal `UPDATE` `SET` clauses, and batch bulk writes in transactions.
7. **Plans verified at realistic `N` (`>= 1,000`–`10,000` rows) after `ANALYZE`** — Run `EXPLAIN QUERY PLAN` (SQLite/D1) or `EXPLAIN (ANALYZE, BUFFERS)` (PostgreSQL). Never trust a query tested only at `N = 2`.

---

## Core Mental Model (Why Indexes Get Slow)

Every B-tree lookup executes **three steps**:

1. **Tree traversal (`O(log N)`):** Root → branch → first matching leaf. Bounded by depth (~4–5 hops for millions of rows). **Almost never slow** ("unbalanced B-trees" is a myth).
2. **Leaf-node chain traversal (unbounded):** Walks doubly linked leaves until the stop bound. Wide ranges or leading-column gaps explode page reads here.
3. **Table data fetch (unbounded):** Jumps from each leaf entry to scattered table blocks (or runs a second B-tree lookup on clustered/IOT tables like InnoDB or SQLite `rowid`/`WITHOUT ROWID`). Poor clustering turns 500 matches into 500 random page reads.

**Operational rules:**
- **Golden rule of indexing:** Keep the scanned index range as small as possible — ask *where the scan starts* and *where it stops*.
- **Access vs. filter predicates:** *Access predicates* define start/stop bounds on the B-tree. *Index filter predicates* discard rows while walking leaves without shrinking the range. *Table filter predicates* are worst — they fetch table blocks only to discard rows.
- **Inspect vs. return:** Latency depends on how many rows the database **inspects**, not how many it returns.
- **Hardware does not fix bad SQL:** Adding CPUs scales *throughput* (more highway lanes), not single-query *latency* (a faster car). Only indexing gives `O(log N)` scaling.

---

## Composite Index Ordering & Canonical Patterns

Order composite index columns strictly left-to-right by role:

```sql
CREATE INDEX idx_name ON table_name (
  -- 1. Equality (=) columns first: pin to one sub-range, preserve order for trailing cols
  tenant_id,
  -- 2. At most ONE range (<, >, BETWEEN) OR ORDER BY / GROUP BY columns (exact ASC/DESC)
  created_at DESC, id DESC
  -- 3. Optional extra SELECT/filter columns for covering scan (use INCLUDE in PG 11+)
)
WHERE status = 'open'; -- Partial index: omits 'status' from key AND shrinks row count!
```

- **No prefix gaps:** `(a, b, c)` cannot seek on `c` if `b` is missing from `WHERE`.
- **PostgreSQL covering columns:** Put `SELECT`-only columns in `INCLUDE (total_cents)` so they live only in leaf nodes without bloating branch pages.
- **Partial indexes (PG & SQLite):** For constant hot filters (`WHERE processed_at IS NULL`), put the condition in the index `WHERE` clause and remove that column from the key list — shrinks the index both vertically and horizontally.
- **Canonical Keyset (Seek) Pagination** (use `LIMIT page_size + 1` to compute `hasNextPage` without `COUNT(*)`):
  ```sql
  -- Preferred (PostgreSQL, SQLite 3.15+, MySQL 5.7+ when sort directions match):
  SELECT id, created_at, total_cents FROM orders
  WHERE tenant_id = ? AND (created_at, id) < (?, ?)
  ORDER BY created_at DESC, id DESC
  LIMIT 21;

  -- Portable / mixed ASC+DESC / positional-bind OR fallback:
  -- KEEP the redundant `created_at <= ?` bound! Without it, positional ?1/?2/?3 OR degrades to SCAN!
  SELECT id, created_at, total_cents FROM orders
  WHERE tenant_id = ?1
    AND created_at <= ?2
    AND (created_at < ?3 OR (created_at = ?4 AND id < ?5))
  ORDER BY created_at DESC, id DESC
  LIMIT 21;
  ```
- **Canonical Date-Range & Expression Rewrites** (keep the indexed column bare, or index the exact deterministic expression):
  ```sql
  -- GOOD: half-open range preserves B-tree seek (never DATE(created_at) = '2026-05-01')
  WHERE created_at >= '2026-05-01T00:00:00Z' AND created_at < '2026-05-02T00:00:00Z'

  -- GOOD: deterministic expression index (standardize on LOWER across the codebase)
  CREATE INDEX idx_users_email_lower ON users (LOWER(email));
  SELECT id FROM users WHERE LOWER(email) = LOWER(?);
  ```
- **Canonical Batched 1:N Fetch** (2 queries total, `O(1)` round trips, no parent duplication):
  ```sql
  -- PostgreSQL: WHERE order_id = ANY($1)
  -- SQLite/D1:  WHERE order_id IN (SELECT value FROM json_each(?))
  SELECT order_id, sku, qty FROM order_items WHERE order_id = ANY($1);
  ```

---

## Banned Antipatterns → Exact Fixes

| Antipattern | Why It Fails | Exact Fix |
|---|---|---|
| **N+1 queries in a loop** (`for (p of parents) db.get(p.id)`) | Stacks network/RPC latency on disk seeks (`O(N)` round trips). | Single SQL `JOIN`, CTE, or 2-query batched `IN` / `= ANY($1)` with indexed FK. |
| **Deep `OFFSET` pagination** (`LIMIT 20 OFFSET 2000`) | Scans & discards `offset + limit` rows (slow past ~page 20) and drifts on concurrent writes. | Keyset (seek) pagination on deterministic `ORDER BY ts DESC, id DESC` + matching index. |
| **Function / math on indexed column** (`LOWER(email) = ?`, `DATE(ts) = ?`, `price * 1.1 > 100`) | Optimizer treats column expressions as black boxes → full scan. | Half-open date ranges (`ts >= ? AND ts < ?`), isolate column (`price > 100 / 1.1`), or deterministic expression index (`ON users (LOWER(email))`). |
| **Range column before equality** (`INDEX (created_at, tenant_id)` for `tenant_id = ? AND created_at >= ?`) | Leading range scans all tenants in the window; `tenant_id` degrades to a filter predicate. | Equality before range: `INDEX (tenant_id, created_at)`. |
| **`SELECT *` on hot queries** | Defeats covering (index-only) scans; bloats hash-join build tables and I/O. | Select only needed columns so covering indexes skip table fetches entirely. |
| **Row-by-row processing / loading full table or aggregate inside a loop** | Re-scans tables or aggregates `N` times (`O(N^2)` CPU/I/O). | Use set-based SQL: single `GROUP BY`, `JOIN`, window function, multi-row `INSERT`, or `UPDATE ... FROM`. |
| **Optional-filter `OR` "smart logic"** (`WHERE (? IS NULL OR col = ?)`) | Planner prepares for worst case (all filters off) → full table scan. | Build dynamic SQL emitting **only active predicates**, always with bind parameters. |
| **Leading-wildcard `LIKE '%term%'`** | Cannot seek a B-tree; bind params trick optimizers into assuming no leading wildcard. | Use SQLite FTS5 or PostgreSQL `pg_trgm` GIN / `tsvector`. Only prefix `LIKE 'term%'` seeks B-trees. |
| **Implicit type mismatch** (`WHERE numeric_text_col = 42`) | Engine casts the *column* to a number → disables index and risks runtime cast errors. | Match column and bind types strictly; convert the search parameter, never the column. |
| **Full-row ORM `UPDATE` / over-indexing write tables** | Re-writes every index on untouched columns; every extra index slows every `INSERT`. | Emit minimal `SET` clauses (enable ORM dynamic updates); drop unused/redundant indexes. |
| **Testing only at `N = 2` (or stale stats)** | Tiny tables fit in 1 page; planner hides `O(N)`/`O(N^2)` plans and concurrency blowups. | Seed `N >= 1,000`–`10,000` rows, run `ANALYZE`, inspect plans, and assert constant query counts. |

---

## Join, Sort, Bind & Write Quick Rules

### Join Algorithm → Indexing Strategy

| Algorithm | When Used | Index What? |
|---|---|---|
| **Nested Loops** | Small driving set; **always in SQLite** | Driving `WHERE` columns + **inner join column(s)** (and selective inner filters). |
| **Hash Join** | Large inputs (PG, MySQL 8+, MSSQL, Oracle) | **Independent `WHERE` filters only** — join-column indexes do not help; narrow `SELECT` so hash table fits in RAM. |
| **Sort-Merge** | Both inputs already ordered by join key | Indexes matching join key order on both sides; otherwise usually loses to hash join. |

### Pipelining, Binds & Write Costs
- **Pipelined `ORDER BY`, `GROUP BY`, and Top-N:** Pipelining requires the **scanned index range** to match the required sort order. Equality on leading columns preserves sort order; a **range predicate** on a leading column breaks downstream pipelining. Always pass explicit `LIMIT k` so the planner selects a pipelined stopkey plan (`O(log N + k)`).
- **Bind parameters vs. literals:** Default to bind parameters (plan reuse, SQLi prevention, avoids `n!` join-order replanning on multi-table queries). Exception: extreme data skew (e.g., 99.5% `'done'`, 0.5% `'pending'`) — pair a literal `WHERE status = 'pending'` with a **partial index**.
- **Write amplification:** Every index slows every `INSERT` (the first index causes the largest relative jump). Wrap batch writes in a single transaction; drop/recreate secondary indexes only for offline bulk loads. `UPDATE` only pays for indexes containing modified columns (avoid full-row ORM updates so unchanged indexes and PostgreSQL HOT updates stay intact).
- **Statistics:** Always run `ANALYZE` after adding indexes or bulk-loading rows so the cost-based optimizer stops using stale estimates.

---

## Storage Engines & OLAP

SQL tuning cannot outrun a storage-layout mismatch. Before adding indexes or rewriting predicates, verify the engine fits the workload:

| Workload / Pattern | Optimal Storage & Index Choice | Primary Anti-Pattern to Avoid |
| --- | --- | --- |
| **Interactive OLTP** (point lookups, single-row writes) | Row-oriented B-tree (PG, InnoDB) or LSM-tree (RocksDB, Cassandra) | Running wide analytical scans on OLTP tables (evicts buffer pool, spikes user p99) |
| **Analytical OLAP** (scans & rollups over millions+ rows) | Columnar store (ClickHouse, DuckDB, Snowflake, Parquet) + batched writes | `SELECT *` (defeats projection pushdown) or row-by-row `UPDATE`/`DELETE` mutations |
| **Write-heavy vs. range-heavy OLTP** | LSM-tree for sequential write throughput; B-tree for predictable point/range latency | Relying on LSM Bloom filters for range scans (they only help point lookups) or ignoring compaction stalls |
| **Non-1D predicates** (geo, FTS, `%substr%`, embeddings) | `GiST`/R-tree, `GIN`/inverted, `pg_trgm`, or `IVF`/`HNSW` ANN vector indexes | Concatenated B-trees for simultaneous 2D ranges, leading wildcards, or vector similarity |

Key architectural rules of thumb:
- **Sort keys drive columnar speed:** Lead columnar `ORDER BY` / clustering keys with your primary filter + time range to unlock block pruning and RLE compression; keep raw tables for ad-hoc queries and layer materialized views only for hot, repetitive rollups.
- **Embed only cohesive, bounded aggregates:** Document/`JSONB` locality pays off when whole aggregates are read together; normalize shared, unbounded, or frequently mutated many-to-many data to avoid whole-document write amplification and drift.
- **Every index costs write throughput:** Add covering (`INCLUDE`) and specialized indexes only for verified query shapes, never speculatively.

---

## Verification Gate (Prove It Before Shipping)

Never assume an index is used because it exists. Verify plans at `N >= 1,000`–`10,000` rows after `ANALYZE`:

### SQLite / D1
```bash
sqlite3 app.db "ANALYZE; EXPLAIN QUERY PLAN <your SQL>;"
```
- **PASS:** `SEARCH <table> USING COVERING INDEX <idx> (...)` or `SEARCH <table> USING INDEX <idx> (...)` with all expected leading columns inside `(...)`, and **zero** `USE TEMP B-TREE FOR ORDER BY` on paginated/Top-N queries.
- **FAIL:** `SCAN <table>`, `SCAN <table> USING INDEX` when expecting a seek, `AUTOMATIC COVERING INDEX` (missing permanent join/filter index), or `USE TEMP B-TREE`.

### PostgreSQL
```sql
ANALYZE target_table;
-- Wrap INSERT/UPDATE/DELETE in BEGIN; ... ROLLBACK; — EXPLAIN ANALYZE EXECUTES THE QUERY!
EXPLAIN (ANALYZE, BUFFERS) <your SQL>;
```
- **PASS:** `Index Only Scan` (`Heap Fetches: 0`) or `Index Scan` / `Bitmap Heap Scan` with low `Buffers: shared hit/read` (e.g., < 25 pages for a keyset page), `actual rows` near estimated `rows`, and low `Rows Removed by Filter`.
- **FAIL:** `Seq Scan` on a selective query over a large table, high `Rows Removed by Filter` (table-level filter discarding fetched heap rows!), `Sort` feeding `Limit` on a hot Top-N query, or `Index Cond` masking a leading-column gap (always cross-check `Index Cond` against `\d+ target_table`).

### MySQL Quick Check
Check `EXPLAIN` `type` (`const`/`eq_ref`/`ref`/`range` = pass; `index`/`ALL` = fail), verify `key_len` covers all leading access columns, and watch `Extra` (`Using index` = covering; `Using filesort`/`Using temporary` = non-pipelined).

### Automated Query-Count Gate
Assert in integration tests that `queries(N=50) === queries(N=5)` — any linear growth in query count fails CI as an N+1 regression.

---

## Deep-Dive References

Load these only when you need detailed mechanics, edge cases, or verification harnesses:

- **[references/indexing-and-predicates.md](references/indexing-and-predicates.md)** — B-tree anatomy, leaf chains vs. depth, access vs. filter predicates, composite ordering, covering indexes (`INCLUDE`), heap vs. clustered/IOT tables, functions/casts/`LIKE`/dynamic SQL, NULLs & partial indexes, and `INSERT`/`UPDATE`/`DELETE` write costs.
- **[references/joins-sorting-pagination.md](references/joins-sorting-pagination.md)** — Nested loop vs. hash vs. sort-merge join indexing, eliminating N+1 and row-by-row loops, pipelined `ORDER BY`/`GROUP BY` (`ASC`/`DESC`/`NULLS` rules + Winand's sort diagnostic), Top-N stopkeys, and complete **keyset (seek) pagination** patterns (row values, positional-bind `OR` trap, reverse paging, window-function caveats).
- **[references/query-plans-and-verification.md](references/query-plans-and-verification.md)** — Complete guides to SQLite/D1 `EXPLAIN QUERY PLAN`, PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)`, and MySQL `EXPLAIN`, plus copy-paste `N = 10,000` verification harnesses and query-count test assertions.
- **[references/storage-engines-and-olap.md](references/storage-engines-and-olap.md)** — OLTP vs. OLAP I/O physics, B-tree vs. LSM-tree amplification and compaction stalls, columnar storage (`ORDER BY` pruning, RLE/bitmaps, vectorized execution, open table formats), document vs. relational locality, and specialized indexes (`GiST`/R-tree, `GIN`/`pg_trgm`, `IVF`/`HNSW`).
