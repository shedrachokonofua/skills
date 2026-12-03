# Replication Lag, End-to-End Idempotency, Transactional Outbox, and Reconciliation

Deep reference for replica-safe reads, multi-leader/leaderless boundaries, avoiding fragile distributed transactions (2PC/XA), transactional outbox relays, and integrity auditing. Grounded in *Designing Data-Intensive Applications (2nd ed.)*, Chapters 6, 8, 12, and 13.

---

## 1. Replication Lag Guarantees (Single-Leader Read Scaling)

Read replicas almost always replicate **asynchronously** (fully synchronous replication halts all writes if any single follower goes down; semisynchronous keeps 1 sync follower + async others). Under normal load lag is milliseconds, but during traffic spikes, heavy DDL, or network hiccups it expands to **seconds or minutes**. Never code as though async replicas are synchronous.

### A. Read-Your-Writes (Read-After-Write) Consistency
**Failure:** User submits an edit -> primary commits -> browser reloads and hits a lagging follower -> user's own change appears lost.

**Fixes (pick by workload):**
1. **Owner-routed primary reads:** Route reads of data the current user can edit (e.g., their own profile or cart) to the primary; serve other users' profiles from followers.
2. **Post-write primary window:** When most data is editable, store the user's `last_write_at` (in session/cookie) and route all their reads to the primary for a short window (e.g., 30–60 s) after any write.
3. **LSN / GTID watermark (best for read-heavy scale):** On write, return the primary's **logical** log position (PostgreSQL `pg_current_wal_lsn()`, MySQL GTID). On subsequent reads, pass that watermark: the router selects a follower whose replayed position is `>= watermark`, waits briefly (bounded deadline), or falls back to the primary. *Always use logical log positions, never wall-clock timestamps, to avoid clock-skew bugs.*
4. **Cross-device consistency:** If a user writes on mobile and immediately opens desktop, store the watermark server-side per user or pin all of a user's devices to one home region.

### B. Monotonic Reads
**Failure:** User refreshes a page twice. Request 1 hits a fresh follower (shows new comment); Request 2 hits a lagging follower (comment disappears — time appears to go backward).

**Fix:** Deterministically pin each user/session to the same follower (e.g., consistent hash of `user_id` modulo healthy followers). If that follower fails, fail over while carrying the highest observed LSN watermark.

### C. Consistent Prefix Reads
**Failure:** In sharded databases, causally linked writes on different shards replicate at different speeds, letting a reader observe an *answer* before the *question* was written.

**Fix:** Co-locate causally dependent records on the same shard (same partition key) so they share one ordered replication log, or pass explicit causal context / HLC watermarks between read paths.

### D. Async Failover Key-Reuse Hazard
If a primary crashes before shipping its latest WAL and a lagging follower is promoted, those acknowledged writes are discarded. Worse, if the database uses **auto-incrementing primary keys** referenced by external stores (caches, search indexes, object keys), the promoted follower's lagging counter **reuses previously assigned IDs**, linking new users' records to old users' cached private data (the classic MySQL/Redis disclosure incident).
- **Mitigate:** Use semisynchronous / consensus-replicated primaries for authoritative data, prefer globally unique IDs (UUIDv7 / ULID) over raw auto-increment IDs for cross-system keys, or isolate cache namespaces per epoch/deployment.

---

## 2. Multi-Leader and Leaderless Consistency Boundaries

| Architecture | Where It Shines | Hard Consistency Limits | Required Conflict Strategy |
| :--- | :--- | :--- | :--- |
| **Multi-Leader** (multi-region active-active, offline-first sync engines) | Hiding inter-region write latency; <16 ms local UI writes in offline clients | **Cannot enforce strict global invariants** (unique usernames, non-negative balances, non-overlapping bookings) across leaders | Route per-entity to one home leader (breaks on failover), or use **CRDTs / OT** / explicit sibling merge. Avoid blind wall-clock LWW (silent data loss). |
| **Leaderless** (Dynamo-style quorums `w + r > n`, Cassandra, ScyllaDB) | High write availability, gray-failure tolerance, tail-latency masking via request hedging | **Not linearizable** even when `w + r > n`: sloppy quorums, node restoration from stale backup, rebalancing view mismatches, concurrent reads/writes, and LWW clock skew still return stale data or drop writes | Use **version vectors** to detect concurrent siblings; treat `w` and `r` as staleness-probability knobs rather than strict isolation; never assume CAS or locks work without consensus. |

---

## 3. Why Heterogeneous 2PC / XA Fails in Practice

