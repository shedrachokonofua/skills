# Scale & Async Runtime Discipline

Concrete engineering rules and Before/After patterns for **TypeScript (Cloudflare Workers / Node.js / Bun)** and **Rust (Tokio)** to eliminate amplification cliffs, runtime stalls, lock contention, and keep-alive resets.

---

## 1. Order-of-Magnitude Pre-Flight Budgeting at Realistic `N`

Never design or benchmark at `N = 2` (two rows, two objects, two tenants). Before coding any handler or batch job, plug in **realistic max `N`** (including 10× growth and power-law outlier tenants) and check every budget line:

### Back-of-the-Envelope Latency & Resource Baselines

| Operation | Typical Order of Magnitude | Cliff Warning |
| --- | --- | --- |
| In-memory `Map`/`HashMap` lookup | ~0.05–0.5 µs | Safe inside loops |
| `JSON.parse` / `serde_json` | ~100–300 MB/s (~3–10ms per MB) | Multi-MB sync parse stalls JS event loop / Tokio worker |
| Indexed SQL point query (LAN) | ~0.5–3 ms | 1,000 sequential N+1 queries = 1–3s + pool exhaustion |
| Object-store `GET` (S3/R2/GCS) | ~15–80 ms p50; ~150–400 ms p99 | Hydrating 200 blobs sequentially = 5–15s+; `Promise.all` blows RAM |
| External HTTPS API call | ~50–300 ms p50; ~1–5s+ tail | 3 sequential calls = tail-latency collisions blow SLA |
| Serverless/Worker isolate limits | ~128 MB RAM; ~10–50ms–30s CPU; subrequest caps | Buffering large blobs or N+1 subrequests kills isolate |

### Budget Formula Check
For any list, sync, or batch endpoint with `N` items:
- **I/O count**: `db_queries + kv_ops + object_gets + http_calls` → target `O(1)` or `O(N / batch_size)` with bounded concurrency, NEVER `O(N)` sequential or `O(N²)`!
- **Peak RAM**: `in_flight_concurrency × max_item_bytes` → must stay well below container/isolate heap ceiling (leave ≥3× headroom for serialization buffers and GC).
- **Response size**: `page_size × projected_row_bytes` → enforce hard page ceiling (e.g., `<= 200` items, `<= 1–5 MB` JSON).

---

## 2. Narrow Read Projections (Never Hydrate `N` Blobs to Render a List or 1 Item)

A classic 100× scaling cliff: listing `N` objects from S3/R2/KV or querying `SELECT *` with giant JSON/text columns, hydrating all `N` full payloads into memory, then discarding 95% of the fields to render a summary table or filter down to 1 item.

### Rules
1. **Maintain a compact metadata index** (DB table or lightweight summary index) for list/search/count views; fetch the full blob **only** on the single-item detail/download route.
2. **Project only required columns** in SQL/ORM (`SELECT id, status, updated_at`), never `SELECT *` when tables carry large JSONB/BYTEA/text columns.
3. **Filter and sort at the data source**, not after loading the full dataset into app memory.
4. **Stream large payloads**: pipe `ReadableStream` (TS) or `AsyncRead` / `bytes_stream()` (Rust) directly between object storage and HTTP response instead of buffering whole files in `Buffer`/`Vec<u8>`.

```ts
// BAD: Hydrates N full 200 KB blobs (200 MB RAM + 1,000 GETs) just to list titles
const keys = await store.list({ prefix });
const items = await Promise.all(keys.map(k => store.getJson(k)));
return items.filter(i => i.active).map(i => ({ id: i.id, title: i.title }));

// GOOD: Narrow indexed projection + caller-enforced limit & cursor
const limit = Math.min(req.limit ?? 50, 200);
const rows = await db.query(
  `SELECT id, title, updated_at FROM items
   WHERE active = true AND (updated_at, id) < ($1, $2)
   ORDER BY updated_at DESC, id DESC LIMIT $3`,
  [cursor.updatedAt, cursor.id, limit],
);
```

---

## 3. Eliminating `O(N²)` Amplification & N+1 Fan-Out

