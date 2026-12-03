# Fan-Out, Skew, Sharding & Tail-Latency Amplification

Grounded in *Designing Data-Intensive Applications (2nd ed.)* Chapters 2 and 7, this reference covers how queueing, fan-out multiplicity, power-law skew, and shard routing shape application latency and throughput at scale.

---

## 1. Response Time, Queueing & Percentiles (DDIA Ch. 2)

### Separate Response Time, Service Time, Latency & Throughput

- **Response time:** Total wall-clock delay the **client** observes from sending the request to receiving the full answer (service time + queueing + network + serialization).
- **Service time:** Time the server actively spends processing the request.
- **Latency:** Catchall for passive waiting time when a request is *not* being actively processed (network transit, socket accept queues, thread-pool/event-loop queues).
- **Throughput:** Requests or bytes processed per second; drives infrastructure capacity and cost.

### Queueing & Head-of-Line Blocking

When utilization stays well below saturation, response time stays close to service time. As throughput approaches hardware capacity, **queueing delays explode nonlinearly**. Because a server executes only a bounded number of tasks concurrently (CPU cores, worker threads, single-threaded JS event loop), a small fraction of slow requests stalls subsequent fast requests behind them — **head-of-line blocking**. Always measure response times from the **client side**, because server-side timers miss queueing before the handler even starts.

### Percentiles Over Averages & Histogram Aggregation

- **Averages lie:** A mean of 80 ms hides a `p99` of 4 seconds. Track `p50` (median), `p95`, `p99`, and—for consumer/B2B platforms where heavy accounts drive revenue—`p99.9`.
- **Why the tail hits your best users (DDIA Ch. 2):** Amazon targeted `p99.9` for internal services because the slowest 0.1% of requests disproportionately belonged to customers with the largest order histories — their most valuable accounts.
- **Know where optimization stops paying off:** Optimizing `p99.99` (1 in 10,000) typically hits diminishing returns because external noise (OS scheduling, packet loss, GC) dominates.
- **Never average percentiles:** Averaging `p99` across servers or across 1-minute windows is mathematically meaningless. Always store and **merge raw histograms** (e.g., HDRHistogram or OpenTelemetry exponential histograms) before computing aggregate percentiles.

---

## 2. Tail-Latency Amplification Math (DDIA Ch. 2)

When one end-user request depends on `k` parallel backend calls (microservices, storage shards, object-store GETs, downstream APIs), the request cannot finish until the **slowest** call returns. Assuming independent calls where each call has probability `p` of being slow:

$$P(\text{end-user request slow}) = 1 - (1 - p)^k$$

| Parallel fan-out `k` | Each call `p = 0.001` (`p99.9`) | Each call `p = 0.01` (`p99`) | Each call `p = 0.05` (`p95`) |
|---:|---:|---:|---:|
| `1` | `0.10%` | `1.00%` | `5.00%` |
| `5` | `0.50%` | `4.90%` | `22.62%` |
| `10` | `1.00%` | `9.56%` | `40.13%` |
| `20` | `1.98%` | `18.21%` | `64.15%` |
| `50` | `4.88%` | `39.50%` | `92.31%` |
| `100` | `9.52%` | `63.40%` | `99.41%` |
| `200` | `18.14%` | `86.60%` | `99.996%` |

*(If calls share a contending resource or hot shard, delays are positively correlated and tail latency is even worse than the independent lower bound above.)*

### Algorithmic Levers to Shrink `k`

1. **Coalesce keys into batched RPCs:** Replace `k` single-key lookups with 1 batched lookup (or 1 per touched shard).
2. **Precompute derived read views:** Turn a `k`-source read merge into a single `O(1)` materialized lookup.
3. **Eliminate cross-shard scatter-gather:** Carry the partition key on hot read paths so reads hit 1 shard (`k = 1`) instead of all `S` shards (`k = S`).
4. **Deduplicate repeated sub-calls within a request:** Request-scoped batching/memoization (DataLoader pattern) collapses duplicate lookups for the same user/entity ID across resolvers.

---

## 3. Fan-Out-on-Read vs. Fan-Out-on-Write vs. Hybrid (DDIA Ch. 2)

