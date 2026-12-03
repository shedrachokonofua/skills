# Indexing & Predicates

Grounded in Markus Winand's *SQL Performance Explained* (Chapters 1, 2, 5, and 8), adapted for SQLite/D1, PostgreSQL, and MySQL.

---

## 1. B-Tree Anatomy & The "Slow Index" Myth

A B-tree index maintains logical key order across two levels:
1. **Within each leaf page (block):** entries are sorted by the index key columns and point to table rows (a heap `ctid`/ROWID, or the primary/clustering key in clustered tables).
2. **Across leaf pages:** leaves form a **doubly linked list** so the engine can scan forwards or backwards and insert new entries by updating pointers instead of physically shifting megabytes of data.
3. **Branch nodes:** store the boundary key value of each child node up to a single root node. Because every leaf is at the same depth (balanced) and each node holds hundreds of entries, tree depth grows **logarithmically** — real-world tables with millions of rows typically have a tree depth of only **4 or 5** (rarely 6).

### The Three Steps of an Index Lookup
1. **Tree traversal** (`O(log N)`): root → branch → first matching leaf. Bounded by tree depth; usually cached in memory. **Almost never the cause of slowness.**
2. **Following the leaf node chain** (unbounded): walks sibling leaf pages until the stop predicate fails. Wide index ranges read hundreds or thousands of leaf pages.
3. **Fetching table data** (unbounded): dereferences each matching index entry to load the table row. If matching rows are physically scattered across table blocks, each match can trigger a separate random page read.

**Why "slow indexes" happen:** Never assume a B-tree is "unbalanced" or "broken." Slowness comes from steps 2 and 3 — scanning too many leaf entries (weak access predicates) and fetching too many scattered table blocks (poor clustering factor).

### When a Full Table Scan Beats an Index
An index lookup reads one block at a time because the engine cannot know the next block until it reads the current one. A full table scan reads sequential **multi-block chunks**. When a query returns a large fraction of the table (commonly > 10–25%, depending on clustering and cache), a full table scan (`Seq Scan` / `SCAN`) is genuinely faster than an index scan.

---

## 2. Access Predicates vs. Filter Predicates

Every `WHERE` condition falls into one of three categories during execution:

| Predicate Type | When Evaluated | Performance Impact |
|---|---|---|
| **Access predicate** | Sets B-tree **start and stop bounds** | **Best.** Narrows the scanned leaf chain directly. |
| **Index filter predicate** | Checked on each leaf entry **during** traversal | **Medium.** Still walks all leaves in the range, but discards non-matches *before* touching the table heap. |
| **Table filter predicate** | Checked **after** fetching the table row | **Worst.** Pays random table-block I/O for rows that get thrown away. |

**Design goal:** Turn selective `WHERE` conditions into **access predicates** first; if a column cannot be an access predicate (e.g., after a range predicate), placing it in the index as an **index filter predicate** still eliminates wasted table fetches when selectivity is high.

---

## 3. Composite (Concatenated) Index Column Order

A composite index `(a, b, c)` sorts entries lexicographically by `a`, then `b` within equal `a`, then `c` within equal `(a, b)`.

### Core Ordering Rules
1. **Leftmost prefix (no gaps):** A query filtering only on `b` or `c` cannot use `(a, b, c)` for B-tree seeking. A query on `a = ? AND c = ?` uses `a` as an access predicate and `c` only as an **index filter predicate** (must scan all leaves matching `a`).
2. **Equality (`=`) before range (`<, <=, >, >=, BETWEEN`):**
   ```sql
   -- Query:
   SELECT id, amount FROM invoices
   WHERE tenant_id = ? AND issued_at >= ? AND issued_at < ?;

   -- BAD: scans ALL tenants in the date window; tenant_id is only an index filter
   CREATE INDEX idx_bad  ON invoices (issued_at, tenant_id);

   -- GOOD: both tenant_id AND issued_at act as access predicates!
   CREATE INDEX idx_good ON invoices (tenant_id, issued_at);
   ```
3. **At most ONE range column acts as an access predicate:** Once a column uses a range operator, subsequent index columns are no longer contiguous across the scanned slice and cannot serve as access predicates (nor preserve `ORDER BY` sort order). Put the more selective range column first if you have two independent ranges — and note that **one composite index `(range1, range2)` is generally faster than two separate single-column indexes** (which require scanning two trees and intersecting bitmaps/rowids).
4. **Among multiple equality columns:** Order matters less for a single query that supplies all of them, so order them by **query reuse** (put columns queried alone or with prefixes first) and **selectivity / write locality**.
5. **Prefer one well-ordered composite index over separate single-column indexes:** An index on `(a, b)` already serves queries on `(a)` alone — drop the redundant single-column index on `(a)` to save storage and write cost.
6. **Watch side effects:** Changing an existing index's column order can regress *other* queries that relied on the old leading column. Audit all queries against the table before altering an index.

---

## 4. Covering Indexes (Index-Only Scans) & Table Organization

An **index-only scan** (covering index) satisfies the entire query from index leaf pages without touching the table at all.

