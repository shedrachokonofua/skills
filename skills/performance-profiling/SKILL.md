---
name: performance-profiling
description: >-
  Evidence-first performance profiling, wall-clock latency attribution, and
  tail-latency root-cause analysis grounded in Richard L. Sites's Understanding
  Software Dynamics and Brendan Gregg's Systems Performance, 2nd Ed. Use when
  diagnosing slow requests, p99/p99.9 spikes, CPU/memory/I/O/lock bottlenecks,
  benchmark regressions, or unattributed latency in unprivileged containers,
  sandboxes, or privileged Linux hosts.
---

# Performance Profiling

**Golden Anti-Cheat Rule:** Never raise timeouts, add retries, or guess an optimization before accounting for where 100% of wall-clock time actually went.

A numerical metric (throughput, p99, CPU %) tells you *what* happened, never *why*. Effective profiling replaces mental models with observed dynamics across the full stack. First classify which problem you have (Sites, *Understanding Software Dynamics*, Ch. 1.7):
- **Always-slow / extra work:** Reproduces standalone on an idle test machine; heavy instrumentation (2x–20x overhead) is acceptable to trace errant branches or wasted work.
- **Occasionally slow / hindered transactions:** Fast most of the time, slow in the tail under live concurrent load due to contention for shared resources; requires **<1% overhead** live observation.

## Four Questions Before Running Any Tool

Answer these four questions before picking a profiler (Sites, Ch. 1 & Ch. 13):

1. **How slow should it be?** Build an order-of-magnitude latency expectation first; discrepancies between expected and observed times isolate the right layer immediately:
   - CPU cycle / L1 cache: `O(1) ns` (`0.3–1 ns`) | DRAM access: `O(100) ns`
   - Context switch / NVMe SSD I/O: `O(10) us` (`2–100 us`)
   - Same-datacenter LAN RTT: `O(1) ms` (`~0.5 ms`)
   - Rotational disk seek / 1 MB disk read: `O(10) ms` (`1–20 ms`)
   - Cross-continent RTT / default LAN TCP retransmit: `O(100) ms` (`40–200 ms+`)
2. **What do you need to observe?** Ask what is required to explain the missing time—not what your most familiar tool happens to print.
3. **How frequently and for how long?** Match sampling intervals to burst durations and capture windows to anomaly rates. Coarse averages and per-second counters erase millisecond/microsecond stalls.
4. **With how much overhead?** Budget **<1% CPU and memory overhead** in live, time-constrained systems. Tools adding >20% CPU overhead induce exponential, non-linear queueing delays that distort the system under test.

## Wall-Clock Attribution Decision Tree

Every nanosecond of elapsed transaction time belongs to exactly one branch (Sites, Ch. 1.8 & Ch. 20; Gregg, *Systems Performance*, Ch. 2.5.13 & Ch. 5.4.5):

```text
Total Wall-Clock Latency (start -> end; specify client-side vs. server-side)
├── On-CPU (User + Kernel)
│   ├── High IPC (> 1.0) -> Compute / instruction-bound (executing too much code)
│   │   └── Action: CPU flame graph (top-down plateaus + bottom-up ancestry)
│   └── Low IPC (< 0.5)  -> Stall-bound (cache/LLC misses, DRAM, TLB, HT, clock drop)
│       └── Action: perf stat PMCs, LLC/branch misses, ctx-switch rate, noisy neighbors
└── Off-CPU (Not running — waiting)
    ├── Runnable (CPU wait)      -> Core saturation, cgroup throttle, CFS affinity/idle exit
    ├── Memory wait              -> Major page faults, swapping, direct reclaim, page-table lock
    ├── Disk / SSD I/O wait      -> Page-cache miss, sync/fsync flush, device queue saturation
    ├── Network wait             -> Downstream RPC, TCP retransmits, NIC drops, RPC slop
    ├── Lock / critical section  -> Futex/mutex wait, spin-then-block, lock capture/starvation
    └── Timer / Queue / Idle     -> Explicit sleep, periodic cron burst, worker queue backlog
```

## Core Diagnostic Workflow (Measure -> Observe -> Reason -> Verify)

Follow this sequence in order; do not edit code until Step 3 isolates the dominant bucket:

