# Clocks, Pauses, Leases, Fencing Tokens, and ID Ordering

Deep reference for building fault-tolerant leases, timeouts, causal ordering, and ID generation in distributed systems. Grounded in *Designing Data-Intensive Applications (2nd ed.)*, Chapters 9–10.

---

## 1. Unreliable Networks and Partial Failure Ambiguity

In a shared-nothing network, every absent reply has four indistinguishable causes:
1. The request packet was dropped in transit.
2. The request is stuck in a switch, OS, hypervisor, or receiver queue.
3. The remote node crashed before or after processing the request.
4. The response packet was dropped or delayed on the return path.

### Operational Consequences
- **TCP does not prove application processing:** A TCP `ACK` only proves the remote **OS kernel** buffered the bytes. If the application crashes before parsing or committing, TCP never knows. Only an explicit application-level acknowledgment proves completion.
- **Timeouts are double-edged:** Network delays are unbounded because packet-switched networks dynamically share bandwidth. Overly short timeouts cause **false-positive failure detection**: declaring a slow-but-alive node dead transfers its workload to peer nodes, pushing them into overload and triggering a cascading failure. Determine timeouts experimentally from measured p99/p99.9 latency distributions or adaptive failure detectors (e.g., Phi Accrual) rather than guessing constants.
- **Assume gray ("limping") failures:** Nodes frequently continue answering lightweight health checks while failing real queries due to disk stalls, memory pressure, or packet loss. Design timeouts, retries with idempotency, and circuit breakers for partial degradation, not just clean crash-stop failures.

---

## 2. Process, GC, and VM Pauses

Any process in a non-real-time server environment can stop executing for seconds or minutes between **any two lines of code**, with zero notification upon resuming:

- **Garbage collection:** Stop-the-world pauses (even modern low-latency collectors can spike under allocation pressure or heap compaction).
- **Virtualization:** Hypervisor VM suspension during live migration or CPU overcommit steals cycles unpredictably.
- **OS & I/O stalls:** Synchronous disk I/O (including lazy class/binary loading), swap thrashing, OS preemption, or `SIGSTOP`.

### Why Local Lease Checks Always Fail

```text
// UNSAFE: Classic check-then-write lease race
if (lease.isValid()) {         // <-- Thread freezes here for 20s (GC / VM migration)
                               //     Lease expires; Node B acquires lease and writes
    storage.write(newState);   // <-- Node A wakes up and silently corrupts Node B's state!
}
```

Checking `lease.isValid()` locally is a **courtesy optimization** to skip obviously doomed work — it provides **zero safety**.

---

## 3. Monotonic Clocks vs Time-of-Day (Wall) Clocks

Every machine exposes two fundamentally different clocks. Mixing them up causes subtle, catastrophic bugs.

| Clock Type | Behavior | Safe Uses | Unsafe Uses |
| :--- | :--- | :--- | :--- |
| **Monotonic Clock** | Guaranteed never to jump backward on one machine; NTP may gently slew its tick rate, never step it | Measuring elapsed durations, request timeouts, retry budgets, local rate-limit windows, cache TTLs | Comparing timestamps across two different machines; persisting across restarts |
| **Time-of-Day (Wall) Clock** | Synchronized to UTC via NTP; **can jump backward or forward** on NTP resets, leap seconds, or VM clock jumps | Human-readable logs, UI display, coarse calendar dates, cross-machine approximate timestamps | Measuring durations (`t2 - t1` can be negative!), ordering events, Last-Write-Wins conflict resolution |

### Monotonic Clock APIs by Language

| Runtime | Use (Monotonic) | Ban for Durations (Wall Clock) |
| :--- | :--- | :--- |
| **JavaScript / TypeScript** | `performance.now()` or Node `process.hrtime.bigint()` | `Date.now()`, `new Date().getTime()` |
| **Rust** | `std::time::Instant::now()` | `std::time::SystemTime::now()` |
| **Go** | `start := time.Now(); time.Since(start)` (carries monotonic reading in-process; stripped on serialize) | Parsing serialized `time.Time` to measure elapsed durations |
| **Python** | `time.monotonic()` / `time.perf_counter()` | `time.time()`, `datetime.now()` |
| **Java / JVM** | `System.nanoTime()` | `System.currentTimeMillis()` |
| **C / POSIX / Linux** | `clock_gettime(CLOCK_MONOTONIC, ...)` | `gettimeofday()`, `CLOCK_REALTIME` |