### When Covering Indexes Pay Off — and When They Don't
- **Big win:** Queries fetching **many rows** where table rows have poor **clustering** (physically scattered across many blocks — low probability that adjacent index entries live on the same table page).
- **Negligible win (avoid speculative bloat):** Single-row primary-key lookups or queries whose matching rows are already physically clustered in 1–2 table pages.
- **Fragility:** Adding a non-indexed column to `SELECT` or `WHERE` (or writing `SELECT *`) silently breaks the index-only scan and re-introduces table fetches — even if the extra `WHERE` clause returns *fewer* rows! The decisive factor is **how many rows the database must inspect**, not how many it returns.

### `INCLUDE` vs. Key Columns
- **PostgreSQL (11+) / SQL Server:** Put extra `SELECT`-only columns in `INCLUDE (...)` so they are stored only in leaf nodes (keeping branch nodes narrow and avoiding key-uniqueness bloat):
  ```sql
  CREATE INDEX idx_orders_tenant_created
    ON orders (tenant_id, created_at DESC)
    INCLUDE (status, total_cents);
  ```
- **SQLite / MySQL:** Append extra `SELECT` columns as trailing key columns (SQLite has no `INCLUDE` clause). Remember that in SQLite standard `rowid` tables, `INTEGER PRIMARY KEY` (`rowid`) is already stored in every secondary index.
- **PostgreSQL Visibility Map caveat:** Even with a covering index, PostgreSQL must consult the heap for pages not marked *all-visible* in the visibility map (`Heap Fetches > 0` in `EXPLAIN ANALYZE`). Healthy autovacuum keeps `Heap Fetches` near zero.
- **Function-based indexes cannot cover the raw column:** An index on `LOWER(email)` stores the lowercased string, not original-case `email`, so `SELECT email WHERE LOWER(email) = ?` still requires a table fetch unless `email` is also included (`INCLUDE (email)` in PG).
- **Key-size limits:** Respect B-tree entry size caps (PostgreSQL ~2,704 bytes per index tuple; avoid stuffing wide `TEXT`/`JSONB` blobs into B-tree indexes).

### Heap Tables vs. Clustered Indexes / Index-Organized Tables (IOTs)
- **Heap tables** (PostgreSQL always; Oracle default): Every index points directly to physical row location (`ctid`/ROWID) — 1 hop to table.
- **Clustered / IOT tables** (MySQL InnoDB always; SQL Server PK default; SQLite `rowid` tables & `WITHOUT ROWID`): Table rows live inside the primary-key B-tree itself. Primary-key lookups are automatically index-only.
- **Secondary-index tax on clustered tables:** Because rows move inside the primary B-tree on splits, secondary indexes cannot store physical pointers; they store the **clustering key (PK)** instead. Looking up a non-covered row via a secondary index searches **two B-trees** (secondary index scan → primary B-tree lookup per row), and wide clustering keys (e.g., 36-byte UUID text PKs in InnoDB or SQLite `WITHOUT ROWID`) bloat every secondary index. Prefer compact sequential integer keys (`BIGINT` / `INTEGER PRIMARY KEY`) or heap tables when a table has many secondary indexes.

---

## 5. Predicates That Defeat Indexes (and Exact Fixes)

### A. Functions, Casts, and Arithmetic on Columns
Optimizers do not contain algebra solvers; wrapping an indexed column in a function hides it from standard B-tree indexes.

```sql
-- BAD: wraps indexed columns -> full scan
WHERE DATE(created_at) = '2026-05-01'
WHERE LOWER(email) = 'alice@example.com'
WHERE price * 1.10 > 100

-- GOOD: keep column bare on one side!
WHERE created_at >= '2026-05-01T00:00:00Z' AND created_at < '2026-05-02T00:00:00Z'
WHERE price > 100 / 1.10
```

When a transformation is unavoidable (like case-insensitive lookup), create a **deterministic / `IMMUTABLE` expression index** and standardize on ONE function across the entire codebase (never mix `UPPER()` and `LOWER()` on the same column):
```sql
-- SQLite (3.9+) & PostgreSQL:
CREATE INDEX idx_users_email_lower ON users (LOWER(email));
-- Query MUST match the exact expression:
SELECT id FROM users WHERE LOWER(email) = LOWER(?);
```
- **Deterministic rule:** Never mark a time-dependent or volatile function (e.g., computing age from `CURRENT_DATE`) as `IMMUTABLE`/`DETERMINISTIC` to force indexing — the index freezes the computed value at insert/update time and silently returns stale results later.
- **PostgreSQL / SQLite `COLLATE NOCASE` / `citext`:** In SQLite, indexing `(email COLLATE NOCASE)` works cleanly if queries also use `COLLATE NOCASE` (or column default collation).

### B. Implicit Type Mismatches
Never store numbers in `TEXT`/`VARCHAR` columns and compare against numeric literals (`WHERE zip_code = 10001`). Because a string can format a number in multiple ways (`'010001'`, `'10001'`), the engine casts the **column** to a number, disabling the index and risking runtime cast errors on non-numeric rows. Always match types strictly and convert the *parameter*, never the column.

