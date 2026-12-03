# Brokers, CDC & Transactional Outbox

Grounded guidance for choosing messaging topologies, eliminating dual-write corruption, capturing database changes safely, and maintaining derived read stores without distributed transactions.

## 1. Traditional Message Brokers vs. Partitioned Log-Based Brokers

Polling a database for new rows wastes I/O at low latency because most polls return empty results. Direct messaging (UDP multicast, point-to-point webhooks) avoids a broker but assumes both sides are online and pushes buffering, retries, and loss recovery into application code. Use a broker intermediary, choosing the storage model deliberately:

### Failure & Performance Mechanics

| Property | Traditional Queue Broker (AMQP / JMS / SQS) | Log-Based Broker (Kafka / NATS JetStream / Pulsar) |
| :--- | :--- | :--- |
| **Storage model** | Transient working set; message deleted on consumer ACK. | Append-only sharded log on disk (optionally tiered to object storage / Iceberg). Reading is non-destructive. |
| **Distribution** | Load-balancing (competing consumers on one queue) or fan-out (topic/exchange bindings). | Consumer groups combine both: fan-out *across* groups, partition-level load balancing *within* a group. |
| **Ordering under failure** | **Broken when load-balanced:** Worker 2 crashes on `m3` while Worker 1 finishes `m4`; broker redelivers `m3` to Worker 1 → execution order becomes `m4, m3, m5`. | **Strict per-partition order:** Each partition assigns monotonic offsets; consumer reads sequentially. No ordering guarantee *across* partitions. |
| **Parallelism & blocking** | Parallelize arbitrarily per message; one slow job does not stall others. | Max concurrency per group = number of partitions (unless using newer share-group/workqueue extensions). One slow or poison message causes **head-of-line blocking** on its partition. |
| **Slow consumer blast radius** | Growing queues exceed RAM, spill to disk, and degrade broker throughput for everyone. | Slow consumer only tracks an older offset; if it falls past retention, **only that consumer** misses segments—producers and other consumers stay unaffected. |
| **Replay & debugging** | Impossible once ACKed. | Reset consumer offset to replay historical events into staging, bug-fixed consumers, or new derived views. |
| **Durability vs. speed** | Configure disk persistence + replication for critical tasks; in-memory/lossy only for replaceable signals. | Tolerating loss (no fsync/quorum) boosts throughput for high-rate telemetry; enforce `acks=all` + replication for financial/counting events where every lost message corrupts totals. |

### Partition Key Selection
- **Rule:** Route all causally related events for an entity to the **same partition** using a deterministic key (e.g., `account_id`, `order_id`, `tenant_id:entity_id`).
- **Trap:** Keying by high-skew attributes (e.g., `country="US"` or a celebrity `user_id`) creates hot partitions that bottleneck throughput and cause uneven consumer lag.
- **Blurring boundaries:** Modern log brokers (e.g., Kafka share groups, JetStream workqueues) support per-message ACK within a partition. Still decide explicitly: if entity ordering matters, stick to strict single-consumer-per-partition; if ordering does not matter and individual tasks are slow (seconds/minutes), use queue semantics.

## 2. Why Dual Writes Fail Silently

Writing directly to two systems from application code (e.g., commit to PostgreSQL, then publish to Kafka or update Elasticsearch) causes **two distinct classes of permanent corruption**:

1. **Interleaved concurrency race (silent divergence):**
   - Client 1 wants `X = A`; Client 2 wants `X = B`.
   - Both write to the DB, then to the search index/broker.
   - Network jitter delivers `A` then `B` to the DB (final value: `B`), but `B` then `A` to the search index (final value: `A`).
   - **Zero errors are raised**, yet the two stores are permanently out of sync until a full backfill occurs.
2. **Partial failure (atomicity failure):**
   - Write 1 succeeds; the process crashes or times out before Write 2 completes.
   - Making heterogeneous systems succeed or fail together requires distributed atomic commit (Two-Phase Commit / XA), which introduces coordinator blocking, high latency, and poor operational fault tolerance—and most brokers/search engines do not support it cleanly anyway.