### Why Wall-Clock Timestamps Break Last-Write-Wins (LWW)
Quartz oscillators drift (up to ~200 ppm, or ~6 ms every 30 s between resyncs), and NTP accuracy is bounded by asymmetric network round-trip times (often tens to hundreds of milliseconds). Because clock uncertainty exceeds datacenter network latency:

1. Client A writes `x = 1` on Node 1 (whose clock is 50 ms fast -> timestamp `100.050`).
2. Client B reads `x = 1` and causally increments to `x = 2` on Node 2 (true clock -> timestamp `100.010`).
3. Under LWW (e.g., Cassandra/ScyllaDB client timestamps), `100.050 > 100.010`, so `x = 2` is **silently dropped with no error**. Node 2 cannot overwrite Node 1's key until the clock skew elapses.
4. LWW also cannot distinguish fast sequential writes from truly concurrent writes.

**Safe time handling across nodes:**
- Treat wall-clock readings as **confidence intervals** `[earliest, latest]`, never exact instants (Google Spanner's TrueTime and Amazon ClockBound expose this interval explicitly; Spanner waits out the uncertainty window before committing read-write transactions to guarantee causal non-overlap).
- Actively monitor NTP offset across all nodes and remove/quarantine nodes whose drift breaches your alert threshold.
- Use **logical clocks**, **version vectors**, or **OCC revision counters** instead of wall clocks for ordering and conflict resolution.

---

## 4. Leases, Zombies, and Storage-Enforced Fencing Tokens

A **zombie** is a former leaseholder that paused or lost connectivity and continues sending writes after another worker acquired the lease.

**Why killing the old node (STONITH) fails:** Power-cycling or disconnecting a suspected zombie cannot stop packets already queued in network switches or storage buffers, and during a bidirectional partition nodes can shoot each other down.

### The Fencing Token Protocol

```text
Lock Service (consensus)          Worker 1 (paused)         Worker 2 (new)             Storage Layer
       |                                 |                        |                         |
       |--- lease + token 33 ----------->|                        |                         |
       |                                 | (GC pause / stalls)    |                         |
       |   [lease 33 expires]            |                        |                         |
       |--- lease + token 34 ------------------------------------>|                         |
       |                                 |                        |-- immediate write(34)-->| (stores max=34)
       |                                 |                        |<-- OK ------------------|
       |                                 | (wakes up as zombie!)  |                         |
       |                                 |--- write(token=33) ----------------------------->| REJECT (33 < 34)
```

### Implementation Rules
1. **Generate strictly monotonic tokens from consensus or a single authority:**
   - **etcd:** use lease creation/key `mod_revision` (monotonically increasing 64-bit integer).
   - **ZooKeeper:** use `zxid` or lock node `cversion`.
   - **PostgreSQL / SQL DB:** atomically increment a `fencing_token BIGINT` column on the lease row inside a transaction when granting or taking over an expired lease.
2. **Fence immediately on lease acquisition:** As soon as a new leaseholder acquires token `N`, it **must immediately issue a write with token `N` to the storage service**. Once that write completes, every zombie with token `< N` is permanently fenced off.
3. **Enforce the token in the storage layer on EVERY write:**
   - **Multi-write lease session** (same leaseholder makes multiple writes under token `N`): accept only if `incoming_token >= stored_token`, updating `stored_token = incoming_token`:
     ```sql
     UPDATE resource_state
     SET data = $payload, fencing_token = $token
     WHERE resource_id = $id AND fencing_token <= $token;
     -- 0 rows updated => fenced out (zombie); step down immediately!
     ```
   - **Single-shot operation token** (unique token per command): require strict inequality `WHERE fencing_token < $token`.
   - **Object storage:** store token in metadata / object key ordering or verify via conditional write (`If-Match` ETag) against a manifest holding `fencing_token`.
   - **Leaderless LWW stores (DDIA 2nd ed. Ch. 9):** encode the monotonic fencing token in the **most significant bits** of the client-assigned timestamp so any write from token `34` numerically outranks any later-arriving write from zombie token `33`, and quorum reads + read repair converge to the newer leaseholder's value.
4. **Distinguish efficiency locks from correctness locks:**
   - **Efficiency** (avoiding duplicate expensive work where occasional double execution is harmless): a simple Redis lease with TTL is fine.
   - **Correctness** (preventing data corruption, double charging, split-brain writes): **must** use a consensus-backed lock service + storage-enforced fencing tokens.

---

## 5. Linearizability: When to Pay for It and When to Skip It

**Linearizability** (strong / atomic consistency) creates the recency illusion of a single copy of data: once a write completes — or once *any* client observes the new value while the write is still in flight — **all** subsequent reads by **any** client must observe that value or newer (never flipping back to the old value).

### When Linearizability Is Mandatory
- **Distributed locks, leases, and leader election** (single authority at any instant).
- **Hard global uniqueness constraints** (registering unique usernames, claiming unique IDs — equivalent to atomic Compare-and-Set).
- **Cross-channel timing dependencies:** If Service A writes a blob to Storage and then sends a "ready" message over a Queue to Worker B, a non-linearizable Storage layer can cause Worker B to read stale/missing data because the Queue outraced Storage replication.

### The Real Cost of Linearizability
- **Always-on latency tax:** Provably proportional to network delay uncertainty — even when zero nodes fail. In consensus clusters (Raft/Paxos), even **linearizable reads** must verify with a quorum (or bounded leader lease) that the node is still leader; reading locally from a stale leader violates linearizability.
- **Partition unavailability:** Under a network partition, minority replicas cannot talk to a quorum and must refuse reads/writes.
- **Coordination services are not databases:** Run etcd/ZooKeeper on a small fixed cluster (3 or 5 nodes) for small, slow-changing coordination state (locks, shard assignments, config updated on minutes/hours scale). Never use them for high-frequency data writes or high-availability service discovery (where cached DNS/registries with TTLs are faster and more resilient).

**Skip linearizability when** staleness is tolerable (timeliness can lag) and integrity is protected via idempotency, constraints, or compensation workflows (e.g., overbooking with apology/refund).

---

## 6. ID Generators and Causal Ordering

Choosing the wrong ID scheme breaks sorting, B-tree locality, or causal snapshots:

| Generator | Ordering Guarantee | Multi-Node Scalability | Limitations & Traps |
| :--- | :--- | :--- | :--- |
| **Single-node `BIGSERIAL` / auto-increment** | Strict creation order on one node | Low (single bottleneck, cross-region RTT, SPOF) | Async failover to lagging follower can **reuse IDs**, corrupting external caches/systems referencing those IDs (classic MySQL/Redis disclosure bug) |
| **Sharded / preallocated blocks** | None across shards | High | Numeric order no longer reflects creation time |
| **UUIDv4 (random)** | None | Infinite (local) | 128-bit; random inserts cause severe B-tree page splits / cache thrashing |
| **UUIDv7 / ULID / Snowflake / ObjectID** | Approximate wall-clock order (B-tree friendly) | High (local / per-node) | **Not linearizable, not causally ordered** — clock skew and NTP steps can assign an earlier ID to a causally later event |
| **Lamport Timestamps `(counter, node_id)`** | Total order **consistent with causality** (`A -> B => ts(A) < ts(B)`) | High (piggybacked on messages) | Cannot distinguish concurrent vs causal events when counters differ; cannot query by calendar date; **not linearizable** |
| **Hybrid Logical Clocks (HLC)** | Causal order + stays close to wall clock (fast nodes pull peers forward on communication) | High | Suitable for MVCC snapshot timestamps, **but NOT linearizable across non-communicating write paths**: if a user revokes permission in DB 1 and uploads a photo in DB 2 without the write paths exchanging HLCs, a reader's MVCC snapshot can see the new photo under old permissions! |
| **Version Vectors** | Exact causal partial order (detects true concurrency vs overwrites) | Medium (`O(replicas)` size) | Needed for leaderless / multi-leader sibling conflict detection |

**Fundamental limit of ID generators & clocks:** Neither logical clocks nor linearizable ID generators can implement fault-tolerant locks or uniqueness constraints. Knowing whether your timestamp is the smallest requires hearing from *every* other node — a single crashed node halts the protocol. Fault-tolerant locks and uniqueness always reduce to **consensus** (or linearizable atomic CAS).
