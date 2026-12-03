# Consumers, Windows & End-to-End Correctness

Operational playbook for delivery guarantees, sink-level idempotency, poison-pill isolation, event-time windowing, stream joins, replays, and continuous integrity verification.

## 1. Delivery Semantics & The End-to-End Argument

| Semantic | Mechanism | Failure Behavior | When Acceptable |
| :--- | :--- | :--- | :--- |
| **At-most-once** | Commit offset / ACK **before** processing. | Crash mid-handler drops message silently. | Replaceable metrics, ephemeral sensor pings, best-effort UI telemetry. |
| **At-least-once** | Process and commit sink state **before** committing offset / ACK. | Crash after sink commit and before ACK replays message → duplicate delivery. | Default baseline for all business workflows; pair with idempotent sinks. |
| **Effective exactly-once** | At-least-once delivery + **end-to-end idempotent sink** (or internal atomic TX within a single closed engine). | Replays converge to identical final state; external side effects happen once. | Financial transfers, inventory deductions, billing, notifications, counters. |

### Why Framework "Exactly-Once" Is Not Enough
- **Checkpointing / microbatching** (Flink, Spark) and **broker-internal transactions** (Kafka read-process-write transactions) guarantee atomic state + offset + output-topic updates *only while data stays inside that single homogeneous framework*.
- The instant a consumer writes to an external database, calls a payment gateway, posts a webhook, or sends an email, a crash before checkpoint completion causes the retry to execute that external side effect a **second time**.
- **The End-to-End Argument:** Lower-level deduplication (TCP sequence numbers, broker producer idempotence, local DB transactions) cannot tell whether a client retrying after a network timeout is repeating an earlier action or submitting a new one. Only an application-generated unique `request_id` / `event_id` generated at the origin and enforced at the final sink delivers true end-to-end duplicate suppression.

## 2. Idempotent Consumer Implementation Patterns

### Pattern A: Sink `UNIQUE` Deduplication Table (Gold Standard for RDBMS)
Let the database enforce uniqueness inside the **same ACID transaction** as the state mutation. Never write application-level `SELECT exists ...; IF NOT exists THEN INSERT`—two concurrent deliveries pass the `SELECT` simultaneously under Read Committed or Snapshot Isolation and double-apply the write.

```sql
CREATE TABLE processed_events (
  consumer_group TEXT        NOT NULL,
  event_id       UUID        NOT NULL,
  processed_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (consumer_group, event_id)
);

-- Inside consumer handler (auto-commit disabled on broker):
BEGIN;
INSERT INTO processed_events (consumer_group, event_id)
VALUES ($1, $2)
ON CONFLICT (consumer_group, event_id) DO NOTHING;

-- Read RETURNING or rowCount():
-- If rowCount == 0 -> already processed; COMMIT (no-op) and ACK broker message.
-- If rowCount == 1 -> execute non-idempotent state mutation:
UPDATE ledger_accounts
SET balance_cents = balance_cents + $3
WHERE account_id = $4;
COMMIT;
-- Only NOW commit broker offset / ACK.
```

- **Pruning dedup state:** Partition `processed_events` by day/week on `processed_at` and drop partitions older than your maximum replay + broker retention horizon (or keep indefinitely when the table also serves as an audit/request log).
- **Consumer-managed offsets (zero crash gap):** For single-DB sinks, store `(consumer_group, topic, partition, last_offset)` in a table inside the **same DB transaction** as the business update. On consumer startup/rebalance, seek to `last_offset + 1` from the DB instead of relying on broker offset storage.

### Pattern B: Monotonic Offset High-Water Mark + Fencing
When a sink cannot maintain a separate dedup table (e.g., KV store, document DB, search index):
1. Store `(source_partition, last_offset)` alongside every derived record.
2. On update, conditionally apply only if `incoming_offset > record.last_offset` (compare-and-swap / conditional write).
3. **Three mandatory preconditions:**
   - Failed tasks replay the **same messages in the same order** (partitioned log broker).
   - Processing logic is **deterministic** (no `rand()`, wall-clock time, or unordered map iteration affecting output).
   - **Single active writer per partition**—enforce **fencing tokens** (monotonically increasing epoch/generation ID checked by the storage layer) so a paused "zombie" consumer waking up after a GC pause or rebalance cannot overwrite newer state.

### Pattern C: Prefer Naturally Idempotent Operations
Replace delta commands (`increment count`, `add $10`) with absolute target-state assignments (`set balance = $110 at version 42`, `upsert doc_id with source_ts`, `delete key`) wherever the domain allows.

### Offset Commit Ordering Rule
1. Disable client `enable.auto.commit`.
2. Fetch batch → deserialize → execute durable sink transaction → flush any downstream producer batch → **commit offset / ACK**.
3. On shutdown (`SIGTERM`), stop polling, finish in-flight transaction, commit final processed offset, then exit cleanly to minimize rebalance duplicates.

