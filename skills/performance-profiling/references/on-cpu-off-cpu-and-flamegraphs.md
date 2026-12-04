# On-CPU, Off-CPU Analysis, and Flame Graphs

This reference covers choosing between counters, profiles, and traces; attributing executing (on-CPU) and blocked (off-CPU) wall-clock time; interpreting `perf stat` cycle efficiency; and reading CPU, off-CPU, FlameScope, and differential flame graphs accurately.

## 1. Counters vs. Profiles vs. Traces

Choose the instrument that matches the failure mode (Sites, Ch. 8, 11, 12, 30; Gregg, Ch. 1.7 & 4):

| Instrument | Mechanism | Overhead | Strengths | Blind Spots |
|---|---|---|---|---|
| **Counters** | Always-on kernel/app totals (`vmstat`, `iostat`, `sar`, `perf stat`, cgroups) | ~0% (avoid tight `/proc` polling loops) | Fast overview, USE ratios, hardware PMC efficiency | Zero event sequencing; averages hide sub-second bursts and tail spikes |
| **Profiles** | Timed or PMC-triggered stack sampling (`perf record`, BPF `profile`, runtime CPU profilers) | Low (~1% at 49–99 Hz) | Maps hot code paths across thousands of samples | **Blind to off-CPU wait time**; averages normal + slow transactions; misses short functions between ticks |
| **Traces** | Timestamped event streams (`offcputime`, `biosnoop`, `bpftrace`, KUtrace, Playwright traces) | Medium to high unless bounded (<1% via in-kernel maps or ring buffers) | Only method showing exact causality, interference, and intermittent slow transactions | High-frequency hooks (`malloc`, `sched_switch`) distort live latency if unfiltered |

**Sites's Profiling Blind-Spot Lesson (Ch. 12):** In Sites's early mail-server trace, waiting on critical-section locks (`semaphore::dec`, 42%) and waiting for new work (`SelectServer`) took **over 50% of elapsed wall-clock time** yet never appeared in the CPU profile—while three slow-only functions were buried by averaging normal and slow transactions together.

## 2. On-CPU Analysis and Cycle Efficiency (IPC / PMCs)

### Kernel vs. User-Mode Profilers
When host privileges are available, **start with kernel-based profilers** (`perf`, BPF `profile`) rather than runtime profilers (Gregg, Ch. 5.4.1):
- Kernel profilers capture **user + kernel stacks together** (exposing syscalls, page faults, TCP copies, and kernel locks).
- User-mode runtime profilers miss kernel time and can skew CPU attribution when the OS scheduler deschedules a thread.
- In unprivileged containers without `CAP_PERFMON`, use runtime profilers (`bun --cpu-prof-md`, `node --cpu-prof`, `pprof-rs`) and cross-check wall vs. user+sys CPU via `/usr/bin/time -v` or `/proc/<pid>/schedstat`.

### Sampling Frequency Hygiene
Use an **odd / prime frequency** (**99 Hz** or **49 Hz**, never 100 Hz or 1000 Hz) to avoid lock-step aliasing with 10 ms / 1 ms timers and periodic loops.

### Cycle-Analysis Walkthrough (`perf stat`)
CPU utilization only tells you cycles are non-idle—not whether the core is retiring instructions or stalled on memory (Gregg, Ch. 6.3.7, 6.5.5, 16.1; Sites, Ch. 11.6 & 22):

```text
Performance counter stats (example interpretation):
  156.93 task-clock (msec)     # 0.987 CPUs utilized (compare vs. elapsed -> off-CPU gap)
  209,911,358 cycles           # 1.338 GHz           (compare vs. nominal -> frequency drop?)
  288,321,441 instructions     # 1.37 insn per cycle (IPC > 1.0 = compute-bound)
   66,240,624 branches
    1,382,627 branch-misses    # 2.09% of all branches
```

