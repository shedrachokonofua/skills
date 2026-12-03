# Query Plans & Verification

Grounded in Markus Winand's *SQL Performance Explained* (Chapters 3 and 8) plus concrete verification recipes for SQLite/D1, PostgreSQL, and MySQL.

---

## 1. Why `N = 2` Benchmarks Lie (Scalability Rule)

Never validate query performance on a fixture with 2–20 rows:
1. **Tiny tables fit in one 4 KB–8 KB page.** A full table scan (`SCAN` / `Seq Scan`) costs 1 page read and runs in < 0.1 ms — hiding `O(N)` and `O(N^2)` cliffs completely.
2. **Cost-based optimizers intentionally ignore indexes on tiny tables** because scanning 1 heap page is cheaper than reading 1 index page + 1 heap page.
3. **Concurrent load amplifies bad indexes exponentially.** Winand demonstrates a poorly indexed query taking **30x longer** under 25 concurrent queries than in an idle dev environment — even on an identical copy of production data.

**Verification rule:** Always verify execution plans and buffer/row counts on **`N >= 1,000`–`10,000` realistically distributed rows after running `ANALYZE`**, and verify **query count invariance** (`queries(N=50) == queries(N=5)`) in automated tests.

---

## 2. Reading SQLite & Cloudflare D1 `EXPLAIN QUERY PLAN`

### Commands
```bash
# Local SQLite database
sqlite3 app.db "ANALYZE; EXPLAIN QUERY PLAN <your SQL>;"

# Interactive inspection with schema & index definitions
sqlite3 app.db <<'SQL'
PRAGMA index_list('orders');
PRAGMA index_info('idx_orders_tenant_feed');
ANALYZE;
.eqp on
.timer on
SELECT id, created_at, total_cents
FROM orders
WHERE tenant_id = 42 AND (created_at, id) < ('2026-05-01', 9000)
ORDER BY created_at DESC, id DESC
LIMIT 20;
SQL

# Cloudflare D1 (local or preview)
wrangler d1 execute <db-name> --local --command "ANALYZE; EXPLAIN QUERY PLAN <your SQL>;"
```

### Decoding SQLite `EXPLAIN QUERY PLAN` Output

| Plan Line | Meaning | Verdict |
|---|---|---|
| `SCAN <table>` | Full table scan (every row read). | **FAIL** on any non-tiny table unless intentionally reading most of the table. |
| `SCAN <table> USING INDEX <idx>` / `USING COVERING INDEX <idx>` | Full scan of the entire B-tree index leaf chain. | **FAIL** if you expected a seek (common bug: leading-column gap, function on column, or bare `OR` with positional `?1/?2`). OK only for full-table aggregates or tiny lookup tables. |
| `SEARCH <table> USING INTEGER PRIMARY KEY (rowid=?)` | Direct B-tree seek on the table's clustered `rowid`. | **PASS (Gold).** `O(log N)` single lookup. |
| `SEARCH <table> USING COVERING INDEX <idx> (col1=? AND col2<?)` | Index-only B-tree seek; zero table B-tree lookups. | **PASS (Gold).** Verify all expected leading columns appear inside `(...)`. |
| `SEARCH <table> USING INDEX <idx> (col1=? AND col2>?)` | B-tree seek on secondary index + table lookup by `rowid` per match. | **PASS** for selective queries; consider covering index if returning many rows. |
| `USE TEMP B-TREE FOR ORDER BY` / `GROUP BY` / `DISTINCT` | Materialized sort/dedup buffer — breaks pipelining! | **FAIL** on paginated/Top-N queries; fix index column order or `ASC`/`DESC` direction. |
| `AUTOMATIC COVERING INDEX` / `BLOOM FILTER` | SQLite built a temporary index on the fly for a join/subquery. | **WARNING / FAIL** on hot paths — add a permanent index on the join/filter column! |

### SQLite Plan Gotchas
- **Operator shorthand:** SQLite prints `(created_at<?)` even when the SQL uses `<=` or row values `(created_at, id) < (?, ?)` — it summarizes range bounds with `<` / `>`. Verify the exact columns listed in parentheses against `PRAGMA index_info('<idx>')`.
- **Inspecting actual scan work:** Where SQLite is compiled with `SQLITE_ENABLE_STMT_SCANSTATUS`, `.scanstats on` prints actual loop counts and rows visited per plan node. Otherwise, benchmark with `.timer on` at `N = 10,000` vs `N = 100,000` and verify latency stays flat.
- **Keep stats fresh:** Run `ANALYZE` after bulk inserts or migrations, and `PRAGMA optimize;` before closing long-lived connections.

---

