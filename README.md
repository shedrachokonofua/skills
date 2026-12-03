# Agent Skills

Reusable, book-grounded engineering [Agent Skills](https://agentskills.io) served via [Meridian](https://gitlab.home.shdr.ch/so/meridian).

Canonical repository: `https://gitlab.home.shdr.ch/so/skills` (mirrored to `https://github.com/shedrachokonofua/skills`).

## Skills

| Skill | Focus | Grounded In |
| --- | --- | --- |
| [`software-engineering`](skills/software-engineering/SKILL.md) | Parent router skill: universal production-engineering invariants and boundary-to-skill routing for building and reviewing code | Synthesizes all skills below |
| [`sql-performance`](skills/sql-performance/SKILL.md) | SQLite/D1, PostgreSQL, MySQL, and columnar OLAP indexing, predicates, joins, keyset pagination, storage engines (B-tree/LSM/columnar), specialized indexes, and `EXPLAIN` plan verification | Markus Winand — *SQL Performance Explained*; Martin Kleppmann & Chris Riccomini — *Designing Data-Intensive Applications (2nd ed.)* |
| [`app-performance`](skills/app-performance/SKILL.md) | Application-layer scaling: `O(1)`/`O(N)` vs. `O(N²)` cliffs, read/write amplification, narrow projections, chunked batching, bounded fan-out, tail-latency amplification, hot-key skew, and TS/Rust runtime scaling | Martin Kleppmann & Chris Riccomini — *Designing Data-Intensive Applications (2nd ed.)* |
| [`production-resilience`](skills/production-resilience/SKILL.md) | Stability antipatterns, unbounded result sets, timeouts, circuit breakers, bulkheads, backpressure, load shedding, steady state, and TS/Rust async/pool resilience | Michael T. Nygard — *Release It! (2nd ed.)* |
| [`transactions-and-consistency`](skills/transactions-and-consistency/SKILL.md) | Isolation levels, MVCC anomalies, lost updates, write skew, phantoms, OCC fences, idempotency keys, monotonic vs. wall clocks, leases/fencing tokens, and replica-safe reads | Martin Kleppmann & Chris Riccomini — *Designing Data-Intensive Applications (2nd ed.)* |
| [`event-driven-and-streaming`](skills/event-driven-and-streaming/SKILL.md) | Queues vs. partitioned logs, transactional outbox, log-based CDC, at-least-once idempotent consumers, poison pills & DLQs, event-time watermarks/windows, Protobuf/Avro schema evolution, and immutable batch pipelines | Martin Kleppmann & Chris Riccomini — *Designing Data-Intensive Applications (2nd ed.)* |

## Planned Additions

- `performance-profiling` — 5-resource wall-clock accounting, On-CPU vs. Off-CPU, tail latency, and unprivileged profiling playbooks
- `software-design` — deep modules, information hiding, complexity reduction, and boundary clarity
- `effective-testing` — high-signal unit/integration testing, determinism, fakes vs. mocks, and mutation-resistant assertions
- `api-security` — authentication, authorization, injection/SSRF/rate-limit defenses, and fail-closed API design
- `observability-instrumentation` — OpenTelemetry auto-instrumentation, structured high-cardinality events, tracing, and SLOs
- `debugging-discipline` — hypothesis-driven root-cause isolation, minimal reproduction, and verification
- `web-accessibility` — semantic HTML, keyboard navigation, ARIA discipline, focus management, and contrast
