# Isolation Levels, Anomalies, and Database Engine Quirks

Deep reference for diagnosing and preventing concurrency anomalies in relational and document databases. Grounded in *Designing Data-Intensive Applications (2nd ed.)*, Chapters 8 (Transactions).

---

## 1. ACID Reality Check

"ACID" is not a uniform specification — guarantees vary dramatically by engine:

- **Atomicity** means **abortability** (all-or-nothing rollback on crash or error), *not* concurrency safety. A transaction can be atomic and still suffer lost updates or write skew.
- **Consistency** is an **application-level invariant** (e.g., debits equal credits, at least one doctor on call). The database only enforces invariants explicitly declared as schema constraints (`UNIQUE`, `CHECK`, `FOREIGN KEY`, `EXCLUDE`).
- **Isolation** controls how concurrent transactions interact. Classic textbook isolation means **serializability**, yet almost all production databases default to weaker levels (`READ COMMITTED` or `REPEATABLE READ`).
- **Durability** is probabilistic, never absolute: combine WAL + `fsync` + checksums + replication + periodically tested backups.

### Transaction Retry Rules

When a database aborts a transaction for concurrency reasons, your retry wrapper must distinguish error classes:

| Error Class | Examples (SQLSTATE / Code) | Action |
| :--- | :--- | :--- |
| **Transient concurrency conflict** | PG `40001` (serialization failure), PG `40P01` (deadlock), MySQL `1213` (deadlock), SQLite `SQLITE_BUSY`, OCC `0 rows updated` | Retry the **entire** transaction from `BEGIN` with bounded attempts (e.g., 3–5) and full-jitter exponential backoff |
| **Permanent domain / constraint failure** | PG `23505` (unique violation), `23503` (FK violation), `23514` (check violation), MySQL `1062` | Do **not** blindly retry — map to domain outcome (idempotent hit, `409 Conflict`, or `422 Unprocessable Entity`) |
| **System overload / pool exhaustion** | Connection timeouts, lock wait timeout (`55P03`, MySQL `1205`) | Shed load or back off aggressively; blind retries amplify contention into a retry storm |

Never execute external side effects (charging a card, sending email, publishing to a non-transactional broker) *inside* a retryable transaction body — if the transaction aborts and retries, the external effect fires multiple times.

---

## 2. Read Committed and Snapshot Isolation (MVCC)

### Read Committed
Guarantees only two things:
1. **No dirty reads:** Readers only see committed data. Modern engines implement this with **MVCC** (keeping old committed row versions while a write is in progress) rather than read locks, which would stall writers.
2. **No dirty writes:** Row-level write locks are acquired before modifying a row and held until `COMMIT` or `ROLLBACK`.

**What Read Committed allows — Read Skew (Non-Repeatable Read):**
A transaction reads Account A ($500), another transaction transfers $100 from A to B and commits, then the first transaction reads Account B ($600). The reader sees $1,100 total instead of $1,000. While tolerable for some short UI queries, read skew breaks:
- **Database backups** (foreign keys and balances captured across different points in time become permanently corrupt on restore).
- **Analytical queries and integrity audits** (sum checks report phantom imbalances).

### Snapshot Isolation (MVCC Visibility Rules)
Every transaction reads from a consistent point-in-time snapshot taken at its start (or first statement). Core invariant: **readers never block writers, and writers never block readers.**

In MVCC engines like PostgreSQL, each transaction receives an incrementing `txid`, and each row version records `created_by` and `deleted_by`:
- A row version is **visible** to transaction `T` if and only if:
  1. `created_by` was already **committed** before `T` began (ignoring in-progress, later-started, and aborted transactions), AND
  2. `deleted_by` is empty, aborted, or committed **after** `T` began.
- Some storage engines (LMDB, CouchDB, Datomic) implement MVCC via immutable copy-on-write B-trees, where each write creates a new tree root.

> **Critical MVCC `WHERE`-Clause Exception:** Many MVCC engines deviate from pure snapshot visibility when evaluating the `WHERE` clause of an `UPDATE` or `DELETE` statement. If another transaction concurrently committed a modification to a target row:
> - Under PostgreSQL `READ COMMITTED`, PostgreSQL waits for the writer to commit, then re-evaluates the `WHERE` clause against the **newly committed row version** (causing silent read-modify-write overwrite if the new column value was computed from an earlier `SELECT`).
> - Under PostgreSQL `REPEATABLE READ`, PostgreSQL detects the concurrent update to the same row and immediately aborts with `ERROR: could not serialize access due to concurrent update` (`40001`).

---

## 3. Lost Updates: Four Defenses and Their Boundaries

A **lost update** occurs when two transactions perform a read-modify-write cycle concurrently: both read value `10`, compute `11`, and write `11` — one increment vanishes. ORM frameworks frequently trigger this accidentally by fetching full entities, mutating one field in memory, and saving all columns back.

### Defense 1: Atomic Single-Object Operations (First Choice)
Express the mutation inside one database command so the engine holds an exclusive lock (or executes serially) during read-modify-write:

