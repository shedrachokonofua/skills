# Agent Skills

Reusable, book-grounded engineering [Agent Skills](https://agentskills.io) served via [Meridian](https://gitlab.home.shdr.ch/so/meridian).

Canonical repository: `https://gitlab.home.shdr.ch/so/skills` (mirrored to `https://github.com/shedrachokonofua/skills`).

## Skills

| Skill | Focus | Grounded In |
| --- | --- | --- |
| [`software-engineering`](skills/software-engineering/SKILL.md) | Parent router skill: 10 universal engineering invariants and boundary-to-skill routing for building, debugging, and reviewing code | Synthesizes all skills below |
| [`software-design`](skills/software-design/SKILL.md) | Deep modules, information hiding, complexity reduction, error-free semantics, design-it-twice, high-signal comments, and Red Flag diff audits | John K. Ousterhout — *A Philosophy of Software Design (2nd ed.)* |
| [`sql-performance`](skills/sql-performance/SKILL.md) | SQLite/D1, PostgreSQL, MySQL, and columnar OLAP indexing, predicates, joins, keyset pagination, storage engines (B-tree/LSM/columnar), specialized indexes, and `EXPLAIN` plan verification | Markus Winand — *SQL Performance Explained*; Martin Kleppmann & Chris Riccomini — *Designing Data-Intensive Applications (2nd ed.)* |
| [`app-performance`](skills/app-performance/SKILL.md) | Application-layer scaling: `O(1)`/`O(N)` vs. `O(N²)` cliffs, read/write amplification, narrow projections, chunked batching, tail-latency amplification, hot-key skew, TS/Rust runtimes, and CPU/cache-line/contention efficiency | Martin Kleppmann & Chris Riccomini — *Designing Data-Intensive Applications (2nd ed.)*; Fedor G. Pikus — *The Art of Writing Efficient Programs* |
| [`production-resilience`](skills/production-resilience/SKILL.md) | Stability antipatterns, unbounded result sets, timeouts, circuit breakers, bulkheads, backpressure, load shedding, steady state, and TS/Rust async/pool resilience | Michael T. Nygard — *Release It! (2nd ed.)* |
| [`transactions-and-consistency`](skills/transactions-and-consistency/SKILL.md) | Isolation levels, MVCC anomalies, lost updates, write skew, phantoms, OCC fences, idempotency keys, monotonic vs. wall clocks, leases/fencing tokens, and replica-safe reads | Martin Kleppmann & Chris Riccomini — *Designing Data-Intensive Applications (2nd ed.)* |
| [`event-driven-and-streaming`](skills/event-driven-and-streaming/SKILL.md) | Queues vs. partitioned logs, transactional outbox, log-based CDC, at-least-once idempotent consumers, poison pills & DLQs, event-time watermarks/windows, Protobuf/Avro schema evolution, and immutable batch pipelines | Martin Kleppmann & Chris Riccomini — *Designing Data-Intensive Applications (2nd ed.)* |
| [`api-security`](skills/api-security/SKILL.md) | Fail-closed API design, 5-layer filter pipeline, STRIDE, input/SSRF/CORS hardening, Argon2id/cookies/CSRF, JWT/PASETO/OAuth2/OIDC, BOLA/IDOR data-layer checks, RBAC/ABAC/capabilities, and service mTLS | Neil Madden — *API Security in Action* |
| [`observability-instrumentation`](skills/observability-instrumentation/SKILL.md) | OpenTelemetry auto-instrumentation first + active-span enrichment, wide structured events, metric cardinality & exemplars, async Span Links, Collector pipelines/tail sampling, and event-based SLO burn alerts | Charity Majors, Liz Fong-Jones & George Miranda — *Observability Engineering*; Ted Young & Austin Parker — *Learning OpenTelemetry* |
| [`effective-testing`](skills/effective-testing/SKILL.md) | Four Pillars & CAP trade-off, Classical vs. London isolation, observable behavior, Output > State > Communication styles, managed vs. unmanaged dependency boundaries, Humble Object, and clean DB integration tests | Vladimir Khorikov — *Unit Testing Principles, Practices, and Patterns* |
| [`debugging-discipline`](skills/debugging-discipline/SKILL.md) | Systematic 9-rule debugging: check the plug, deterministic reproducers, direct observation before theorizing, divide-and-conquer / `git bisect`, one change at a time, audit trails, and causal fix verification | David J. Agans — *Debugging: The 9 Indispensable Rules* |

## Planned Additions

- `performance-profiling` — 5-resource wall-clock accounting, On-CPU vs. Off-CPU, tail latency, and unprivileged profiling playbooks *(pending retry/completion of Gregg & Sites)*