## 3. Reading PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)`

### Commands
```sql
ANALYZE orders;

-- For SELECT:
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at, total_cents
FROM orders
WHERE tenant_id = 42 AND (created_at, id) < ('2026-05-01', 9000)
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- CRITICAL SAFETY RULE: EXPLAIN ANALYZE EXECUTES THE STATEMENT!
-- Always wrap INSERT / UPDATE / DELETE in a rolled-back transaction:
BEGIN;
EXPLAIN (ANALYZE, BUFFERS)
UPDATE orders SET status = 'archived' WHERE created_at < '2025-01-01';
ROLLBACK;
```

### Decoding PostgreSQL Plan Nodes

| Node | Meaning | What to Check |
|---|---|---|
| `Seq Scan` | Full table scan (multi-block sequential I/O). | **FAIL** for selective lookups on large tables. OK for tiny tables or > ~15–20% table reads. |
| `Index Only Scan` | Covering index scan — reads index leaves only. | **PASS (Gold)** when `Heap Fetches: 0` (or tiny). High `Heap Fetches` means pages aren't all-visible → run `VACUUM <table>`. |
| `Index Scan` | B-tree traversal + immediate heap fetch per tuple. | **PASS** when `actual rows` is small and `Rows Removed by Filter` is low. |
| `Bitmap Index Scan` → `Bitmap Heap Scan` | Collects matching TIDs into a bitmap, sorts by physical page order, reads heap sequentially. | **PASS** for medium-selectivity / poorly clustered ranges. Watch `Heap Blocks: exact=X lossy=Y` — `lossy` means `work_mem` overflowed and PostgreSQL must recheck every row on those pages. |
| `Sort` under `Limit` | Check `Sort Method`: `top-N heapsort` (`O(N log k)`) or `external merge Disk` (spilled!). | **FAIL** on hot paginated/Top-N queries — align index with `ORDER BY` to get pipelined `Limit -> Index [Only] Scan` with zero `Sort` node! |

### Winand's Two Crucial PostgreSQL Plan Rules
1. **`Index Cond` hides access vs. index-filter predicates!** PostgreSQL lists BOTH access predicates and index filter predicates under the single label `Index Cond: (...)`. You **must** compare `Index Cond` against the actual index definition (`\d+ orders`) to confirm there is no skipped leading column or range-before-equality bug!
2. **`Filter:` is ALWAYS a table-level (heap) filter** — even when printed directly under an `Index Scan`! Look at `Rows Removed by Filter: <count>`:
   - `actual rows=15` with `Rows Removed by Filter: 18400` means PostgreSQL fetched 18,415 heap tuples only to throw away 99.9% of them! Add that filter column to the index (or fix a function/type mismatch preventing index use).

### Reading `BUFFERS` & Statistics
- **`Buffers: shared hit=X read=Y`:** Each unit is one 8 KB page. Unlike wall-clock milliseconds (which fluctuate with CPU cache and warm/cold OS buffers), **buffer touches are deterministic**. A healthy keyset page query touches ~4–25 pages (`O(log N + k)`), not thousands (`O(N)`).
- **Row-estimate accuracy:** Compare `(cost=... rows=EST ...)` vs `(actual ... rows=ACT ...)`. An order-of-magnitude discrepancy signals stale statistics (`ANALYZE <table>`) or correlated columns needing extended stats (`CREATE STATISTICS s_ab (dependencies, ndistinct) ON col_a, col_b FROM tbl; ANALYZE tbl;`).
- **Prepared statements:** PostgreSQL (9.2+) builds custom plans using actual bind values for the first 5 executions, then may switch to a generic plan if estimated cost is comparable — test skewed filters with `SET plan_cache_mode = force_generic_plan` if a prepared query regresses after 5 calls.

---

## 4. MySQL / MariaDB `EXPLAIN` Quick Reference

```sql
EXPLAIN SELECT ...;
-- MySQL 8.0.18+ (actually executes the query — wrap writes in ROLLBACK!):
EXPLAIN ANALYZE SELECT ...;
```

- **`type` column** (most critical indicator — do not be fooled by a non-null `key`!):
  - Good: `const`, `eq_ref`, `ref`, `range`.
  - Red flags: `index` (full index scan), `ALL` (full table scan).