```sql
-- Atomic counter / inventory decrement with guard
UPDATE inventory
SET available = available - $qty
WHERE sku = $sku AND available >= $qty
RETURNING available;
```

Equivalent primitives exist in document and KV stores (MongoDB `$inc` / `$addToSet`, Redis `INCR` / Lua scripts). Does **not** work when logic spans multiple rows or requires arbitrary external computation.

### Defense 2: Explicit Row Locking (`SELECT ... FOR UPDATE`)
Force concurrent read-modify-write cycles to wait in line:

```sql
BEGIN;
SELECT balance_cents, tier FROM accounts WHERE id = $id FOR UPDATE;
-- Complex application logic computing new balance and tier...
UPDATE accounts SET balance_cents = $new_bal, tier = $new_tier WHERE id = $id;
COMMIT;
```

**Pitfalls:**
- Easy to forget `FOR UPDATE` on one code path (e.g., an admin endpoint or background job), reintroducing the race.
- Deadlocks if two transactions lock rows in opposite orders. **Rule:** Always lock multiple rows in deterministic ascending primary-key order (`ORDER BY id FOR UPDATE`).
- For job queues, use `SELECT ... FOR UPDATE SKIP LOCKED` to avoid head-of-line blocking; use `FOR UPDATE NOWAIT` when immediate failure is better than waiting.

### Defense 3: Automatic Lost-Update Detection (First-Committer-Wins)
Allow concurrent transactions to proceed optimistically; if two update the same row from the same snapshot, abort the second commit and require a retry.
- **Supported:** PostgreSQL `REPEATABLE READ`, Oracle `SERIALIZABLE`, SQL Server `SNAPSHOT`.
- **NOT supported:** MySQL/InnoDB `REPEATABLE READ` (silently allows lost updates on plain `SELECT` + `UPDATE`).
- **Requirement:** Application code **must** wrap the transaction in a retry loop on serialization failure (`40001`).

### Defense 4: Compare-and-Set (Optimistic Concurrency Control)
Gate the `UPDATE` on a monotonic `revision` (or content hash / ETag) without holding database locks across user think-time or multi-request workflows:

```sql
UPDATE documents
SET body = $new_body, revision = revision + 1
WHERE id = $doc_id AND revision = $seen_revision;
-- Verify affected_rows == 1; if 0, reload and retry or return 409 Conflict.
```

Also applies to non-transactional stores and object storage conditional writes (`If-Match` / `If-None-Match`).

**Distributed boundary:** Locks and CAS assume a single authoritative copy of the row. Neither works safely in asynchronous multi-leader or standard Dynamo-style leaderless stores; those require commutative operations (CRDTs) or sibling merging with version vectors.

---

## 4. Write Skew and Phantoms

### Write Skew
**Write skew** is a generalization of lost updates across **multiple rows**: two transactions read an overlapping premise, make a valid decision individually, and then update **different** rows so their writes do not collide — yet the combined result breaks a business invariant.

Classic examples:
- **On-call doctors:** Rule requires `>= 1` doctor on call. Both Aaliyah and Bryce check `COUNT(*) WHERE on_call = true` (both see `2`), then each updates *their own row* to `on_call = false`. Both commit under Snapshot Isolation; `0` doctors remain on call.
- **Double-spending across accounts / claims:** Both transactions check total balance across checking + savings (or claim limit across rows) and insert separate debit rows.
- **Preventing duplicate active state:** Two transactions check that no row has `status = 'ACTIVE'` for `tenant_id`, then each inserts a new active row.

**Why Snapshot Isolation fails:** Neither automatic lost-update detection nor single-row atomic updates detect write skew because the two transactions modify disjoint rows.

### Phantoms
A **phantom** occurs when a write in one transaction changes the result of a search query (`SELECT ... WHERE ...`) in another transaction. Check-then-insert races (booking a meeting room for `[10:00, 11:00]`, claiming a username) are phantoms: both transactions query for conflicting rows, find **zero** rows, and insert conflicting records. Because no row exists at read time, `SELECT ... FOR UPDATE` has nothing to lock!

### Exact Defenses Against Write Skew and Phantoms

1. **Use `SERIALIZABLE` isolation (preferred when supported via SSI):** Automatically detects read-write premise violations across rows and phantoms. Requires retry logic on `40001`.
2. **Use schema constraints whenever the invariant maps to keys or ranges:**
   - Uniqueness (usernames, idempotency keys, one active subscription per user):
     ```sql
     CREATE UNIQUE INDEX uniq_one_active_sub
     ON subscriptions (user_id) WHERE status = 'ACTIVE';
     ```
   - Non-overlapping intervals in PostgreSQL (room bookings, shift ranges):
     ```sql
     CREATE EXTENSION IF NOT EXISTS btree_gist;
     ALTER TABLE bookings ADD CONSTRAINT no_room_overlap
       EXCLUDE USING gist (room_id WITH =, during WITH &&);
     ```
