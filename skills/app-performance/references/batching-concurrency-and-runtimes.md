# Batching, Bounded Concurrency & Async Runtime Budgets

Even with a clean data model, application code routinely turns `O(N)` workloads into latency cliffs or runtime stalls through serial `await` loops, unbounded fan-out, quadratic in-memory scans, or blocked event loops / async worker threads.

---

## 1. Chunked Batching

Process collections in fixed-size chunks `B` rather than 1-by-1 (`N` round-trips) or all-at-once (payload/memory/lock blowups).

### Choosing Chunk Size `B`

Size `B` to stay safely inside the tightest constraint along the path:
- **DB parameter / statement limits:** e.g., `100–1,000` IDs per batched `IN` / `ANY` / bulk upsert (respecting bind-parameter limits like SQLite's `999`/`32766` or Postgres's `65535`).
- **Payload & frame size:** Keep each RPC/HTTP/queue batch under `~256 KB – 2 MB` to avoid large-object GC promotion, head-of-line socket blocking, and request-size rejections.
- **Lock & transaction hold time:** Smaller chunks (`50–500` rows) prevent long-held row locks and allow checkpointing progress between chunks.
- **Shard-aware grouping first:** Before slicing into chunks of `B`, group items by `tenant_id` or `partition_key` so each batch hits **1 shard** instead of scattering every chunk across all shards.

```ts
export function chunkArray<T>(items: readonly T[], size: number): T[][] {
  if (size <= 0) throw new RangeError("chunk size must be positive");
  const chunks: T[][] = [];
  for (let i = 0; i < items.length; i += size) {
    chunks.push(items.slice(i, i + size));
  }
  return chunks;
}
```

---

## 2. Bounded Concurrency: Neither Serial `await` Nor Unbounded `Promise.all`

| Pattern | At `N = 500`, `RTT = 15ms` | Failure mode |
|---|---|---|
| Serial `for (...) { await call(x); }` | `~7,500 ms` (`O(N * RTT)`) | Latency grows linearly with `N`; blows request budgets |
| Unbounded `await Promise.all(items.map(call))` | Spikes `500` simultaneous calls | Saturates downstream queueing knee, triggers OOM, explodes edge subrequest ceilings |
| **Chunked + Bounded Concurrency `K`** | e.g., 10 chunks of 50 at `K = 4`: `~45 ms` | Predictable memory, smooth downstream load, bounded tail latency |

### TypeScript: Reusable `mapBounded` Worker Pool

No external packages required; preserves input order, bounds in-flight tasks strictly to `K`, and aborts dispatching new work on first error:

```ts
export async function mapBounded<T, R>(
  items: readonly T[],
  concurrency: number,
  worker: (item: T, index: number) => Promise<R>,
): Promise<R[]> {
  if (concurrency <= 0) throw new RangeError("concurrency must be >= 1");
  const results = new Array<R>(items.length);
  let nextIndex = 0;
  let failed = false;

  async function runWorker(): Promise<void> {
    while (!failed) {
      const i = nextIndex++;
      if (i >= items.length) return;
      try {
        results[i] = await worker(items[i], i);
      } catch (err) {
        failed = true;
        throw err;
      }
    }
  }

  const workerCount = Math.min(concurrency, items.length);
  await Promise.all(Array.from({ length: workerCount }, () => runWorker()));
  return results;
}
```

**Combining chunking + bounded concurrency:** First batch `N` items into chunks of `B` (collapsing `N` network calls into `N / B` bulk calls), then run `mapBounded(chunks, K, processChunk)` with `K = 4..8`.

### Rust (Tokio): `buffer_unordered(K)` / `buffered(K)`

