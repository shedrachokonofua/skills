# Stability Patterns

Concrete production defenses distilled from Michael T. Nygard's *Release It! (2nd ed.)* (Part I Ch. 5 & Part II Ch. 8–10).

> **Anti-cargo-cult rule** (Nygard): *"Count of patterns applied is never a good quality metric."* Patterns do not prevent faults — they act as **crackstoppers** that contain damage and preserve partial service. Apply them purposefully at real risk boundaries.

---

## 1. Timeouts & Deadline Propagation

**Purpose**: Bound wait times on every outbound call, resource pool, and lock so a hang in dependency X never becomes blocked workers in your service.

### Mandatory Timeout Layers
Never rely on language/OS defaults (many default to infinite or 15–30 minutes):
1. **Connect timeout**: short (e.g., 500ms–2s intra-DC; 2–5s public internet). Fails fast when a host is unreachable or SYN-dropped.
2. **Read / header / idle-stream timeout**: catches peers that accept connections or send headers then stall mid-body.
3. **Overall call deadline**: total wall-clock budget covering DNS + TLS + connect + headers + body + any retries.
4. **Pool checkout & lock acquisition timeout**: `acquire_timeout` on DB/HTTP pools and `try_acquire_timeout` on semaphores/locks — never call unbounded "CheckoutAndMaybeKillMySystem" overloads.

### Deadline Propagation
- Compute a single absolute `deadline` at the ingress boundary (`now + route_sla_ms`).
- Pass remaining time (`deadline - now`) into every downstream RPC/HTTP header (`x-request-deadline` / gRPC deadline) and local `AbortSignal` / `tokio::time::timeout_at(deadline, ...)`.
- Before starting each sequential stage, check remaining budget: if `remaining < min_stage_budget`, **fail fast** instead of starting doomed work.
- **Abort cleanly**: propagate cancellation to cancel in-flight `fetch` requests, SQL statements (`statement_timeout` / query cancel), and background futures so abandoned work stops consuming CPU and pool slots.

### Rule with Retries
- **Timeouts + immediate retries usually hurt**: network/server problems inside a DC rarely heal in 5ms. Immediate retries double latency and push callers past *their* timeout. For non-interactive writes or durable workflows, prefer **queue-and-retry asynchronously** (store-and-forward).
- **Complementarity**: Timeouts defend *outbound* calls; **Fail Fast** defends *inbound* callers.

---

## 2. Circuit Breakers

**Purpose**: Stop calling a failing or severely degraded integration point ("don't do it if it hurts"), preserving caller capacity and giving the downstream breathing room to recover.

### State Machine
```
          fault density > threshold
  [CLOSED] ────────────────────────► [OPEN]  (fail fast / run fallback; zero remote calls)
     ▲                                 │
     │ probe succeeds                  │ cool-down timer expires
     │                                 ▼
     └────────── [HALF-OPEN] ──────────┘
                     │  (allow 1 or K trial calls)
                     └── probe fails ─► [OPEN] (reset cool-down)
```

### Design Rules (Critical Details)
- **Measure fault density, not raw count**: 5 errors in 5 hours is noise; 5 errors in 10 seconds is an outage. Use a **sliding time/count window** or Nygard's **Leaky Bucket** (increment on fault, decrement periodically down to 0; trip when count > threshold).
- **Track failure classes separately**: consider a stricter threshold for **timeouts** (slow, expensive) than fast errors, and **never trip on 4xx application/validation errors** — only trip on *system* failures (5xx, network errors, timeouts).
- **Process-local scope**: share circuit breaker state across tasks/threads *within a single process*, **not** across processes via Redis/DB. Cross-process breaker state adds a network dependency inside your safety mechanism, introducing a new failure mode!
- **Never hold the breaker lock across I/O**:
  ```
  1. Lock state → check Closed/Half-Open (reserve single probe permit if Half-Open) → UNLOCK
  2. Execute remote call with timeout
  3. Lock state → record success/failure & transition → UNLOCK
  ```
  Holding the lock during step 2 accidentally single-threads all traffic to the dependency.