3. **Lock existing premise rows (`SELECT ... FOR UPDATE`):** Works only when rows exist to lock (e.g., locking all currently on-call rows for `shift_id = 1234`, or locking a parent `rooms` row for the room being booked so all bookings for that room serialize on the room row).
4. **Materialize conflicts (last resort):** When stuck on weak isolation without exclusion constraints or a natural parent lock row, pre-populate a dedicated lock table (e.g., `room_slots(room_id, slot_start)` for every 15-minute slot) and `SELECT ... FOR UPDATE` those concrete rows before checking and inserting into `bookings`. Only use when no cleaner alternative exists — it leaks concurrency control into your domain schema.

---

## 5. How Databases Implement True Serializability

| Strategy | Mechanism | Strengths | Trade-offs & Limits |
| :--- | :--- | :--- | :--- |
| **Actual Serial Execution** (Redis, VoltDB, SQLite write lock) | Execute transactions one by one on a single thread (or per shard) | Zero lock/conflict overhead; fast for short, in-memory single-shard txs | Throughput capped at 1 CPU core per shard; interactive multi-round-trip txs stall the thread (requires stored procedures); cross-shard txs collapse throughput (~1k/s); one slow query stalls everything |
| **Two-Phase Locking — 2PL** (MySQL/InnoDB `SERIALIZABLE`, SQL Server `SERIALIZABLE`, DB2) | Shared read locks + exclusive write locks held until commit/abort; phantoms stopped via **index-range (gap/next-key) locks** | Pessimistic: guarantees progress without aborts when uncontended | **Writers block readers and readers block writers**; erratic tail latencies; frequent deadlocks; missing index forces fallback to a **full table lock** |
| **Serializable Snapshot Isolation — SSI** (PostgreSQL `SERIALIZABLE`, CockroachDB) | Optimistic MVCC: readers never block writers; tracks (1) reads of stale MVCC versions and (2) writes hitting prior readers' index-range "tripwires"; aborts dangerous rw-cycles at commit | Keeps Snapshot Isolation's read scalability & long-running read-only snapshots; scales across cores/nodes | Requires app-level retry on `40001`; high write contention causes high abort rates; keep read-write txs short; missing indexes coarsen predicate locks to page/table level (false-positive aborts) |

---

## 6. Engine Quirks Matrix

Never assume SQL isolation level keywords mean the same thing across engines:

| Engine | Default Level | `REPEATABLE READ` Reality | `SERIALIZABLE` Reality | Critical Quirks & Mandatory Habits |
| :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL** | `READ COMMITTED` | True Snapshot Isolation + **auto-aborts lost updates (`40001`)**. Still allows **write skew & phantoms**. | True **SSI** (optimistic, non-blocking reads, aborts dangerous rw-antidependency cycles with `40001`). | Always retry `40001` & `40P01`. For analytical dumps under `SERIALIZABLE`, use `BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE` (waits once for safe snapshot, then never aborts). Use `EXCLUDE USING gist` for intervals. |
| **MySQL / InnoDB** | `REPEATABLE READ` | Weaker than pure Snapshot Isolation: plain `SELECT` reads snapshot, but `UPDATE`/`DELETE` does a **current read** on latest committed rows — **does NOT detect lost updates!** | **2PL** (implicitly adds `FOR SHARE` to every plain `SELECT`; uses gap/next-key locks). | Never trust InnoDB `REPEATABLE READ` to stop lost updates: use atomic SQL, `SELECT ... FOR UPDATE`, or OCC `WHERE version = ?`. Watch for gap-lock deadlocks (`1213`) on non-unique/unindexed predicates. |
| **SQLite** | Serializable (single-writer file lock) | N/A (single writer + snapshot readers in WAL mode) | Single writer serialized at a time | Enable `PRAGMA journal_mode = WAL;` and `PRAGMA busy_timeout = 5000;`. **Critical trap:** Default `BEGIN` (`BEGIN DEFERRED`) starts read-only and upgrades to a write lock on the first write; if another writer already holds the lock, SQLite returns `SQLITE_BUSY` **immediately, bypassing `busy_timeout`** to avoid deadlock. Always use **`BEGIN IMMEDIATE`** for any transaction that writes! |
| **Oracle** | `READ COMMITTED` | Not supported | **Snapshot Isolation only** (auto-aborts lost updates `ORA-08177`; **allows write skew & phantoms**). | Do not trust Oracle's `SERIALIZABLE` label for write skew — use `SELECT ... FOR UPDATE` or schema constraints. |
| **SQL Server** | `READ COMMITTED` (lock-based unless RCSI enabled) | 2PL for existing rows (allows phantoms) | 2PL with key-range locks | Enable `READ_COMMITTED_SNAPSHOT ON` to stop readers/writers blocking each other; use `SNAPSHOT` isolation for MVCC with lost-update abort (`3960`). |

### SQLite Safe Write Pattern

```sql
-- Connection initialization (once per connection):
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;   -- FULL if crash power-loss durability trumps speed
PRAGMA busy_timeout = 5000;    -- Wait up to 5s on lock contention
PRAGMA foreign_keys = ON;

-- Every write transaction (NEVER plain BEGIN / BEGIN DEFERRED):
BEGIN IMMEDIATE;
-- ... read and write safely; busy_timeout applies at BEGIN IMMEDIATE ...
COMMIT;
```
