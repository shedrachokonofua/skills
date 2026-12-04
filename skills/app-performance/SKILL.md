---
name: app-performance
description: >-
  Design and optimize application read/write paths, batch jobs, storage boundaries, caching, and async runtimes so work stays O(1)/O(N) at realistic scale. Use when building list/batch/sync endpoints, object-store + DB workflows, fan-out handlers, or reviewing code for N+1 I/O, aggregate reload amplification, O(N^2) loops, and tail-latency cliffs.
---

# Application Performance

Keep application request paths, batch jobs, storage boundaries, and async runtimes **`O(1)` or chunked `O(N)` at realistic production `N`**. Ground every design in measured load parameters and explicit I/O budgets rather than toy-scale assumptions.

> **Scope boundary:** SQL index design, query predicates, joins, pagination, and `EXPLAIN` plans belong to `sql-performance`. Timeouts, circuit breakers, bulkheads, retry backoff, and connection-pool exhaustion belong to `production-resilience`. This skill owns algorithmic and data-access scaling in application code.

---

## 1. Pre-Flight Complexity & Subrequest Budget

Never design or test for `N = 2`. Before writing or reviewing any list, batch, sync, or fan-out operation, quantify its **load parameters** (DDIA Ch. 2):

- **Traffic & mix:** peak `req/s`, read:write ratio, expected cache hit rate.
- **Cardinality & skew:** typical `N`, realistic **max `N`** (largest whale tenant/account), and fan-out distribution (`p50` vs. `p99` vs. extreme outlier).
- **Payload size:** bytes per item and total aggregate/blob size.

Complete this budget at **realistic max `N`** before coding:

```text
Workload: <endpoint / batch job>   Realistic max N: <e.g. 10,000>   Chunk B: <e.g. 100>   Concurrency K: <e.g. 4>
- DB round-trips:       <formula & exact count at max N>   (interactive target: O(1), <= 5)
- Object-store GET/PUT: <formula & exact count at max N>   (list/summary target: 0; detail: <= 1)
- Outbound HTTP calls:  <formula & exact count at max N>   (interactive target: k <= 3; stay far under edge cap)
- Bytes read / written: <formula & exact MB at max N>      (must be O(response) or O(delta), never O(N * blob_size))
- Peak heap & CPU:      <O(1) / O(B) streaming vs O(N)>    (zero O(N^2) scans or multi-MB event-loop blocks)
```

| Budget dimension | Interactive request target | Batch / sync job target | Hard red flag |
|---|---|---|---|
| DB round-trips | `O(1)` (1–5 queries) | `O(N / B)` batched queries | `O(N)` queries per request (N+1) |
| Object-store GET/PUTs | `0` on list/summary; `1` on detail | `O(N / B)` or single stream | `N` blob GETs to render a list; `O(N^2)` rewrites |
| Outbound HTTP fan-out `k` | `k <= 3` (no serial chains) | Bounded concurrency `K` | Unbounded `Promise.all(N)` or all-shard scatter |
| Bytes read / rewritten | Proportional to response size | `O(total_delta_bytes)` | Reloading/rewriting full aggregate per small edit |
| In-memory CPU / heap | `O(N)` time, bounded heap | `O(N)` time, `O(B)` stream heap | Nested `.find()`/`.some()` (`O(N^2)`), full buffering |

**Pragmatic scaling rule (DDIA Ch. 2, Ch. 7):** Expect to rethink architecture roughly every **`10x` load increase**; do not over-engineer more than one order of magnitude ahead. Keep a single-node architecture while data volume and write throughput fit comfortably.

---

## 2. Fan-Out, Tail-Latency Amplification & Read/Write Trade-Offs

### Tail-Latency Amplification & Queueing (DDIA Ch. 2)

An end-user request issuing `k` parallel backend calls waits for the **slowest** call. Even when each call is slow only `p = 1%` of the time (`p99`), composite slowness grows as `1 - (1 - p)^k`:

