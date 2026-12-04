# CPU, Memory, and Concurrency Mechanical Sympathy

Hardware-aware performance engineering grounded in Fedor G. Pikus's *The Art of
Writing Efficient Programs*. Applies across compiled native languages (Rust,
C++, Go) and runtime-managed environments (TypeScript/V8) whenever CPU
execution, memory hierarchy, or multicore synchronization dominates runtime.

## Prerequisite Guardrail: Profile First, Optimize Hot Paths Only

Apply the techniques below **only** after profiling proves a CPU-, memory-, or
synchronization-bound hotspot.

- **Fix macro bottlenecks first:** Never tune cache lines, branches, or atomics
  before eliminating `O(N^2)` algorithms, N+1 queries, chatty RPCs, unindexed
  scans, or blocking I/O.
- **Avoid premature optimization, but also avoid premature pessimization:**
  Do not add speculative complexity that harms readability without measured
  gains—yet do design interfaces cleanly up front (avoid unnecessary copies,
  do not leak internal container layouts via APIs, classify shared vs.
  thread-private data early) so hot paths remain optimizable later.
- **Respect Amdahl's Law:** Any serial or globally locked fraction caps
  multicore speedup. Even a `1/256` serial fraction limits a 256-core machine
  to 128x speedup (50% capacity). Before optimizing a component, check its
  share of end-to-end runtime against your actual goal.

## 1. Measurement and Microbenchmarking Discipline

Performance intuition routinely fails—Pikus demonstrates cases where removing
an "unnecessary" check slows code down by over 2x while a subtle type change
speeds it up. Let measurements drive every decision.

- **Pick the right target metric:** Throughput (work/sec), tail latency
  (p99/p99.9 in real-time or interactive services, where occasional spikes
  matter more than average speed), or total CPU time across threads (a strong
  proxy for power/cost).
- **Follow the iterative measurement loop:**
  1. Profile the **whole program** compiled with production optimizations plus
     debug symbols (e.g., `-O2 -g` or Rust `release` with `debug = true`).
     Profiling unoptimized debug builds measures the wrong machine code.
  2. Drill into hotspots with isolated microbenchmarks fed **real captured
     inputs**—synthetic uniform inputs distort cache and branch behavior.
  3. **Re-validate on the whole program.** Microbenchmarks lie: they omit
     surrounding L3/DRAM bandwidth pressure, allocator state, and different
     compiler inlining decisions.
- **Prevent dead-code and dead-store elimination:** Compilers discard
  computations whose outputs have no observable effect—and eliminate repeated
  writes to a non-volatile sink variable.
  - **Rust:** Wrap inputs and outputs in `std::hint::black_box(...)`.
  - **C++:** Use `benchmark::DoNotOptimize(...)`, write to a `volatile` sink,
    or compile the unit under test in a separate translation unit.
  - **Go:** Assign loop outputs to a package-level sink variable inside `testing.B`.
  - **TS/V8:** Accumulate and return/observe results; warm up JIT tiers before
    sampling.
- **Isolate variance:** Disable CPU frequency scaling / turbo / power-saving
  modes for stable local benchmarks, gather enough samples for statistical
  confidence, and compare process CPU time vs. wall time (wall > CPU on a
  single compute thread indicates OS scheduling contention or swapping). Treat
  tiny prototype differences (within ~10%) as noise unless whole-program runs
  confirm them.
- **Distinguish hot code from hot data:** When time-based profiling is flat
  (no function exceeds 1–2%), check hardware event counters (`perf stat`,
  `perf record -e cache-misses` / `L1-dcache-load-misses`) and look for many
  functions suffering misses on the **same underlying data structure**.

## 2. CPU and Memory Hierarchy (Locality, Layout, and Allocation)

Modern CPUs execute billions of instructions per second via pipelining,
out-of-order execution, and instruction-level parallelism (ILP), while DRAM
latency lags far behind—the **memory gap**.

### Cache Hierarchy and Cache Lines

- **Latency cliffs:** Typical per-core SRAM L1 (~32 KB) serves hits in
  sub-nanosecond time; L2 (~256 KB–1 MB) and shared L3 (MBs) step down; random
  DRAM misses cost tens of nanoseconds (~7 ns+ in Pikus's measurements—over
  20x slower than L1).
- **64-byte cache lines:** Memory transfers across cache levels in fixed cache
  lines (64 bytes on x86; 64–128 bytes on ARM/Apple Silicon). Touching 1 byte
  loads the entire line; wasted padding or cold sibling fields squander cache
  capacity and memory bandwidth.

### Sequential Access, Prefetching, and Data Layout

- **Sequential means address order, not logical order:** Iterating a linked
  list sequentially jumps across scattered heap addresses (random memory
  access), defeating hardware prefetchers. Scanning contiguous arrays lets
  hardware prefetchers stream cache lines into L1 ahead of the CPU.
- **Eliminate pointer chasing:** Prefer contiguous containers (`Vec<T>`,
  `std::vector`, Go slices, flat open-addressing hash maps like `hashbrown` /
  SwissTable / `absl::flat_hash_map`) over linked lists, node-based maps, or
  trees on hot paths. Follow Pikus's *minimum information principle*: avoid
  exposing bucket/node APIs (like `std::unordered_set::bucket_count`) that lock
  implementations into pointer-chasing separate chaining.
- **AoS vs. SoA and hot/cold splitting:** If a hot scan reads only 2 fields of
  a 128-byte struct (Array of Structures, AoS), most of every cache line is
  unused cold bytes. Split cold fields into a parallel struct or convert to
  **Structure of Arrays (SoA)** so hot loops stream packed arrays and unlock
  SIMD auto-vectorization.
