# Complexity, Error Semantics & Interface Design

Use these principles to diagnose structural complexity, justify strategic design
investments, pull complexity out of caller interfaces, eliminate unnecessary
error handlers, and optimize bottlenecks cleanly.

## The Complexity Model & Strategic Investment

**Complexity** is anything in system structure that makes software hard to
understand and modify. It is experienced per task—a large, feature-rich system
that is easy to modify is simpler than a tiny, tangled one.

Weight overall complexity by developer touch frequency: `C = sum(c_p * t_p)`,
where `c_p` is the complexity of part `p` and `t_p` is the fraction of time
spent working on it. Encapsulating unavoidable complexity where developers
rarely touch it is almost as effective as eliminating it.

### Two Causes → Three Symptoms

1. **Dependencies** (code cannot be understood or modified in isolation) cause:
   - **Change amplification**: a simple logical change forces edits across many places.
   - **Cognitive load**: callers must hold wide APIs, manual cleanup rules, or subtle cross-module interactions in memory.
   - *Goal*: minimize dependencies and replace implicit, scattered dependencies with explicit, compiler-checked APIs.
2. **Obscurity** (important information is not obvious—generic names, missing units, undocumented tables, inconsistency) causes:
   - **Unknown unknowns** *(most dangerous)*: developers cannot even discover what code must change or what invariant exists until bugs surface.
   - **Cognitive load**: reading wide swaths of code to reconstruct missing intent.
   - *Goal*: simplify design first (heavy documentation needs often flag a flawed design), then document remaining non-obvious rules.

### Strategic vs. Tactical Programming

Complexity is **incremental**—no single shortcut ruins a codebase, yet hundreds
of "small compromises" paralyze it. Adopt zero tolerance for avoidable complexity:

| Mindset | Behavior | Outcome |
| --- | --- | --- |
| **Tactical** | Optimize purely for finishing today's ticket; accept kludges; postpone cleanup; celebrate **tactical tornadoes** | Short-term speed burst followed by compounding technical debt that slows every future change and drives away strong engineers |
| **Strategic** | Invest **10–20% of time continuously** in design quality (not big-upfront waterfall): **proactive** (compare alternatives, clean abstractions, upfront docs) + **reactive** (fix design mistakes immediately instead of patching around them) | Modest upfront slowdown quickly repaid once developer memory fades; past investments fund ongoing cleanups for free |

## Pull Complexity Downwards & Configuration Discipline

Most modules have many more callers than implementers. When unavoidable
complexity belongs to a module's core domain, absorb it inside the
implementation so callers get a simpler interface: **a simple interface matters
more than a simple implementation**.

- **Example**: In a text editor backed by line storage, a line-oriented API (`getLine`/`putLine`) keeps the text class simple while forcing every UI caller to split and join lines. A character-range API pulls splitting/joining downward into one place, lowering system-wide complexity.
- **Configuration parameters push complexity upward**: exporting knobs (cache sizes, static retry intervals, buffer counts) shifts unfinished design work onto callers and operators who rarely know optimal values—and static configs rot as workloads shift.
- **The config gate**: before exporting any configuration parameter, ask: *"Can callers or operators determine a better value than this module can compute automatically?"*
  - Compute dynamically when possible (e.g., measure successful round-trip times to derive retry intervals automatically).
  - Export parameters only when domain intent lives exclusively outside the module (e.g., caller-assigned request priority), and always provide safe defaults so common callers never specify them.
