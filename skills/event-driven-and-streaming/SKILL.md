---
name: event-driven-and-streaming
description: >-
  Design reliable event-driven architectures, queues, partitioned logs, CDC pipelines, idempotent consumers, derived views, and schema-safe messages. Use when building async workers, outbox publishers, JetStream/Kafka/Queue consumers, materialized views, replays, or dead-letter handling.
---

# Event-Driven & Streaming Systems

Build async pipelines, message consumers, CDC streams, and derived views that preserve **integrity** across retries, lag, rolling deploys, and replays. Prioritize single-source-of-truth write ordering, end-to-end idempotency, schema compatibility, and event-time semantics over fragile distributed transactions.

## Pre-Flight Event & Consumer Checklist

Verify all 7 invariants before writing producer, consumer, or pipeline code:

1. **Single source of truth (no dual writes):** Every state mutation commits to one system of record first; all brokers, caches, search indexes, and downstream services derive from its transactional outbox or replication log (CDC).
2. **Delivery semantics & idempotency key:** Assume **at-least-once** delivery and network retries. Carry a deterministic, producer-generated `event_id` / `request_id` end-to-end and enforce deduplication at the sink (DB `UNIQUE` constraint or monotonic offset check).
3. **Full schema compatibility:** Rolling deploys and retained logs force old and new code to coexist. Enforce **backward + forward** compatibility via additive optional fields with defaults; never reuse field tags or strip unknown fields on republish.
4. **Ordering key & partitioning:** Route causally related events (e.g., per `account_id`, `order_id`, `user_id`) to the same partition via a stable partition key. Never assume ordering across partitions or across load-balanced queue redeliveries.
5. **Backpressure, bounded retry & DLQ:** Classify failures into transient vs. permanent (poison pills). Cap retries with backoff + jitter, route poison messages to an alerted Dead-Letter Queue (DLQ), and define overflow behavior (drop, buffer, or backpressure).
6. **Event-time vs. processing-time:** Use embedded **event timestamps** (never worker wall clocks) for analytics windows and deduplication rules. Define watermark thresholds and an explicit straggler policy (drop + alert, or emit retractions/corrections).
7. **Replayability & auditability:** Ensure consumers can safely reprocess historical logs/snapshots into a fresh derived view without duplicating external side effects, and add periodic end-to-end integrity audits ("trust, but verify").

## Message Queue vs. Partitioned Log Decision Table

| Dimension | Traditional Queue (AMQP / RabbitMQ / SQS / WorkQueue) | Partitioned Append-Only Log (Kafka / NATS JetStream / Pulsar) |
| :--- | :--- | :--- |
| **Message retention** | Deleted on ACK (transient). No historical replay. | Retained by time/size/compaction. Non-destructive reads. |
| **Parallelism unit** | Per-message load balancing across arbitrary workers. | Coarse-grained: 1 active consumer per partition in a group.* |
| **Ordering** | Broken whenever load balancing combines with crash redelivery (`m4` runs before redelivered `m3`). | Strict total order within each partition (monotonic offset); no order across partitions. |
| **Slow consumer impact** | Growing queues spill to disk and can degrade broker throughput. | Consumer lag is isolated; slow consumer only risks aging out of retention. |
| **Head-of-line blocking** | Low — slow or failing message does not stall siblings. | High — one slow or poison message stalls its entire partition unless isolated. |
| **Choose when** | Expensive per-item jobs (PDF render, LLM call, email), unordered task queues, fine-grained worker autoscaling. | High-throughput event streams, ordered entity state changes, fan-out to multiple derived views, CDC, replays/backfills. |

*\*Note: Modern brokers blur this boundary (e.g., Kafka share groups and JetStream workqueue/AckExplicit consumers add per-message ACK on log storage). Still choose explicitly between ordered-per-key log consumption and unordered task parallelism.*

## Core Patterns

### 1. Transactional Outbox or Log-Based CDC (Replace Dual Writes)
Never write to a database and publish to a broker in two uncoordinated calls.
- **Transactional Outbox (decoupled contract):** Insert the domain row and an `outbox_events` row in **one local DB transaction**. A relay (CDC tailing the outbox table, or a `SELECT ... FOR UPDATE SKIP LOCKED` poller) publishes to the broker and marks/deletes published rows. Protects downstream consumers from internal table refactors.
- **Log-Based CDC (zero app changes):** Stream the DB replication log (WAL/binlog via Debezium/pgoutput) into a log-based broker. Requires a consistent initial snapshot anchored to an exact log offset (e.g., DBLog incremental watermarking) before tailing. Use log compaction only when each event carries the full latest record state per primary key.

### 2. At-Least-Once + Idempotent Consumer Deduplication
Broker-internal "exactly-once" (checkpointing, microbatching, broker transactions) stops at the broker boundary; external DB writes, HTTP calls, and emails still duplicate on crash recovery. Enforce idempotency at the sink:

```sql
-- Pattern A: End-to-end request/event ID with DB-enforced UNIQUE constraint (same tx as state change)
CREATE TABLE processed_events (
  event_id     UUID PRIMARY KEY,
  processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

BEGIN;
INSERT INTO processed_events (event_id) VALUES ($1) ON CONFLICT DO NOTHING;
-- Check affected rows == 1 before applying non-idempotent mutations:
UPDATE accounts SET balance = balance + $2 WHERE account_id = $3;
COMMIT;
```

- **Never** use application-level `SELECT` then `INSERT` for dedup—concurrent retries race under weak isolation. Let the database `UNIQUE` constraint adjudicate.
- **Pattern B (monotonic offset guard):** For single-writer ordered partition consumers updating a target record, store `(partition, last_offset)` alongside the row and apply updates only when `incoming_offset > last_offset`. Combine with fencing tokens if zombie workers can race during failover.
- **Commit ordering rule:** Commit the state mutation durably **before** committing the broker offset/ACK (or commit both in the same database transaction). Never auto-commit offsets on fetch.

