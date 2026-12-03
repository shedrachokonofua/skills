# Joins, Sorting, Grouping & Pagination

Grounded in Markus Winand's *SQL Performance Explained* (Chapters 4, 6, and 7), adapted for SQLite/D1, PostgreSQL, and MySQL.

---

## 1. Join Algorithms & Algorithm-Specific Indexing

Every relational engine joins **two tables at a time**, chaining intermediate results (ideally pipelined row-by-row rather than materialized in memory). Join order does not change results, but drastically changes speed — and evaluating all join orders grows factorially (`n!`), making **bind parameters** essential for multi-table queries so plans are reused instead of recompiled.

The right index depends on **which join algorithm** the optimizer picks:

| Join Algorithm | How It Works | Best When | How to Index / Optimize |
|---|---|---|---|
| **Nested Loops** | Scans driving (outer) table; for each row, executes an inner lookup on the joined table. | Driving result set is **small** (selective `WHERE` or `LIMIT`), or SQLite (which executes joins via nested loops). | 1. Index driving table's `WHERE` predicates.<br>2. **Index inner table's join columns** (plus selective inner `WHERE` predicates, equality first!). |
| **Hash Join** (PG, MSSQL, Oracle, MySQL 8.0.18+) | Loads smaller input into an in-memory hash table; scans larger input once and probes the hash table in `O(1)`. | **Large** join inputs where repeated B-tree lookups would thrash I/O. | 1. **Do NOT add indexes just on join columns** — hash join scans each input once.<br>2. Index **independent `WHERE` predicates** on either side (symmetric wrt join order).<br>3. **Select fewer columns** (no `SELECT *`) so the build hash table fits in `work_mem` without spilling to disk! |
| **Sort-Merge Join** (PG, MSSQL, Oracle) | Merges two inputs already sorted by the join key in a single linear pass. | Both sides are **already sorted via indexes** (avoids expensive explicit sorts), or non-equi/range merges. | Align indexes on both tables with the join key order to eliminate sort stages; rarely optimal if both sides require explicit sorting. |

> **SQLite note:** SQLite does not implement hash joins or sort-merge joins — it runs nested loops (and synthesizes an `AUTOMATIC COVERING INDEX` if you forgot an index on the inner join column). Seeing `AUTOMATIC COVERING INDEX` in SQLite `EXPLAIN QUERY PLAN` is a direct signal to create a permanent index on the join column(s)!

---

## 2. Eliminating N+1 Selects & Row-by-Row Loops

### The N+1 Antipattern
Fetching `N` parent rows in 1 query, then running 1 query per parent inside application code (`for (const order of orders) await db.query('SELECT * FROM items WHERE order_id = ?', [order.id])`) is a manual nested-loops join **over the network**. Network/IPC latency stacks on top of disk seeks, turning 50 rows into 51 round trips.

**Exact fixes:**
1. **Join in SQL** when parent+child shape fits cleanly (1 query total).
2. **Batched `IN` / `ANY` (2 queries total, zero parent duplication):** Ideal for 1:N trees with large parent rows or multiple sibling collections:
   ```sql
   -- Query 1: fetch page of N parents (e.g., 20 orders)
   SELECT id, customer_id, created_at FROM orders WHERE tenant_id = ? ORDER BY created_at DESC, id DESC LIMIT 20;

   -- Query 2 (PostgreSQL): single round trip for ALL children via = ANY($1)
   SELECT order_id, sku, qty FROM order_items WHERE order_id = ANY($1);

   -- Query 2 (SQLite/D1): single round trip with json_each or bound IN (?, ?, ...)
   SELECT order_id, sku, qty FROM order_items
   WHERE order_id IN (SELECT value FROM json_each(?));
   ```
   Ensure `order_items` has an index with `order_id` as its leading column!

### ORM Traps to Audit
- **Lazy loading in loops:** Default lazy relations silently fire N+1 queries during serialization. Always log SQL in tests and assert constant query counts.
- **Fetch-join parent duplication:** `LEFT JOIN` eager fetches multiply parent rows by child count; deduplicate properly (`DISTINCT` or ID-keyed map) and avoid combining 1:N `JOIN` with `LIMIT` on the joined result (which slices child rows instead of parent count — paginate parent IDs first, then join!).
- **Hidden `ORDER BY` injection:** Some ORMs inject `ORDER BY` on eager prefetches, silently forcing sorts. Inspect generated SQL.

