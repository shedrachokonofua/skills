---
name: production-resilience
description: >-
  Design and review backend services, external integrations, HTTP clients, connection pools, queues, retries, timeouts, and async runtimes to survive partial failures and hostile production traffic. Use when adding external API/DB calls, retry/timeout policies, pools, caches, health checks, or reviewing code for unbounded result sets, blocked event loops, and cascading failures.
---

# Production Resilience

Design and review backend systems for hostile production reality, not `N = 2` happy paths. Faults are inevitable; stability comes from **containing cracks** (isolation, timeouts, circuit breakers, bulkheads, backpressure, load shedding) and **bounding resource exposure** (result sets, pools, queues, disk/memory steady state) before one slow dependency takes down the fleet.

Grounded in Michael T. Nygard's *Release It! (2nd ed.)* and modern async runtimes (TypeScript/Workers/Node/Bun, Rust/Tokio).

---

## 1. Pre-Flight Scale & Failure Budget

Before writing an endpoint, worker, batch/sync job, or external client, compute its worst-case cost at **realistic max `N`**. Never design for `N = 2`. Nygard's rule: the only sensible counts are **0, 1, and lots** — production entities follow **power-law distributions**, so your largest tenant or busiest user will have 100×–10,000× the average row or edge count.

| Dimension | Calculate at Realistic Max `N` | Hard Guardrail Required |
| --- | --- | --- |
| **DB / index queries** | Query count (`O(1)` vs `O(N)`) + max rows scanned/returned | Caller-enforced `LIMIT` + keyset cursor; zero queries inside loops |
| **Object-store / KV I/O** | Read/write count + total bytes hydrated (`N × blob_bytes`) | Narrow read projections / metadata index; stream large payloads |
| **Outbound HTTP / RPC** | Fan-out calls + composed p99 tail latency (`Σ tail_i` vs SLA) | Connect + read + total deadline; bounded concurrency; circuit breaker |
| **Memory & payload size** | Peak heap (`in_flight × item_bytes`) + serialized response bytes | Hard page/body ceilings; bounded caches (max entries/bytes + TTL/LRU) |
| **Queues & pools** | Max in-flight tasks, queue depth, pool size, listen backlog | Bounded channels/semaphores; pool `acquire_timeout`; fail fast when full |
| **Failure containment** | What if dep X hangs 10 min, returns 5M rows, or resets idle TCP? | Bulkhead critical pools; degrade or async-queue lower-SLA dependencies |

### Worked Budget Check (`N = 10,000` records, `40 KB` payload each, `128 MB` worker)
- **Bad (`LIST` + hydrate all blobs to render list)**: `10,000` object `GET`s + `400 MB` RAM buffered → OOMs isolate, blows timeout, triggers downstream throttling.
- **Good (indexed projection + cursor pagination)**: `1` indexed query (`LIMIT 50`) × `200 B` projected row = `10 KB` RAM, `< 5 ms` p99; full blob streamed only on `GET /items/:id`.

### Two Composition Laws
- **Safety is not composable (tail-latency collisions)**: two sequential remote calls each averaging 20 ms with p99.9 = 30 ms both fit a 50 ms budget individually, yet their sequential composition regularly blows 50 ms. Parallelize independent calls (`Promise.all` / `tokio::try_join!`) and budget for p99, never mean.
- **Availability multiplies (SLA Inversion)**: synchronous mandatory dependencies multiply: `0.999 × 0.999 × 0.99 = 0.988`. Never put a lower-SLA, rate-limited, or un-bulkheaded service on a critical synchronous path.

**Stop and redesign** whenever any path scales `O(N²)` in CPU/I/O, hydrates `N` full blobs to render a list or 1 item, or lets one hung dependency pin all request workers.

---

## 2. The Golden Anti-Cheat Rule

> **NEVER raise a route, HTTP client, pool, worker, or test timeout to make slow code pass.**

Bumping timeouts hides amplification, pins sockets and pool slots longer, turns local latency into **Slow Responses → Cascading Failures**, and collapses throughput under real concurrency. When a timeout fires:

1. **Count the work**: measure query count, rows scanned, object reads, bytes serialized, loop iterations, and retries at realistic `N`.
2. **Check runtime stalls**: inspect for JS event-loop blocking, Tokio worker starvation, locks held across `.await`, or queue/pool wait inflating residence time (`residence = queue_wait + handler_time`).
3. **Inspect the dependency**: if an external system is genuinely slow or lower-SLA, isolate it (circuit breaker, cached fallback, or durable async queue returning `202 Accepted`) rather than waiting longer.
4. **Fix the amplification** until p95/p99 sits cleanly inside the SLA budget. Only raise a timeout when an external physical or SLA contract genuinely changed — and document the measured baseline and pool-capacity impact.

