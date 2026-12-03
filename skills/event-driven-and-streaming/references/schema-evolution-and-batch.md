# Schema Evolution & Immutable Batch Pipelines

Rules for evolving message and storage schemas without downtime across rolling deploys, paired with immutable batch design, object-store invariants, and join skew mitigation.

## 1. Core Invariant: Data Outlives Code

Application binaries roll over in minutes, but databases hold rows written five milliseconds ago alongside rows written five years ago, and retained event logs span months of producer versions. During every rolling deployment, **old and new code coexist simultaneously**.

- **Backward compatibility:** New code reads data written by old code.
- **Forward compatibility:** Old code reads data written by new code.

### Compatibility Matrix by Dataflow Mode

| Dataflow Mode | Required Compatibility | Critical Failure Trap |
| :--- | :--- | :--- |
| **Databases** | **Backward + Forward** (during rolling upgrades). | **Unknown-field loss on read-modify-write:** New code writes a record with field `F`; old code reads that record into a model struct, modifies an unrelated field, and writes it back—**silently erasing `F`** unless unknown fields are preserved. |
| **RPC / REST Services** | **Backward** on requests, **Forward** on responses *(assuming servers deploy before clients)*. | External clients across org boundaries may never upgrade → maintain parallel API versions (URL, `Accept` header, or per-API-key pinning). Never mistake RPC for local calls (location transparency is false: handle timeouts, variable latency, and retry idempotency explicitly). |
| **Message Brokers & Event Logs** | **FULL (Backward + Forward)** continuously. | Producers and consumers deploy independently, and replays read ancient records. **Republishing trap:** A consumer that decodes and forwards an event to another topic will strip unknown fields written by newer producers unless its decoder preserves them. |
| **Durable Execution Workflows** | Deterministic replay across in-flight runs. | Reordering RPC calls or calling non-deterministic wall-clock/RNG functions breaks replay; deploy new workflow versions side-by-side instead of mutating live workflow code in place. |

## 2. Encoding Format Selection & Evolution Rules

**Banned for persistence or cross-service messaging:** Language-specific serializers (Python `pickle`, Java `Serializable`, Ruby `Marshal`). They create remote-code-execution security risks, lock consumers to one language/class hierarchy, lack real schema versioning, and perform poorly.

### Format Comparison

| Format | Strengths | Hazards & Trade-offs |
| :--- | :--- | :--- |
| **JSON / JSON Schema** | Ubiquitous across org boundaries, human-readable, zero codegen needed. | Numbers lack integer/float distinction (integers `> 2^53 - 1` silently lose precision in JS/IEEE-754 → encode 64-bit IDs and money as strings or scaled integers); binary payloads require Base64 (+33% bloat); JSON Schema's open/closed rules and conditionals make strict evolution unwieldy. |
| **Protocol Buffers** | Compact binary (packs tag + wire type in 1 byte, varint ints), strong typed codegen, preserves unknown fields by default in modern runtimes. | Manual tag-number lifecycle management; no built-in value constraints (range/regex); awkward for dynamically generated schemas (e.g., arbitrary DB table dumps). |
| **Apache Avro** | Most compact wire format (no field names, tags, or type metadata per record); ideal for dynamically generated DB/CDC schemas and analytical files (container headers). | Reader **must** have the exact writer schema to decode bytes (else garbage output); requires Schema Registry ID prefix per message, file header, or connection handshake. |

### Protocol Buffers Evolution Matrix

| Change | Backward? | Forward? | Rule |
| :--- | :--- | :--- | :--- |
| Add new optional field (new tag) | Yes (uses default) | Yes (old code skips bytes via wire type) | Safe. Give every field a brand-new tag number. |
| Rename field (same tag) | Yes | Yes | Safe on wire (tags identify fields, not names), though breaks JSON mapping/source code. |
| Change existing tag number | **NO** | **NO** | **Forbidden.** Corrupts all stored/in-flight records. |
| Remove optional field | Yes (if tag reserved) | Yes (old code uses default) | **Always add `reserved <tag>;`** so no future developer ever reuses the retired tag. |
| Widen `int32` → `int64` | Yes (zero-extends) | **NO (truncation!)** | Unsafe while old 32-bit readers run—values `> 2^31 - 1` silently truncate. Add a new field instead. |
| Lists (`repeated`) | Single ↔ repeated has wire rules | Verify exact scalar/packed rules | Prefer adding a new `repeated` field rather than changing cardinality in place. |

