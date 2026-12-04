---
name: software-engineering
description: >-
  Core software engineering discipline and skill router for writing, designing, testing, securing, instrumenting, debugging, and reviewing production code. Load first when starting a feature, architecture change, bug investigation, or code review to apply universal invariants and route to the right specialized engineering skills.
---

# Software Engineering

Apply universal production-engineering discipline first, then load **only the 1–3 specialized child skills** matching the boundaries touched by your task or diff. Do not load every skill upfront.

---

## Universal Engineering Invariants

These 10 rules apply across every codebase, language, and service layer:

1. **Minimize structural complexity with deep modules** — Hide complexity behind narrow, obvious interfaces, pull hard decisions downward, and leave modified code cleaner than you found it.
2. **Budget at realistic `N` before coding** — The only sensible production counts are `0, 1, and lots`. Expect power-law tenants (`100×–1,000×` average volume); count DB queries, object reads, RPC fan-outs, and peak heap bytes before implementing.
3. **Never raise timeouts to mask slow code** — A timeout is a symptom of amplification, runtime stalls, or an uncontained dependency. Count the work and fix the root cliff instead of extending the deadline.
4. **Keep hot paths `O(1)` in I/O and bounded in memory** — Push filtering, narrow column projection, and keyset pagination down to storage. Zero queries or RPCs inside loops; cap every queue, cache, concurrency fan-out, and payload size.
5. **One system of record per state mutation** — Never dual-write a database and a broker, cache, or search index. Commit state + transactional outbox together or stream CDC; assume at-least-once delivery and enforce sink-level idempotency.
6. **Contain every external boundary** — Enforce explicit connect + read + total deadlines, process-local circuit breakers, bulkheads, idempotent jittered retries, and clean `4xx` caller vs. `5xx` system error separation.
7. **Make concurrency and security fail closed** — Never assume default DB isolation prevents lost updates or write skew (use atomic SQL, OCC fences, constraints, or fencing tokens). Never rely on route-only authz or trust untrusted inputs/origins/URLs.
8. **Auto-instrument first, emit wide structured context** — Let OpenTelemetry auto-instrumentation build cross-service traces, enrich the active root span with high-cardinality domain attributes, and keep metric labels strictly low-cardinality.
9. **Test observable behavior, not internals** — Prioritize resistance to refactoring: test pure domain logic with fast unit tests, test managed databases against real DBs (never mock your own DB), and mock only unmanaged dependencies at the outer edge.
10. **Observe before patching and prove causality** — Check the plug, build a deterministic reproducer, inspect runtime evidence before theorizing, change one variable at a time, and prove the fix toggles the failure off and back on.

---

## Skill Routing Table

Select the 1–3 specialized child skills matching what your task or diff touches:

