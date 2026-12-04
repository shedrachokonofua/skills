# Unprivileged vs. Privileged Profiling Playbooks

Choose your playbook by checking kernel privileges first. Never waste time fighting `perf_event_paranoid` or missing `CAP_BPF` inside a sandboxed container when unprivileged user-space, `/proc`, cgroup v2, and timeline profilers already expose where wall-clock time goes.

## 1. Privilege Probe & Container Observability Traps

Run this one-shot check to pick Tier 1 (Unprivileged) or Tier 2 (Privileged Host):

```bash
id -u
cat /proc/sys/kernel/perf_event_paranoid 2>/dev/null || echo "no perf_event_paranoid"
grep CapEff /proc/self/status 2>/dev/null
cat /proc/self/cgroup 2>/dev/null
```

- **Tier 1 (Unprivileged container / Kata / CI sandbox):** Non-root or restricted capabilities (`perf` and `dmesg` fail, BPF unavailable).
- **Tier 2 (Privileged Linux host):** `root` or `CAP_PERFMON` + `CAP_BPF` + `CAP_SYS_ADMIN` available.

**Container Observability Trap (Gregg, Ch. 11.3.4, Table 11.6):** Inside Linux containers, traditional tools (`uptime`, `vmstat`, `mpstat`, `free`, `iostat`) often read host `/proc` and `/sys` counters—showing busy CPUs or 100% disk `%util` caused by *other tenants* while your container is idle. Conversely, they are blind to **cgroup CPU bandwidth throttling**! Always verify container limits and throttling directly via cgroup v2:

```bash
# Cgroup v2 resource limits and throttling (inside container: /sys/fs/cgroup/)
cat /sys/fs/cgroup/cpu.max /sys/fs/cgroup/cpu.stat       # check nr_throttled & throttled_usec!
cat /sys/fs/cgroup/memory.current /sys/fs/cgroup/memory.max /sys/fs/cgroup/memory.events
cat /sys/fs/cgroup/io.stat 2>/dev/null
```

If `throttled_usec` increments during latency spikes while host CPU looks idle, your workload is hitting its cgroup CPU quota—not a hardware bottleneck.

---

## 2. Tier 1: Unprivileged Container & Sandbox Playbooks

### A. Per-Process Wall vs. CPU & Scheduler Wait (`/proc` + `rusage`)
Works inside any Linux container with zero special capabilities (Gregg, Ch. 4.3.1 & Appendix A):

```bash
# 1. Wall vs. User+Sys CPU, page faults, max RSS, voluntary vs. involuntary context switches
/usr/bin/time -v <command>
# If Real >> (User + Sys), the process spent most of its time OFF-CPU (I/O, lock, sleep, or runnable wait).

# 2. Live per-PID thread-state clues (sample twice, e.g., 5 seconds apart, and diff)
grep -E 'State|Threads|VmRSS|VmHWM|ctxt_switches' /proc/<PID>/status
# High voluntary_ctxt_switches -> blocking on I/O, locks, or sleep.
# High nonvoluntary_ctxt_switches -> CPU contention, preemption, or cgroup throttling.

# 3. Per-PID CPU runtime vs. run-queue wait delay (nanoseconds, no perf/eBPF needed!)
cat /proc/<PID>/schedstat
# Fields: <on_cpu_ns> <run_delay_wait_on_runqueue_ns> <timeslices_run>
# Rising field 2 (run_delay) directly proves CPU saturation or cgroup throttling!
```