- **Low IPC (`< 0.2–0.5`) — Stall-bound:** Cycles are stalled on L1/L2/L3 cache misses, DRAM latency, TLB walks, or remote NUMA interconnects (`stalled-cycles-frontend` = I-cache/decode fetch stalls; `stalled-cycles-backend` = data/execution-unit stalls). **Faster CPU clocks will not proportionally help** because DRAM latency in nanoseconds stays fixed. Check `LLC-load-misses`, `branch-misses`, NUMA locality, and context-switch rates.
- **Cache-eviction case study (Gregg, Ch. 16):** A VM ran **2.6x lower IPC** than a container not because of CPU frequency, but because **2M context switches/s** cut on-CPU bursts to `<10 us` (vs. 2–4 ms), collapsing LLC hit ratio from 90% to 30%.
- **High IPC (`> 1.0`) — Instruction-bound:** Pipeline is executing smoothly; reduce total work (fewer instructions, less serialization/allocation, better algorithms).
- **IPC Trap (Gregg, Ch. 6.3.7):** Adding a wasteful register-only busy loop *increases* IPC while hurting wall-clock latency. Always pair IPC with total retired instructions and transaction latency.

### Microbenchmarking Measurement Pitfalls (Sites, Ch. 2–3)
When isolating hardware/function latency directly:
- **Variable clocks vs. constant-rate TSC:** Constant-rate timestamp counters measure elapsed wall time even as CPU frequency scales—do not conflate TSC ticks with variable core clock cycles.
- **Compiler & hardware shortcuts:** Compilers silently elide dead benchmark outputs or reorder independent operations; hardware prefetchers and DRAM row-buffer hits mask true random-access memory latency. Use dependent chains, black-box sinks, and warmup passes; report realistic precision (~3 significant digits).
- **Fastest vs. distribution:** For single-instruction hardware baselines on an idle host, take the *fastest* observed run (noise only slows execution); for live transaction systems, always inspect the *full tail distribution* (p50/p95/p99/p99.9).

## 3. Off-CPU Analysis and Wakeup Attribution

**Off-CPU analysis** measures every thread from schedule-out (`sched_switch`) to schedule-in, summing blocked time by call stack (Gregg, Ch. 5.4.2 & 5.5.3). Together, `profile(8)` (on-CPU) and `offcputime(8)` (off-CPU) cover **100% of thread time**.

### Keep On-CPU and Off-CPU Flame Graphs Separate
Never merge on-CPU and off-CPU blindly into a single "hot/cold" flame graph: blocked/idle worker threads outnumber running threads by ~100x, crushing all on-CPU work into an unreadable 1% sliver (Gregg, Ch. 5.4.2). Keep them separate and color-coded by background.

### Filtering "Waiting for Work" Noise
Unfiltered off-CPU profiles are dominated by idle worker pools sleeping in `pthread_cond_wait()` / `futex()` / `epoll_wait()`. Isolate real request stalls with three filters (Gregg, Ch. 5.4.2 & 5.5.3):
1. **Zoom / filter to the request-handler frame** (e.g., RPC/HTTP dispatch) to discard idle pool loops.
2. **Cap individual sleep duration** (`offcputime -f -M 900000 10` excludes >900 ms idle waits).
3. **Filter kernel state** (`TASK_UNINTERRUPTIBLE` / state `D` isolates disk I/O and uninterruptible kernel locks, though it omits interruptible socket/futex sleeps).

### Wakeup Chain Attribution ("Who Unblocked Me?")
Off-CPU stacks show *where* a thread blocked (e.g., `futex`), not *who* held the lock or completed the I/O. Pair `offcputime` with `offwaketime` to stitch the blocked stack to the **waker thread's stack**:

```bash
# On-CPU flame graph (Linux 5.8+ native perf, or BPF profile -> FlameGraph)
perf record -F 99 -a -g -- sleep 15 && perf script report flamegraph
profile -af -F 49 15 | flamegraph.pl --hash --title="On-CPU Flame Graph" > oncpu.svg

# Off-CPU & Off-Wake flame graphs (blue background; exclude >900 ms idle waits)
offcputime -f -M 900000 15 | flamegraph.pl --bgcolors=blue --title="Off-CPU Time" > offcpu.svg
offwaketime -f 15          | flamegraph.pl --bgcolors=blue --title="Off-Wake Time" > offwake.svg

# Memory growth / page-fault flame graph (green background; 4 KB pages per fault)
perf record -e page-faults -a -g -- sleep 30
perf script --header | stackcollapse-perf.pl | flamegraph.pl --bgcolors=green --countname=pages > pagefaults.svg
```