| Parallel fan-out `k` | `P(slow)` at `p = 1%` (`p99`) | `P(slow)` at `p = 5%` (`p95`) | Operational reality |
|---:|---:|---:|---|
| `1` | `1.0%` | `5.0%` | Baseline single-hop tail |
| `10` | `9.6%` | `40.1%` | ~1 in 10 requests hits backend `p99` |
| `50` | `39.5%` | `92.3%` | Tail latency becomes the common case |
| `100` | `63.4%` | `99.4%` | Most requests stall on the slowest shard/call |

- **Queueing & head-of-line blocking:** As utilization nears capacity, queueing spikes nonlinearly; a handful of slow requests stall fast ones queued behind limited cores/event-loop slots. Always measure **client-side** response time (which includes queueing, unlike server timers).
- **Percentiles & whales:** Track `p50`, `p95`, `p99`, and `p99.9` (DDIA Ch. 2 notes Amazon targeted `p99.9` because the slowest accounts hold the most history and are often the highest-value customers; `p99.99` usually hits diminishing returns). **Never average percentiles** across hosts or time windows — merge raw histograms.
- **Shrink `k` algorithmically:** Batch keys per shard/service, coalesce duplicate request-scoped lookups, precompute derived views, and avoid cross-shard scatter-gather.

### Fan-Out-on-Read vs. Fan-Out-on-Write vs. Hybrid (DDIA Ch. 2, Ch. 13)

Derived datasets sit where eager **write-path** precomputation meets lazy **read-path** work:

| Workload pattern | Strategy | Trade-off & DDIA benchmark |
|---|---|---|
| Write-heavy or tiny bounded fan-out (`k <= 5`) | **Fan-out-on-read** (lazy query/merge) | `O(1)` write, `O(k)` read; avoids maintaining unused views |
| Read-heavy (`>= 10:1`) with modest fan-out | **Fan-out-on-write** (eager materialized view) | DDIA Ch. 2 timeline (200 avg follows): **~1.16M writes/s** vs. **400M read lookups/s**; unlocks `O(1)` reads and server-push |
| Read-heavy + **power-law skew** (celebrities/whales) | **Hybrid** (materialize normal; merge whales on read) | Avoids million-write spikes for whale producers while keeping reads bounded; drop/sample writes *only* for heavy readers who cannot consume all items, never for high-fan-out producers |

---

## 3. Banned Scaling Antipatterns -> Exact Fixes

| Banned antipattern | Failure mode at scale | Required fix |
|---|---|---|
| **Hydrating `N` blobs/documents to render a list or summary** | `O(N)` object-store GETs + megabytes parsed for a few fields; explodes `p99` and subrequest caps | Separate the write aggregate from a **narrow read projection / metadata index** (CQRS, DDIA Ch. 3). Query the narrow projection for lists; fetch the full blob only on single-item open. |
| **Reloading & re-encoding an entire aggregate inside a per-item loop** | `O(N^2)` bytes read, parsed, serialized, and rewritten (write amplification, DDIA Ch. 3–4) | Load the aggregate **once**, apply all mutations in memory, and write once — or carry `{ state, etag }` forward across an OCC loop and reload **only on conflict**. For unbounded growth, append immutable deltas/events. |
| **Nested `.find()` / `.some()` / `.includes()`, `Array.shift()` queues, or spread-cloning in `reduce`** | `O(N^2)` / `O(N^3)` CPU & GC thrash; freezes workers once `N >= 5,000` | Pre-index once into `Map`/`Set` (TS) or `HashMap`/`HashSet` (Rust) for `O(1)` lookups. Mutate a local array/Vec or use an index cursor/`VecDeque` instead of `[...acc, x]` or `shift()`. |
| **Serial `await` loop OR unbounded `Promise.all(items.map(...))`** | Serial: `O(N * RTT)` latency cliff. Unbounded: saturates queues, OOMs, trips edge subrequest ceilings | Group by shard/key, slice into chunks of size `B`, and execute with **bounded concurrency `K`** (`mapBounded` in TS; `stream::iter(...).buffer_unordered(K)` in Rust). |
| **Scatter-gather across all shards / local secondary indexes** | Every shard handles every query -> **zero QPS scaling** as shards grow + `S`-way tail amplification (DDIA Ch. 7) | Include the partition key on hot paths, project display columns into a global index / derived read table, or keep single-node until write limits genuinely require sharding. |
| **Blocking JS event loops or Tokio worker threads** | Head-of-line blocking stalls all concurrent requests sharing that isolate/core | Ban sync FS/compression/crypto and multi-MB `JSON.parse`/`stringify` on request paths; stream payloads, yield/offload CPU work (`worker_threads`, `tokio::task::spawn_blocking`, `rayon`), and never hold locks across `.await`. |