### 1. State the Problem and Characterize the Workload
- Capture a falsifiable problem statement: baseline vs. current **p50/p95/p99/p99.9**, error rate, exact start/end boundaries (client vs. server), and standalone vs. live-load reproducibility.
- Run **Workload Characterization** (Gregg, Ch. 2.5.11): answer **Who** (PID, client, caller), **Why** (code path/stack), **What** (rate, IOPS, payload size, read/write mix, and **variance**), and **How** load varies over time.
- Separate **load vs. architecture** first: flat request rate + rising latency = architecture/contention; rising request rate past the offered-load limit + rising latency = overload, not necessarily a code bug.
- Rank candidate optimizations using Gregg's **Performance Mantras** (most effective first):
  1. *Don't do it* (eliminate unnecessary work—"the fastest query is the one you don't do at all").
  2. *Do it, but don't do it again* (cache repeated results).
  3. *Do it less* (batch or reduce frequency).
  4. *Do it later* (defer off the synchronous critical path).
  5. *Do it when they're not looking* (shift heavy work off-peak).
  6. *Do it concurrently* (parallelize independent steps).
  7. *Do it cheaper* (micro-optimize remaining hot paths).

### 2. Run the First-Pass Playbook for Your Privilege Tier
Probe environment capabilities before reaching for kernel tracers:
- **Unprivileged container / sandbox** (no `CAP_PERFMON`/`CAP_BPF`): Remember that host tools (`vmstat`, `iostat`, `free`, `mpstat`) often leak *host* stats from noisy neighbors. Check cgroup v2 (`cpu.stat`, `memory.events`, `io.stat`), per-PID `/proc/<pid>/status` and `/proc/<pid>/schedstat`, `/usr/bin/time -v`, runtime profilers (`bun --cpu-prof-md`, `node --cpu-prof`, Rust `pprof-rs`/`dhat`/`tokio-console`), Playwright `trace.zip`, and `hyperfine`/`oha` against localhost.
- **Privileged Linux host**: Run Gregg's **60-second Linux checklist** (`uptime`, `dmesg -T | tail`, `vmstat -SM 1`, `mpstat -P ALL 1`, `pidstat 1`, `iostat -sxz 1`, `free -m`, `sar -n DEV 1`, `sar -n TCP,ETCP 1`, `top`), then sweep every resource with the **USE Method** in **Errors -> Saturation -> Utilization** order.

### 3. Binary-Search Latency and Compare Normal vs. Slow Exemplars
- **Find the lowest slow layer** (Sites, Ch. 1.7): optimizing an upper layer achieves nothing while it blocks on a lower layer. Compute 4-timestamp RPC slop `(T4 - T1) - (T3 - T2)` to split server work from network/client delay.
- **Binary-search the largest bucket** (Gregg, Ch. 2.5.13): divide total latency in half repeatedly (on-CPU vs. off-CPU -> wait resource -> queueing vs. service) and apply the Five Whys.
- **Inspect exemplars, not averages**: CPU sampling is blind to off-CPU wait time and blends fast/slow calls together. Compare normal and slow transactions side by side (aligned at `t = 0`).

### 4. Prove the Fix with Active Benchmarking
- Reject passive ("fire-and-forget") benchmarks. Run **Active Benchmarking** (Gregg, Ch. 12.3.2): monitor resource saturation, errors, and profiles *while load runs* to prove the intended target—not a single-threaded load generator, cgroup throttle, or fast-failing error path—set the ceiling.
- Answer Gregg's 6 benchmark sanity questions: *Why not double? Did it break limits? Did it error? Does it reproduce? Does it matter? Did it even happen?*
- Validate before vs. after using full latency percentiles (p50/p95/p99/p99.9) and differential flame graphs.

## Symptom-to-Method Routing

