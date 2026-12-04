# Five Resources, Wall-Clock Accounting, and the USE / TSA Methods

This reference synthesizes Richard L. Sites's wall-clock resource model (*Understanding Software Dynamics*) with Brendan Gregg's systematic bottleneck frameworks (*Systems Performance, 2nd Edition*).

## 1. Sites's Three Execution States and Transaction Timeline Model

Within the elapsed wall-clock time of any transaction on a server, execution falls into exactly three mutually exclusive states (Sites, Ch. 20):

1. **Running normally** — Executing expected user/kernel code at normal IPC. If total CPU time is still excessive, the code is **executing too much** (extra work / unintended branches, Ch. 21), which usually reproduces offline on an idle test machine.
2. **Running slowly** — Executing the *same* code path at lower speed (Ch. 22). Caused by shared-hardware interference (L1/L2/L3 cache eviction, memory-bus saturation, hyperthread functional-unit contention), reduced CPU clock frequency (up to ~5x slower), or slow wakeup from deep power-saving states. Detected via **IPC drops** over microsecond spans.
3. **Not running at all (waiting)** — Blocked or descheduled while waiting on one of the **five fundamental shared resources** (four hardware + one software, Ch. 1.8), or on explicit timers, pipes, or software queues.

### KUtrace Transaction Timeline Thinking (Sites, Ch. 19–20)
Even without kernel patches, reason about every slow transaction as a 100%-accounted timeline comparing a **normal** run against a **slow** run:

```text
Normal (fast):      [==== user (high IPC) ====]
Executing too much: [======== extra user code / errant branch ========]
Executing slowly:   [~~~~ same code at low IPC (cache/clock/HT) ~~~~~~]
Waiting (resource): [==run==]---D(disk)---[=run=]-C(cpu)-[==run==]---L(lock)---[=run=]
Parallel serialized (imagined parallel, actually sequential):
  Thread 1:         [====== work A ======]
  Thread 2:         ---------L(lock)---------[====== work B ======]
```

Assign every non-execution gap to the **wakeup event** that made the thread runnable again (Sites, Ch. 19.4):
- Disk soft-interrupt handler (`BH:block`) -> **Waiting for Disk** (`D`).
- Page-fault completion / page-table manipulation wakeup -> **Waiting for Memory** (`M`).
- Network softirq / socket receive wakeup -> **Waiting for Network** (`N`).
- `futex` unlock wakeup -> **Waiting for Lock** (`L`).
- Gap *between* any wakeup and the thread actually resuming on a core -> **Waiting for CPU** (`C`).

## 2. Failure Signatures Across the Five Fundamental Resources

### Resource 1: CPU (Sites, Ch. 22–23)
- **Contention:** All cores busy, run-queue queueing, or cgroup CPU quota throttling.
- **"Waiting for nothing" (invisible scheduler stalls):** Linux CFS is not strictly fair (5 compute threads on 4 cores can finish ~13% apart) and is not always work-conserving. Rigid core affinity can stall a runnable thread for **1.7–11.9 ms** waiting on its previous core while other cores sit completely idle—a terrible trade to save ~50 us of L3 cache refill.
- **Power states & Half-Optimal Principle:** Putting cores into deep C-state sleep too aggressively delays wakeups. Sites's Half-Optimal Principle states: when exiting a wait state costs time `T`, spin for time `T` before sleeping so worst-case CPU cost is at most 2x optimal.

### Resource 2: Memory (Sites, Ch. 3, 24; Gregg, Ch. 7)
- **Paging & swapping:** Major page faults fetching swapped-out anonymous pages produce **~100x slowdowns**. Production latency-sensitive services should enforce memory limits to avoid swapping entirely.
- **Hidden memory waits:** Even *minor* page faults resolved in RAM burn significant CPU; concurrent `mprotect` + `page_fault` page-table updates block freshly spawned threads; synchronous direct memory reclaim (`drsnoop`) stalls allocations under pressure; remote NUMA memory fetches depress IPC.

### Resource 3: Disk / SSD (Sites, Ch. 5, 25; Gregg, Ch. 8–9)
- **Logical vs. physical I/O:** File-system page caches and asynchronous writeback decouple logical latency from physical disk stats. Background flushes distort disk metrics while synchronous `fsync`/`fdatasync` and cache misses hit request latency directly.
- **Hardware substructure:** Individual 4 KB block timestamps expose bimodal latency (electronic buffer hits vs. mechanical/flash reads) and write-buffer drain interference where intermixed writes spike read latency.