Even in CPU-only flame graphs, spot **indirect off-CPU footprints** (Gregg, Ch. 1.7.2 & 5.4.1): spin paths (`_raw_spin_lock`, `osq_lock`, `futex`), memory churn (`malloc`, `page_fault`, GC), and I/O syscall setup (`vfs_read`, `ext4_sync_file`, `tcp_write_xmit`, `copy_user_*`).

## 4. Reading Flame Graphs Accurately

Synthetic CPU flame graph walkthrough (Gregg, Ch. 6.7.3, Fig. 6.22):

```text
  Y-axis (stack depth)
    ^  [================ func_c() (70% self) ================]            [func_e (10%)]
    |  [====================== func_b() (90% incl, 20% self) ====]        [func_d (10%)]
    |  [====================== func_a() (90% incl,  0% self) ====]        [func_d (10%)]
    +------------------------------------------------------------------------------------>
       X-axis: ALPHABETICAL sample population (NOT chronological time!)
```

- **Top edge = self time** (function directly on-CPU or blocked: `func_c` 70%, `func_b` 20%, `func_e` 10%).
- **Box width = inclusive share** (self + callees: `func_a` 90%, `func_b` 90%). Recursion stacks one frame per depth level.
- **Four classic misreading traps:**
  1. **X-axis is NOT time** — frames sort alphabetically to merge identical stacks. Never infer call ordering left-to-right; use `--flamechart` or **FlameScope** when chronology matters.
  2. **Width != per-call latency** — a wide box may be slow per call *or* fast-but-called-100,000x (sampling has no call count).
  3. **Sample totals can exceed wall time** when parallel threads are sampled concurrently across multiple cores.
  4. **Height != cost** — deep skinny towers cost almost nothing; wide flat **plateaus** dominate runtime.