- **Agree on fallback behavior with product stakeholders**: returning stale cache, generic/unpersonalized content, calling a secondary provider, or failing cleanly is a *business decision*, not purely technical.
- **Instrument state transitions**: log and metric every `closed → open → half_open → closed` transition (a leading indicator of downstream trouble), expose current breaker state in diagnostics/metrics, and provide a manual trip/reset control on long-lived services.

---

## 3. Bulkheads

**Purpose**: Partition finite resources into watertight compartments so failure, overload, or abuse in one compartment cannot sink unrelated capabilities ("save part of the ship").

### Partitioning Granularities
- **Connection & HTTP client pools**: dedicated pool per downstream service AND per criticality tier (e.g., separate DB pools for OLTP checkout vs background reporting/exports).
- **Concurrency semaphores & worker pools**: accept inbound requests on one pool, dispatch slow storage/external I/O on a bounded separate pool; reserve a dedicated pool/port for health checks and admin controls so saturated user traffic never locks out operators.
- **Tenant / caller isolation**: per-tenant concurrency caps and rate limits so a compromised API key or noisy power-law tenant cannot starve other tenants.
- **Compute & physical isolation**: separate containers/deployments/failure domains for critical vs batch/experimental workloads (physical redundancy > co-located VMs sharing one host).

### How to Choose Boundaries
Cross-reference **business impact of losing capability X** against **shared technical bottlenecks**. If an optional recommendation widget shares a connection pool or worker pool with checkout, a crack in recommendations sinks revenue.

*Caveat*: Bulkheads contain blast radius across compartments, not leaks inside one compartment — pair with Steady State and Load Shedding.

---

## 4. Fail Fast

**Purpose**: Refuse doomed requests in microseconds instead of burning CPU, memory, and pool connections only to return a slow failure after the caller has already timed out.

### Fail-Fast Checklist (Order of Execution)
1. **Validate inputs & auth first**: check required parameters, payload size limits, auth tokens, and schema *before* checking out DB connections, hydrating domain objects, or calling downstreams.
2. **Check mandatory dependencies up front**: if a required downstream circuit breaker is **Open** or a required pool is already saturated, fail immediately rather than completing 4 of 5 steps and rolling back.
3. **Enforce deadline gates**: if the propagated request deadline has already expired (or has less remaining time than the minimum feasible work), abort immediately.
4. **Distinguish system vs application errors**:
   - **System / capacity failure** → `503 Service Unavailable`, `504 Gateway Timeout`, `429 Too Many Requests` (signals upstream breakers/shedders/retries).
   - **Application / caller failure** → `400`, `401`, `403`, `404`, `409`, `422` (must NEVER trip upstream circuit breakers!).

---

## 5. Backpressure & Bounded Queues / Concurrency

**Purpose**: Prevent queues from growing without bound. By Little's Law (`L = λW`), **unbounded queues guarantee unbounded latency and eventual OOM**. Every queue, channel, semaphore, and parallel fan-out must have an explicit numeric bound.

### Choosing the Full-Queue Policy
When a bounded queue of capacity `C` is full, choose explicitly among only four strategies (and emit a counter metric every time it fires):

| Policy | Behavior | Best For |
| --- | --- | --- |
| **Refuse (Shed)** | Return `429`/`503` immediately | Edge APIs, internet-facing services, interactive traffic |
| **Block producer (with timeout)** | Slow producer until a slot opens (apply backpressure) | Internal pipelines with finite producers (batch workers, stream consumers) |
| **Drop newest** | Discard incoming item silently/with metric | High-volume non-critical telemetry, sampling |
| **Drop oldest (ring buffer)** | Evict stalest item to enqueue newest | Time-decaying data (live prices, sensor/status snapshots) |