```protobuf
message OrderPlaced {
  string event_id = 1;
  string order_id = 2;
  int64 total_cents = 3;
  string currency = 4;
  // Retired field: never reuse tag 5 or name "legacy_tax_code"
  reserved 5;
  reserved "legacy_tax_code";
  // Additive optional evolution
  optional string tax_rate_version_id = 6;
}
```

### Apache Avro Evolution Matrix

Avro resolves writer schema → reader schema **by field name** at decode time:

| Change | Backward? | Forward? | Rule |
| :--- | :--- | :--- | :--- |
| Add field **with** `default` | Yes (fills default) | Yes (old reader ignores) | Safe for `FULL` compatibility. |
| Add field **without** `default` | **NO** | Yes | Breaks new readers reading old records. |
| Remove field **with** `default` | Yes | Yes (old reader fills default) | Safe only if the removed field originally had a default. |
| Remove field **without** `default` | Yes | **NO** | Breaks old readers reading new records. |
| Make field nullable | — | — | Must declare explicit union with `null` **first** if default is `null`: `union { null, long } taxId = null;`. |
| Rename field (via reader `aliases`) | Yes | **NO** | Backward-compatible only; breaks old readers during rolling deploys. |
| Add branch to union type | Yes | **NO** | Backward-compatible only. |

## 3. Schema Registry, Envelopes & Safe Breaking Migrations

### Standard Event Envelope
Separate stable routing/observability metadata from domain payload evolution:
- `event_id` (UUID/ULID — end-to-end deduplication key)
- `event_type` (e.g., `billing.invoice.finalized`)
- `schema_version` (or 4-byte Schema Registry wire ID header)
- `occurred_at` (RFC 3339 UTC event timestamp; plus client clock fields when device-originated)
- `partition_key` (ordering entity key)
- `producer` (service name + build/version)
- `trace_id` / `correlation_id`
- `payload` (domain body)

### CI Schema Governance
- Enforce **Schema Registry compatibility checks (`FULL` or `FULL_TRANSITIVE`)** in CI before merge.
- Reject unregistered or incompatible schemas at producer serialization time (fail fast in staging/CI, never emit poison pills to production topics).

### Expand-and-Contract Playbook (Breaking Field Change)
When you must change a field's type, semantics, or cardinality (e.g., single `email` → list `emails`, or `int32` → `int64`):
1. **Expand:** Add the new field (`emails`) as optional with a default alongside the old field (`email`).
2. **Dual-write:** Deploy producers writing **both** old and new fields.
3. **Migrate readers:** Deploy consumers reading `emails` with fallback to `email`. Verify zero consumers depend on `email`.
4. **Stop writing old field:** Deploy producers populating only `emails`.
5. **Contract:** Remove `email` from schema (reserve its Protobuf tag / keep Avro default discipline).

### Structural Rewrites via Parallel Derived Views
Simple additive migrations cannot cheaply handle major restructurings (splitting entities, changing primary keys, moving attributes across tables). Instead:
1. Keep the underlying immutable system-of-record log intact (or emit a new versioned event type `OrderPlacedV2` / topic).
2. Build a **new derived view** side-by-side by replaying historical data + tailing live events.
3. **Canary shift** a small percentage of read traffic to the new view, compare outputs and latency against the old view, ramp to 100%, then drop the old view. Every stage stays reversible.

## 4. Immutable Batch Inputs & Deterministic Recomputation

Batch processing handles workloads too large for interactive online requests (analytics, accounting reconciliation, feature engineering, ML/LLM data prep, full derived-view backfills). Its primary metric is **throughput**, not request latency.