### Step-by-Step Interactive Triage Sequence & FlameScope
1. **Zoom into the request root** (click frame) to remove idle/background noise.
2. **Scan top-down (leaf to root)** for wide **plateaus** on the top edge (quick localized wins).
3. **Scan bottom-up (root to leaf)** to trace caller ancestry—eliminating or caching the caller (Mantra #1: *Don't do it*) beats micro-optimizing the leaf.
4. **Search fragmented leaves:** Use `Ctrl-F` in interactive SVGs (displays cumulative % of matching stacks such as `tcp_`, `ext4_`, `futex`, `malloc`), or render a **reversed leaf-to-root graph** (`--reverse`) / **icicle graph** (`--inverted`).
5. **Isolate sub-second perturbations (FlameScope, Gregg, Ch. 6.7.4):** A 100 ms stall inside a 30 s capture spans only **0.3%** of a normal flame graph—virtually invisible. FlameScope plots a subsecond-offset heat map (where a 100 ms stall appears as a prominent 1/10th-height stripe) and builds a flame graph for *only* that selected time slice.

| Flame Graph Variant | Visual Convention / Flag | Best Used For |
|---|---|---|
| **CPU Flame Graph** | Yellow background (`--bgcolors=yellow`, `--hash`) | On-CPU hotspots, plateaus, caller ancestry |
| **Off-CPU / Off-Wake** | Blue background (`--bgcolors=blue`) | Blocked I/O, locks, sleeps, and waker chains |
| **Memory / Page Fault** | Green background (`--bgcolors=green`) | RSS growth paths and allocator churn |
| **IPC Flame Graph** | Blue-white-red per-frame gradient | Pinpointing low-IPC cache/DRAM-stalled functions |
| **Reversed / Icicle** | `--reverse` / `--inverted` | Aggregating one hot leaf called from many parents |
| **Flame Chart / FlameScope** | `--flamechart` / subsecond heat map | Chronological sequence & short sub-second stalls |

## 5. Differential Flame Graphs & Combined Diagnostic Patterns

```bash
# Fold baseline and candidate profiles, then render red/blue differential SVG
stackcollapse-perf.pl < before.stacks > before.folded
stackcollapse-perf.pl < after.stacks  > after.folded
diffflame.pl before.folded after.folded > diff-after.svg     # red = grew, blue = shrank
diffflame.pl after.folded before.folded > diff-removed.svg   # reverse check for vanished paths
```

- **Reading differential flame graphs:** Frame widths come from the **second** (`after`) profile; **red** = regression (more samples), **blue** = improvement (fewer samples), white = unchanged. Because paths reduced to 0 samples disappear from `diff-after.svg`, run the reverse diff (`after` vs. `before`) to verify eliminated hotspots.
- **Throughput normalization pitfall:** Capture before and after under identical duration and fixed offered load—or normalize folded sample counts per completed request. Example: if throughput doubles from 500 to 1,000 req/s after removing a lock bottleneck, raw CPU samples/sec will turn **red** across request-handling code even though CPU-per-request stayed flat or improved!

| Combined Pattern | Signal Mix | Root-Cause Action |
|---|---|---|
| High IPC + wide CPU plateau | `IPC > 1.0`, one wide top-edge frame | Eliminate caller work (Mantra #1) or optimize leaf algorithm |
| Low IPC + high `LLC-load-misses` | `IPC < 0.5`, high ctx switches or pointer chasing | Improve data locality, cut ctx switches, check noisy neighbors / NUMA |
| CPU spin + `futex` off-CPU tower | `_raw_spin_lock` on-CPU + `futex` in `offwaketime` | Follow Sites's lock ladder (fix capture -> shard -> shrink -> RCU) |
| Low CPU + `fsync`/`ext4` off-CPU | `Real >> User+Sys`, wide blue I/O plateau | Batch syncs, check page-cache hit ratio and `biolatency -Fm` |
| 99% `pthread_cond_wait` off-CPU | Idle pool threads drowning real stalls | Re-run with `-M 900000` and zoom into request handler frame |

### Common Profiling Gotchas Checklist (Gregg, Ch. 5.6 & Ch. 7.5.13)
- **Broken stacks (`[unknown]`):** Compile with frame pointers (`-fno-omit-frame-pointer` / `-C force-frame-pointers=yes`) or unwind via `--call-graph dwarf`.
- **Missing symbols / JIT frames:** Install debuginfo or enable runtime symbol maps (`--perf-basic-prof`).
- **Dropped BPF stacks:** If `profile(8)` warns stacks could not be displayed, increase `--stack-storage-size`.
- **High-rate `uprobe` distortion:** Tracing every `malloc()` call can slow targets **2x+**—use CPU sampling or page-fault flame graphs first.

## 6. Pre-Capture, Capture, and Post-Capture Verification Checklist

Use this short operational gate every time you capture a profile so you never waste time analyzing skewed or incomplete data:

### Before Capturing
- Record baseline wall-clock percentiles (`p50`, `p95`, `p99`, `p99.9`), throughput, and error rate.
- Confirm the symptom is actively reproducing under steady-state or targeted burst load—never profile an idle process.
- Verify stack-unwinding prerequisites (frame pointers or DWARF debug info, plus JIT symbol maps where applicable).
- Pick an odd sampling frequency (`49 Hz` or `99 Hz`) and confirm observer CPU + memory overhead stays under the **<1% budget**.

### During Capture
- Run concurrent lightweight counters (`vmstat 1` / `pidstat 1` on hosts, or `/proc/<PID>/schedstat` + cgroup `cpu.stat` in containers) to prove whether the profiled window actually hit the slow state.
- For intermittent sub-second stalls, preserve raw timestamped samples (`perf.data` / `perf script`) so you can isolate narrow windows in FlameScope instead of washing them out across a 60-second average.

### After Capturing
- **Cross-check CPU vs. Wall time:** If total CPU time across threads is much smaller than elapsed request wall time, stop micro-optimizing CPU plateaus and immediately switch to off-CPU (`offcputime`/`offwaketime`), async spans, or I/O/network timelines.
- **Archive reproducible evidence:** Save `before.folded` and `after.folded` alongside workload rate, duration, error rate, and exact commands.
- **Verify both diff directions:** Inspect `diffflame.pl before.folded after.folded` for regressions (red) and improvements (blue), and `diffflame.pl after.folded before.folded` for completely eliminated hot paths, then confirm end-to-end p99/p99.9 latency dropped under active benchmarking.
