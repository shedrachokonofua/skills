---
name: transactions-and-consistency
description: >-
  Design race-free database transactions, optimistic concurrency control, idempotent mutations, leases, fencing tokens, and replica-safe reads. Use when implementing multi-step writes, state machines, counters/quotas, background leases, webhooks, or debugging lost updates, write skew, clock bugs, and stale reads.
---

# Transactions & Consistency

Enforce data integrity under concurrency, retries, clock skew, pauses, and replication lag. Grounded in *Designing Data-Intensive Applications (2nd ed.)* — treat weak isolation, unreliable networks, arbitrary process pauses, and drifting clocks as the default runtime reality.

## Pre-Flight Concurrency & Consistency Checklist

Answer all 7 questions before writing any multi-step write, check-then-act, lease, or webhook handler:

1. **Invariant scope:** Does the rule span one row (lost update risk) or multiple rows / absence of rows (write skew / phantom risk)? Single-row atomic SQL handles the first; multi-row invariants need `FOR UPDATE`, `UNIQUE`/`EXCLUDE` constraints, conflict materialization, or `SERIALIZABLE`.
2. **Engine isolation reality:** What does this database *actually* guarantee at its default level? Never infer guarantees from SQL standard names — verify whether `REPEATABLE READ` detects lost updates and whether `SERIALIZABLE` is true SSI/2PL or Snapshot Isolation.
3. **Retry & duplicate safety:** If the request times out after commit and the client or webhook retries, will the mutation execute twice? Bind an origin-generated `idempotency_key` to a `UNIQUE` constraint inside the same database transaction.
4. **External side effects:** Does this transaction also publish an event, call an external API, or update a cache/search index? Never dual-write outside one atomic boundary — write to a transactional outbox inside the DB transaction and relay asynchronously.
5. **Time & pause sensitivity:** Does correctness depend on elapsed time, TTLs, or event ordering? Use monotonic clocks for durations, logical/fencing tokens for ordering and authority, and assume any thread can freeze for 15+ seconds (GC, VM live migration, disk stall).
6. **Lease authority:** If a background worker holds a lease, what stops a paused former holder ("zombie") from overwriting storage after its lease expires? Require a monotonically increasing fencing token validated by the storage layer on every write.
7. **Replica visibility:** After a user mutates data, could their next read hit a lagging async replica or bounce between replicas at different lag? Pin post-write reads to the primary or enforce an LSN/GTID watermark floor.

## Isolation Anomaly Matrix

| Anomaly | Concrete Symptom | Read Committed | Snapshot Isolation | Serializable | Exact Fix |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Dirty Read** | Reading uncommitted writes from a tx that later aborts | Prevented | Prevented | Prevented | Never use `READ UNCOMMITTED`; rely on MVCC committed reads |
| **Dirty Write** | Interleaved txs overwrite each other's uncommitted rows (mixed invoice + buyer) | Prevented | Prevented | Prevented | Row-level write locks held until commit/abort (standard at RC+) |
| **Read Skew** | Tx reads account A before transfer and account B after; total looks wrong (breaks backups/audits) | **Allowed** | Prevented | Prevented | Snapshot Isolation (`REPEATABLE READ` in PG; `READ ONLY` snapshot) |
| **Lost Update** | Two concurrent read-modify-write cycles overwrite each other (`x=10 -> 11` twice, result `11`) | **Allowed** | Engine-dependent* | Prevented | Atomic `UPDATE x = x + 1`, `SELECT ... FOR UPDATE`, OCC `WHERE rev = ?`, or auto-abort + retry |
| **Write Skew** | Two txs read overlapping set, then update *different* rows, breaking multi-row invariant (0 doctors on call) | **Allowed** | **Allowed** | Prevented | `SERIALIZABLE` (SSI) or `SELECT ... FOR UPDATE` on all premise rows |
| **Phantom** | Tx checks for *absence* of rows, then inserts a conflicting row (double-booked room/slot); nothing exists to lock | **Allowed** | **Allowed** | Prevented | `UNIQUE` / `EXCLUDE` constraint, `SERIALIZABLE` (SSI / index-range locks), or conflict materialization |