Prefer `futures::stream` over `join_all(items.into_iter().map(...))` (which is Rust's unbounded `Promise.all` footgun):

```rust
use futures::stream::{self, StreamExt, TryStreamExt};

pub async fn process_chunks_bounded<T, R, E, F, Fut>(
    chunks: Vec<Vec<T>>,
    concurrency: usize,
    op: F,
) -> Result<Vec<R>, E>
where
    F: Fn(Vec<T>) -> Fut,
    Fut: std::future::Future<Output = Result<R, E>>,
{
    stream::iter(chunks)
        .map(op)
        .buffer_unordered(concurrency.max(1)) // use .buffered(k) if output order matters
        .try_collect()
        .await
}
```

---

## 3. Eliminating Quadratic (`O(N^2)`) In-Memory Work

Nested linear scans look instant at `N = 20` (`400` ops) and lock up a CPU core at `N = 20,000` (`400,000,000` ops).

### Common Hidden Quadratic Traps & `O(N)` Replacements

| Hidden `O(N^2)` trap | Why it blows up | `O(N)` replacement |
|---|---|---|
| `items.map(a => lookup.find(b => b.id === a.id))` | Linear scan inside loop | Pre-index once: `const byId = new Map(lookup.map(b => [b.id, b]))` -> `byId.get(a.id)` |
| `items.filter(x => !seenList.includes(x.id))` | Array `.includes()` scans every item | `const seen = new Set(seenList)` -> `!seen.has(x.id)` |
| `items.reduce((acc, x) => [...acc, f(x)], [])` or `{ ...acc, [x.k]: x.v }` | Allocates & copies the entire accumulator on every element (`O(N^2)` allocations + GC thrash) | Mutate a local array (`out.push(f(x))`) or `Map` (`out.set(x.k, x.v)`) inside the loop |
| `while (queue.length) { const x = queue.shift(); ... }` | `Array.shift()` shifts every remaining element left (`O(N)` per pop) | Track a read cursor (`for (let head = 0; head < queue.length; head++)`) or use a ring buffer (`VecDeque` in Rust) |
| Building grouped children with `parents.map(p => children.filter(c => c.parentId === p.id))` | Scans all `M` children for each of `N` parents (`O(N * M)`) | Single pass over `children` into `Map<ParentId, Child[]>` / `HashMap<ParentId, Vec<Child>>` (`O(N + M)`) |

### Rust Equivalent: Pre-Sized `HashMap` / `HashSet`

```rust
use std::collections::HashMap;

pub fn index_children_by_parent(children: Vec<Child>) -> HashMap<ParentId, Vec<Child>> {
    let mut grouped: HashMap<ParentId, Vec<Child>> = HashMap::with_capacity(children.len());
    for child in children {
        grouped.entry(child.parent_id).or_default().push(child);
    }
    grouped
}
```

*(Also pre-size `Vec::with_capacity(n)` and `HashMap::with_capacity(n)` when `N` is known to avoid repeated doubling reallocations and rehashes.)*

---

## 4. TypeScript Runtime Budgets (Edge Isolates, Node.js, Bun)

### Platform Subrequest Ceilings

Edge/serverless isolate runtimes enforce strict **per-invocation subrequest limits** (e.g., `50` subrequests on standard tiers, `1,000` on paid/unbound tiers; every `fetch`, KV, object-store, and remote DB HTTP call counts):

- Design every interactive endpoint to stay at **`<= 10–25` subrequests** regardless of `N` (never proportional to `N`).
- Collapse per-item remote calls into **1 bulk endpoint**, **1 DB query**, or **1 batched storage operation**.
- For large background jobs exceeding the subrequest ceiling, split into chunked queue messages / workflow steps where each invocation handles one bounded chunk `B`.

### Event-Loop Blocking Budget

JavaScript runtimes multiplex all concurrent requests on a single event-loop thread. Any synchronous CPU block >10 ms creates immediate **head-of-line blocking** for every in-flight request on that isolate/process.

- **Target:** Keep synchronous slices `< 2–5 ms` (hard ceiling `< 10 ms`).
- **Never run on the request event loop:**
  - `fs.readFileSync` / `fs.writeFileSync` / `zlib.gzipSync` / synchronous crypto (`pbkdf2Sync`, `scryptSync`).
  - `JSON.parse` or `JSON.stringify` on multi-MB payloads (a 10 MB JSON blob easily blocks the loop for 50–150 ms).
  - Unbounded regexes with nested quantifiers (catastrophic backtracking).
  - Tight `O(N)` loops over `100,000+` items without yielding.
- **Fixes:**
  - Use async/streaming APIs (`fs.promises`, `CompressionStream`, Web Crypto `subtle`, streaming NDJSON).
  - Offload pure CPU work (image/PDF transforms, large parsing, hashing) to `worker_threads` (Node/Bun) or dedicated compute workers.
  - For unavoidable medium-sized in-memory passes in Node/Bun, yield every `~1,000` items (`await new Promise(r => setImmediate(r))`).

---

## 5. Rust (Tokio) Runtime Budgets

Tokio schedules thousands of tasks cooperatively onto a small fixed pool of OS worker threads (typically equal to CPU cores). A task that computes without hitting `.await` monopolizes its worker thread and starves every task queued behind it.

### Cooperative Scheduling & Offloading Rules

1. **Microsecond poll budget:** Keep CPU work between `.await` points to **`< 10–100 microseconds`** (Tokio's cooperative guideline).
2. **Offload blocking I/O and medium CPU work to `spawn_blocking`:** Sync filesystem I/O, synchronous compression (`flate2`, `zstd`), large serde `JSON`/`CSV`/`Parquet` encode/decode, and password hashing (`argon2`) must run off the async worker threads:
   ```rust
   let parsed: ParsedBatch = tokio::task::spawn_blocking(move || {
       decode_and_validate_payload(&raw_bytes)
   })
   .await
   .expect("blocking task panicked")?;
   ```
3. **Separate heavy CPU parallelism onto a dedicated `rayon` pool:** Tokio's `spawn_blocking` pool can grow to hundreds of threads (designed for blocking syscalls, not CPU-bound compute). For CPU-intensive batch transforms, dispatch to a bounded `rayon::ThreadPool` and bridge the result back via `tokio::sync::oneshot::channel` so CPU work cannot oversubscribe cores.
4. **Keep state locks to microseconds — never hold across `.await`:**
   - Use `std::sync::Mutex` (or `parking_lot::Mutex`) for brief in-memory map/cache updates; scope the guard in a block `{ let mut g = state.lock().unwrap(); ... }` so it drops **before** any `.await`.
   - Use `tokio::sync::Mutex` only when protecting an actual async I/O handle (e.g., a shared stream/connection), and still avoid holding it during slow network calls where message-passing via a bounded `mpsc` actor channel is cleaner.
   - Prefer lock-free atomics (`AtomicU64`) or sharded maps (`DashMap`) for high-contention read/write counters and hot caches.

---

## 6. Realistic-`N` Scale & Budget Verification Harness

Every list, batch, sync, or fan-out feature must ship with an automated **scale budget test** — not just a unit test with `N = 2`.

### What to Assert

1. **Operation count budgets (hard assertions):** Wrap your DB client, object-store adapter, and outbound HTTP client with a lightweight test spy that counts calls and total bytes read/written.
2. **Scaling slope check (`N = 10` vs. `N = 1,000`):**
   - For an `O(1)` interactive path (list/summary/detail): `calls(N=1000) == calls(N=10)` (flat).
   - For an `O(N)` chunked batch (`B = 100`): `calls(N=1000) <= Math.ceil(1000 / 100) + constant_overhead` — catches hidden `O(N^2)` reload loops immediately!
3. **Skewed fixture (whale entity):** Include one outlier entity holding `10x–100x` average items so hot-key and large-aggregate paths are exercised before production.
4. **Client-side latency histogram:** Under concurrent test load against `http://127.0.0.1:8080/...`, record every request duration into a histogram and assert `p95` and `p99` ceilings directly (never average per-worker percentiles).

### Example TypeScript Budget & Slope Test

```ts
import { describe, expect, it } from "vitest";

interface IoBudgetCounters {
  dbQueries: number;
  blobGets: number;
  blobPuts: number;
  bytesRead: number;
  bytesWritten: number;
}

describe("listItems scaling budget", () => {
  it("stays O(1) I/O from N=10 to N=1000 without hydrating blobs", async () => {
    const runAtScale = async (n: number): Promise<IoBudgetCounters> => {
      const counters: IoBudgetCounters = {
        dbQueries: 0,
        blobGets: 0,
        blobPuts: 0,
        bytesRead: 0,
        bytesWritten: 0,
      };
      const env = await seedSkewedFixture({ itemCount: n, blobBytesEach: 32_768, counters });
      const page = await listItems(env.ctx, { tenantId: env.whaleTenantId, limit: 50 });
      expect(page.items).toHaveLength(Math.min(n, 50));
      return counters;
    };

    const small = await runAtScale(10);
    const large = await runAtScale(1_000);

    // O(1) list endpoint: zero blob GETs, flat DB query count, bounded bytes
    expect(large.blobGets).toBe(0);
    expect(large.dbQueries).toBeLessThanOrEqual(2);
    expect(large.dbQueries).toBe(small.dbQueries);
    expect(large.bytesRead).toBeLessThan(128 * 1024);
  });
});
```

### Example Batch Write-Amplification Test (Catches `O(N^2)` Aggregate Reloads)

```ts
it("applies 500 batch mutations with O(1) aggregate reloads and linear bytes", async () => {
  const counters = createCounters();
  const env = await seedAggregateFixture({ initialBytes: 64_000, counters });
  const mutations = Array.from({ length: 500 }, (_, i) => makeMutation(i));

  await applyItemsToAggregate(env.store, env.accountId, mutations);

  // Must NOT reload/rewrite once per item (500 GETs / 500 PUTs)
  expect(counters.blobGets).toBe(1);
  expect(counters.blobPuts).toBe(1);
  expect(counters.bytesWritten).toBeLessThan(256 * 1024);
});
```

### Hard Rule: Never Bump Timeouts to Hide Slow Code

When a realistic-`N` test or production job hits a timeout, **do not raise the timeout**. A timeout hit at realistic `N` is almost always an algorithmic or amplification bug (`N+1` I/O, `O(N^2)` aggregate reloads, unbatched serial `await`, scatter-gather across shards, or event-loop starvation). Profile the subrequest counts, bytes transferred, and CPU flamegraph, and fix the complexity to `O(1)` or chunked `O(N)`.