---

## 3. 6-Point Diff Review Hunt List (10×+ Cliffs Only)

When auditing code or large diffs, hunt **strictly for 10×+ scaling and stability cliffs**.

- **Ban micro-optimization nitpicks**: ignore tiny allocations, stylistic swaps, or shaving microseconds off non-hot paths (e.g., mapping a 10-item config array).
- **Require concrete scaling math**: every review finding MUST follow this format:
  > `[file:line]` **Cliff**: `<category>` — At `N = <realistic count>` × `<unit cost>`, this causes `<concrete I/O, RAM, or latency blowup>` → `<failure mode>`. **Fix**: `<minimal structural fix>`.

### The 6 Cliffs

1. **Unbounded Result Sets & Read Amplification**
   - *Look for*: SQL/ORM queries lacking caller-enforced `LIMIT` + cursor; ORM relation traversals (`user.orders`, audit logs) that grow forever; `LIST` + hydrating `N` full blobs to render summaries or pick 1 item; uncapped external body reads (`await res.text()` / `res.bytes()`).
   - *Fix*: push `LIMIT` + keyset pagination and narrow column projections down to storage; stream blobs on detail routes only.

2. **N+1 Fan-Out & Quadratic (`O(N²)`) Loops**
   - *Look for*: DB/KV/HTTP calls inside `for` loops; unbounded `Promise.all(items.map(...))` or `join_all`; reloading, mutating, and re-encoding an entire JSON/manifest blob inside a loop; nested `.find()`/`.some()`/`iter().find()` scans.
   - *Fix*: chunked batch queries (`WHERE id = ANY($1)`, 100–500/batch); bounded concurrency (`mapBounded` / `buffer_unordered(K)`); load once and flush once; pre-index with `Map`/`Set`/`HashMap`.

3. **Unprotected Integration Points & Missing Timeouts**
   - *Look for*: HTTP/DB/pool/mutex calls with infinite or multi-minute defaults; sequential RPC chains blowing deadline budgets; synchronous calls to lower-SLA dependencies (**SLA Inversion**); blind/immediate retries lacking idempotency, full jitter, `Retry-After`, or retry budgets.
   - *Fix*: explicit connect + read + total deadline propagated downstream; process-local circuit breaker; async queue/fallback for lower-SLA deps; idempotent jittered retry only.

4. **Blocked Threads, Event-Loop Starvation & Coarse Locks**
   - *Look for*: `*Sync` FS/crypto/zlib, catastrophic regex, or multi-MB JSON on JS event loop; blocking syscalls/CPU inside Tokio `async fn`; holding `std::sync::Mutex` or a global `tokio::sync::Mutex` across `.await`/I/O; single-threaded cache population wrapping remote calls.
   - *Fix*: async APIs or worker offload; semaphore-capped `tokio::task::spawn_blocking`; microsecond sync state locks dropped *before* `.await`; per-key singleflight coalescing.

5. **Unbounded Queues, Leaks & Steady-State Violations**
   - *Look for*: `mpsc::unbounded_channel` or growing arrays; in-memory caches/sessions without max entries/bytes + TTL/LRU; resource leaks on exception paths (DB connections, unconsumed `fetch` bodies in Node/Workers); per-request HTTP clients exhausting ephemeral ports/`TIME_WAIT`; LIFO pools behind firewalls silently dropping idle TCP sockets.
   - *Fix*: bounded channels/caches; RAII/`try...finally` cleanup + `res.body?.cancel()`; one shared pooled client per dep with `pool_idle_timeout < LB idle` + TCP keep-alive.

6. **Overload Amplification & Missing Containment**
   - *Look for*: shared pools with no bulkheads (analytics or noisy tenant starving core traffic); queuing indefinitely instead of failing fast (`429`/`503` + `Retry-After`); returning `500` for bad user input (tripping upstream circuit breakers); synchronized cron/cache-flush/restart **dogpiles**; `/livez` probing external DBs (fleet-wide restart loops on DB blips).
   - *Fix*: dedicated bulkhead pools; self-aware load shedding at edge; strict `4xx` vs `5xx` error separation; jittered schedules & staggered wave restarts; local `/livez` + deep `/readyz`.