### Set-Based SQL vs. Row-by-Row Loops
Never load an entire table or recompute an aggregate inside a per-row loop. Push set logic into SQL:
- **Per-entity counts/totals:** Single `GROUP BY` or correlated lateral/window query instead of looping `SELECT COUNT(*)`.
- **Bulk inserts:** Multi-row `INSERT INTO t (a, b) VALUES (?, ?), (?, ?), ...` (or PostgreSQL `UNNEST` / `COPY`) inside one transaction.
- **Bulk updates:** Single `UPDATE ... FROM (VALUES ...) AS v(...)` (PG / SQLite 3.33+) or `INSERT ... ON CONFLICT DO UPDATE` instead of `N` single-row updates.

---

## 3. Pipelined `ORDER BY` & `GROUP BY`

Standard `Sort` and `HashAggregate` operations are **blocking (materializing)**: the engine must read and buffer the **entire** input before outputting row 1. When an index already delivers rows in the required order, the engine runs **pipelined** — streaming row 1 immediately without buffering.

### The Scanned-Range Sort Rule (Critical!)
Pipelining does not require the *entire* index to match `ORDER BY` — it requires the **scanned index range** to be sorted in `ORDER BY` order:

```sql
-- Index: (tenant_id, created_at DESC, id DESC)

-- PIPELINED! tenant_id is pinned by '=', so the scanned slice is strictly sorted by (created_at DESC, id DESC)
SELECT id, created_at FROM orders
WHERE tenant_id = ?
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- NOT PIPELINED! Range on leading column breaks sort order of subsequent column:
-- Index: (created_at, product_id)
SELECT product_id, SUM(amount) FROM sales
WHERE created_at >= '2026-01-01'      -- range spans multiple dates -> product_id is interleaved!
GROUP BY product_id;                  -- forces HashAggregate / TEMP B-TREE!
```

### Direction (`ASC`/`DESC`) & `NULLS FIRST/LAST`
- **All-reversed works automatically:** Because B-tree leaves are doubly linked, an index on `(a ASC, b ASC)` satisfies both `ORDER BY a ASC, b ASC` and `ORDER BY a DESC, b DESC` (backward index scan).
- **Mixed directions require a matching index:** `ORDER BY a ASC, b DESC` cannot use `(a ASC, b ASC)` without an explicit sort; define `CREATE INDEX ... ON t (a ASC, b DESC)`.
- **`NULLS FIRST` / `NULLS LAST`:**
  - **PostgreSQL:** Default is `ASC NULLS LAST` / `DESC NULLS FIRST`; supports explicit `NULLS FIRST/LAST` in both queries and `CREATE INDEX`.
  - **SQLite:** Sorts `NULL` smallest (`ASC NULLS FIRST` / `DESC NULLS LAST`); SQLite 3.30+ accepts `NULLS FIRST/LAST` in `ORDER BY`, but B-tree indexes store `NULL`s first/last strictly by `ASC`/`DESC` — requesting non-default NULL placement forces `USE TEMP B-TREE FOR ORDER BY` unless column is `NOT NULL`!
  - **IOT/Clustered secondary index quirk (InnoDB / SQLite `WITHOUT ROWID`):** The clustering key is implicitly appended in `ASC` order to secondary indexes; if you need mixed `col DESC, pk ASC` vs `col DESC, pk DESC`, explicitly include the PK with the matching direction.

### Why the Optimizer Still Picks `Sort` (Winand's Diagnostic Test)
If your plan shows `Sort` / `USE TEMP B-TREE` when you expected pipelining, it has one of two causes:
1. **Cost preference (full-result bias):** Without `LIMIT`, the planner optimizes for *time to the last row* — a sequential scan + quick sort can be cheaper than many random index-to-table hops. Adding `LIMIT n` flips the planner to the pipelined index scan.
2. **Order mismatch in the scanned range:** To test which cause applies, temporarily set `ORDER BY` to the exact full index column list. If the sort disappears, your original `ORDER BY` didn't match the scanned index order; if the sort stays, it's a cost/LIMIT preference.

### Pipelined `GROUP BY`
Databases execute `GROUP BY` via either **Hash Aggregation** (buffers only the distinct group buckets — low memory when group count is small, non-pipelined) or **Sort/Group** (requires input ordered by grouping keys). With a matching index (and no range predicate before the grouping key), Sort/Group runs **pipelined** (`GroupAggregate` in PG without a child `Sort`, no `TEMP B-TREE` in SQLite), emitting each finished group immediately — crucial for `GROUP BY ... LIMIT n` queries.

---

## 4. Top-N Queries

To get `O(log N + k)` latency (independent of total table size, scaling linearly only with `k` returned rows):
1. Always specify an explicit limit (`LIMIT k` / `FETCH FIRST k ROWS ONLY`) — never fetch all rows and slice in application code.
2. Back `WHERE` + `ORDER BY` with a matching B-tree index so the engine executes a **pipelined stopkey scan** and aborts after `k` rows.
3. Verify the plan does **not** run a blocking `Sort` underneath `Limit`! (Aborting a materialized sort after 10 rows still paid to read and sort the entire input.)