- **`key_len` column:** Byte length of the index prefix actually used as **access predicates**. Compute expected bytes per column (e.g., `INT NOT NULL` = 4, nullable adds +1, `VARCHAR(N) utf8mb4` = `4*N + 2`) to confirm every expected leading column is seeking.
- **`Extra` column:**
  - `Using index` = **Index-Only Scan** (note: InnoDB omits `Using index` when scanning the clustered `PRIMARY` key even though it is index-only!).
  - `Using index condition` = **Index Filter Predicate** (Index Condition Pushdown — filters during leaf scan before touching table).
  - `Using where` = **Table-level filter** evaluated after loading rows.
  - `Using filesort` / `Using temporary` = Non-pipelined sort/group; breaks Top-N pipelining.

---

## 5. Copy-Paste Verification Harnesses (`N = 10,000`)

### A. Standalone SQLite `N = 10,000` Plan & Regression Script
Run in CI or locally against any migration before merging:

```bash
sqlite3 :memory: <<'SQL'
-- 1. Load your migration / schema
CREATE TABLE orders (
  id INTEGER PRIMARY KEY,
  tenant_id INTEGER NOT NULL,
  status TEXT NOT NULL,
  created_at TEXT NOT NULL,
  total_cents INTEGER NOT NULL,
  notes TEXT
);
CREATE INDEX idx_orders_tenant_feed ON orders (tenant_id, created_at DESC, id DESC);

-- 2. Seed N = 10,000 realistic rows (multiple tenants, timestamps, statuses)
WITH RECURSIVE cnt(x) AS (
  SELECT 1 UNION ALL SELECT x + 1 FROM cnt WHERE x < 10000
)
INSERT INTO orders (id, tenant_id, status, created_at, total_cents, notes)
SELECT
  x,
  (x % 20) + 1,
  CASE WHEN x % 50 = 0 THEN 'pending' ELSE 'done' END,
  datetime('2026-01-01', '+' || (x * 60) || ' seconds'),
  (x * 137) % 50000,
  'payload-' || x
FROM cnt;

-- 3. Gather statistics BEFORE checking plans
ANALYZE;

-- 4. Verify plans (inspect output: must be SEARCH, zero SCAN <table>, zero TEMP B-TREE)
.headers off
SELECT '--- Keyset Page N ---';
EXPLAIN QUERY PLAN
SELECT id, created_at, total_cents
FROM orders
WHERE tenant_id = 7 AND (created_at, id) < ('2026-01-05 00:00:00', 5000)
ORDER BY created_at DESC, id DESC
LIMIT 20;
SQL
```

### B. Standalone PostgreSQL `N = 10,000` Buffer-Budget Check
```sql
CREATE TEMP TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  tenant_id INT NOT NULL,
  status TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  total_cents INT NOT NULL
);
CREATE INDEX idx_orders_tenant_feed
  ON orders (tenant_id, created_at DESC, id DESC)
  INCLUDE (total_cents);

INSERT INTO orders (tenant_id, status, created_at, total_cents)
SELECT
  (g % 20) + 1,
  CASE WHEN g % 50 = 0 THEN 'pending' ELSE 'done' END,
  TIMESTAMPTZ '2026-01-01 00:00:00Z' + (g * INTERVAL '1 minute'),
  (g * 137) % 50000
FROM generate_series(1, 10000) AS g;

VACUUM ANALYZE orders;

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at, total_cents
FROM orders
WHERE tenant_id = 7 AND (created_at, id) < (TIMESTAMPTZ '2026-01-05 00:00:00Z', 5000)
ORDER BY created_at DESC, id DESC
LIMIT 20;
-- Target: Index Only Scan, Heap Fetches: 0, Buffers: shared hit < 20, zero Sort node.
```

### C. Automated Query-Count Assertion (Catch N+1 Regressions in Tests)
Wrap your DB driver/client in tests to count executed statements and assert **`O(1)` query count** as fixture size grows 10x:

```ts
// Pseudocode (works with better-sqlite3, D1, pg, Drizzle, Prisma, SQLAlchemy, etc.)
async function assertConstantQueryCount(runEndpoint: () => Promise<unknown>) {
  await seedParentsAndChildren({ parents: 5, childrenPerParent: 4 });
  const countSmall = await countSqlQueries(runEndpoint);

  await seedParentsAndChildren({ parents: 50, childrenPerParent: 4 });
  const countLarge = await countSqlQueries(runEndpoint);

  // Strict O(1) gate: scaling rows 10x must NOT add a single extra SQL query!
  expect(countLarge).toBe(countSmall);
  expect(countLarge).toBeLessThanOrEqual(3); // e.g., 1 auth + 1 parents + 1 batched children
}
```
Combine this with an `EXPLAIN QUERY PLAN` / `EXPLAIN` assertion in your test suite that fails if any hot query plan emits `SCAN <table>`, `Seq Scan`, `AUTOMATIC COVERING INDEX`, or `USE TEMP B-TREE FOR ORDER BY`.