### Resource 4: Network & Multi-Machine RPC Slop (Sites, Ch. 6–7, 26; Gregg, Ch. 10)
- **Client vs. server latency & RPC slop:** Always specify both endpoints. Record four timestamps—Client Send (`T1`), Server Receive (`T2`), Server Send (`T3`), Client Receive (`T4`)—and compute:
  ```text
  Client: T1 (send) --------------------------------------------> T4 (recv)
  Server:              T2 (recv) === server work ===> T3 (send)
  slop = (T4 - T1) - (T3 - T2)   # wire transit + retransmits + client/server queueing
  ```
- **Call-tree reconstruction & clock skew:** Assign every RPC a pseudorandom `rpc_id` (plus `parent_rpc_id` for fan-out sub-RPCs). Do not trust NTP wall clocks to align microsecond traces across servers—clocks drift by tens of milliseconds; use minimum-slop RPC pairs in post-processing to bound cross-host clock offset and drift slope.
- **Hidden network stalls:** Default **200 ms** TCP retransmit timeouts inside a sub-millisecond datacenter LAN, NIC interrupt coalescing, ring-buffer drops, and client-side scheduling delays invisible on server dashboards.

### Resource 5: Software Critical-Section Locks (Sites, Ch. 27; Gregg, Ch. 5)
- **Spin-then-block:** High-performance locks spin briefly (~5 us, matching two context switches) before sleeping in `futex(wait)` to stay within 2x optimal CPU cost.
- **Pathologies:** **Lock capture / starvation** (one thread re-acquiring a hot lock repeatedly), **lock saturation**, and holding locks across syscalls or blocking I/O.
- **Mitigation ladder (Sites, Ch. 27):** (1) fix lock capture/fairness, (2) shard into multiple locks, (3) move non-shared work outside the critical section, (4) switch read-heavy state to RCU or lock-free snapshots.

### Timers and Software Queues (Sites, Ch. 28–29)
- Periodic cron tasks steal CPU unpredictably; hardcoded inline delays and legacy timeouts age badly; bursty arrivals into multi-stage worker queues cause non-linear queueing blowups even at modest average arrival rates.

### Order-of-Magnitude Latency Reference (Sites Table 1.1 & Gregg Table 2.2)

| Operation | Typical Latency | Order of Magnitude |
|---|---|---|
| CPU cycle (~3.5 GHz) / L1 cache hit | `0.3–1 ns` | `O(1) ns` |
| Branch mispredict / L2–L3 cache hit | `3–10 ns` | `O(10) ns` |
| Uncontended mutex / Main memory (DRAM) | `25–100 ns` | `O(100) ns` |
| Context switch / NVMe flash SSD I/O | `2–100 us` | `O(10) us` |
| Same-datacenter network RTT | `0.5 ms` | `O(1) ms` |
| Rotational disk seek / 1 MB sequential disk | `1–20 ms` | `O(10) ms` |
| Cross-continent RTT / LAN TCP retransmit | `40–200 ms+` | `O(100) ms` |

## 3. Tail Latency, Distributions, and Observation Budgets

- **Execution skew (Sites, Ch. 1.3):** When one request fans out to 100 parallel sub-requests, the **99th percentile** slowest sub-request sets total latency.
- **Headroom for interactive workloads (Sites, Ch. 1.1):** Batch software thrives at 98% CPU, whereas transaction servers break tail SLAs when average CPU leaves no headroom for 3x short bursts (e.g., 36% busy sustains tail goals where 72% collapses them).
- **Why medians, means, and maxes fail (Sites, Ch. 1.4 & Ch. 9):** Multi-modal distributions (cache hit vs. disk vs. timeout) hide behind medians; maximums reflect one recovered hardware error. Track **p50, p95, p99, p99.9** plus histograms.
- **Why coarse intervals hide stalls (Sites, Ch. 9.1–9.2; Gregg, Ch. 6.7.2):** "7 req/sec" over 5 s can hide 17 req in 1 s or 7 req in 100 ms (70 req/sec burst); 1-second CPU line charts hide 100 ms full-database lock freezes visible immediately in subsecond-offset heat maps.
- **Log-binned exemplars (Sites, Ch. 9.5 & 9.9):** Linear x-axes crush normal peaks; pure log x-axes distort `<10 ms` and Gaussian humps. Keep **power-of-2 log bins** (or piecewise-linear axes) with **~3 recent exemplars per bin** aligned at `t = 0`:
  - Shared traits across slow exemplars (large payload, cold key, extra branch) -> transaction-specific work.
  - Identical-looking slow exemplars -> **innocent bystanders** of external interference; switch to timelines/traces.