DDIA Ch. 2's social-network home timeline case study quantifies the core trade-off:

- **Fan-out-on-read (polling/merge at read time):** 10M online users polling every 5s = `2M` timeline queries/sec × `200` avg followed accounts = **400M per-sender post lookups/sec** — and catastrophic latency for users following tens of thousands of accounts.
- **Fan-out-on-write (materialized timelines):** `5,800` posts/sec × `200` avg followers = **~1.16M timeline writes/sec** — a `~340x` drop in total lookup/write operations, fast `O(1)` reads, and native support for server-push notifications instead of polling.
- **The power-law outlier trap & asymmetric fix:**
  - **Heavy consumers** (a user following tens of thousands of active accounts): their materialized timeline receives extreme write rates, but they will never read every post. **Dropping/sampling** a fraction of writes to their view protects the system acceptably.
  - **High-fan-out producers ("celebrities" / whale accounts)** followed by millions: dropping writes is **unacceptable** because followers expect delivery, yet writing to millions of timelines causes massive write spikes and delivery lag. **Hybrid solution:** materialize writes for normal accounts (`followers <= threshold`), store celebrity posts separately, and **merge celebrity posts at read time** with the user's materialized timeline.

### Choosing the Fan-Out Strategy

| Workload shape | Best strategy | Why |
|---|---|---|
| High read:write ratio (`>= 10:1`), bounded fan-out (`k <= few thousand`) | **Fan-out-on-write** (materialized view) | Moves `O(k)` work off the latency-sensitive read path; `O(1)` reads |
| Write-heavy (`writes >= reads`) or tiny bounded fan-out (`k <= 5`) | **Fan-out-on-read** (lazy query/merge) | Avoids maintaining materialized views that are rarely read |
| Read-heavy + **power-law skew** (median `k` small, max `k` huge) | **Hybrid** (fan-out-on-write below threshold + merge-on-read for whales) | Keeps both read latency and worst-case write amplification bounded |

```ts
// Hybrid read path: 1 materialized timeline fetch + bounded merge of followed whales
async function loadHomeFeed(userId: string, limit: number): Promise<FeedItem[]> {
  const [materialized, followedWhales] = await Promise.all([
    feedStore.getMaterialized(userId, limit),
    followStore.getFollowedWhaleIds(userId), // small set (e.g., <= 20)
  ]);

  if (followedWhales.length === 0) return materialized;

  // Single batched multi-key fetch for whale posts (not N serial calls)
  const whalePosts = await postStore.getRecentByAuthorsBatch(followedWhales, limit);
  return mergeSortedDescending(materialized, whalePosts, limit);
}
```

---

## 4. Sharding, Multitenancy & Hot-Key Skew (DDIA Ch. 7)

### When NOT to Shard (DDIA Ch. 2 & Ch. 7)

- Prefer a single-node database as long as data volume and write throughput fit comfortably (with headroom for the next `10x` growth). Read-only pressure is usually solved far more cheaply with caching, narrow projections, or read replicas.
- Sharding locks you into a **partition key** that is painful to change, turns queries missing the partition key into expensive all-shard scans, and turns cross-shard writes into slow distributed transactions.

### Multitenancy & Whale Tenants (DDIA Ch. 7)

Sharding by `tenant_id` (packing small tenants into shared shards and placing large tenants or cells on dedicated shards) gives strong resource and fault isolation. Two application scaling traps to design for up front:

1. **Whale tenant growth:** A single enterprise tenant can outgrow one node/shard. Avoid assuming every tenant fits on one partition forever; make compound keys `(tenant_id, sub_bucket)` feasible for high-volume tables/streams.
2. **Cross-tenant features:** Global search, cross-org reports, or admin rollups cannot run as single-shard queries — materialize them asynchronously into an analytical/derived store.

### Consistent Hashing Does Not Eliminate Skew (DDIA Ch. 7)

Even when a hash function distributes **keys** uniformly across shards, **load** can remain severely skewed for two reasons:
1. **Request-rate skew:** One viral/celebrity key receives 100x–10,000x normal QPS.
2. **Data-volume skew:** One tenant or bucket holds 100x more rows/bytes than average.

In extreme skew, 9 of 10 shards sit idle while 1 hot shard saturates and cascades tail latency.