**Invariant:** Funnel every write through **one system of record** that establishes a single authoritative write order. Every other store, index, cache, or broker topic must be **derived** from that ordered log.

## 3. Log-Based CDC vs. Transactional Outbox

### Option A: Log-Based Change Data Capture (CDC)
Stream the primary database's replication log (PostgreSQL WAL via logical decoding / `pgoutput`, MySQL binlog via Debezium/Maxwell) into a partitioned log broker.

- **Pros:** Zero application-code write-path changes; captures exact committed write order; asynchronous so slow downstream consumers never block OLTP transactions.
- **Operational trade-offs:**
  - **Replication lag:** Asynchronous propagation means derived systems lag behind primary commits.
  - **Initial consistent snapshots:** Because WAL/log retention is finite, bootstrapping a new consumer requires taking a consistent database snapshot **anchored to an exact log offset/LSN**, loading the snapshot, then streaming changes starting strictly after that offset. Prefer incremental watermarked snapshots (such as Debezium's implementation of Netflix's DBLog algorithm) to avoid long locks on large production tables.
  - **Log compaction:** CDC events normally carry the full post-update row keyed by primary key (with tombstone markers for deletes). Log compaction can safely discard older versions per key, allowing new derived stores to rebuild directly from the compacted topic without re-snapshotting the primary DB.
  - **Quorum-database caveat:** Leaderless/quorum stores (e.g., Cassandra) have no single total-order commit log; CDC consumers must read and reconcile raw per-node log segments.
  - **Critical hazard — internal schema leakage:** Direct CDC exposes internal database tables as a **public API**. Dropping or renaming a column in a migration breaks production downstream services and causes customer-facing outages.

### Option B: Transactional Outbox Pattern (Recommended for Service Boundaries)
Eliminate schema coupling while preserving single-database atomicity by writing to a dedicated `outbox_events` table **inside the exact same local DB transaction** as the domain state mutation:

```sql
CREATE TABLE outbox_events (
  id            BIGSERIAL PRIMARY KEY,
  event_id      UUID        NOT NULL UNIQUE,
  aggregate_key TEXT        NOT NULL, -- becomes broker partition key
  event_type    TEXT        NOT NULL,
  schema_ver    INT         NOT NULL,
  payload       JSONB       NOT NULL, -- or BYTEA for Protobuf/Avro
  occurred_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at  TIMESTAMPTZ
);

CREATE INDEX idx_outbox_unpublished ON outbox_events (id) WHERE published_at IS NULL;

-- Atomic application write: both commit or both roll back
BEGIN;
INSERT INTO orders (id, customer_id, total_cents, status)
VALUES ($1, $2, $3, 'PLACED');

INSERT INTO outbox_events (event_id, aggregate_key, event_type, schema_ver, payload)
VALUES ($4, $1::text, 'order.placed', 1, $5);
COMMIT;
```

**Choosing the Outbox Relay:**
1. **Log-tailing relay (preferred at scale):** Attach Debezium (with Outbox Event Router) to tail `outbox_events` from the WAL. Optionally `DELETE` the row immediately inside the same transaction (PostgreSQL still logs the `INSERT` to WAL) or periodically purge old rows so the table stays tiny.
2. **Polling relay (zero CDC infra):** A worker loop claims batches safely across multiple relay replicas:
   ```sql
   WITH batch AS (
     SELECT id, event_id, aggregate_key, event_type, schema_ver, payload, occurred_at
     FROM outbox_events
     WHERE published_at IS NULL
     ORDER BY id
     LIMIT 100
     FOR UPDATE SKIP LOCKED
   )
   SELECT * FROM batch;
   -- Publish batch to broker keyed by aggregate_key, wait for broker ACK, then:
   -- UPDATE outbox_events SET published_at = now() WHERE id = ANY($1);
   ```
   - **Important:** If the relay crashes *after* the broker ACKs a message and *before* `published_at` commits, the next poll republishes the same `event_id`. Downstream consumers **must** deduplicate by `event_id`.

**Outbox trade-offs:** Developers own the mapping from internal tables to stable public event schemas (data contracts), and every business write adds WAL + table/index write amplification.