- **Guardrail (don't over-pull)**: pull complexity downward ONLY when all three hold: (1) it is closely related to the module's existing functionality, (2) pulling it down simplifies callers elsewhere, and (3) pulling it down simplifies the module's own interface. Never absorb unrelated application/UI logic into a general module.

```go
// BAD: Punts tuning upward via static config that drifts as network latency changes
type RpcClientBad struct { RetryIntervalMs int }

// GOOD: Pulls complexity downward; derives retry interval from observed RTT
type RpcClient struct { smoothedRtt time.Duration }
func (c *RpcClient) retryInterval() time.Duration {
    return max(2*c.smoothedRtt, 5*time.Millisecond) // adapts automatically
}
```

## Four Techniques to Shrink Error-Handling Complexity

Exceptions—whether thrown objects or special error return codes—are a primary
driver of complexity. They interrupt control flow, force delicate state
unwinding on abort, spawn secondary failures during recovery, clutter normal
paths, and rarely execute in tests ("code that hasn't been executed doesn't
work"). Studies of distributed storage outages trace >90% of catastrophic
failures to broken error handling. Every exception a method can emit expands
both its own interface and every caller's stack above it.

Throwing errors is cheap; handling them is expensive. Minimize the number of
places where exceptions must be handled using four techniques:

| Technique | Mechanism | Best Applied When | Classic Example |
| --- | --- | --- | --- |
| **1. Define errors out of existence** *(best)* | Redefine API semantics so edge conditions are valid normal behavior | Caller rarely cares about the edge condition; checking/catching adds clutter | Idempotent delete (`unset` ensures absence); Unix `unlink` on open files; clamped/overlapping `substring` |
| **2. Mask exceptions** | Detect and resolve the failure inside a low-level module | Failure is transient or low-level and callers cannot act better than the module | Transport retransmission hiding dropped packets; NFS client retrying an unreachable server |
| **3. Aggregate (and promote) exceptions** | Let many distinct errors propagate up to one generic high-level handler; optionally promote rare minor errors into a larger tested recovery path | Many operations share the same recovery action (e.g., abort request + format error response) | Top-level HTTP dispatcher formatting request-error responses; storage node crashing on rare object corruption to reuse node-rebuild recovery |
| **4. Just crash (fail fast)** | Log clear diagnostics and abort immediately | Error is rare and unrecoverable for this application | Out-of-memory (`ckalloc` aborting on `malloc` failure); unrecoverable invariant violation |

### Before vs. After: Defining Away Errors (Rust)

```rust
// BAD: Defensive error proliferation forces every caller to pre-validate or branch
fn slice_range_bad(s: &str, start: usize, end: usize) -> Result<&str, SliceError> {
    if start > end || end > s.len() { return Err(SliceError::OutOfBounds); }
    Ok(&s[start..end])
}
fn delete_key_bad(store: &mut HashMap<String, String>, key: &str) -> Result<(), MissingKey> {
    store.remove(key).ok_or(MissingKey)?; // forces catch-and-ignore during cleanup
    Ok(())
}

// GOOD: Normal semantics cover edge cases; zero error paths for callers
fn slice_range(s: &str, start: usize, end: usize) -> &str {
    let lo = start.min(s.len());
    let hi = end.min(s.len()).max(lo);
    &s[lo..hi] // returns characters overlapping [start, end), empty if start >= end
}
fn ensure_removed(store: &mut HashMap<String, String>, key: &str) {
    store.remove(key); // contract: ensure key no longer exists
}
```

### Before vs. After: Exception Aggregation (TypeScript)

```typescript
// BAD: Every route handler repeats try/catch and leaks HTTP error syntax
function handleOrderBad(req: HttpRequest, res: HttpResponse) {
  let qty: number;
  try { qty = req.getIntParameter("quantity"); }
  catch (e) { res.writeError(400, `missing/bad quantity: ${e}`); return; }
  // repeated for every parameter and every route...
}

// GOOD: Propagate RequestError upward; one dispatcher formats all responses
class RequestError extends Error { constructor(public status: number, msg: string) { super(msg); } }

function dispatch(req: HttpRequest, res: HttpResponse, handler: RouteHandler) {
  try { handler(req, res); }
  catch (e) {
    if (e instanceof RequestError) { res.writeError(e.status, e.message); return; }
    throw e; // keep process-fatal errors separate from request-abort errors
  }
}
```

### Applying Aggregation, Promotion & Crashing Safely

- **Aggregate upward, mask downward**: masking works best in low-level shared modules (preventing N callers from writing handlers); aggregation works best several layers *up* the stack (catching errors from many sibling handlers in one request loop). Keep error *message construction* at the throw site (which knows what failed) and *response formatting* in the top-level handler (which knows protocol syntax)—preserving information hiding.
- **Error promotion trade-off**: promoting a small error (corrupted record) into a big failure (node restart) shrinks code and exercises recovery paths more often, but raises per-incident recovery cost. Use only for **rare** errors—never frequent ones like packet loss.
- **Crash suitability is domain-dependent**: aborting on disk I/O errors makes sense in a CLI tool, but violates the core value of a replicated storage service whose job is recovering lost data.
- **Guardrail (don't hide critical failures)**: never swallow or define away errors callers *need* to know (e.g., silently dropping network write failures hides lost messages from callers). Remember: while defensive errors catch some bugs, excess error code creates more bugs—simplicity wins overall *provided* important failure modes stay visible.

## Designing for Performance Without Breaking Simplicity

Simple, deep designs are usually fast: fewer layers, fewer allocations, and
fewer special-case checks reduce both complexity and latency.

1. **Build intuition for expensive operations**: network RPCs, disk/flash I/O, dynamic memory allocation, lock contention, and cache misses dominate cost—pick naturally fast structures when complexity is equal.
2. **Measure before optimizing**: never tune on guesswork; profile first to verify the actual bottleneck and re-measure afterward.
3. **Prefer structural fixes over micro-hacks**: fix algorithmic or I/O-amplification causes first. If an optimization complicates an interface, start simple and optimize only with evidence.
4. **Design proven bottlenecks around the critical path**:
   - Identify the minimum straight-line code needed for the common case.
   - Move special-case checks *off* the critical path—collapse them into a single upfront `if` guard branching to simpler off-path handlers.
   - Consolidate fragmented helper calls on the hot path and maintain derived state on write to avoid repeated recomputation on read, keeping the optimization hidden behind a clean interface.

```go
// Single upfront guard keeps the common read path straight-line; derived
// `contiguousLen` is maintained on write so hot reads skip chunk walks.
func (b *Buffer) ReadFast(offset, n int) []byte {
    if offset+n <= b.contiguousLen { // single guard for 99% common case
        return b.head[offset : offset+n]
    }
    return b.readAcrossChunksSlow(offset, n) // off-path: optimize for clarity
}
```
