# Stability Antipatterns

Distilled from Michael T. Nygard's *Release It! (2nd ed.)* (Part I & II) and translated into concrete code-level traps and fixes for modern HTTP services, databases, object stores, TypeScript, and Rust.

> **Core mental model**: A **fault** (incorrect internal state or external anomaly) becomes an **error** (visibly wrong behavior) which becomes a **failure** (unresponsive system). Failures in coupled layers are **not independent events** — a slowdown in one layer directly raises the failure probability of every caller above it. Design cynically: ask *"How can dependency X hurt me?"*

---

## 1. Unbounded Result Sets

### Mechanism
A caller queries a database, object store, or API without specifying an upper bound, allowing the producer to dictate response size. It is a **failure of handshaking**.
- **Power-law trap**: QA datasets look like bell curves; production relationships follow **power-law distributions**. An entity with 1,000×–1,000,000× the average child count is guaranteed to exist — meaning unbounded traversals punish your most active, highest-value users with crashes and OOMs.
- **Zero, One, or Lots**: Unless a query selects at most 1 row by unique key, assume it can return millions.

### Code-Level Traps
- `SELECT * FROM events WHERE account_id = $1` with no `LIMIT`.
- ORM association traversal (`user.orders`, `org.auditLogs`) loading every child row eagerly or lazily.
- Querying all rows from the DB and `break`ing in app code after 50 items (protects app RAM partially, still burns DB I/O and network bandwidth).
- Public/internal list endpoints trusting client-supplied `limit` without a server-side ceiling (`limit=9999999`).
- Storing paginated search results inside server-side session memory.

### Concrete Fix
- **Push limits down to the storage/API contract**: require explicit `LIMIT` + keyset pagination (`WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT $3`) and clamp `limit = Math.min(requested ?? 50, MAX_PAGE_SIZE)`.
- **Bound object-store listings & streams**: pass `maxKeys`/`limit` and cap response body bytes while reading external HTTP streams (never blindly `await res.text()` / `res.bytes()` on untrusted responses).
- **Test with skewed volumes**: seed at least one outlier entity with 100×–1,000× normal cardinality.

---

## 2. Blocked Threads / Event-Loop Starvation

### Mechanism
Blocked workers are the proximate cause of most application outages. A service can show **near-zero CPU usage while 100% unresponsive** because every request worker is parked waiting on a resource pool, lock, or socket with no timeout.
- **Coarse critical sections**: locking a shared cache or singleton (`synchronized` in Java, global `tokio::sync::Mutex` in Rust) while executing a slow remote call inside the lock turns one slow downstream call into a total site hang.
- **Hidden blocking**: third-party SDKs and callback APIs hide internal pools, mutexes, or synchronous syscalls.
- **Single-threaded / cooperative runtimes**: in JS (Node/Bun/Workers), any synchronous CPU or FS call stalls *every* in-flight request, timer, and health check. In Tokio, running blocking syscalls or long CPU loops on async worker threads starves the entire executor.

### Code-Level Traps
- Acquiring a DB connection or HTTP slot with infinite wait (`acquireTimeout = 0` or default).
- Holding a `MutexGuard` across `.await` or network/DB calls.
- Calling `fs.readFileSync`, `zlib.gzipSync`, `crypto.scryptSync`, or parsing 50 MB JSON on the JS event loop.
- Calling `std::fs::*`, `std::thread::sleep`, heavy compression/hashing, or sync SQLite directly inside `async fn` on Tokio.

### Concrete Fix
- **Timeout every wait**: pool checkout, lock acquisition, semaphore acquire, socket connect/read.
- **Split locks from I/O**: lock only for microsecond in-memory reads/writes, drop the guard *before* `.await`. Use singleflight / per-key coalescing instead of a global lock during cache population.
- **Offload blocking work**: `tokio::task::spawn_blocking` (bounded by a semaphore) or dedicated thread pool in Rust; async APIs or `worker_threads` in JS.
- **Quarantine timeout-less vendor SDKs**: wrap calls on an isolated worker pool and race against a deadline so request handlers can abandon hung calls.

---

## 3. Cascading Failures