### *Engine Isolation Traps & Retry Codes

| Engine | Default Level | `REPEATABLE READ` Reality | Retryable Conflict Codes | Mandatory Engine Habit |
| :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL** | `READ COMMITTED` | True Snapshot Isolation + **auto-aborts lost updates**; still allows write skew | `40001` (serialization), `40P01` (deadlock) | Use `SERIALIZABLE` (SSI) + retry loop, or `FOR UPDATE` / `EXCLUDE USING gist` |
| **MySQL / InnoDB** | `REPEATABLE READ` | Weaker than pure SI: **does NOT detect lost updates** on plain `SELECT` + `UPDATE` | `1213` (deadlock), `1205` (lock timeout) | Always use atomic SQL, `SELECT ... FOR UPDATE`, or OCC `WHERE rev = ?` |
| **SQLite** | Single-writer serial | Single writer + WAL snapshot readers | `SQLITE_BUSY` / `SQLITE_LOCKED` | Set `WAL` + `busy_timeout`; **always use `BEGIN IMMEDIATE`** for writes (`BEGIN DEFERRED` fails immediately on upgrade!) |
| **Oracle** | `READ COMMITTED` | N/A (`SERIALIZABLE` is Snapshot Isolation only!) | `ORA-08177`, `ORA-00060` | Never rely on Oracle `SERIALIZABLE` for write skew; lock premise rows |

## Core Defensive Patterns

### 1. Atomic Single-Row Updates (Counters, Quotas, Balances)
Eliminate application read-modify-write cycles whenever the mutation fits in one statement. Enforce bounds in `WHERE` and check affected rows:

```sql
UPDATE wallets
SET balance_cents = balance_cents - $amount
WHERE account_id = $id AND balance_cents >= $amount
RETURNING balance_cents;
-- 0 rows returned => insufficient funds (no race window)
```

### 2. Explicit Row Locking (`SELECT ... FOR UPDATE`)
When multi-statement logic reads rows and updates them (or updates *other* rows based on them under RC/SI), lock the entire premise set in deterministic key order to prevent deadlocks:

```sql
BEGIN;
SELECT id FROM shifts WHERE shift_id = $shift AND on_call = true ORDER BY id FOR UPDATE;
-- Verify count >= 2 in application code, then:
UPDATE shifts SET on_call = false WHERE id = $doctor_id AND shift_id = $shift;
COMMIT;
```

Use `FOR UPDATE SKIP LOCKED` for worker queues and `FOR UPDATE NOWAIT` when immediate rejection beats blocking.

### 3. Optimistic Concurrency Control (Compare-and-Swap)
For state machines, user-edited documents, or long think-times where holding locks hurts throughput, gate writes on a monotonic `revision` column:

```sql
UPDATE orders
SET status = 'PAID', revision = revision + 1
WHERE id = $order_id AND status = 'PENDING' AND revision = $expected_rev;
-- 0 rows affected => concurrent modification; reload & retry or return 409 Conflict
```

**Retry discipline:** Retry **only** transient concurrency conflicts (`40001`, `40P01`, `1213`, CAS miss) from `BEGIN` with bounded attempts (3–5) and full-jitter exponential backoff. Never retry permanent constraint violations (`23505`, `23503`), and never run external API calls inside a retryable transaction.

### 4. `UNIQUE` Constraints & Conflict Materialization (Phantoms)
`SELECT ... FOR UPDATE` cannot lock rows that do not yet exist:
- **Uniqueness (usernames, idempotency keys, single active subscription):** Enforce via `UNIQUE` or partial unique index; map `23505` / `1062` to conflict or idempotent hit:
  ```sql
  CREATE UNIQUE INDEX uniq_active_sub ON subscriptions (user_id) WHERE status = 'ACTIVE';
  ```