- **Cache blocking and phase migration:** Process large datasets in tiles that
  fit inside L1/L2 (temporal locality) so each miss amortizes across many
  operations. When mutation and read phases differ, build in a flexible
  structure and pack into a contiguous buffer for hot reads. Because DRAM loads
  are expensive, doing extra CPU work to avoid random memory accesses often
  wins.

### Allocation Churn, Arenas, and Ownership

- **Eliminate hot-loop allocations:** In Pikus's benchmark, allocating inside a
  loop ran at 40% the speed of preallocating once—and real-world fragmentation
  makes the penalty worse. Preallocate (`with_capacity` / `reserve`), reuse
  grow-only buffers, or use arenas / fixed-size slab/block pools (reusing
  recently freed blocks keeps them hot in L1/L2 and prevents fragmentation).
- **Avoid hidden copies:** Pass large structures by reference/slice; in C++,
  rely on Return Value Optimization (never write `return std::move(local)`,
  which disables RVO); avoid copying `shared_ptr`/`Arc` when borrowing suffices.
- **Keep allocations thread-owned:** Modern allocators (TCMalloc, jemalloc,
  mimalloc) avoid global locks via thread-local caches, but **cross-thread
  deallocation** degrades performance by an order of magnitude and hurts NUMA
  locality. Allocate and free on the same thread/pool when possible.
- **TS/V8 runtime sympathy:** Keep hot objects monomorphic (consistent property
  order and types so inline caches stay fast), pack numeric buffers into
  `TypedArray`s instead of boxed object arrays, and reuse buffers in tight
  loops to cut GC pause tails.

## 3. Branch Prediction and Data-Dependent Branches

Predictable branches (including loop termination checks) are cheap because the
CPU speculates through them. Unpredictable data-dependent branches flush the
pipeline (~5x slowdown in Pikus's random-condition benchmark).

- **Profile and inspect assembly first:** Check hardware branch miss rates
  (`perf stat -e branches,branch-misses`). Well-behaved programs typically stay
  below **0.1%** misprediction; **>= 1%** signals a real bottleneck. Inspect
  compiled output (`objdump`, `cargo asm`, Compiler Explorer) because compilers
  already convert simple ternaries/clamps into branchless `cmov` or SIMD masks.
- **Make branches predictable before going branchless:** Sorting or partitioning
  hot batches by predicate lets the branch predictor hit >99% when the scan
  amortizes partitioning cost.
- **Watch short-circuit operators:** Complex `&&`/`||` chains emit separate
  conditional jumps that can confuse predictors even when the combined result
  is steady. When operands are strictly boolean (`0`/`1`), cheap, and
  side-effect-free, bitwise `&`/`|` or precomputed dense byte arrays (avoid
  bit-packed `std::vector<bool>`) can remove intermediate branches.
- **Use branchless selection selectively:** Arithmetic masking or indexing by a
  strict `0`/`1` predicate computes both sides using idle ILP units with zero
  pipeline flushes. Always re-benchmark: branchless code slows down predictable
  branches, reduces readability, and can block compiler auto-vectorization.

## 4. Multicore Scaling, False Sharing, and Lock Contention

Adding threads beyond physical cores (SMT/hyperthreading) typically yields only
25–50%—or zero—gain and must be measured. More importantly, memory-bound code
hits a wall once threads saturate shared L3/DRAM bandwidth (often 4–6 threads).

- **Cache coherence makes shared writes expensive:** An atomic write or lock
  acquires exclusive ownership of an entire **64-byte cache line**,
  invalidating copies in every other core's cache and forcing expensive
  coherence traffic (cache-line bouncing).
- **Eliminate false sharing:** When threads update *distinct* variables that
  sit inside the same 64-byte cache line (such as adjacent elements of a
  per-thread counter array), performance collapses just like true sharing.
  - Isolate hot per-thread state on thread-local stack variables or pad/align
    entries to cache-line boundaries:
    - **Rust:** `#[repr(align(64))]` or `CachePadded<T>` (128 B on Apple Silicon/ARM64).
    - **C++17:** `alignas(std::hardware_destructive_interference_size)`.
    - **Go:** Explicit `[64]byte` (or `[128]byte` for ARM64) struct padding.
- **Share nothing first, shard second, lock third:** Doing zero synchronization
  always beats optimizing a lock. Give each worker a private local accumulator
  and merge into shared state once at completion. When shared access is
  unavoidable, batch multiple operations under one lock acquisition if critical
  sections are short.
- **Right-size locks and transaction boundaries:** Provide weak thread safety
  on low-level containers and place locks at **transactional application
  boundaries** so invariants hold before and after every call (never split
  `empty()` and `pop()` across separate locks). Prefer standard OS mutexes
  over custom spinlocks—naive spinlocks bounce cache lines and starve lock
  holders from OS scheduling. Treat `RwLock`/`shared_mutex` skeptically: its
  extra bookkeeping loses to a plain mutex on short critical sections and only
  wins when reads dominate *and* critical sections are long.
- **Avoid premature lock-free cleverness:** Lock-free CAS loops waste CPU
  under high contention (retrying threads steal cycles), introduce ABA and
  deferred-reclamation hazards, and are vastly harder to verify without clear
  critical sections. Use sharding, batching, or read-mostly atomic snapshot
  publishing (acquire/release pointer swap to immutable data) before writing
  custom lock-free structures—and always test non-mutex ordering under Thread
  Sanitizer (TSAN), because x86's strong implicit ordering hides bugs that
  break on ARM.