### Trap A: Reload & Re-Encode Inside Loops (`O(N²)` I/O + CPU)
Reading a collection/JSON manifest from storage, appending 1 item, re-encoding, and writing the whole blob back on every loop iteration performs `N` reads + `N` writes moving `O(N²)` total bytes.
- **Fix**: Load once (or use per-item / append-only rows), apply all mutations in memory, serialize and flush **once** (with optimistic concurrency / `ETag` / DB transaction).

```ts
// BAD: O(N^2) bytes read, parsed, serialized, and written (N=1,000 × 50 KB avg = 50 MB each way!)
for (const entry of newEntries) {
  const manifest = await store.getJson<Entry[]>(manifestKey);
  manifest.push(entry);
  await store.putJson(manifestKey, manifest);
}

// GOOD: O(N) — load once, mutate in memory, serialize and write once (w/ ETag CAS)
const { data: manifest, etag } = await store.getJsonWithEtag<Entry[]>(manifestKey);
manifest.push(...newEntries);
await store.putJsonIfMatch(manifestKey, manifest, etag);
```

### Trap B: N+1 I/O & Unbounded `Promise.all` / `join_all`
- Sequential `for (const id of ids) await fetch(id)` multiplies latency by `N`.
- Unbounded `Promise.all(ids.map(fetch))` / `futures::future::join_all` blasts 10,000 simultaneous requests at once, exhausting sockets, memory, and downstream rate limits (**Self-Denial**).
- **Fix**: Prefer **chunked batch queries** (`WHERE id = ANY($1)` in chunks of 100–500). When per-item remote calls are unavoidable, enforce a **hard concurrency cap**:

```ts
// TypeScript: bounded concurrency worker pool (no unbounded Promise.all)
async function mapBounded<T, R>(
  items: readonly T[],
  concurrency: number,
  fn: (item: T) => Promise<R>,
): Promise<R[]> {
  const results = new Array<R>(items.length);
  let next = 0;
  const workers = Array.from({ length: Math.min(concurrency, items.length) }, async () => {
    while (next < items.length) {
      const idx = next++;
      results[idx] = await fn(items[idx]);
    }
  });
  await Promise.all(workers);
  return results;
}
```

```rust
// Rust / Tokio: bounded concurrent stream fan-out
use futures::{stream, StreamExt, TryStreamExt};

let results: Vec<Item> = stream::iter(ids)
    .map(|id| fetch_item(&client, id, deadline))
    .buffer_unordered(8) // hard in-flight concurrency cap
    .try_collect()
    .await?;
```

### Trap C: Nested Linear Scans (`.find()` / `.some()` / `Vec::iter().find()`)
Calling `.find()`, `.some()`, or `.includes()` inside `.map()`/`.filter()` turns `N = 20,000` × `M = 20,000` into `400,000,000` iterations, freezing the JS event loop or Tokio worker for seconds.
- **Fix**: Pre-index the inner collection once into a `Map`/`Set` (TS) or `HashMap`/`HashSet` (Rust) → `O(N + M)`.

```ts
// BAD: O(N * M)
const enriched = orders.map(o => ({ ...o, user: users.find(u => u.id === o.userId) }));

// GOOD: O(N + M)
const userById = new Map(users.map(u => [u.id, u]));
const enriched = orders.map(o => ({ ...o, user: userById.get(o.userId) }));
```

```rust
// GOOD: O(N + M) borrowing zero-copy lookup
let user_by_id: HashMap<&str, &User> = users.iter().map(|u| (u.id.as_str(), u)).collect();
let enriched: Vec<_> = orders
    .iter()
    .map(|o| (o, user_by_id.get(o.user_id.as_str()).copied()))
    .collect();
```

---

## 4. Async Runtime & Locking Discipline

### TypeScript (Workers / Node.js / Bun)
JavaScript runs on a **single-threaded cooperative event loop**. Any synchronous stretch > ~5–10ms stalls *every* concurrent request, timer, WebSocket heartbeat, and health probe.