| Unprivileged Signal | What It Proves | Next Step |
|---|---|---|
| `Real >> (User + Sys)` + high `voluntary_ctxt_switches` | Off-CPU wait (I/O, lock, network, sleep) | Runtime async spans, Playwright trace, or `sqlite3` timing |
| Rising `schedstat` field 2 + rising `throttled_usec` | Container CPU quota throttling | Raise CPU quota or cut on-CPU work via runtime CPU profile |
| Rising `schedstat` field 2 + `throttled_usec == 0` | Host CPU saturation / noisy neighbors | Inspect thread count vs. available cores & nonvoluntary switches |
| `User + Sys ~= Real` (or `> Real` across threads) | On-CPU bound | Bun/Node/Rust CPU profile + check major/minor faults |
| Rising `memory.events` (`high`/`max`/`oom`) or major faults | Memory pressure / thrashing | Bun/Node heap profile or Rust `dhat` allocation profile |

### B. Bun and Node.js CPU & Heap Profiling
User-space V8/JSC profilers run completely unprivileged and emit actionable profiles (cross-check wall vs. user+sys time so off-CPU I/O/lock stalls aren't misread as CPU hotspots):

```bash
# Bun — Markdown CPU and heap profiles (directly readable without browser tooling)
bun --cpu-prof-md --cpu-prof-dir=./profiles server.ts
bun --heap-prof-md --heap-prof-dir=./profiles server.ts

# Node.js — V8 sampling CPU profile (.cpuprofile) and allocation heap profile (.heapprofile)
node --cpu-prof --cpu-prof-interval=1000 --cpu-prof-dir=./profiles server.js
node --heap-prof --heap-prof-dir=./profiles server.js
```

### C. Rust CPU, Heap, and Async Off-CPU Profiling
- **CPU (unprivileged):** Instrument a profiling endpoint or benchmark harness with `pprof-rs` (signal-based sampling -> SVG flame graph or protobuf, no `perf` required). Build release binaries with `debug = true` (or `"line-tables-only"`) and `RUSTFLAGS="-C force-frame-pointers=yes"`.
- **Heap allocations:** Use `dhat` (`dhat-rs` global allocator wrapper) on a representative run to capture exact allocation counts, total bytes, and peak live bytes per call stack.
- **Async / off-CPU wait attribution:** Emit structured spans via `tracing` (`tracing-chrome` JSON timeline or `tracing-flame` folded stacks) and run `tokio-console` (requires `RUSTFLAGS="--cfg tokio_unstable"` + `console-subscriber`) to distinguish **long busy polls** (blocking the executor on-CPU) from **long idle/wake waits** (tasks stuck on locks, channels, or slow I/O).

### D. Browser & End-to-End Waterfall Analysis (Playwright)
When diagnosing frontend or full-stack request latency without server kernel access:

```bash
# Record full action + network + DOM snapshot trace
npx playwright test --trace on
# Open interactive timeline viewer (or inspect trace.network NDJSON inside trace.zip)
npx playwright show-trace test-results/<run>/trace.zip
```

Split each slow user action into: (1) **Client prep & JS main-thread long tasks**, (2) **Network waterfall** (DNS, TCP, TLS, request queueing, TTFB = server + slop, content download), and (3) **Post-response rendering/hydration**. Never optimize backend code when 80% of wall time is client main-thread blocking or serial waterfall requests.

### E. Statistical CLI & HTTP Benchmarking (`hyperfine` + `oha`)
Always run active checks alongside benchmarks (watch `/proc/<PID>/status`, `schedstat`, and `cpu.stat` while load runs):

```bash
# Statistical CLI benchmark with warmup, variance, outlier detection, and JSON export
hyperfine --warmup 3 --runs 20 --export-json bench.json './bin_before' './bin_after'

# HTTP load against localhost with latency percentiles & coordinated-omission correction
oha -z 15s -c 32 --latency-correction http://127.0.0.1:3000/api/items
```

Verify three things on every `oha` run: (1) **Status code distribution** is 100% expected (200s, not fast 500s or timeouts), (2) **p50 / p90 / p95 / p99 / p99.9** (not only mean), and (3) **the load generator itself isn't CPU-pegged** (compare `oha` CPU vs. target server CPU).

### F. SQLite Query Timing & Plan Verification (`sqlite3`)
Attribute whether an application request's CPU or off-CPU stall sits inside SQLite execution vs. app code:

```bash
sqlite3 ./app.db \
  ".timer on" \
  "EXPLAIN QUERY PLAN SELECT id, created_at FROM events WHERE tenant_id = 42 ORDER BY created_at DESC LIMIT 50;" \
  "SELECT id, created_at FROM events WHERE tenant_id = 42 ORDER BY created_at DESC LIMIT 50;"
```

Compare `.timer on` `real` vs. `user` + `sys`: high `user` with `SCAN` means CPU-bound full-table work; `real >> (user + sys)` indicates disk page-in wait or `SQLITE_BUSY` write-lock contention.

---

## 3. Tier 2: Privileged Linux Host Playbooks

### A. Gregg's 60-Second Linux Performance Checklist (Ch. 1.10.1, Table 1.1)
Run these ten commands in order during the first minute of any host investigation:

```bash
uptime                 # 1. 1/5/15m load trend (note: Linux includes uninterruptible D-state I/O)
dmesg -T | tail        # 2. Kernel errors, OOM kills, hardware/MCE faults
vmstat -SM 1           # 3. Run queue (r), swap (si/so), CPU (us/sy/id/wa/st — st = hypervisor steal)
mpstat -P ALL 1        # 4. Per-CPU balance (one 100% CPU = single-thread limit or IRQ pinning)
pidstat 1              # 5. Per-process %usr and %system CPU consumers
iostat -sxz 1          # 6. Disk IOPS, throughput, await, aqu-sz (saturation), %util
free -m                # 7. Memory capacity, buffers, and page cache
sar -n DEV 1           # 8. Network interface RX/TX packets and throughput
sar -n TCP,ETCP 1      # 9. Active/passive TCP connections, retransmits, resets
top                    # 10. System + per-process overview (press 'I' to toggle Irix/Solaris CPU%)
```

### B. `perf` — Cycle Efficiency, Stack Profiling, and Scheduler Wait (Gregg, Ch. 6 & 13)
```bash
# IPC, cache misses, and branch mispredictions (system-wide or per-PID)
perf stat -a -- sleep 5
perf stat -e cycles,instructions,LLC-loads,LLC-load-misses,branches,branch-misses -p <PID> -- sleep 10

# System-wide on-CPU stack profile at 99 Hz (frame pointers; use --call-graph dwarf if omitted)
perf record -F 99 -a -g -- sleep 30
perf report -n --stdio                  # quick CLI hierarchy
perf script report flamegraph           # Linux 5.8+ native HTML flame graph

# Per-process scheduler wait latency (run-queue delay)
perf sched record -- sleep 10 && perf sched latency
```

### C. eBPF / BCC / `bpftrace` — Targeted Low-Overhead Tracing (Gregg, Ch. 5, 6, 9, 10, 15)
```bash
# On-CPU folded stacks aggregated in-kernel (no perf.data disk I/O)
profile -af -F 49 15 > oncpu.folded

# Off-CPU stacks excluding >900 ms idle wait loops (pair with --bgcolors=blue flame graph)
offcputime -f -M 900000 15 > offcpu.folded

# CPU run-queue wait latency histogram (on >1M ctx-switch/s hosts, prefer sampling: runqlen 10 1)
runqlat 10 1

# Block I/O latency histogram including OS queue time (-Q) and split by I/O flags (-F)
biolatency -mQ 10 1
biolatency -Fm 10 1

# Low-overhead TCP session lifespans (duration MS, TX/RX KB, PID) & retransmits
tcplife -t
tcpretrans

# Custom bpftrace one-liner: histogram of VFS read latency (us) by process
bpftrace -e 'k:vfs_read { @s[tid] = nsecs; } kr:vfs_read /@s[tid]/ { @us[comm] = hist((nsecs - @s[tid])/1000); delete(@s[tid]); }'
```