### Canonical Fix Patterns

**A. OCC carry-forward (zero happy-path reload; reload only on conflict):**

```ts
let { state, etag } = await store.loadAggregate(id);
for (const chunk of chunkArray(items, 100)) {
  while (true) {
    const next = chunk.reduce(applyItem, state);
    const res = await store.trySave(id, next, { ifMatch: etag });
    if (res.ok) { state = next; etag = res.newEtag; break; }
    if (res.reason !== "conflict") throw res.error;
    ({ state, etag } = await store.loadAggregate(id)); // reload ONLY on conflict
  }
}
```

**B. Pre-index once (`O(N + M)`) + shard-grouped chunked bounded concurrency:**

```ts
const refById = new Map(refs.map((r) => [r.id, r]));          // O(M) once
const enriched = items.map((i) => ({ ...i, ref: refById.get(i.refId) }));
const chunks = groupByPartitionThenChunk(enriched, 100);      // 1 shard per chunk
await mapBounded(chunks, 4, (chunk) => repo.upsertBatch(chunk));
```

**C. Tokio cooperative async (bounded fan-out, offload CPU, microsecond lock):**

```rust
let snapshot = { state.lock().unwrap().clone_small_config() }; // drop guard before .await
let decoded = tokio::task::spawn_blocking(move || decode_heavy(&raw)).await??;
stream::iter(decoded.chunks(100).map(|c| c.to_vec()))
    .map(|chunk| push_chunk(client.clone(), snapshot.clone(), chunk))
    .buffer_unordered(4)
    .try_collect::<Vec<_>>()
    .await?;
```

---

## 4. Storage Boundaries, Skew & Runtime Rules

- **Object-store + metadata index (DDIA Ch. 3, Ch. 7):** Never `LIST` + `N` `GET`s to filter, sort, or render summaries. Write immutable, versioned object keys first, then atomically commit the narrow metadata/projection row (or derive projections deterministically from a transactional outbox / CDC log — never naive dual writes). Prefer **Incremental View Maintenance (`O(delta)`)** over full-table view refreshes (DDIA Ch. 12). Keep projections reproducible and free of external side effects.
- **Skew & hot keys (DDIA Ch. 7):** Consistent hashing distributes *keys*, **not load** (request-rate skew and data-volume skew still saturate one shard).
  - *Read-hot keys:* Protect with read replicas or a bounded-size L1 in-process micro-cache + single-flight miss coalescing (never mask `O(N^2)` code behind a cache).
  - *Write-hot keys:* Isolate onto a dedicated range shard/cell, or salt **only tracked hot keys** (`key#00..99`) to split writes — remembering salting forces `M`-way read scatter-gather and never reduces per-shard read load.
- **Async runtime ceilings:**
  - *TypeScript (Workers / Node / Bun):* Budget interactive requests for `<= 10–25` subrequests (well below edge caps of `50–1,000`), keep sync event-loop turns `< 5–10 ms`, and stream multi-MB bodies (`O(chunk)` heap).
  - *Rust (Tokio):* Keep poll intervals between `.await` points `< 10–100 us`, offload blocking I/O and heavy serde/compression/hashing to `spawn_blocking` (or a dedicated `rayon` pool for CPU compute), and keep `std::sync::Mutex` guards to microseconds dropped before `.await`.