- **Ban synchronous I/O & heavy sync CPU on hot paths**: no `fs.*Sync`, `crypto.pbkdf2Sync`/`scryptSync`, `zlib.*Sync`, catastrophic backtracking regexes, or synchronous multi-MB `JSON.parse`/`JSON.stringify`. Use async streaming APIs or offload to `worker_threads` / Web Workers.
- **Always propagate `AbortSignal` & deadlines**:
  ```ts
  const signal = AbortSignal.any([req.signal, AbortSignal.timeout(3_000)]);
  const res = await fetch(url, { signal });
  if (!res.ok) {
    await res.body?.cancel(); // CRITICAL: drain or cancel body so Undici/Workers releases socket!
    throw new UpstreamStatusError(res.status);
  }
  ```
- **Always drain or cancel `fetch` bodies**: leaving an unread `Response.body` open leaks connections from the HTTP pool (especially in Node/Undici and Cloudflare Workers).
- **Avoid global async locks**: never serialize unrelated requests behind a shared promise chain; use per-key in-flight coalescing (`Map<string, Promise<T>>` with `.finally(() => map.delete(key))`) to prevent cache stampedes without blocking other keys.

### Rust (Tokio)
Tokio schedules thousands of tasks onto a small fixed pool of OS worker threads (typically `#CPU cores`). Blocking a worker thread starves timers, heartbeats, socket reads, and other tasks.

- **10–100µs rule**: never run blocking syscalls (`std::fs`, sync DNS, sync SQLite, `std::thread::sleep`) or heavy CPU (compression, crypto/argon2, image/PDF rendering, huge serde/regex) directly inside an `async fn`.
- **Offload to `spawn_blocking` (and bound it!)**:
  ```rust
  // Bound blocking concurrency so bursts don't exhaust Tokio's blocking pool (default 512)
  let _permit = cpu_semaphore.acquire_owned().await?;
  let compressed = tokio::task::spawn_blocking(move || zstd::encode_all(&bytes[..], 3)).await??;
  ```
  For sustained CPU-heavy pipelines, use a dedicated `rayon::ThreadPool` bridged via `tokio::sync::oneshot`.