---

## 4. Non-Negotiable Production Contracts

Apply patterns purposefully — Nygard's warning: *"Count of patterns applied is never a good quality metric."* Enforce these baseline contracts at every I/O boundary:

- **Timeouts & Deadlines**: set separate connect + read/idle + total deadline; propagate `AbortSignal` / `tokio::time::timeout_at(deadline, ...)`; always bound pool `acquire_timeout` and lock/semaphore waits.
- **Circuit Breakers**: scope **process-local** (never share breaker state over a network); measure **fault density** (sliding window / leaky bucket, not raw count); **drop lock before remote I/O**; trip only on system failures (`5xx`/timeouts), NEVER on `4xx` caller errors; align fallback behavior with product.
- **Retries**: only **idempotent** (`GET`/`HEAD`/`PUT`/`DELETE`, or `POST` with `Idempotency-Key`) + **transient** (`429`/`502`/`503`/`504`, or single retry on stale keep-alive `ECONNRESET`); exponential backoff + **full jitter**; honor `Retry-After` (fail fast if it exceeds remaining deadline); cap inline attempts (≤2–3), enforce a client retry budget, and skip retries when the breaker is Open.
- **Backpressure vs Load Shedding**: use **backpressure** (bounded channels/semaphores) *inside* system boundaries; use **load shedding** (`503`/`429`) or async decoupling (`202`) *at the edge*. Keep listen queues short (`≈ ((max_wait / mean_proc) + 1) × workers × 1.5`).
- **Health Checks, Telemetry & Steady State**: `/livez` checks local process/loop only; `/readyz` checks warm-up, pool contention, and mandatory breakers (`503` when overloaded/draining). Alert on **in-flight saturation, queue wait, timeout rate, and breaker transitions** — never mean latency or CPU% alone (hung workers show low CPU and disappear from completed-request averages). Every accumulating bucket (cache, log, session, DB table) ships with automated eviction/purging before launch.
- **Automation & Rollout Safety**: roll out and restart in staggered waves to avoid cold-cache dogpiles; bound graceful drain durations; wrap autoscalers/automation in **governors** (cooldown hysteresis, cost caps, human confirmation before dropping >50% capacity; if >80% of nodes suddenly look down, suspect the observer).

---

## 5. Runtime Guardrails (TypeScript vs Rust)

### TypeScript (Workers / Node.js / Bun)
- Never block the single-threaded event loop > ~5–10 ms (no `fs.*Sync`, sync crypto/zlib, huge sync `JSON.parse`, or backtracking regexes on hot paths).
- Always wire `AbortSignal.any([req.signal, AbortSignal.timeout(ms)])` on outbound `fetch` and DB queries.
- Always drain or call `await res.body?.cancel()` on unused/error `fetch` responses so Node/Undici and Workers release pooled sockets.
- Reuse a single `undici.Agent`/`Pool` per dependency with `keepAliveTimeout` strictly shorter than upstream LB/NAT idle timeout.

### Rust (Tokio)
- Keep work between `.await` points under ~10–100 µs; offload sync FS, compression, hashing, SQLite, or heavy serde to semaphore-capped `tokio::task::spawn_blocking` (or a dedicated `rayon` pool).
- Split microsecond state locks (`std::sync::Mutex` / `parking_lot::Mutex` — drop guard **before** `.await`) from I/O; never wrap remote calls in a global `tokio::sync::Mutex`.
- Construct one shared `reqwest::Client` per dependency with `.connect_timeout()`, `.timeout()`, `.pool_idle_timeout()` (< LB idle), and `.tcp_keepalive()`.
- Bound every channel (`mpsc::channel(cap)`) and background task (`Arc<Semaphore>` / `JoinSet`); never fire-and-forget unbounded `tokio::spawn` from request handlers.

---

## 6. Antipattern → Fix Cheat Sheet

