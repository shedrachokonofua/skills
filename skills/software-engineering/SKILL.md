---
name: software-engineering
description: >-
  Core software engineering discipline and skill router for writing, designing, and reviewing production code. Load first when starting a feature, architecture change, performance fix, or code review to apply universal invariants and route to the right specialized engineering skills.
---

# Software Engineering

Apply universal production-engineering discipline first, then load **only the 1–3 specialized child skills** matching the boundaries touched by your task or diff. Do not load every skill upfront.

---

## Universal Engineering Invariants

These 8 rules apply across every codebase, language, and service layer:

1. **Budget at realistic `N` before coding** — The only sensible production counts are `0, 1, and lots`. Expect power-law tenants with `100×–1,000×` average volume; count DB queries, object reads, RPC fan-outs, and peak heap bytes before implementing.
2. **Never raise timeouts to mask slow code** — A timeout is a symptom of amplification, runtime stalls, or an uncontained dependency. Count the work and fix the root cliff instead of extending the deadline.
3. **Keep hot paths `O(1)` in I/O and bounded in memory** — Push filtering, narrow column projection, and keyset pagination down to storage. Zero queries or RPCs inside loops; cap every queue, cache, concurrency fan-out, and payload size.
4. **One system of record per state mutation** — Never dual-write a database and a broker, cache, or search index. Commit state + transactional outbox together or stream CDC; assume at-least-once delivery and enforce sink-level idempotency.
5. **Contain every external boundary** — Enforce explicit connect + read + total deadlines, process-local circuit breakers, bulkheads, idempotent jittered retries, and clean `4xx` caller vs. `5xx` system error separation.
6. **Make concurrency invariants explicit** — Never assume default database isolation prevents lost updates or write skew. Protect critical state transitions with atomic conditional updates, OCC version fences, constraints, or fencing tokens.
7. **Prove behavior beyond `N = 2` happy paths** — Verify `EXPLAIN` plans at `N >= 1,000`–`10,000` rows, assert constant query counts (`queries(N=50) === queries(N=5)`), and test retries, skew, and partial failure paths before shipping.
8. **Hunt `10×+` cliffs in review; skip micro-nitpicks** — Prioritize correctness bugs, data-integrity hazards, and structural `10×+` scaling/stability cliffs backed by realistic-`N` math over stylistic micro-optimizations.

---

## Skill Routing Table

Select the specialized child skill(s) matching what your task or diff touches:

| When Touching or Investigating... | Load Skill | Covers |
| --- | --- | --- |
| SQL schemas, migrations, indexes, queries, ORMs, pagination, `EXPLAIN` plans, OLTP vs. OLAP tables, specialized indexes | **`sql-performance`** | Composite/partial/covering B-trees, sargable predicates, join algorithms, keyset pagination, write costs, B-tree vs. LSM vs. columnar OLAP, GiST/GIN/vector indexes, plan verification |
| Application data access, projections, batching, object-store/blob reads, fan-out latency, algorithmic complexity, TS/Rust hot paths | **`app-performance`** | `O(1)`/`O(N)` vs. `O(N²)` cliffs, read/write amplification, narrow list projections, chunked batching, bounded concurrency, scatter-gather tail latency, hot-key skew, V8/Tokio scaling |
| Outbound HTTP/RPC clients, retries, timeouts, connection pools, queues, caches, health checks, async runtime stability | **`production-resilience`** | Stability antipatterns, unbounded result sets, timeouts/deadlines, circuit breakers, bulkheads, backpressure, load shedding, steady-state limits, keep-alive resets, event-loop/Tokio safety |
| Multi-step DB writes, balances/quotas/inventory, isolation levels, race conditions, distributed locks/leases, read-after-write consistency | **`transactions-and-consistency`** | Read Committed vs. Snapshot vs. Serializable, lost updates, write skew, atomic SQL/OCC fences, replication lag, idempotency keys, leader leases & monotonic fencing tokens |
| Message queues, partitioned logs (Kafka/JetStream), async workers, transactional outbox, CDC, derived views, schema evolution, batch jobs | **`event-driven-and-streaming`** | Queue vs. log selection, dual-write elimination, outbox & WAL CDC, at-least-once idempotent consumers, poison pills & DLQs, event-time watermarks/windows, Protobuf/Avro compatibility, immutable batch |

---

## Common Multi-Skill Combos

Load the tightest combination for your work rather than guessing:

- **New CRUD, list, or search endpoint** → `sql-performance` + `app-performance`
- **Billing, ledger, quota, booking, or state-machine mutation** → `transactions-and-consistency` + `sql-performance`
- **External API integration, webhook sender, or sync worker** → `production-resilience` + `app-performance`
- **Async consumer, outbox publisher, or CDC read model** → `event-driven-and-streaming` + `transactions-and-consistency` *(+ `production-resilience` if calling external HTTP APIs)*
- **Analytical rollup, warehouse schema, or batch backfill** → `sql-performance` + `event-driven-and-streaming`

---

## Execution Workflows

### 1. Building a Feature, Service, or Migration
1. **Map boundaries:** Identify which storage engines, application loops/projections, external dependencies, concurrency invariants, and async streams the change touches.
2. **Load 1–3 child skills** from the Routing Table before writing code.
3. **Run their pre-flight checklists** at realistic `N` and satisfy their verification gates (`EXPLAIN`, query-count assertions, failure/idempotency tests) before declaring done.

### 2. Reviewing a PR / MR Diff
1. **Triage by diff surface:** Inspect changed paths and boundary primitives (SQL/ORM/migrations, loops/blob reads/fan-out, HTTP/pool/timeout/retry code, transactions/locks/state updates, queues/streams/message schemas).
2. **Load the 2–3 matching child skills** as structured review lenses.
3. **Report high-signal findings only:** Every performance or resilience finding must cite `[file:line]`, realistic-`N` scaling math or concrete interleaving/failure trace, user/system impact, and the minimal structural fix. Ignore style nitpicks and `< 1 ms` non-hot-path allocations.

### 3. Investigating Slowness or Production Failures
1. **Measure before changing code:** Capture actual query counts, `EXPLAIN` plans, I/O amplification, latency percentiles (`p50`/`p95`/`p99`), error breakdown, and runtime/pool saturation.
2. **Route to the confirmed bottleneck skill(s)** and fix the underlying amplification, concurrency race, or containment gap — never mask it with larger timeouts or blind retries.