### 3. Derived & Materialized Views from a System of Record
Treat search indexes, caches, read models, and aggregations as **derived datasets** computed from one authoritative write log:
- Shift work from the read path to the write path via eager stream updates (Incremental View Maintenance) or local CDC-fed lookup tables (replacing fragile synchronous RPCs with local stream-table joins).
- Perform breaking read-model migrations **gradually**: build a second derived view from the same log/snapshot, shadow-verify and canary traffic to it, then retire the old view.
- Remember async views lack default **read-your-own-writes**; if the writer must immediately see its own write, read from the primary, pass a write-offset/watermark token, or apply optimistic UI state.

### 4. Event-Time Watermarks & Stragglers
- Always bucket analytics windows by **event time**, not processing time; otherwise restarts, deploys, or backfills fabricate phantom traffic spikes.
- When client device clocks are untrustworthy, record three timestamps: `t_occurred_device`, `t_sent_device`, and `t_received_server`. Estimate clock skew `offset = t_received_server - t_sent_device` and adjust `t_event = t_occurred_device + offset`.
- Define a watermark delay for out-of-order arrivals and pick one explicit straggler policy:
  1. **Drop late events** and emit a `dropped_stragglers_total` counter with an alert threshold; or
  2. **Emit corrections/retractions** updating the previously emitted window result.

### 5. Poison-Pill Isolation & Bounded Retry → DLQ
- Separate **transient errors** (timeouts, 503, DB deadlocks → retry with exponential backoff + jitter) from **permanent errors** (deserialization failure, missing required key, invariant violation → route straight to DLQ).
- On a partitioned log, cap retries per message; after `N` attempts, publish the raw bytes plus `{source_topic, partition, offset, error_class, error_message, attempts, failed_at}` to `<topic>.dlq`, then advance the offset to unblock the partition.
- Treat any message landing in a DLQ as an actionable alert; provide a replay tool to re-inject after fixing consumer code or repairing payloads.

### 6. Forward/Backward-Compatible Message Envelope Evolution
- Standardize an explicit envelope: `event_id`, `event_type`, `schema_version`, `occurred_at`, `partition_key`, `producer`, `payload`.
- **Protobuf:** Never change a field's tag number; always `reserved` removed tag numbers; never widen `int32` to `int64` while old readers run (silent truncation).
- **Avro:** Add or remove only fields with explicit default values; make nullable fields `union { null, T }` with `null` first; use reader `aliases` for renames (backward-compatible only).
- **Republishing / Read-Modify-Write:** Configure decoders to preserve unknown fields when forwarding or updating records; otherwise old workers silently strip fields written by newer versions.

## Banned Antipatterns → Exact Fixes

| Banned Antipattern | Failure Mode | Exact Fix |
| :--- | :--- | :--- |
| **Dual-writing DB + broker / search index** | Concurrent writes interleave in different orders across systems (silent permanent divergence); partial crashes split state. | Commit to DB + `outbox_events` in one transaction, or stream the DB WAL via log-based CDC. |
| **Trusting broker "exactly-once" end-to-end** | Checkpoints/broker TXs cannot roll back external DB commits, HTTP calls, or emails on worker crash/retry. | Propagate end-to-end `event_id` / `request_id` and deduplicate via sink `UNIQUE` constraint or offset guard. |
| **ACKing / committing offsets before durable commit** | Worker crashes mid-write or during shutdown → message silently lost forever. | Persist state (and outbound publish) durably first, then ACK/commit offset; disable auto-commit. |
| **Non-idempotent retries or check-then-insert dedup** | `SET balance = balance + amt` double-charges; `SELECT` then `INSERT` races under concurrent retries. | Gate mutations on `INSERT INTO processed_events ... ON CONFLICT DO NOTHING` inside the same DB transaction. |
| **Unbounded redelivery loop on a poison pill** | Malformed JSON crashes workers forever, stalling a log partition or starving queue workers. | Classify permanent errors, bound retries, route to `<topic>.dlq` with failure context, alert, and advance offset. |
| **Breaking schema changes in rolling deploys** | Reusing Protobuf tags, adding required Avro fields without defaults, or stripping unknown fields corrupts in-flight data. | Enforce Schema Registry `FULL` compatibility in CI; use expand-and-contract or versioned event types/topics. |
| **Windowing by processing time** | Deploy restarts, consumer lag, and historical backfills compress old events into fake spikes and break determinism. | Window by event time with watermarks, explicit straggler handling, and 3-timestamp client skew adjustment. |

## Deep-Dive References

Load only the reference matching the current design problem:
- **[Brokers, CDC & Transactional Outbox](references/brokers-cdc-and-outbox.md)** — Queue vs. partitioned log internals, dual-write failure mechanics, Outbox relay vs. WAL-based CDC, snapshots & compaction, unbundling derived stores, safe batch-to-serving buffers.
- **[Consumers, Windows & End-to-End Correctness](references/consumers-windows-and-correctness.md)** — Delivery semantics, idempotency SQL & offset fencing, DLQ anatomy, event-time/clock skew/watermarks, tumbling/hopping/sliding/session windows, stream joins & SCDs, replays, and continuous auditing.
- **[Schema Evolution & Immutable Batch Pipelines](references/schema-evolution-and-batch.md)** — Forward/backward compatibility across DBs, RPCs, and brokers, Protobuf/Avro/JSON rules, unknown-field preservation, Schema Registry gates, immutable batch recomputation, object-store caveats, and handling join skew.