- **Observation overhead rules (Sites, Ch. 6.9 & Ch. 13):** Budget **<1% CPU and memory**; calculate bytes/event up front (10,000 RPC/s x 100 B binary = 1 MB/s vs. 1,000 B ASCII = 10 MB/s), use per-CPU buffers to avoid observer lock contention, and continuously monitor observer overhead.

## 4. Gregg's USE Method (Utilization, Saturation, Errors)

Sweep every resource in **Errors -> Saturation -> Utilization** order (Gregg, Ch. 2.5.9 & Appendix A):
1. **Errors first:** Quick, objective, and errors trigger slow retries/timeouts.
2. **Saturation second:** Queued work beyond capacity. **Any non-zero saturation is actionable**, even at low average utilization (bursts hit 100% inside the averaging interval).
3. **Utilization third:** % time busy (CPU/disk/NIC) or % capacity used (RAM/FDs); >60–70% signals likely hidden burst saturation.

| Resource | Errors (Check 1st) | Saturation (Check 2nd) | Utilization (Check 3rd) |
|---|---|---|---|
| **CPU** | MCEs (`dmesg`, `ras-mc-ctl`) | `vmstat 1` (`r > nCPU`), `runqlat`, `/proc/PID/schedstat` #2, `/proc/pressure/cpu` | `mpstat -P ALL 1` (`100 - %idle`), `pidstat 1` |
| **Memory** | `dmesg` OOM kills, ECC, failed `malloc` | `vmstat 1` (`si`/`so`), `sar -B` (`pgscank+pgscand`), `/proc/pressure/memory` | `free -m`, `sar -r`, `top` (`RES`), cgroup `memory.current / max` |
| **Disk / SSD** | `dmesg` I/O errors, SMART | `iostat -sxz 1` (`aqu-sz > 1`, high `await`), `biolatency -mQ` | `iostat -sxz 1` (`%util`), `iotop`/`biotop` |
| **Network (TX+RX)** | `ip -s link` (`errors`), `sar -n EDEV` | `nstat` (`TcpRetransSegs`), `sar -n EDEV` (`drop/s`, `fifo/s`) | `sar -n DEV 1` (`rx/tx kB/s / link speed`) |
| **Software Pools** | `EAGAIN`/`EMFILE`/rejections | Lock wait queue/time, worker queue depth, listen backlog | Lock hold-time %, busy workers / max, FDs / `ulimit` |
| **Container Quotas** | `memory.events` (`oom`, `oom_kill`) | `cpu.stat` (`nr_throttled`, `throttled_usec` rising), `blkio` throttles | `cpu.stat` usage vs. `cpu.max`, `memory.current / max` |

**USE for Microservices (Gregg, Ch. 2.5.9):** Map cluster-wide CPU usage -> **Utilization**, tail-vs-median latency divergence -> **Saturation**, and non-2xx/timeout rates -> **Errors**.

## 5. TSA (9 Thread States) and Workload Characterization

**Thread State Analysis (TSA)** (Gregg, Ch. 5.4.5) divides thread wall-clock time into nine states; improve latency by cutting every state except `Idle`:

| TSA State | Category | Meaning | Primary Linux Diagnostic Clue |
|---|---|---|---|
| **1. User** | On-CPU | Running application code | `pidstat 1` (`%usr`), CPU flame graph, `perf stat` IPC |
| **2. Kernel** | On-CPU | Executing syscalls/kernel | `pidstat 1` (`%system`), kernel CPU flame graph, `perf trace` |
| **3. Runnable** | Off-CPU | Ready, waiting for a core | `/proc/PID/schedstat` field 2, `runqlat`, cgroup `cpu.stat` |
| **4. Swapping** | Off-CPU | Blocked on anonymous page-ins | `vmstat 1` (`si`/`so`), `/proc/pressure/memory`, `drsnoop` |
| **5. Disk I/O** | Off-CPU | Blocked on block/file I/O | `iostat -sxz 1`, `biolatency -mQ`, `offcputime` (`D` state) |
| **6. Net I/O** | Off-CPU | Blocked on socket read/write | `sar -n TCP,ETCP 1`, `tcplife`, `offcputime`, RPC slop |
| **7. Sleeping** | Off-CPU | Voluntary sleep / timers | `offcputime` (`nanosleep`/timer stacks), `tracing` spans |
| **8. Lock** | Off-CPU | Waiting on synchronization | `offcputime` (`futex`), `offwaketime`, lock wait histograms |
| **9. Idle** | Off-CPU | Waiting for incoming work | Filter out of off-CPU profiles (`-M 900000` or handler zoom) |