### C. `LIKE` Patterns & Leading Wildcards
- **Prefix match (`LIKE 'abc%'`):** Can use a B-tree index as an access predicate (in PostgreSQL, requires `text_pattern_ops` / `C` collation if the database uses a non-C locale; in SQLite, `LIKE` is case-insensitive by default unless `PRAGMA case_sensitive_like = ON` or column has `COLLATE NOCASE`).
- **Leading wildcard (`LIKE '%abc%'` or `LIKE '%abc'`):** **Cannot** act as a B-tree access predicate.
- **Bind-parameter trap:** When writing `WHERE col LIKE ?`, many optimizers optimistically assume *no* leading wildcard and choose an index scan on `col` — which then degenerates into a full index scan + random heap lookups instead of a better index or sequential scan. Note that concatenating `'%' || ? || '%'` in SQL does *not* make all optimizers recognize the leading wildcard.
- **Real fix:** Use a dedicated text index — **SQLite FTS5** (`CREATE VIRTUAL TABLE ... USING fts5`), **PostgreSQL `pg_trgm` GIN/GiST index** (`gin_trgm_ops` accelerates `%term%`), or `tsvector` GIN. Only as a last resort to stop an optimizer from mis-picking a harmful index on a leading-wildcard `LIKE`, obfuscate the column (`col || '' LIKE ?`) so the planner chooses another index.

### D. Optional-Filter `OR` "Smart Logic"
```sql
-- BANNED ANTI-PATTERN: planner must prepare for all params = NULL -> full table scan
SELECT id, total FROM orders
WHERE (? IS NULL OR tenant_id = ?)
  AND (? IS NULL OR status = ?);
```
Even with bind-peeking / parameter sniffing, this creates nondeterministic plan flips.
**Fix:** Build **dynamic SQL** in application code containing only the active predicates, always binding values with parameters:
```sql
-- Active filters: tenant_id only
SELECT id, total FROM orders WHERE tenant_id = ?;
```

### E. Bind Parameters vs. Literals (Skew & Plan Reuse)
- **Default to bind parameters** for SQL-injection safety, plan caching, and avoiding `n!` join-order optimization overhead on complex queries.
- **Exception — extreme data skew:** With a bind parameter (`WHERE status = ?`), a generic plan assumes uniform distribution. If 99.5% of rows are `'done'` and 0.5% are `'pending'`, a literal (`WHERE status = 'pending'`) paired with a **partial index** guarantees an index scan for the rare hot state while avoiding index misuse for `'done'`.

---

## 6. NULLs & Partial (Filtered) Indexes

- **PostgreSQL & SQLite index `NULL`s** in standard B-tree indexes, so `WHERE col IS NULL` can use an index directly (unlike Oracle, which excludes all-NULL index rows unless a `NOT NULL` column or constant is added to the index).
- **Partial indexes** (PostgreSQL, SQLite 3.8+, SQL Server filtered indexes) index only rows matching a constant predicate:
  ```sql
  -- Hot queue query: WHERE processed_at IS NULL AND receiver_id = ?
  -- Drop processed_at from key columns — it is constant in the partial index!
  CREATE INDEX idx_messages_unprocessed
    ON messages (receiver_id, created_at)
    WHERE processed_at IS NULL;
  ```
  This shrinks the index **in two dimensions**: vertically (only unprocessed rows) and horizontally (fewer key columns), slashing both read I/O and write amplification on historical rows!
- **Matcher rule:** The query's `WHERE` clause must statically imply the partial index's `WHERE` predicate (using matching constants, not bind parameters for the constant condition).

---

## 7. Write Amplification & Index Maintenance Trade-Offs

Every index speeds reads at the expense of writes:

- **`INSERT`:** Index count is the **dominant cost factor** — adding even the first index dramatically multiplies insert time compared to an unindexed heap, and every additional index adds another B-tree traversal + leaf split risk.
  - **Bulk loads:** Wrap batches in a single transaction (`BEGIN ... COMMIT`, multi-row `VALUES`), and for offline/warehouse loads where no concurrent reads need the indexes, drop secondary indexes before loading and recreate them afterward.
- **`DELETE`:** Uses indexes to *locate* rows (`WHERE`), then pays index maintenance to remove entries.
  - **PostgreSQL MVCC nuance:** `DELETE` marks tuples dead in the heap without immediately modifying indexes; physical index cleanup is deferred to `VACUUM` (which still incurs background I/O and bloat if autovacuum lags).
  - **`TRUNCATE`:** Orders of magnitude faster than full-table `DELETE`, but does not fire row-level triggers and causes an implicit commit in MySQL/Oracle (transactional in PostgreSQL).
- **`UPDATE`:** Only pays maintenance for **indexes that include a modified column**.
  - **ORM danger:** ORMs that emit full-row `UPDATE t SET a=?, b=?, c=?, d=? WHERE id=?` force maintenance of *every* index even when only `d` changed (and defeat PostgreSQL **HOT — Heap-Only Tuple** updates!). Configure dynamic updates or write explicit minimal `SET` clauses.
- **Post-migration statistics:** Always run `ANALYZE` (SQLite/PostgreSQL) after creating indexes or bulk-loading data so cost-based optimizers have accurate row-count and distribution statistics.