### Edge vs Internal Boundary Rule
- **Inside system boundaries (finite callers)**: use **Backpressure** — bounded channels (`tokio::sync::mpsc::channel(cap)`), bounded streams (`buffer_unordered(K)`), and concurrency semaphores with timeouts.
- **At system edges (uncontrolled/internet callers)**: **never block indefinitely** — pair internal backpressure with **Load Shedding** (`503`/`429`) or **asynchronous decoupling** (enqueue to durable store/queue and return `202 Accepted`).

### Short Listen Queues (Residence Time Rule)
Total **residence time = queue wait + processing time**. Because a listen/work queue drains serially while workers process in parallel, queue time dominates under load — a service measuring only handler CPU thinks it is fast while callers time out!
- Keep listen/accept queues short so overflow fails fast instead of staging stale requests.
- **Nygard's starting heuristic**:
  `queue_len ≈ ((max_wait_time / mean_processing_time) + 1) × worker_count × 1.5`

---

## 6. Handshaking & Load Shedding

**Purpose**: *"You can't out-scale the world."* Shed excess load as close to the network edge as possible before doomed requests activate downstream tiers.

### Self-Aware Load Shedding
- Track **residence time** (queue wait + handler latency), **in-flight concurrency**, and **pool wait time** relative to your SLA.
- Enforce an explicit per-instance concurrency limit (semaphore) and/or adaptive latency gate (e.g., rolling p95 > SLA threshold).
- Prioritize traffic when shedding: drop non-essential/background/anonymous/low-priority requests first while preserving health checks, auth, and in-progress checkout/write completions.
- Return a crisp `503 Service Unavailable` or `429 Too Many Requests` with `Retry-After` (under extreme socket backlog saturation, an explicit "listen queue purge" accepts and immediately emits a canned `503` so clients don't sit in TCP SYN retry loops).

### Deep Health Checks as Load-Balancer Handshaking
Split health endpoints by purpose:
- **Liveness (`/livez`)**: proves the process and event loop/executor are alive (runs a trivial local check). **Never probe external databases here** — if the DB blips for 10 seconds, a DB-coupled liveness check causes Kubernetes/orchestrators to restart-loop your entire fleet, triggering a cold-cache dogpile!
- **Readiness (`/readyz`)**: handshakes with the load balancer. Verify startup/warm-up completion, critical pool health/contention, mandatory dependency circuit breakers, and overload/draining state. Return `503` when overloaded or draining so the LB stops routing new traffic immediately (LBs recycle connections far faster than app threads).
- **Rich diagnostic fields** (on internal/authenticated status endpoint): app version, runtime version, host/pod IP, accepting-work flag, pool active/waiting counts, cache hit rate, and circuit breaker states.

### Cooperative Handshaking on Clients & Custom Protocols
- Clients must actually honor `503` and `429` + `Retry-After` as back-off signals, not treat every non-200 identically or retry immediately in a tight loop.
- When designing custom TCP/streaming/RPC protocols, build explicit credit/window or "not ready" handshaking directly into the protocol.

---

## 7. Steady State (Bounded Memory, Disk, Logs & DB)

**Purpose**: Nygard's calculus bucket rule — *"For every mechanism that accumulates a resource, a corresponding mechanism must recycle or purge it at an equal or greater rate."* A production service must run for at least an entire deployment cycle with **zero manual fiddling** (no nightly restarts, no SSH log cleanup).

### The 5 Accumulation Buckets to Bound
1. **In-Memory Caches**: Ask two questions: *(a) Is the key space finite or infinite? (b) Do values change?* If keys are unbounded, enforce hard **max entry count AND/OR max memory bytes** plus TTL or LRU eviction. Monitor **cache hit rate** — a cache with low hit rate burns RAM and CPU while making latency *worse*.
2. **Sessions & Per-Connection State**: Store minimal tokens in memory (never paginate search results in session RAM); move authoritative session state to TTL-bounded external storage (Redis/KV) with strict per-key size caps.
3. **Database & Object-Store Growth**: Implement **application-level data purging / TTL archival** before v1 launch (DBAs writing ad-hoc `DELETE` scripts break ORM/referential integrity). "We'll add purging in 6 months" lights a ticking fuse.
4. **Logs & Local Disk**: Rotate logs by **size + count**, stream off production/ephemeral hosts to centralized logging immediately (never hold compliance logs on prod disks), strip `DEBUG`/`TRACE` in production builds, and reserve `ERROR` strictly for actionable system faults. Clean temp files in `finally`/`Drop`.
5. **Automation Governors**: Control planes and autoscalers act as force multipliers. Add asymmetric **governors** — fast inside the safe operating band, increasing resistance/cooldowns outside it (accounting for actuation lag/momentum), hard cost ceilings, and human confirmation before removing >50% of fleet capacity.

---

## 8. Idempotent Retries with Jittered Backoff & `Retry-After`

**Purpose**: Recover cleanly from genuinely transient glitches without amplifying partial failures into full outages.

### Strict Retry Rules
1. **Idempotency gate**:
   - Safe to retry automatically: `GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE`, or `POST` carrying an explicit server-enforced **`Idempotency-Key`**.
   - Never auto-retry non-idempotent mutations after request bytes may have reached the server (risk of double charges / duplicate writes).
2. **Error-class gate**:
   - **Retryable**: `429`, `502`, `503`, `504`, connection reset before send, DNS transient glitch, stale keep-alive `ECONNRESET` (once).
   - **Non-retryable (fail immediately)**: `400`, `401`, `403`, `404`, `405`, `409`, `413`, `422`, TLS/cert errors, schema parse errors.
3. **Exponential backoff + Full Jitter**:
   ```
   sleep_ms = random(0, min(max_cap_ms, base_ms * 2^attempt))
   ```
   Full jitter disperses synchronized callers and prevents dogpile waves.
4. **Honor `Retry-After`**: if the server returns `Retry-After` (delta-seconds or HTTP-date), wait at least that duration — **unless** `now + retry_after > request_deadline`, in which case **fail fast immediately** rather than sleeping past your own deadline!
5. **Bound attempts, deadline, and global retry budget**:
   - Interactive request path: cap at **1–2 retries** (max 3 total attempts) and never exceed remaining request deadline.
   - Apply a **client-wide retry budget** (e.g., retries may not exceed 10–20% of normal request rate) and check the **Circuit Breaker** before every attempt — if the breaker opens, abort all retries immediately.
   - Long-horizon resilience: for non-interactive/durable tasks, push to a durable queue with exponential backoff + dead-letter queue instead of retrying inline.

### Sketch: Deadline-Aware Full-Jitter Retry Honoring `Retry-After`

```ts
// TypeScript: deadline-bounded idempotent retry with full jitter + Retry-After
async function fetchWithRetry(
  url: string,
  init: RequestInit & { idempotent: boolean },
  deadlineMs: number,
  maxAttempts = 3,
): Promise<Response> {
  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    const remaining = deadlineMs - Date.now();
    if (remaining <= 50) throw new Error("Request deadline exceeded");

    const res = await fetch(url, { ...init, signal: AbortSignal.timeout(remaining) });
    const retryable = res.status === 429 || res.status === 502 || res.status === 503 || res.status === 504;
    if (!retryable || !init.idempotent || attempt === maxAttempts - 1) return res;

    const retryAfterSec = Number(res.headers.get("retry-after"));
    await res.body?.cancel(); // release pooled socket before sleeping

    const baseBackoff = Math.min(2_000, 100 * 2 ** attempt);
    const delayMs = Number.isFinite(retryAfterSec)
      ? retryAfterSec * 1_000
      : Math.random() * baseBackoff; // full jitter

    if (Date.now() + delayMs + 50 >= deadlineMs) {
      throw new Error("Retry-After / backoff exceeds remaining deadline");
    }
    await new Promise((r) => setTimeout(r, delayMs));
  }
  throw new Error("Unreachable");
}
```