- **Split microsecond state locks from I/O locks**:
  - Use **`std::sync::Mutex` / `parking_lot::Mutex`** for short, synchronous state reads/mutations — **clone or extract data and drop the guard *before* `.await`**.
  - NEVER hold `std::sync::MutexGuard` across `.await`.
  - Avoid wrapping network/disk I/O inside a global **`tokio::sync::Mutex`** (it serializes all callers and turns one slow call into a site-wide hang — Nygard's `RemoteAvailabilityCache` bug!). If per-key serialization is required, shard locks by key or route through a bounded actor channel.

```rust
// BAD: Global async lock held across network I/O — 1 slow call blocks every tenant/key!
let mut cache = self.cache.lock().await;
if let Some(v) = cache.get(&key) { return Ok(v.clone()); }
let fresh = self.fetch_remote(&key).await?; // <-- ENTIRE SERVER SERIALIZED HERE
cache.insert(key, fresh.clone());

// GOOD: Microsecond sync lock for state; I/O runs completely outside the lock
{
    let cache = self.cache.lock().unwrap(); // std::sync::Mutex
    if let Some(v) = cache.get(&key) {
        return Ok(v.clone());
    }
} // guard dropped before .await!
let fresh = tokio::time::timeout(Duration::from_secs(2), self.fetch_remote(&key)).await??;
{
    let mut cache = self.cache.lock().unwrap();
    cache.put(key, fresh.clone()); // bounded LRU cache!
}
```

- **Bound channels and spawned tasks**:
  - Never use `tokio::sync::mpsc::unbounded_channel` for externally triggered work; use `mpsc::channel(cap)` with `try_send` (shed) or `send_timeout` (backpressure).
  - Never fire-and-forget `tokio::spawn` inside an unbounded request handler; gate background tasks with an `Arc<Semaphore>` (`try_acquire_owned`) or `JoinSet` with a hard max concurrency cap.

---

## 5. HTTP Connection Pooling & Keep-Alive `ECONNRESET` Discipline

### Pool Hygiene
1. **One shared client per dependency (process lifetime)**:
   - Rust: construct one `reqwest::Client` (`Clone` is cheap — wraps an internal `Arc` pool) with explicit `.connect_timeout(...)`, `.timeout(...)`, `.pool_max_idle_per_host(...)`, `.pool_idle_timeout(...)`, and `.tcp_keepalive(...)`.
   - TypeScript/Node: reuse a shared `undici.Agent` / `Pool` (`keepAliveTimeout`, `connections`, `pipelining: 1`); never allocate a fresh `http.Agent` per request.
2. **Set client idle timeout strictly shorter than upstream LB/NAT/firewall idle timeout**:
   - If your ALB/NAT/firewall drops idle connections at `60s`, configure `pool_idle_timeout = 30–45s` so the client proactively retires idle sockets before intermediaries silently drop them (avoids Nygard's 5 A.M. firewall hang).
   - Enable `tcp_keepalive` (e.g., 30–60s) on long-lived DB/gRPC/streaming connections.

### Stale Keep-Alive `ECONNRESET` Idempotent Retry
Even with shorter idle timeouts, a narrow race exists: the server sends TCP `FIN` to close an idle keep-alive socket at the exact millisecond the client writes a new request to it. The client sees `ECONNRESET` / `UND_ERR_SOCKET` (Node) or `hyper` `IncompleteMessage`/`Closed` / `BrokenPipe` (Rust).

**Safe Handling Rule**:
- **Idempotent requests** (`GET`, `HEAD`, `PUT`, `DELETE`, or `POST` with `Idempotency-Key`): retry **once** on a fresh connection (minimal jitter, e.g., 10–50ms) when the error indicates a stale pooled socket reset.
- **Non-idempotent requests without an idempotency key**: **do NOT blindly retry** once request bytes may have been transmitted (only safe if failure occurred strictly before writing bytes, e.g., connection-establishment error).
- Count stale-reset retries separately from real upstream `5xx` errors so normal keep-alive churn does not spuriously trip your circuit breaker — while repeated resets *do* surface as anomalies.

```rust
// Rust / Tokio: shared client w/ idle timeout < LB idle + single idempotent retry on stale keep-alive
let client = reqwest::Client::builder()
    .connect_timeout(Duration::from_secs(2))
    .timeout(Duration::from_secs(5))
    .pool_max_idle_per_host(16)
    .pool_idle_timeout(Duration::from_secs(30)) // strictly < 60s ALB/NAT idle timeout
    .tcp_keepalive(Duration::from_secs(30))
    .build()?;

async fn get_resilient(client: &reqwest::Client, url: &str) -> Result<reqwest::Response, reqwest::Error> {
    match client.get(url).send().await {
        Ok(resp) => Ok(resp),
        Err(err) if err.is_connect() || err.is_request() => {
            // Safe single retry for idempotent GET on stale keep-alive close race
            client.get(url).send().await
        }
        Err(err) => Err(err),
    }
}
```

---

## 6. Golden Anti-Cheat Protocol: Never Hide Slow Code by Raising Timeouts

When a route, client call, worker job, or test fails with a timeout:

1. **STOP before editing any timeout constant.** Treating a timeout failure by bumping `5s → 30s` or `30s → 120s` is an anti-cheat violation that masks a scaling cliff until production collapses under real concurrency.
2. **Profile & count work at realistic `N`**:
   - Log/trace DB query count, total rows fetched, object-store `GET` count, bytes read/serialized, and external call latencies.
   - Check if residence time = **queue/pool wait** + **lock wait** + **event-loop/executor lag** rather than actual work.
3. **Apply the structural fix**:
   - Amplification (`O(N)` / `O(N²)`) → narrow projection, batch query, index map, or single-flush write.
   - Runtime stall → offload blocking work (`spawn_blocking`/worker thread), drop locks before `.await`.
   - Slow/hung dependency → keep timeout tight, add circuit breaker + fallback, or move work off the synchronous path into a durable queue (`202 Accepted`).
4. **Verify**: confirm p95/p99 drops well inside the original SLA budget at realistic `N`. Only change a timeout constant when an external SLA or physical transfer size genuinely requires it, with documented proof of measured work and pool capacity impact.