Two-Phase Commit (2PC) attempts atomic commit across independent systems via two points of no return:
- **Phase 1 (Prepare):** Each participant writes changes to disk and votes `yes`, surrendering its right to unilaterally abort.
- **Phase 2 (Commit / Abort):** The coordinator writes the irrevocable decision to its disk log and tells participants to finish.

**Why you must avoid XA / 2PC across heterogeneous services (DB + broker + HTTP microservices):**
1. **Indefinite blocking ("in-doubt" locks):** If the coordinator crashes after Phase 1, participants holding prepared transactions **must retain row locks even across database restarts** until the coordinator recovers. Rebooting the database does *not* clear them; a dead app server (where XA coordinator libraries usually run) can lock out the entire application.
2. **Orphaned transactions & log loss:** If the coordinator's local disk log is lost or truncated, automatic recovery is impossible (and partial log loss can make the coordinator abort an already-committed tx). Operators must manually resolve or use "heuristic decisions" that break atomicity.
3. **Performance & capability tax:** Extra network round trips + multiple `fsync` barriers; no cross-system deadlock detection; incompatible with SSI; and external HTTP/SaaS APIs (payment gateways, email providers) do not implement 2PC.

*Distinction:* **Database-internal** distributed transactions (e.g., Spanner, CockroachDB) replicate their coordinators with Raft/Paxos and integrate concurrency control — those are safe *inside* one homogeneous database, unlike heterogeneous XA across disparate services.

---

## 4. End-to-End Idempotency Keys (Replacing Distributed Transactions)

By the **End-to-End Argument**, lower-level mechanisms (TCP retransmission, HTTP client retries, single-DB transactions) cannot deduplicate retries across a client timeout or user form resubmission — from the server's view, a retry is a brand-new request. True exactly-once effect requires an **origin-generated unique request ID** enforced at the final storage boundary with a database `UNIQUE` constraint.

### Pattern A: Idempotent Mutation API (Single-DB Atomic Transaction)