| Observed Symptom | Primary Suspect | Unprivileged First Check | Privileged Host First Check |
|---|---|---|---|
| p99/p99.9 spikes, flat p50 | Shared-resource interference or bursts | `oha` percentiles + cgroup `cpu.stat` + `/proc/PID/schedstat` | `runqlat`, `biolatency -mQ`, `offcputime`, FlameScope |
| Wall time >> (User + Sys CPU) | Off-CPU wait (I/O, lock, net, sleep) | `/usr/bin/time -v`, Playwright `trace.zip`, `tokio-console` | `offcputime -f -M 900000`, `offwaketime` |
| One core 100%, others idle | Single-threaded bottleneck or hot lock | `bun --cpu-prof-md` / `node --cpu-prof` / `pprof-rs` | `mpstat -P ALL 1`, `perf record -F 99 -g` |
| All cores busy, slow throughput | Compute-bound vs. LLC/DRAM stall | Runtime CPU profile + `rusage` page faults | `perf stat` (IPC, LLC-load-misses, branch-misses) |
| Container slow, host looks idle | Cgroup CPU/memory/I/O throttling | `cat /sys/fs/cgroup/cpu.stat` (`throttled_usec`) | `docker stats`, cgroup `cpu.stat`, `runqlat` |
| Benchmark plateaus early | Load-gen limit, throttle, or silent errors | Check `oha` status codes + client vs. server CPU | Active USE sweep + `perf` on both client & server |

## Anti-Methods to Refuse

| Anti-Method | Failure Mode | Required Replacement |
|---|---|---|
| **Streetlight Anti-Method** | Checking familiar tools (`top`) instead of matching the missing time | USE Method + TSA + 4 measurement questions |
| **Random Change Anti-Method** | Blindly tuning knobs until a test looks faster; regresses at peak load | Measure -> hypothesize -> predict -> verify |
| **Blame-Someone-Else Anti-Method** | Escalating to DB/network/OS teams without boundary proof | RPC slop `(T4-T1)-(T3-T2)` + lowest-slow-layer evidence |
| **Passive Benchmarking** | Publishing numbers without knowing what hit 100% or if errors occurred | Active benchmarking with concurrent USE + profiling |
| **Averaging Away the Tail** | Reporting mean/p50 while p99/p99.9 or sub-second bursts hurt users | Log-binned histograms, exemplars, p99/p99.9 |
| **Timeout Inflation** | Masking stalls by raising timeouts without attributing wait time | Account for 100% of wall-clock time first |

## Minimum Evidence Before Recommending a Fix

Every profiling diagnosis must report:
1. **Expected vs. observed latency** (order-of-magnitude estimate vs. measured p50/p95/p99/p99.9 and error rate).
2. **Workload characterization** (offered load, concurrency, payload/query mix, variance).
3. **100% wall-clock attribution** (share spent on-CPU [compute vs. stall] vs. each off-CPU resource/state, down to the lowest slow layer).
4. **Verification plan** (exact active-benchmark command, limiter confirmation, and before/after metric criteria).

## Scope Boundaries

This skill owns **measurement, wall-clock attribution, tail-latency diagnosis, and benchmark validation**. Once root cause is proven:
- Hand off SQL index design, join rewrites, and schema tuning to SQL query-tuning workflows.
- Hand off algorithmic `O(N^2)` / N+1 / batching code refactors to application optimization workflows.
- Hand off permanent OpenTelemetry SDK/collector wiring to observability instrumentation workflows.

## Reference Guides

- **[references/five-resources-and-use-method.md](references/five-resources-and-use-method.md)** — Sites's 5-resource wall-clock accounting, KUtrace timeline model, invisible delays, tail-latency distributions, RPC slop, Gregg's USE Method (hardware/software/cgroups), 9-state TSA, workload characterization, and active benchmarking.
- **[references/on-cpu-off-cpu-and-flamegraphs.md](references/on-cpu-off-cpu-and-flamegraphs.md)** — Counters vs. profiles vs. traces, on-CPU + IPC/PMC cycle walkthrough, off-CPU analysis and idle-wait filtering, flame graph reading geometry, FlameScope, differential flame graphs, and profiling gotchas.
- **[references/unprivileged-profiling-playbooks.md](references/unprivileged-profiling-playbooks.md)** — Tiered command playbooks: unprivileged containers/sandboxes (`/proc`, cgroups v2, `rusage`, Bun, Node, Rust, Playwright, `hyperfine`, `oha`, `sqlite3`) vs. privileged Linux hosts (60-second checklist, `perf`, BCC, `bpftrace`).