### Hot-Key Mitigations & Exact Trade-Offs

| Skew type | Mitigation | Cost / caveat (DDIA Ch. 7) |
|---|---|---|
| **Write-hot key** (counter, viral post reactions, ingest stream) | **Key salting:** append random suffix `00..99` to split writes across `M` shards | **Read amplification:** readers must fetch & merge all `M` derived keys. Does **not** reduce per-shard read load. Requires hot-key registry/bookkeeping so ordinary keys aren't penalized. |
| **Isolated hot key or whale tenant** | **Range / hash-range splitting:** place the hot key on its own dedicated shard/machine | Requires range-capable sharding and careful rebalancing; avoid coupling aggressive automatic rebalancing with failure detection (false-positive overload can shift data and cascade — DDIA Ch. 7). |
| **Read-hot key** (popular config, celebrity profile, viral item) | **Read replication + L1 in-process micro-cache** (short TTL + single-flight) | Tolerate brief bounded staleness; salting will NOT fix read-hot load. |

---

## 5. Scatter-Gather Traps in Secondary Indexes (DDIA Ch. 7)

Secondary indexes don't map cleanly to primary-key shards. Both strategies carry distinct scaling cliffs:

### Local (Document-Partitioned) Secondary Indexes
- **How it works:** Each shard indexes only its own records. Writes touch **1 shard**.
- **Scaling trap:** Any query without the primary partition key must **scatter-gather to all `S` shards** and merge results.
  - **Tail-latency amplification:** Every query waits on the slowest of all `S` shards (`k = S`).
  - **Zero query-throughput scaling:** Adding shards increases storage capacity, **not QPS**, because every shard still executes every query!
- **Rule:** Never rely on unpartitioned scatter-gather queries for high-QPS interactive endpoints. Always include the partition key (`tenant_id`, `account_id`) in the query predicate.

### Global (Term-Partitioned) Secondary Indexes
- **How it works:** The index itself is sharded by the indexed attribute value (e.g., `status` or `tag`). Single-predicate index lookups hit **1 index shard**.
- **Hidden traps:**
  1. **Record hydration fan-out:** Reading IDs hits 1 index shard, but fetching full records for `M` returned IDs fans out across all primary shards owning those IDs. **Fix:** project the display columns directly into the global index (covering projection) so list views don't hydrate primary records.
  2. **Multi-term `AND` bandwidth:** Intersecting `color = red AND make = honda` across different index shards requires shipping potentially long postings lists over the network.
  3. **Write cost & staleness:** Updating a document updates multiple index shards—either via slow distributed transactions or asynchronously (meaning global-index reads can lag behind recent writes).

---

## 6. Caching & Invalidation Trade-Offs

In DDIA Ch. 1's taxonomy, a cache is **derived data** — it accelerates reads and can always be reconstructed from the system of record.

| Pattern | Best for | Scaling pitfalls to guard against |
|---|---|---|
| **Cache-aside (lazy)** | Read-heavy point lookups with skewed popularity (Zipf working set) | **Miss stampede** on hot-key expiry -> deduplicate concurrent misses in-process (**single-flight**) and add small jitter to TTLs. |
| **L1 in-process micro-cache (1–30s TTL)** | Ultra-hot read keys (feature flags, tenant metadata, celebrity headers) | Bound entry count & max byte size strictly (LRU/TinyLFU) to prevent OOM; never cache per-user unbounded blobs in app RAM. |
| **Write-through / CDC-driven refresh** | Materialized read views where stale reads hurt UX or cache misses are expensive | Never maintain multi-key caches via ad-hoc dual writes; drive invalidation/refresh from the DB change log or versioned cache keys (`entity:<id>:v<version>`). |
| **Negative caching** | Repeated lookups for missing keys (bots, invalid IDs) | Keep short TTL (seconds) and cap cache capacity so random-ID scans cannot evict the real working set (**cache pollution**). |

**Rule:** Never use caching to mask an `O(N^2)` algorithm or an N+1 loop. A cold cache or hot-key miss will immediately re-expose the underlying cliff. Fix the uncached complexity to `O(1)`/`O(N)` first, then cache to reduce constant factors and protect hot keys.