### Mechanism
A failure in a downstream layer **jumps the gap** into an upstream calling layer, taking down services that had no bug of their own. High fan-in shared services (auth, config, session store, core DB) propagate failures widest.
Two classic jump mechanisms:
1. **Resource exhaustion**: slow/hung downstream pins upstream threads, tasks, or connection pools until the caller dies.
2. **Aggressive retry loop**: caller catches fast errors from a failing downstream and immediately hammers it in a tight loop, burning 100% CPU on both caller and callee.

### Code-Level Traps
- Calling downstream services synchronously without timeouts, circuit breakers, or bounded concurrency.
- Retrying unconditionally without distinguishing transient vs systemic faults.
- Sharing a single connection/thread pool across optional features and core revenue/critical paths.

### Concrete Fix
- **Circuit Breakers + Timeouts** on every remote boundary ("stop calling it when it hurts").
- **Bulkheads** separating critical from non-critical pools so a failing optional dependency cannot starve core paths.
- **Decoupling middleware (queues/outbox)** wherever synchronous request-reply is not strictly required by the user transaction.

---

## 4. Integration Points & Missing Timeouts

### Mechanism
Integration points are the **#1 source of system instability**. Every socket, pipe, RPC, HTTP call, and database connection can hang or misbehave outside its documented spec.
- **Fast failure vs slow failure**: `ECONNREFUSED` returns in milliseconds (safe); a **dropped ACK**, full server TCP listen queue (SYN accepted, `accept()` stalled), accepted connection that never reads a large request body (filling the TCP send window), or silent firewall drop blocks callers for **minutes or forever**.
- **Malformed / hostile replies**: external HTTP providers send `200 OK` with HTML login pages, wrong `Content-Type`, truncated JSON, or endless chunked streams.

### Code-Level Traps
- Using HTTP/DB/RPC defaults with no read timeout (`fetch(url)` without `AbortSignal`, `reqwest::Client::new()` without `.timeout()`).
- Trusting `Content-Length` or parsing external JSON without a byte cap and strict schema validation.
- Relying on mock objects alone in tests (mocks conform to interfaces; real networks drop packets, stall mid-body, and send garbage).

### Concrete Fix
- **Always set granular timeouts**: connect timeout, header/read/idle timeout, and overall request deadline.
- **Validate defensively**: treat every external response as untrusted bytes; cap response size, check status + `Content-Type`, validate schema before hydrating domain types.
- **Fault-injecting test harnesses**: test clients against a local harness server that accepts sockets and hangs, trickles 1 byte/sec, resets mid-body, returns `503`/`429`, and sends malformed payloads.

---

## 5. Chain Reactions

### Mechanism
In a horizontally scaled homogeneous cluster of `N` nodes, a load-related defect (memory leak, race condition, GC thrash, OOM under peak load) kills 1 node. Survivors absorb its traffic, increasing each survivor's load by **`1 / (N - 1)`** (losing 1 of 8 raises survivor load ~14.3%–15%; losing 1 of 2 **doubles** load). Higher load accelerates the defect on the survivors, producing an **accelerating collapse** (e.g., crashes spaced 6 min → 3 min → seconds apart).

### Code-Level Traps
- Memory leaks in long-lived processes (unbounded maps/caches, event listeners, leaked timers/closures).
- Running clusters near 85–95% utilization with zero headroom for `N - 1` failover.
- Assuming autoscaling alone saves you (autoscalers react slower than a chain reaction propagates — and autoscaling a leaky service just multiplies cloud bills).

### Concrete Fix
- **Fix the underlying leak/defect** (run longevity/soak tests under continuous load to catch slow leaks).
- **Load shedding + Fail Fast** on each node so survivors reject excess traffic instead of crashing too.
- **Keep `N + 1` / `N + 2` headroom** and partition large pools into **bulkheads** (contains blast radius to one cell, buying time).

---

## 6. Slow Responses

### Mechanism
Nygard's maxim: **a slow response is worse than no response, and a slow failure is worst of all**.
- A fast failure frees caller and callee resources immediately. A slow response pins sockets, memory, and pool slots on *both* sides simultaneously.
- **Positive feedback loops**: slow responses hold DB connections longer → higher pool contention → even slower responses; for web/app users, slow pages trigger repeated **Reload** clicks, multiplying traffic right when capacity collapses.
- **Lagging metric illusion**: mean/p95 response-time charts only record *completed* requests — hanging/timed-out requests disappear from the average, making a totally wedged service look green!