### Immutability = Human Fault Tolerance
- Batch jobs treat inputs as **strictly read-only** and write results to a **brand-new output prefix/table version**—never mutating inputs or existing outputs in place.
- If buggy code corrupts a derived dataset, recover cleanly by rolling back the code and rerunning on the untouched inputs, or pointing readers back to the previous output snapshot (or open table format time-travel version).
- **Archival / warehouse dumps:** When exporting database snapshots for archival or analytics, re-encode consistently into the **latest schema** and columnar format (**Parquet** or Avro object container files) so analytical queries do not pay mixed-version decoding overhead.

### Object Store vs. Distributed Filesystem (DFS) Pitfalls
Modern batch storage has shifted from HDFS to cloud object stores (S3, GCS, R2):
- **Objects are immutable:** Updating requires rewriting the entire object (except specialized append variants).
- **No real directories:** Slashes (`/`) are flat key-prefix conventions; empty directories do not exist and prefix listings behave differently from POSIX trees.
- **No atomic directory rename, hard links, or file locks:** Renaming a "directory" copies and deletes every object individually—non-atomic and slow.
- **Action:** Never commit batch outputs via `rename(tmp_dir, final_dir)` on object storage. Write outputs to a unique run prefix and commit atomically via an **open table format** (Apache Iceberg / Delta Lake) or a versioned manifest pointer file.

### Modern Dataflow Engines vs. MapReduce
- **Intra-job vs. Inter-job dataflow:** Within a single Spark/Flink job, operators pipeline data through bounded in-memory buffers with backpressure and fuse consecutive stages that preserve partitioning (eliminating MapReduce's intermediate DFS write penalty). Between *separate* jobs in an orchestrated DAG (Airflow, Dagster, Prefect), decouple via durable object storage.
- **Task-level fault tolerance:** Because inputs are immutable and parallel tasks are independent/idempotent, engines retry single failed tasks (via lineage recomputation in Spark or checkpoints in Flink) rather than aborting the whole job—making batch workloads ideal for cheap **preemptible/spot instances**.
- **Distributed DataFrame caveat:** Unlike local Pandas (eager execution, guaranteed row index/order), distributed DataFrames (Spark, Flink) compile lazy query plans for cost-based optimization and **do not preserve global row ordering or positional indexes** across partitions. Always sort explicitly when order matters.

## 5. Distributed Joins & Handling Key Skew

### How Distributed Shuffles & Sort-Merge Joins Work
A **shuffle** is not randomization—it is a **distributed sort**:
1. Mappers hash-partition output records by join key and sort them locally into segment files per reducer.
2. Reducers fetch their assigned partition files from all mappers and merge-sort them so identical keys arrive consecutively.
3. **Secondary sort optimization:** Sort reducer inputs by `(join_key, source_tag, timestamp)` so dimension records (e.g., `user_profile`) arrive strictly *before* fact records (e.g., `page_views`). The reducer holds only **one** profile record in memory while streaming all views for that user—zero network lookups, minimal RAM.

### Diagnosing & Fixing Skew (Hot Keys)
Hash partitioning fails when one key ("celebrity" account, `null` join key, default tenant `0`) holds a disproportionate share of rows: 99 executors finish in seconds while 1 executor stalls for hours or OOMs.

| Skew Cause | Fix | Trade-off |
| :--- | :--- | :--- |
| **Join against a small dimension table** | **Broadcast hash join:** Load the entire small table into memory on every mapper/executor; stream the large skewed table with zero shuffle. | Small side must fit comfortably in worker memory. |
| **Null / sentinel keys (`NULL`, `"unknown"`)** | Filter out non-joinable sentinel keys before shuffle (or salt them if preserved in outer joins). | Trivial, zero extra complexity—always check first. |
| **True hot key in large-to-large join or `GROUP BY`** | **Salted keys / two-stage aggregation:** Append a random salt `0..K-1` to hot keys in the skewed stream/table; replicate matching hot-key rows `K` times on the other side (or do partial `GROUP BY (key, salt)` → final `GROUP BY key`). | Only salt **known/detected hot keys**; salting normal keys wastes read/merge fan-out and multiplies replication overhead. |
| **Dynamic / viral hot spots** | Track hot-key cardinality dynamically (adaptive query execution / skew join splitting in Spark, or heat management in managed stores). | Requires engine support and monitoring of task duration percentiles (`p99 / p50` ratio). |