- **Overlapping ranges (bookings):** Prefer PostgreSQL `EXCLUDE USING gist` (requires `btree_gist`) or `SERIALIZABLE`:
  ```sql
  ALTER TABLE bookings ADD CONSTRAINT no_overlap EXCLUDE USING gist (room_id WITH =, during WITH &&);
  ```
- **Materializing conflicts (last resort):** Only when stuck on weak isolation without exclusion constraints, pre-create lock rows `(room_id, slot_start)` and lock them with `FOR UPDATE` before checking and inserting.

### 5. End-to-End Idempotency Keys (APIs & Consumers)
TCP and DB transactions cannot deduplicate client timeouts or webhook redeliveries. Require an origin-generated `idempotency_key` (or `message_id`) and enforce a `UNIQUE` constraint inside the **same** DB transaction as the business write:

```sql
BEGIN;
INSERT INTO idempotency_keys (key, request_hash, status)
VALUES ($key, $hash, 'IN_PROGRESS') ON CONFLICT (key) DO NOTHING;
-- If 0 rows: verify request_hash matches (else 422); replay stored response if COMPLETED (else 409).
-- If 1 row: execute domain writes, update status = 'COMPLETED' + response payload, and COMMIT.
```

For queue/webhook consumers, insert `message_id` into `processed_messages` (with `PRIMARY KEY (message_id)`) in the same DB transaction as state updates, and send broker `ACK` **only after `COMMIT`**.

### 6. Transactional Outbox & Reconciliation (No Dual Writes)
Write domain changes and the outbound event in **one** atomic DB transaction, then relay asynchronously via CDC or a `FOR UPDATE SKIP LOCKED` polling worker carrying `event_id` as the downstream idempotency key:

```sql
BEGIN;
UPDATE orders SET status = 'PAID', revision = revision + 1
WHERE id = $order_id AND status = 'PENDING' AND revision = $rev;
INSERT INTO outbox_events (event_id, aggregate_id, event_type, payload)
VALUES ($event_uuid, $order_id, 'order.paid', $payload_json);
COMMIT;
```

Pair with a periodic idempotent **reconciliation loop** to heal stuck external states and audit invariants ("trust, but verify").

### 7. Monotonic vs Wall-Clock Timestamps
- **Elapsed durations / timeouts / TTLs / retry budgets:** Always use monotonic clocks — **JS:** `performance.now()`, **Rust:** `Instant::now()`, **Python:** `time.monotonic()`, **Go:** `time.Since(t)`, **Java:** `System.nanoTime()`, **POSIX:** `CLOCK_MONOTONIC`. Wall clocks jump backward/forward on NTP steps and leap seconds.
- **Display / audit logs / approximate sort IDs (UUIDv7/ULID):** Use UTC wall clocks, treating cross-node readings as uncertainty intervals (`+/-` skew), never as exact total order or causality.

### 8. Monotonic Fencing Tokens on Leases
Any worker can freeze mid-request right after `lease.isValid()` and wake up as a zombie. Local TTL checks and STONITH cannot stop in-flight delayed packets.
- Issue a strictly increasing `fencing_token` from consensus (etcd `mod_revision`, ZooKeeper `zxid`, or primary SQL sequence) on every lease grant.
- **Immediately write** the new token to storage upon lease acquisition to fence off all prior holders.
- Enforce the token on every storage mutation (for leaderless LWW stores, pack the token into the high-order timestamp bits):

```sql
UPDATE job_state
SET payload = $payload, fencing_token = $token
WHERE job_id = $id AND fencing_token <= $token;
-- 0 rows => caller is a fenced zombie; step down immediately
```