### Code-Level Traps
- Allowing unbounded request queuing before processing (queue wait grows nonlinearly while handler latency looks flat).
- Monitoring only mean latency and CPU% without tracking **in-flight count**, **queue depth**, **timeout rate**, and **residence time** (queue + processing).

### Concrete Fix
- **Self-aware Fail Fast / Load Shedding**: track residence time and concurrency against your SLA; immediately return `503` when requests cannot finish within budget.
- **Short listen/work queues** so doomed requests are rejected early instead of timing out after burning CPU.
- **Alert on in-flight saturation, error/timeout rate, and queue wait** — never average latency alone.

---

## 7. Dogpile (Thundering Herd) & Retry Storms

### Mechanism
Many clients or instances issue expensive identical work at the exact same instant, creating a transient demand spike orders of magnitude above steady-state capacity:
- **Cold-cache stampede**: fleet restarts simultaneously (or an operator runs "flush cache"), causing every instance to hammer the DB for the same hot keys.
- **Clock alignment**: cron jobs scheduled at `:00` / midnight, config pushes applied simultaneously, or load tests using fixed think times.
- **Lock convoy**: hundreds of tasks block on one lock/fetch; when it finishes, they wake simultaneously and slam the next downstream tier.
- **Synchronized retries**: fixed retry delays (`sleep(1000ms)`) cluster failed callers into repeating destructive pulses. Speculative/hedged retries without budgets double load on an already slow backend.

### Code-Level Traps
- `setInterval` / cron jobs across `N` workers firing at identical wall-clock timestamps with zero jitter.
- Cache miss path allowing 500 concurrent requests for the same expired key to all hit the DB simultaneously.
- Fixed-delay retry loops (`for i in 0..5 { retry_after(1s) }`).

### Concrete Fix
- **Add random jitter/slew** to cron schedules, cache TTLs (`ttl * (0.85..1.15)`), config reloads, and exponential retry backoffs (full jitter).
- **Singleflight / request coalescing**: deduplicate concurrent in-flight misses for the same cache key per process, or serve stale-while-revalidate.
- **Wave rollouts & staggered restarts**: bring instances up in small waves so caches warm gradually.
- **Cap retries with retry budgets + circuit breakers**.

---

## 8. SLA Inversion & Unbalanced Capacities

### Mechanism
1. **SLA Inversion**: synchronously depending on a downstream system with a **lower availability SLA, slower support hours, or tighter capacity** caps your own availability to the **product** of all mandatory synchronous dependencies (e.g., `99.9% × 99.9% × 99.0% = 98.8%` — turning "three nines" into "two eights"). Classic case: a 24/7 storefront synchronously calling an internal scheduling/ERP system maintained only during business hours.
2. **Non-composable safety (tail latency collisions)**: two services each averaging 20ms with p99.9 = 30ms individually fit a 50ms timeout; calling them sequentially blows the 50ms budget far more often than expected.
3. **Unbalanced capacities**: QA runs 2 front-end nodes talking to 2 back-end nodes (`1:1`), masking a production `100:4` (`25:1`) imbalance. A marketing promo or traffic shift lets the front end trivially DDoS its own back end.

### Code-Level Traps
- Putting optional/enrichment/lower-SLA third-party APIs on the synchronous critical path of checkout, login, or write APIs.
- Chaining 3+ sequential synchronous RPCs inside one tight HTTP handler without parallelizing or budgeting tail latency.
- Sizing backend protection only for "normal traffic mix" rather than `2×` max front-end concurrency hitting the single most expensive endpoint.

### Concrete Fix
- **Decouple lower-SLA dependencies**: move to asynchronous queues/outbox (`202 Accepted`) or read from a local/replicated cache updated asynchronously.
- **Make non-critical integrations degradable**: wrap in tight timeout + circuit breaker + static/cached fallback so their outage never fails the parent transaction.
- **Parallelize independent calls** (`Promise.all` / `tokio::try_join!`) with per-call deadlines and **bulkheads** capping how much of the front end can hit a smaller back end.