- **CPU, memory & multicore hot paths (Pikus — profiled bottlenecks only, never before fixing `O(N^2)` / N+1 I/O):**
  - Profile optimized builds with symbols and prevent dead-code elimination (`black_box`/`DoNotOptimize`) when benchmarking; respect Amdahl's Law.
  - Favor 64-byte cache-line locality (contiguous `Vec`/slices, flat hash maps, SoA/hot-cold splitting) and thread-owned buffer reuse over pointer chasing and inner-loop heap churn.
  - Pad per-thread mutable state to cache lines (no false sharing), shard thread-local accumulators before merging once, and tune branches only when `branch-misses` > 0.1%.

---

## 5. Scale Verification Gate

Before merging any list, batch, sync, storage, or fan-out change, pass all four gates:

1. **Test at realistic `N` with skew:** Seed realistic production `max N` plus a whale entity (e.g., `N = 1,000–10,000` items with realistic blob sizes), never `N = 2`.
2. **Assert hard resource counters:** Wrap DB, object-store, and HTTP clients in test counters and assert exact ceilings for query count, blob GET/PUT count, outbound subrequests, and bytes read/written.
3. **Verify scaling slope (`N = 10` vs. `N = 1,000`):** Confirm `O(1)` request paths have flat call counts (`calls(1000) === calls(10)`) and `O(N)` batch paths scale linearly with constant peak heap (`<= ceil(N / B) + c`).
4. **Never bump timeouts to hide slow code:** A timeout hit at realistic `N` is an algorithmic or amplification bug. Fix the N+1 I/O, aggregate reload loop, scatter-gather, or blocking slice — never raise the timeout to paper over it.

```ts
// Minimum scale gate assertion pattern (run against a skewed whale fixture)
const small = await measureIo(() => listItems(ctx, { tenantId: whaleId, n: 10 }));
const large = await measureIo(() => listItems(ctx, { tenantId: whaleId, n: 1_000 }));
expect(large.blobGets).toBe(0);                     // narrow projection, no blob hydration
expect(large.dbQueries).toBe(small.dbQueries);      // O(1) slope from N=10 -> N=1,000
expect(large.outboundCalls).toBeLessThanOrEqual(5); // well below platform subrequest cap
expect(large.bytesRead).toBeLessThan(128 * 1024);   // proportional to page size, not total N
expect(large.p99Ms).toBeLessThan(200);              // client-side histogram p99, never mean
```

---

## References

Load only the reference file relevant to the current design or bottleneck:

- [references/amplification-and-projections.md](references/amplification-and-projections.md) — Read/write/space amplification math, DDIA storage locality, CQRS narrow projections & IVM, TypeScript OCC carry-forward patterns, object-store + metadata index commit protocol, and streaming vs. buffering.
- [references/fanout-skew-and-tail-latency.md](references/fanout-skew-and-tail-latency.md) — Queueing & head-of-line blocking, percentile & histogram aggregation, full tail-latency amplification table, fan-out-on-read vs. fan-out-on-write hybrid implementation, sharding & hot-key salting trade-offs, local vs. global secondary-index scatter-gather traps, and caching patterns.
- [references/batching-concurrency-and-runtimes.md](references/batching-concurrency-and-runtimes.md) — Chunk sizing, drop-in `mapBounded` (TS) & `buffer_unordered` (Rust), hidden `O(N^2)` in-memory fixes, Workers/Node/Bun & Tokio runtime budgets, and realistic-`N` scale budget test harnesses.
- [references/cpu-memory-and-concurrency-efficiency.md](references/cpu-memory-and-concurrency-efficiency.md) — Hardware mechanical sympathy for profiled hot paths: honest microbenchmarking & Amdahl's Law, 64-byte cache-line & SoA layouts, allocator reuse, branch prediction, false sharing, and sharded contention reduction.