## 3. Backpressure, Poison Pills & Dead-Letter Queues (DLQ)

When producers outpace consumers, every streaming system must choose one of three policies:
1. **Drop messages** (acceptable only for loss-tolerant telemetry).
2. **Buffer** (bounded disk/memory queue with alerting on lag/depth).
3. **Apply backpressure** (throttle/block producer or shed load at the edge with `429`).

### Failure Classification & Bounded Retry
Never retry every error blindly in an infinite loop—on an ordered log partition, one malformed message stalls all downstream processing for every key on that partition.

| Error Class | Examples | Action |
| :--- | :--- | :--- |
| **Transient (retryable)** | Network timeout, DB deadlock/serialization failure, broker leader election, upstream `429`/`503`. | Retry with capped exponential backoff + full jitter (e.g., 5 attempts: 100ms → 200ms → 400ms → 800ms → 1.6s). Pause partition consumption during prolonged downstream outage rather than burning retries into DLQ. |
| **Permanent (poison pill)** | Invalid JSON/Protobuf/Avro bytes, missing required field, domain invariant violation, `400`/`422` validation rejection. | **0 retries** — immediately publish to DLQ and advance offset. |
| **Unknown / Exhausted** | Unexpected exception after `N` transient retries fail. | Route to DLQ (or delayed retry topic if partition ordering is not strict) and advance offset. |

### DLQ Envelope & Operations
Publish to `<source_topic>.dlq` preserving the **exact raw bytes** alongside diagnostic metadata:
- `source_topic`, `source_partition`, `source_offset`, `source_key`, `source_timestamp`
- `consumer_group`, `error_class`, `error_message`, `stack_trace_truncated`
- `attempt_count`, `first_failed_at`, `last_failed_at`, `payload_raw_bytes`

**Operational discipline:**
- Alert on **any** message entering a DLQ (DLQ depth > 0 is an active error, not a trash bin).
- Provide a replay CLI that filters DLQ records by `error_class` / time range and republishes to the source topic (or a dedicated replay group) after deploying the consumer fix or patching malformed payloads.

## 4. Reasoning About Time, Watermarks & Windows

### Event Time vs. Processing Time
- **Event time:** Timestamp when the event actually occurred (embedded in the event). Required for deterministic analytics and historical replays.
- **Processing time:** Local wall clock of the consumer node when it handles the record. Simple when lag is zero, but **corrupts metrics** whenever restarts, deploys, queue backlogs, or backfills occur—compressing minutes or hours of steady traffic into a massive phantom spike.
- *Mental model:* Like watching Star Wars in release order (Episodes IV–VI, then I–III) vs. narrative order—processing order routinely diverges from event-time order due to network paths and multi-server buffering.

### Correcting Untrustworthy Client / Device Clocks
Mobile and browser clocks are routinely wrong (skewed by seconds, hours, or user tampering). Log **three timestamps** per event:
1. `t_occurred_device` — when the event happened (device clock)
2. `t_sent_device` — when the batch was transmitted (device clock)
3. `t_received_server` — when the API received the batch (server clock)

Compute estimated offset and adjusted event time:
```text
clock_offset  = t_received_server - t_sent_device
t_event_est   = t_occurred_device + clock_offset
```
*Assumptions:* Network transit delay is small relative to required accuracy, and the device's clock offset did not jump between `t_occurred_device` and `t_sent_device`. Store all three raw timestamps so adjustments can be re-evaluated during replay.

### Watermarks & Stragglers
In an asynchronous network, you can **never** be 100% sure all events for a past event-time window have arrived (e.g., an offline mobile device reconnects hours later).
- **Declaring a window ready:** Either advance a heuristic watermark (`max_seen_event_time - allowed_lateness`) or emit explicit watermark control messages ("no future messages with timestamp `< t`"). Note that explicit watermarks grow brittle with dynamic multi-producer sets because consumers must track every active producer's minimum timestamp independently.
- **Explicit straggler policy (choose one):**
  1. **Ignore late events:** Drop events older than the closed watermark, increment `stream_stragglers_dropped_total`, and alert if the drop ratio exceeds SLO.
  2. **Emit retractions / corrections:** Keep window state open for an allowed-lateness horizon and emit updated aggregates (retracting or overwriting the prior emission in an upsert sink).

### Window Types & State Sizing

| Window Type | Definition | Implementation & State Cost |
| :--- | :--- | :--- |
| **Tumbling** | Fixed duration `W`, non-overlapping (`floor(t / W)`). Each event belongs to exactly 1 window. | Lowest state: maintain incremental accumulator (sum/count/sketch) per active window key. |
| **Hopping** | Fixed duration `W`, advances by hop `H < W` (smoothing). | Compute tumbling sub-windows of size `gcd(W, H)`, then roll up adjacent buckets; avoids duplicating raw event buffers. |
| **Sliding** | All events within interval `W` of each other (no aligned boundaries). | Must buffer time-sorted events in state until expiration → memory/disk scales with `event_rate × W`. |
| **Session** | Per-key variable duration; closes after inactivity gap `G` (e.g., 30m user idle). | Scales with active concurrent keys; out-of-order arrivals can **merge** two previously separate sessions. |