---

## 9. Connection Pool & Keep-Alive Exhaustion / Resets

### Mechanism
- **Firewall silent-drop + LIFO pool ("The 5 A.M. Problem")**: stateful firewalls, NAT gateways, and LBs keep finite connection tables and **silently drop idle TCP connections** (suppressing ICMP/RST). A **LIFO** pool reuses the single newest connection during low overnight traffic while the other 39 connections sit idle past the firewall timeout. When morning load arrives, workers check out silently dead sockets — OS TCP retransmission (`tcp_retries2`) blocks writes for **20–30 minutes** and reads **forever**. Even `SELECT 1` checkout validation hangs because sending a packet over the dead socket blocks!
- **Cleanup leaks**: an exception thrown while closing one resource (e.g., cursor/statement close) skips closing the parent connection, draining the pool until deadlock.
- **Keep-alive close race (`ECONNRESET` / `IncompleteMessage`)**: remote server closes an idle keep-alive socket at the exact millisecond the client writes a request to it.
- **Ephemeral port & `TIME_WAIT` exhaustion**: creating a fresh HTTP client per request burns through ephemeral ports (~16k–64k) and piles sockets in `TIME_WAIT`.

### Code-Level Traps
- Constructing `new Agent()` / `reqwest::Client::new()` inside a request handler.
- Pool `idleTimeout` longer than (or unset relative to) upstream firewall/NAT/LB idle timeout.
- Uncaught cleanup errors leaking connections or unconsumed Node/Workers `fetch` response streams holding sockets open.
- Relying on default OS TCP timeouts instead of explicit app timeouts + keep-alives.

### Concrete Fix
- **Reuse one pooled client per dependency** across the process lifetime.
- **Evict idle connections *before* intermediaries do**: set pool `max_idle_time` < firewall/ALB idle timeout (e.g., 30–45s for 60s ALB timeout) and enable TCP keep-alives / DB dead-connection detection. Prefer idle-swept pools over blind LIFO.
- **Always bound pool checkout wait** (`acquire_timeout`) and wrap every resource in RAII (`Drop`) / independent `try...finally` cleanup (and always cancel/drain unused `fetch` bodies).
- **Retry stale keep-alive resets once — for idempotent requests only** (see `references/scale-and-async-discipline.md`).

---

## 10. Self-Denial Attacks & Automation Force Multipliers

### Mechanism
1. **Human-facilitated self-denial**: mass marketing emails, push notifications, or viral promo codes deep-linking straight to expensive, uncached dynamic pages create flash mobs that overwhelm origin servers.
2. **Session-explosion bots/scrapers**: stateless HTTP scrapers or search bots hitting pages without session cookies force servers to allocate a brand-new session per request (OOM); requests with a user cookie but no session cookie trigger repeated DB login writes to the same user row → row-lock deadlocks.
3. **Machine self-denial & scaling effects**: $O(N^2)$ point-to-point mesh connections across `N` instances, or a single global lock manager serializing an entire horizontal tier.
4. **Automation force multipliers**: control planes/autoscalers acting on partial/stale state (e.g., during a config store restart) can wipe out healthy capacity in seconds, then trigger a massive dogpile during recovery.

### Code-Level Traps
- Creating sessions/DB rows on anonymous `GET` requests or embedding session IDs in query strings (crawlers spider every URL into a new session).
- Dynamically rendering identical public landing pages with dozens/hundreds of DB queries per hit.
- Unbounded auto-remediation / autoscalers with no rate limits, floor, or sanity check.

### Concrete Fix
- **Never allocate sessions on unauthenticated reads**; cache/pre-render public landing pages at CDN edge; send mass notifications in staggered waves.
- **Shared-nothing or pub/sub/queue topologies** instead of $O(N^2)$ peer meshes or global pessimistic locks.
- **Add Governors to automation**: hysteresis/cooldowns, asymmetric rate limits, min-capacity floors, financial caps, and human confirmation whenever automation proposes removing >50% of capacity (or if >80% of nodes suddenly look "down", suspect the observer, not the fleet!).