```sql
CREATE TABLE idempotency_keys (
  idem_key       TEXT PRIMARY KEY,
  request_hash   TEXT NOT NULL,          -- SHA-256 of canonical method + path + body
  status         TEXT NOT NULL CHECK (status IN ('IN_PROGRESS', 'COMPLETED')),
  response_code  INT,
  response_body  JSONB,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Transaction flow on `POST /v1/transfers` with header `Idempotency-Key: <uuid>`:
1. Compute `request_hash` over canonical payload.
2. Open a single DB transaction (`BEGIN`):
   ```sql
   INSERT INTO idempotency_keys (idem_key, request_hash, status)
   VALUES ($key, $hash, 'IN_PROGRESS')
   ON CONFLICT (idem_key) DO NOTHING;
   ```
3. **If 0 rows inserted (duplicate key):**
   - `SELECT request_hash, status, response_code, response_body FROM idempotency_keys WHERE idem_key = $key FOR UPDATE;`
   - If `request_hash != $hash`: abort and return `422 Unprocessable Entity` (client reused key for a different operation).
   - If `status == 'COMPLETED'`: commit read-only and replay stored `(response_code, response_body)` — **zero duplicate writes**.
   - If still `IN_PROGRESS` (concurrent in-flight request): return `409 Conflict` with `Retry-After`.
4. **If 1 row inserted (first attempt):**
   - Execute domain writes (e.g., debit/credit ledger entries) inside the **same transaction**.
   - Update `idempotency_keys SET status = 'COMPLETED', response_code = 201, response_body = $res WHERE idem_key = $key`.
   - `COMMIT` and return the response.

### Pattern B: Exactly-Once Queue / Webhook Consumer (No Broker-DB 2PC)

```sql
CREATE TABLE processed_messages (
  message_id   TEXT PRIMARY KEY,
  processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Inside the consumer handler:
1. `BEGIN;`
2. `INSERT INTO processed_messages (message_id) VALUES ($msg_id) ON CONFLICT (message_id) DO NOTHING;`
3. If `0 rows inserted`: `COMMIT;` -> acknowledge (`ACK`) message to broker/webhook provider and return immediately.
4. Otherwise apply all domain mutations in the **same transaction** and `COMMIT;`.
5. Only **after** `COMMIT` succeeds, `ACK` the message to the broker.

**Failure trace:**
- Crash **before `COMMIT`** -> DB rolls back -> broker redelivers -> processes cleanly.
- Crash **after `COMMIT`, before `ACK`** -> broker redelivers -> `UNIQUE` insert returns 0 rows -> skips domain logic and `ACK`s cleanly.
- **Concurrent redelivery** while tx 1 is still open -> `UNIQUE` index blocks tx 2 until tx 1 commits/aborts, preventing double execution automatically.

---

## 5. Eliminating Dual Writes with the Transactional Outbox

Application code that writes to a primary database *and* directly publishes to a message broker, search index, cache, or external webhook ("dual write") breaks in two ways:
1. **Interleaved race (permanent divergence without errors):** Request 1 updates DB to `A`, Request 2 updates DB to `B`; Request 2 hits Search Index first (`B`), then Request 1 overwrites Search Index with `A`. DB says `B`, Search says `A` forever.
2. **Partial failure:** App crashes between DB commit and broker publish (lost event) or broker succeeds and DB rolls back (phantom event).

### Transactional Outbox Schema & Relay

Keep both writes inside **one** database transaction:

```sql
CREATE TABLE outbox_events (
  id             BIGSERIAL PRIMARY KEY,
  event_id       UUID NOT NULL UNIQUE,      -- Downstream idempotency key!
  aggregate_type TEXT NOT NULL,
  aggregate_id   TEXT NOT NULL,
  event_type     TEXT NOT NULL,
  payload        JSONB NOT NULL,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at   TIMESTAMPTZ                -- NULL until relayed (if using polling worker)
);

CREATE INDEX idx_outbox_unpublished ON outbox_events (id) WHERE published_at IS NULL;
```

```sql
-- Single atomic transaction:
BEGIN;
UPDATE orders SET status = 'PAID', revision = revision + 1
WHERE id = $order_id AND status = 'PENDING' AND revision = $rev;
-- Verify 1 row updated, then append outbox event in the SAME transaction:
INSERT INTO outbox_events (event_id, aggregate_type, aggregate_id, event_type, payload)
VALUES ($event_uuid, 'order', $order_id, 'order.paid', $payload_json);
COMMIT;
```

### Two Delivery Options
1. **Log-based CDC (Debezium / logical replication slot):** Tails the database WAL/binlog on `outbox_events` in exact commit order and pushes to the event stream. Decouples internal domain tables from public event schemas (changing `orders` never breaks downstream consumers).
2. **Polling Relay Worker (simpler ops):**
   ```sql
   BEGIN;
   SELECT id, event_id, aggregate_id, event_type, payload
   FROM outbox_events
   WHERE published_at IS NULL
   ORDER BY id
   LIMIT 100
   FOR UPDATE SKIP LOCKED;
   -- Publish each event (passing event_id as Idempotency-Key / message_id to target).
   -- Mark succeeded rows published_at = now() and COMMIT.
   ```
   *Delivery semantics:* **At-least-once** — downstream consumers **must** deduplicate on `event_id` (Pattern B above). Note that outboxes add write amplification; prune or partition-drop old published rows on a schedule.

---

## 6. Timeliness vs Integrity, Compensation, and Reconciliation Loops

DDIA splits the overloaded word "consistency" into two separate properties:
- **Timeliness:** Observing up-to-date state (violated temporarily by replication lag or async relays; heals on its own).
- **Integrity:** Absence of corruption, lost money, or contradictory records (violations are **permanent**).

> **Rule:** *Violations of timeliness are tolerable under eventual consistency; violations of integrity cause perpetual inconsistency.* Protect integrity with atomic single-DB commits, `UNIQUE` constraints, and end-to-end idempotency keys rather than fragile cross-system locks.

### Optimistic Workflows + Compensation
Where synchronous global coordination is impossible or too expensive (e.g., cross-service orders, third-party payment capture + fulfillment):
- Validate invariants before any **irreversible** external action (shipping physical goods, wiring funds).
- For reversible reservations (seats, inventory), accept optimistic writes and implement explicit, idempotent **compensation workflows** (refund, cancel, backorder notification) — you need them anyway for real-world exceptions.

### Continuous Reconciliation & Integrity Auditing ("Trust, But Verify")
Even `SERIALIZABLE` transactions cannot protect against application logic bugs, silent disk/memory corruption, or dropped third-party webhooks:
- **External reconciliation loops:** Run a scheduled idempotent sweeper comparing local state (e.g., `orders` stuck in `AUTHORIZING` > 5 min) against the external provider's authoritative API (querying by `idempotency_key`), advancing or compensating stuck rows to terminal state.
- **Invariant audits:** Run periodic read-only snapshot checks (e.g., ledger debits == credits, no orphaned child records, outbox lag below SLA) and alert immediately on divergence.
- **Backup restore drills:** Periodically restore backups into an isolated environment and run integrity assertions — unverified durability is not durability.
