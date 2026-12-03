# Agent Skills

Reusable, book-grounded engineering [Agent Skills](https://agentskills.io) served via [Meridian](https://gitlab.home.shdr.ch/so/meridian).

Canonical repository: `https://gitlab.home.shdr.ch/so/skills` (mirrored to `https://github.com/shedrachokonofua/skills`).

## Skills

| Skill | Focus | Grounded In |
| --- | --- | --- |
| [`sql-performance`](skills/sql-performance/SKILL.md) | SQLite/D1, PostgreSQL, and MySQL indexing, predicates, joins, keyset pagination, write costs, and `EXPLAIN` plan verification | Markus Winand — *SQL Performance Explained* |
| [`production-resilience`](skills/production-resilience/SKILL.md) | Stability antipatterns, unbounded result sets, timeouts, circuit breakers, bulkheads, backpressure, steady state, and TS/Rust async/pool resilience | Michael T. Nygard — *Release It! (2nd ed.)* |

## Planned Additions

- `app-performance` — data-access & algorithmic scaling (`O(1)`/`O(N)` projections, batching, read/write amplification, fan-out tail latency)
- `transactions-and-consistency` — isolation levels, OCC fences, lost updates, write skew, leases/fencing tokens, idempotency, transactional outbox
- `event-driven-and-streaming` — queues/streams, at-least-once idempotent consumers, CDC, derived views, event-time windows, replays & DLQs
- `performance-profiling` — 5-resource wall-clock accounting, On-CPU vs Off-CPU, tail latency, and unprivileged profiling playbooks