| When Touching or Investigating... | Load Skill | Covers |
| --- | --- | --- |
| Module boundaries, API/class structure, refactoring, error semantics, naming, comments, or structural diff reviews | **`software-design`** | Deep vs. shallow modules, information hiding, pulling complexity downward, defining errors out of existence, design-it-twice, high-signal comments, Red Flags audit |
| SQL schemas, migrations, indexes, queries, ORMs, pagination, `EXPLAIN` plans, OLTP vs. OLAP tables, specialized indexes | **`sql-performance`** | Composite/partial/covering B-trees, sargable predicates, joins, keyset pagination, write costs, B-tree vs. LSM vs. columnar OLAP, GiST/GIN/vector indexes, plan verification |
| Application data access, projections, batching, object-store/blob reads, fan-out latency, algorithmic complexity, hot CPU/memory paths | **`app-performance`** | `O(1)`/`O(N)` vs. `O(N²)` cliffs, read/write amplification, narrow projections, chunked batching, tail-latency amplification, hot-key skew, TS/Rust runtimes, cache-line/contention efficiency |
| Outbound HTTP/RPC clients, retries, timeouts, connection pools, queues, caches, health checks, async runtime stability | **`production-resilience`** | Stability antipatterns, unbounded result sets, timeouts/deadlines, circuit breakers, bulkheads, backpressure, load shedding, steady-state limits, keep-alive resets, event-loop/Tokio safety |
| Multi-step DB writes, balances/quotas/inventory, isolation levels, race conditions, distributed locks/leases, replica lag | **`transactions-and-consistency`** | Read Committed vs. Snapshot vs. Serializable, lost updates, write skew, atomic SQL/OCC fences, replication lag, idempotency keys, leader leases & monotonic fencing tokens |
| Message queues, partitioned logs (Kafka/JetStream), async workers, transactional outbox, CDC, derived views, schema evolution, batch jobs | **`event-driven-and-streaming`** | Queue vs. log selection, dual-write elimination, outbox & WAL CDC, at-least-once idempotent consumers, poison pills & DLQs, event-time windows, Protobuf/Avro compatibility, immutable batch |
| AuthN/AuthZ, HTTP endpoints, input validation, SQLi/SSRF/CORS/CSRF, sessions, JWT/PASETO/OAuth2/OIDC, rate limits, mTLS | **`api-security`** | Fail-closed design, 5-layer filter pipeline, STRIDE, security headers, Argon2id/cookies, JWT pitfalls, PKCE, BOLA/IDOR data-layer checks, RBAC/ABAC/capabilities, audit logging |
| Telemetry, tracing, structured logging, metrics, OTel auto-instrumentation, Collector pipelines, sampling, SLO alerts | **`observability-instrumentation`** | OTel API vs. SDK, zero-code auto-instrumentation + active-span enrichment, wide events, metric cardinality & exemplars, async Span Links, Collector redaction/tail sampling, SLO burn alerts |
| Writing/reviewing tests, flaky or brittle suites, deciding what to mock, DB test harnesses, refactoring code for testability | **`effective-testing`** | Four Pillars & CAP trade-off, Classical vs. London isolation, observable behavior, Output > State > Communication styles, managed vs. unmanaged deps, Humble Object, DB test lifecycle |
| Failing tests, production incidents, regressions, Heisenbugs, race/config mysteries, or stalled root-cause hunts | **`debugging-discipline`** | Nine Rules workflow: check the plug, deterministic reproducer, observe before theorizing, divide-and-conquer / `git bisect`, one change at a time, audit trail, causal fix verification |
| Slow requests, p99/p99.9 tail spikes, CPU/memory/I/O/lock bottlenecks, container throttling, or benchmark validation | **`performance-profiling`** | 5-resource wall-clock accounting, USE & TSA methods, On-CPU vs. Off-CPU & flame graphs, active benchmarking, unprivileged container (`bun`/`node`/Playwright/`hyperfine`/`oha`) & Linux `perf`/eBPF playbooks |

---

## Common Multi-Skill Combos

- **New public HTTP endpoint (CRUD / list / search)** → `api-security` + `sql-performance` + `app-performance`
- **Billing, ledger, quota, booking, or state-machine mutation** → `transactions-and-consistency` + `sql-performance` + `api-security`
- **External API integration, webhook sender, or sync worker** → `production-resilience` + `app-performance` + `observability-instrumentation`
- **Async consumer, outbox publisher, or CDC read model** → `event-driven-and-streaming` + `transactions-and-consistency` + `observability-instrumentation`
- **Major refactor, new core module, or library API** → `software-design` + `effective-testing`
- **Production incident, regression, or flaky test** → `debugging-discipline` + `observability-instrumentation` *(then route to the confirmed layer skill)*
- **Slow endpoint, tail-latency spike, or benchmark regression** → `performance-profiling` *(measure first, then hand off to `sql-performance`, `app-performance`, or `production-resilience`)*

---

## Execution Workflows

### 1. Building a Feature, Service, or Migration
1. **Map boundaries:** Identify the module design, storage, security, concurrency, async, telemetry, and test boundaries touched.
2. **Load 1–3 child skills** from the Routing Table before writing code.
3. **Verify before declaring done:** Satisfy their checklists and gates (`EXPLAIN` at realistic `N`, constant query counts, authz/boundary checks, real-DB integration tests, active-span telemetry).

### 2. Reviewing a PR / MR Diff
1. **Triage by diff surface:** Scan changed files and boundary primitives (interfaces/modules, SQL/migrations, loops/blobs/fan-out, HTTP/pools/retries, transactions/locks, queues/schemas, auth/headers/URLs, telemetry, tests).
2. **Load the 2–3 highest-signal child skills** as review lenses.
3. **Report high-signal findings only:** Cite `[file:line]`, concrete scaling math / interleaving / exploit path / design red flag, impact, and minimal structural fix. Skip style nitpicks and `< 1 ms` cold-path allocations.

### 3. Debugging Slowness or Failures
1. **Start with `debugging-discipline` or `performance-profiling`** (plus `observability-instrumentation` for live traces/events): check the plug, account for 100% of wall-clock time or failure symptoms, and isolate the failing layer before editing code.
2. **Route to the confirmed bottleneck skill(s)** and fix the underlying root cause — never mask it with larger timeouts, sleeps, or blind retries.