*Capacity planning rule:* Aggregators using fixed-size sketches/counters scale with active keys; sliding windows and windowed joins scale linearly with `throughput × window_duration` and must be backed by disk-spilling embedded state stores (e.g., RocksDB) with checkpoint sizing.

## 5. Stream Joins & Time Dependence

All stream joins maintain state derived from one input to match records from another:

1. **Stream–Stream Join (Window Join):**
   - Example: Join `search_events` with `click_events` by `session_id` within a 1-hour window.
   - Maintain state indexes for *both* streams over the window; expire old entries after window close.
   - **Trap:** Embedding search metadata into the click event is **not** equivalent—it drops searches that received zero clicks, ruining click-through-rate (CTR) denominators.
2. **Stream–Table Join (Stream Enrichment):**
   - Example: Enrich `activity_events` with `user_profiles`.
   - Maintain a local copy of the table inside the stream processor updated continuously from a **CDC changelog** (conceptually an infinite window from genesis where newer updates overwrite older ones for the same key).
   - Avoids slow, fragile remote DB lookups on every event.
3. **Table–Table Join (Materialized View Maintenance):**
   - Example: Maintain a user's home timeline from `posts` and `follows` changelogs.
   - Follows the product rule of calculus: `(u · v)' = u'·v + u·v'`. Keep both tables indexed locally; every change to `u` joins against current `v`, and every change to `v` joins against current `u`.

### Time Dependence & Slowly Changing Dimensions (SCD)
If an invoice event joins against a mutable `tax_rates` table, ordering across the two streams is nondeterministic—replaying last year's invoices today would apply **today's** tax rate and produce wrong numbers. Two deterministic fixes:
- **Versioned reference keys:** Assign every change a new immutable ID (`tax_rate_v14`) and reference that exact ID in the invoice event. **Trade-off:** Disables log compaction on the reference stream because all historical versions must be retained.
- **Denormalization at write time:** Snapshot the applicable `tax_rate` value directly inside the immutable invoice event when it is created.

## 6. Replays, Integrity Guarantees & Continuous Auditing

### Timeliness vs. Integrity
"Consistency" conflates two distinct properties:
- **Timeliness:** Observing up-to-date state (freshness / linearizability). Violations are **temporary** (stale read resolves in milliseconds/seconds).
- **Integrity:** Absence of corruption, lost records, contradictory balances, or double-charges. Violations are **permanent** and catastrophic.

Prioritize **integrity** first. Event-based dataflow preserves multi-shard integrity without distributed 2PC through three mechanisms:
1. Represent the write intent as a **single atomic message** appended to a log.
2. Derive all downstream state updates via **deterministic functions**.
3. Pass a **client-generated `request_id`** end-to-end for duplicate suppression.

**When synchronous coordination is still required:** Hard uniqueness constraints that must reject conflicting writes *immediately* (unique username, non-overlapping seat/room booking with zero overbooking tolerance) or irreversible external commitments. Scale synchronous uniqueness by sharding on the unique value with a single leader/stream processor per shard (never async multi-leader). When the business can tolerate rare conflicts (e.g., airline seats, warehouse stock), **optimistic writes + post-facto validation and compensation/apology workflows** outperform synchronous locks.

### Unifying Batch Backfills & Live Streams
To run identical business logic across historical backfills and live streams without maintaining two divergent pipelines, ensure three capabilities:
1. **Event replay** over retained logs or immutable object-storage snapshots.
2. **Effective exactly-once semantics** (discarding partial outputs of failed tasks + idempotent sinks).
3. **Event-time windowing** (since processing time is meaningless when replaying months of history in minutes).

### State Recovery for Stateful Stream Processors
Choose one recovery strategy based on state size and RTO:
- **Changelog / remote replication:** Write state mutations to a compacted changelog topic or replicated remote store (fast failover, network overhead).
- **Periodic checkpoints/snapshots:** Flush local RocksDB snapshots asynchronously to object storage (Flink-style).
- **Rebuild from input log:** Reprocess short-window or small-state topics from retention start on restart (zero extra storage, longer recovery).

### Trust, But Verify (End-to-End Auditing)
Even serializable ACID databases suffer from application logic bugs, silent hardware bit-flips, and broken backups.
- **Continuous reconciliation:** Schedule automated end-to-end audit jobs comparing system-of-record totals/counts/hashes against every derived store and alert on drift.
- **Deterministic provenance:** Immutable logs let you recompute derived state from scratch and verify outputs via checksums or tamper-evident Merkle structures.
- **Drill replays & restores:** Periodically run a full replay into a shadow view and verify backup restores—an untested replay path will fail during an incident.