### 9. Replica-Safe Reads
Async followers lag unpredictably (ms normally; seconds or minutes under load).
- **Read-your-writes:** Route reads of user-editable data (or reads within a short post-write window) to the primary, or pass the write's logical log watermark (PG WAL LSN / MySQL GTID) and route only to replicas at `>= watermark`.
- **Monotonic reads:** Pin each user/session to one replica (hash of `user_id`) so reloads never step backward in time.
- **Consistent prefix reads:** Co-locate causally linked writes on the same shard, or propagate causal tokens.

## Primitive Selection Quick Guide

- **Single-row counter/balance/quota** -> Atomic `UPDATE ... WHERE guard RETURNING ...`.
- **Single-row state machine / user edit** -> OCC `WHERE revision = $expected_rev` (or `SELECT ... FOR UPDATE`).
- **Multi-row existing invariant** -> `SERIALIZABLE` (SSI + retry) or `SELECT ... ORDER BY id FOR UPDATE` on all premise rows.
- **Check-for-absence + `INSERT` (phantom)** -> `UNIQUE` / partial unique / `EXCLUDE USING gist`, or `SERIALIZABLE`.
- **DB mutation + webhook / queue / search** -> Transactional outbox + downstream idempotency key (never dual-write or 2PC).
- **Exclusive background worker / leader** -> Consensus lease + immediate write + storage-checked monotonic fencing token.

## Banned Antipatterns -> Exact Fixes

| Banned Antipattern | Why It Fails | Exact Fix |
| :--- | :--- | :--- |
| Check-then-act in app code (`SELECT` -> `if` -> `UPDATE/INSERT`) without lock/OCC/constraint | Lost updates, write skew, and phantoms corrupt state silently under concurrency | Atomic `UPDATE ... WHERE`, `SELECT ... FOR UPDATE`, OCC `WHERE revision = ?`, `UNIQUE` index, or `SERIALIZABLE` |
| Assuming `REPEATABLE READ` / Snapshot Isolation stops write skew or phantoms | Snapshot Isolation only isolates reads to a snapshot; disjoint writes still break invariants | Use `SERIALIZABLE` (SSI), `FOR UPDATE` on premise rows, or `UNIQUE`/`EXCLUDE` constraints |
| Using `Date.now()` / `time.time()` for durations, lease expiry, ordering, or LWW | NTP jumps break elapsed math; clock skew causes LWW to silently drop causally newer writes | Monotonic clock for durations; logical clocks / version vectors / OCC revisions for order & conflict handling |
| Acquiring a Redis/DB lease without passing a fencing token to storage | GC/VM pause or delayed packet lets expired holder overwrite newer holder's work | Issue monotonic token on lease acquire; write immediately; enforce `fencing_token <= $token` at storage layer |
| Dual-writing DB + queue/search/webhook in one request handler | Interleaved order causes permanent drift; crash between writes loses sync | Write domain change + outbox row in **one** DB transaction; relay asynchronously with idempotent consumers |
| Running 2PC / XA across HTTP microservices or external SaaS APIs | Coordinator crashes leave in-doubt locks wedged across restarts; external APIs lack prepare/commit | Single-DB transaction + transactional outbox + end-to-end idempotency keys + reconciliation/compensation |

## Deep-Dive References

Load the targeted reference when implementing or debugging a specific subsystem:

- **SQL isolation levels, MVCC visibility, lost updates, write skew, phantoms, and PG/MySQL/SQLite quirks:** [references/isolation-and-anomalies.md](references/isolation-and-anomalies.md)
- **Network ambiguity, GC/VM pauses, wall vs monotonic clocks, fencing tokens, linearizability cost, and ID generators (UUIDv7/ULID/Snowflake/HLC):** [references/clocks-leases-and-fencing.md](references/clocks-leases-and-fencing.md)
- **Replication lag guarantees, multi-leader/leaderless caveats, avoiding 2PC/XA, end-to-end idempotency, transactional outbox, and integrity auditing:** [references/replication-idempotency-and-outbox.md](references/replication-idempotency-and-outbox.md)