- **Workload Characterization (Gregg, Ch. 2.5.11):** Measure **Who** (PID/UID/IP), **Why** (caller stack), **What** (rate, size, read/write mix, **variance**), and **How** it varies over time. Pair with **RED** (flat Rate + rising Duration = architecture; rising Rate + rising Duration = load). Remember: *"the fastest query is the one you don't do at all."*

## 6. Speedup Math, Drill-Down, and Active Benchmarking

- **Drill-Down & Binary-Search Latency (Gregg, Ch. 2.5.12–13):** Monitoring -> Identification -> Analysis (+ Five Whys). Split latency in half repeatedly and convert counts/IOPS into **milliseconds**.
- **Observation-Based Speedup Estimation (Gregg, Ch. 2.8.1):** Verify whether latency sits on the *synchronous* request path (ignore asynchronous background write flushes). Example: if a `10 ms` request spends `9 ms` in synchronous disk reads and caching moves those reads to `10 us` DRAM, expected speedup is `10 ms -> 1.01 ms` (`~9x`).
- **Active Benchmarking (Gregg, Ch. 12.3.2):** Observe **both** target and load generator *while load runs* using USE + CPU profiling until you prove which resource hit 100%. Never trust a passive benchmark result without answering all six checks:
  1. **Why not double?** Identify the true limiter (often a single-threaded load generator, default ZFS/cgroup throttle, or lock).
  2. **Did it break limits?** Sanity-check throughput against physical NIC, disk, and memory bandwidth ceilings.
  3. **Did it error?** Fast 500s or firewall-blocked timeouts routinely masquerade as high throughput or 1 s latency.
  4. **Does it reproduce?** Verify warmup, run-to-run variance, and steady-state stability.
  5. **Does it matter?** Confirm the synthetic test matches characterized production traffic (including variance, not just averages).
  6. **Did it even happen?** Confirm server-side counters actually moved during the run.

## 7. Anti-Methods and Diagnostic Discipline

Recognize and refuse these anti-methods early (Gregg, Ch. 2.5.1–2.5.3 & Ch. 12.1.3):

- **Streetlight Anti-Method:** Inspecting only familiar tools (`top`, random dashboards) "where the light is best." Even when it spots a real anomaly, it frequently finds *an* issue rather than *the* dominant issue because nothing was quantified against total latency.
- **Random Change Anti-Method:** Guessing a tunable, flipping it up/down, and keeping whatever looked faster on one run. Produces undocumented superstitions that break at peak production load or outlive the bug they worked around.
- **Blame-Someone-Else Anti-Method:** Picking a component owned by another team (database, network, kernel) and escalating without evidence. Replace with 4-timestamp RPC slop `(T4 - T1) - (T3 - T2)` and lowest-slow-layer isolation.
- **Benchmarking Failure Modes to Catch:**
  - *Testing cache instead of disk* (working set fits in page cache).
  - *Benchmarking the benchmark* (single-threaded or CPU-pegged load generator sets the ceiling).
  - *Ignoring errors* (firewall drops or fast HTTP 500s report bogus throughput or timeout latency).
  - *Ignoring variance* (constant-rate average load hides bursty production queueing).
  - *Ignoring resource controls* (cgroup CPU/blkio throttles or default I/O limits cap results silently).

### Sites's Reasoning Field Checklist (Ch. 30.4)
Before closing any performance investigation, verify each discipline check:

1. **Estimate before observing** — Write down order-of-magnitude expectations before opening traces; discrepancies between estimate and reality are where real bugs hide.
2. **Distrust the picture in your head** — Real thread/scheduler/lock dynamics are messier than design diagrams.
3. **Assume skewed distributions and cascading delays** — Stress-test under realistic bursty load to surface latent interference.
4. **Ask why when you find a delay** — Fix root causes (interference, lock capture, extra work), never symptomatic timeouts.
5. **Cross-check apparent improvements** — Confirm observations obey physical limits and did not merely shift the bottleneck to another queue or error path.

### Sites's Three-Step Loop for Occasionally Slow Transactions (Ch. 1.7–1.9)
When average latency is acceptable but tail transactions violate response-time goals:
1. **Find the lowest slow layer** — Check offered load vs. offered-load constraints at each service boundary; ignore upper layers that are merely waiting on a slower downstream call.
2. **Identify the interference or extra work** — Determine whether the slow instances execute extra branches (reproducible offline) or suffer shared-resource contention across CPU, Memory, Disk/SSD, Network, or Critical-Section Locks (requires <1% overhead live observation).
3. **Eliminate the root cause and re-measure** — Confirm the tail shrinks at p99/p99.9 without increasing offered-load errors or starving another resource.