### CDC vs. Event Sourcing

| Dimension | Log-Based CDC | Event Sourcing |
| :--- | :--- | :--- |
| **Abstraction level** | Low-level row state mutations extracted from a mutable DB. | High-level immutable domain facts capturing **user intent** (`SeatReserved`, `ItemRemovedFromCart`). |
| **Adoption cost** | Drop-in on existing CRUD databases. | Requires redesigning application writes as appends and building read projections. |
| **Log compaction** | Straightforward—latest full row replaces older rows for the same primary key. | **Generally impossible**—later intent events do not overwrite prior ones; full history (plus periodic snapshots) is needed to rebuild state. |
| **Data churn & GDPR** | Mutable primary handles high churn and hard deletes cleanly. | High update churn explodes log storage; legal erasure requires **crypto-shredding** (encrypt per-subject with revocable keys—remember physical erasure across backups/SSDs/storage layers is hard, so deletion makes data unrecoverable rather than physically scrubbing every bit). |

## 4. Fan-Out to Derived Stores & Unbundling Databases

No single database excels at OLTP transactions, full-text search, caching, analytical rollups, and vector retrieval simultaneously. Instead of federated read queries or fragile cross-system 2PC:

- **Unbundle via the write log:** Treat search indexes, Redis caches, materialized read tables, and OLAP stores as pure transformation functions derived asynchronously from the system-of-record stream.
- **Shift work from read path to write path:** Precomputing indexes, caches, and materialized views eagerly on write saves latency and load on the read path.
- **Replace synchronous microservice RPCs with local stream joins:** Instead of an order service calling an exchange-rate service over HTTP on every checkout (coupling latency and availability), subscribe the order service to an `exchange_rates` compacted stream and query the local replica in microseconds.
- **Know when NOT to unbundle:** Running a DB + broker + CDC connector + search index adds operational complexity, configuration pitfalls, and lag. If a single integrated database satisfies your workload, use it instead of building an unbundled pipeline prematurely.

### Managing Async Derived-View Hazards
1. **Read-your-own-writes gap:** Because CDC/outbox propagation is asynchronous, a user writing to the primary DB and immediately querying a derived read store may see stale state. Mitigate by:
   - Serving the immediate read from the primary DB (or returning the new state directly in the write response).
   - Passing a write watermark (`log_offset` / `lsn`) in the client session/cookie and having the read replica wait (with timeout) until `applied_offset >= required_offset`.
2. **Causal ordering across different sources:** If Service A emits `user.unfriended` and Service B emits `message.sent` on independent streams/partitions, a notification consumer can see `message.sent` first and leak a notification to the ex-friend. Conflict resolution cannot undo external side effects (push notifications, emails). Preserve causality by:
   - Routing causally coupled actions through the same partition key, OR
   - Carrying explicit causal dependencies / version vectors and verifying authorization against authoritative state before firing irreversible external side effects.

## 5. Safe Batch-to-Serving Integration

When a batch pipeline computes derived data (recommendations, search indexes, ML features, billing aggregates) for a live serving store:

- **Banned:** Parallel batch workers writing row-by-row directly into the production OLTP database. Network round-trips kill batch throughput, concurrent tasks overwhelm production I/O, partial writes leak mid-job, and task retries create duplicates.
- **Preferred Pattern 1 — Stream buffer + completion barrier:** Push batch outputs into a partitioned log (e.g., Kafka). Serving stores (Elasticsearch, ClickHouse, Pinot, Druid, derived KV stores) consume at a **throttled rate** that protects live query latency. To preserve all-or-nothing visibility, consumers buffer or tag rows under a `batch_version` and only expose the dataset atomically upon receiving a job-completion marker.
- **Preferred Pattern 2 — Bulk-build immutable storage files:** Build fresh database files (e.g., RocksDB SST files, search segments) inside the batch job, copy them from object storage to serving nodes, and perform an **atomic version swap** (instant cutover + trivial rollback). Use a hybrid store when both full bootstrap swaps and incremental streaming updates are required.