---

## 5. Keyset (Seek) Pagination vs. `OFFSET`

### Why `OFFSET` Fails in Production
1. **Linear degradation (`O(offset + limit)`):** The database must scan and discard `offset` rows on every page request. Performance divergence from keyset pagination becomes clearly visible around **page 20** and catastrophic at page 500+.
2. **Data drift:** Inserting or deleting a row while a user pages forward shifts row numbers — users see duplicate items or silently miss items.

### Implementing Keyset (Seek) Pagination Correctly

**Step 1 — Enforce a deterministic `ORDER BY`:**
If the business sort column (`created_at`) is not unique, rows with identical timestamps can shuffle across executions (especially under parallel scans). **Always append a unique, `NOT NULL` tie-breaker** (typically `id`):
```sql
ORDER BY created_at DESC, id DESC
```

**Step 2 — Create the matching index (equality prefix first, then sort columns + tie-breaker):**
```sql
CREATE INDEX idx_orders_tenant_feed
  ON orders (tenant_id, created_at DESC, id DESC);
```

**Step 3 — Pass the last row's `(created_at, id)` as an opaque cursor and seek directly past it:**

#### Preferred: Row-Value Comparison (PostgreSQL, SQLite 3.15+, MySQL 5.7+)
```sql
-- Page 1 (no cursor):
SELECT id, created_at, total_cents
FROM orders
WHERE tenant_id = ?
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Page N+1 (cursor = last row's created_at, id):
SELECT id, created_at, total_cents
FROM orders
WHERE tenant_id = ?
  AND (created_at, id) < (?, ?)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```
- Row-value comparison `(a, b) < (?, ?)` works cleanly when **both sort columns share the same direction** (`DESC, DESC` → `<`; `ASC, ASC` → `>`).
- In **PostgreSQL** and **SQLite 3.15+**, row values act directly as index **access predicates** (`Index Cond` / `SEARCH ... USING INDEX`), skipping all prior pages in `O(log N)` time!

#### Critical Fallback: Mixed Directions, Unsupported Engines, & The Positional-Bind `OR` Trap
If your sort mixes directions (`ORDER BY created_at DESC, id ASC`) or targets an engine without indexable row values (SQL Server, Oracle), you must expand the comparison.

**WARNING — NEVER write bare `OR` with positional parameters:**
```sql
-- BANNED! Databases (including SQLite with ?1/?2/?3 and PG/Oracle/MSSQL) do NOT
-- factor out `created_at <= ?` from an OR branch -> degrades to full index/table SCAN!
WHERE tenant_id = ?1
  AND (created_at < ?2 OR (created_at = ?3 AND id < ?4))
```
**EXACT FIX — Add the redundant leading bound explicitly so the B-tree seeks:**
```sql
-- Portable, verified index SEEK across SQLite, PostgreSQL, MySQL, Oracle, SQL Server:
WHERE tenant_id = ?1
  AND created_at <= ?2                          -- redundant bound = ACCESS PREDICATE!
  AND (created_at < ?3 OR (created_at = ?4 AND id < ?5))
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Equivalent mixed-direction example (ORDER BY created_at DESC, id ASC):
WHERE tenant_id = ?1
  AND created_at <= ?2
  AND (created_at < ?3 OR (created_at = ?4 AND id > ?5))
ORDER BY created_at DESC, id ASC
LIMIT 20;
```
(Add a brief SQL comment explaining why `created_at <= ?` is intentional so nobody "cleans it up" and reintroduces a full scan!)

### Keyset Trade-Offs & Reverse Paging
- **No arbitrary page jump ("Go to page 47"):** Use keyset for feeds, infinite scroll, cursors, exports, and Prev/Next UIs. If a UI genuinely needs numbered pages, cap page depth (e.g., max 20 pages) or use keyset with first/prev/next controls.
- **Previous-page (reverse) browsing:** Flip both the comparison operator (`<` → `>`) and every `ORDER BY` direction (`DESC` → `ASC`), fetch `LIMIT k` using the **first** row of the current page as cursor, then reverse the `k` rows in application memory.
- **Fetching `hasNextPage` without `COUNT(*)`:** Request `LIMIT pageSize + 1`; if `pageSize + 1` rows return, pop the extra row and set `hasNextPage = true`. Avoid running an unindexed `SELECT COUNT(*)` on every page request!
- **Window function pagination (`ROW_NUMBER()`):** Avoid in PostgreSQL, SQLite, and MySQL — unlike Oracle (`WINDOW NOSORT STOPKEY`) and SQL Server, they do not pipeline-abort `ROW_NUMBER()` scans cleanly, making them slower than even `OFFSET`.