| Antipattern / Cliff | TypeScript (Workers / Node / Bun) Fix | Rust (Tokio) Fix |
| --- | --- | --- |
| **Unbounded query / list** | Clamp `Math.min(req.limit ?? 50, 200)` + keyset cursor; narrow `SELECT` | Clamp `limit.min(200)` + cursor; narrow DTO struct, never `SELECT *` |
| **Hydrating `N` blobs** | Query metadata index; stream single blob via `ReadableStream` | Query metadata index; stream via `ByteStream`/`AsyncRead` |
| **N+1 / unbounded fan-out** | Batch `WHERE id = ANY($1)` (chunks 100–500) or `mapBounded(items, 8)` | Batch SQL `ANY($1)` or `stream::iter(ids).map(f).buffer_unordered(8)` |
| **`O(N²)` reload / scan** | Index with `new Map(...)`/`Set`; mutate in memory and flush once | Pre-index `HashMap`/`HashSet`; batch mutations and write once |
| **Missing timeout** | `AbortSignal.any([req.signal, AbortSignal.timeout(ms)])`; cancel unused body | `tokio::time::timeout_at(deadline, fut)` + `.connect_timeout()` / `.timeout()` |
| **Event-loop / worker block** | Async FS/crypto/zlib or `worker_threads`; stream multi-MB JSON | Semaphore-capped `tokio::task::spawn_blocking` or dedicated `rayon` pool |
| **Lock held across I/O** | Never chain unrelated I/O behind one lock; per-key inflight `Map` | `std::sync::Mutex` for µs state (drop before `.await`); shard/actor for I/O |
| **Unbounded queue / cache** | Concurrency semaphore + `503` shed; bounded LRU (`max`, `maxSize`, `ttl`) | `mpsc::channel(cap)` + `try_send`/`send_timeout`; bounded `moka`/`lru` cache |
| **Retry / keep-alive reset** | Shared `undici.Agent` (`keepAliveTimeout < LB idle`); retry idempotent + stale reset once w/ full jitter | Shared `reqwest::Client` (`pool_idle_timeout < LB idle`); retry idempotent + stale reset once w/ jitter |
| **Cascading / SLA inversion** | Process-local circuit breaker + bulkhead pool; fallback or `202` queue | Process-local breaker (check→unlock→call→record); dedicated `Pool` per tier |

---

## 7. Execution Workflows

### Building New Backend Paths
1. **Budget**: fill out Section 1 at realistic max `N` (DB, blobs, HTTP, bytes, concurrency, failure modes).
2. **Bound**: push `LIMIT`, payload caps, queue bounds, cache limits, and timeouts down to the source.
3. **Contain**: isolate pools with bulkheads, add process-local circuit breakers, and separate `4xx` domain vs `5xx` system errors.
4. **Verify**: test against skewed data and malicious network conditions, never just `N = 2` happy-path mocks:
   - **Power-law volume test**: seed one outlier tenant/account with 100×–1,000× normal rows and verify constant memory + sub-SLA p99.
   - **Fault-injection harness**: run against a local server that accepts sockets and hangs, trickles 1 byte/sec, returns `503`/`429` + `Retry-After`, sends malformed HTML/JSON, and closes idle keep-alive sockets (`ECONNRESET`).
   - **Soak / longevity check**: verify heap, open FDs, pool active counts, and disk/log sizes stay flat under sustained load.

### Reviewing Large Diffs
1. **Locate boundaries**: scan every DB/KV/object-store query, HTTP client, loop, lock, queue, cache, and timeout/retry edit.
2. **Hunt 10×+ cliffs**: run the 6-Point Hunt List; suppress micro-optimization nitpicks.
3. **Prove with math**: plug realistic `N` into each suspect path and compute query, byte, RAM, or latency amplification.
4. **Prescribe cleanly**: report exact cliff, realistic-`N` math, failure mode, and minimal structural fix (never a timeout bump).

#### Skip vs Must-Flag Calibration
- **Skip**: extra array copy on a 20-element config list, minor allocation outside hot loops, `for` vs `.reduce()` style preferences, caching something already `< 1 ms`.
- **Must Flag**: missing `LIMIT` on growing tables, `for ... await` DB/HTTP calls, unbounded `Promise.all` / `join_all`, hydrating `N` full blobs for a list, nested `.find()` on large arrays, missing HTTP/pool timeouts, sync FS/CPU on event loop / Tokio worker, mutex held across `.await`, unbounded caches/channels, or bumping timeouts to mask slowness.

---

## 8. Deep References

| When You Need... | Read Reference |
| --- | --- |
| Nygard's 10 production failure modes, root mechanisms, and code traps | [`references/stability-antipatterns.md`](references/stability-antipatterns.md) |
| Circuit breaker state machines, bulkheads, backpressure, load shedding, steady state, retries | [`references/stability-patterns.md`](references/stability-patterns.md) |
| TypeScript & Rust runtime idioms, realistic-`N` math, `spawn_blocking`, lock splitting, keep-alive resets | [`references/runtime-resilience-idioms.md`](references/runtime-resilience-idioms.md) |
