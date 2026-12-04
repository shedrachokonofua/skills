# Isolation, Reproduction, and Causal Verification

Tactical playbook for deterministic reproducers, intermittent bugs, non-masking
instrumentation, bisection, audit trails, and causal verification. Grounded in
David J. Agans's *Debugging* (Chapters 4–9 and 11); see [../SKILL.md](../SKILL.md)
for the nine-rule triage loop.

## 1. Deterministic Minimal Reproducers

- **Anchor the starting state:** Record commit SHA, runtime/compiler versions,
  lockfile hash, config, schema/seed data, and process state (cold vs. warm
  cache). Clear carryover state between runs.
- **Shrink the trigger, not the reality:** Trim unrelated requests, records,
  and modules step by step, verifying after each cut that the *same* failure
  signature persists. Stop shrinking the moment the signature shifts.
- **Capture and replay real inputs:** For integration or production bugs,
  replay sanitized failing payloads and exact call sequences against the
  failing build. Never build a synthetic stress test for a *guessed* mechanism.
- **Bound destructive failures:** Clone the failing revision and dataset into
  an isolated replica to limit blast radius while keeping the trigger intact.
- **End "impossible" debates live:** When someone claims a bug "cannot happen,"
  run the exact failing sequence together so observation beats assumption.

## 2. Taming Intermittent Failures and Heisenbugs

Intermittent bugs are deterministic bugs driven by uncontrolled variables
(scheduling, network jitter, cache eviction, clock skew, memory layout, or
external state).

### Two-Way Stimulation

1. **Amplify or randomize to increase failure rate:** Automate looping, raise
   concurrency, inject bounded jitter, or tighten pool ceilings—without
   *over-amplifying* into timeouts, OOMs, or unrelated faults that mask the bug.
2. **Pin one variable to make it stop failing:** If fixing one variable
   (single-threaded run, fixed clock, deterministic seed, pinned shard) stops
   the bug, you found a causal factor; sweep its values to pinpoint the trigger.

### Binary Signatures Over Coincidental Correlations

- Capture identically formatted structured logs on **every run** (pass and fail).
- Compare pass vs. fail cohorts for **binary invariants**—conditions *always*
  present on failure or *never* present on success (e.g., an out-of-order
  callback or reused connection)—and ignore weak statistical coincidences.

### Instrumentation Hygiene (Observer Effect)

Debug logs, unoptimized builds, and breakpoints alter timing, binary size, and
memory layout—often hiding timing bugs:

1. **Instrument the exact failing revision** (not a later branch).
2. **Re-trigger immediately** after adding probes to prove the bug still occurs.
3. **Prefer toggleable structured logging** (runtime or startup switches,
   consistent fields for filtering) over compile-only debug prints.
4. **Log derived diagnostics:** Emit elapsed latency, pointer/offset deltas,
   queue-depth changes, and sequence gaps—not only raw hex or payload dumps.
5. **Trigger before ring buffers wrap:** Attach an error, assertion, or
   watchdog trigger that freezes pre-failure traces before new events overwrite
   them.

## 3. Binary Search, Differencing, and Version Bisection

### Data-Flow Binary Search (Divide and Conquer)

- **Start at the bad end:** Inspect the corrupt output or error boundary first,
  then probe the upstream midpoint. At fan-in points (multiple producers or
  middleware stages), check each incoming branch just upstream of the join.
- **Widen when pinned to an edge:** If the earliest point in scope is already
  bad—or the latest is still good—your range excluded the bug; widen to callers,
  proxies, serialization, build outputs, or downstream consumers.
- **Inject recognizable synthetic patterns:** Send unique markers or monotonic
  sequences to expose truncation, byte-swapping, or stale caching, and verify
  the bug still reproduces with the synthetic input.

### Controlled Differencing

Run one passing and one failing case on the *same* host, build, and config with
minimal input delta. Diff the **entire** trace or structured log (stripping
only incidental timestamps/IDs), because the first divergence often appears far
upstream of the crash.

### Regression Bisection (`git bisect`)

1. Bracket verified known-good and known-bad commits; automate via
   `git bisect run` whenever possible.
2. Inspect *everything* in the first bad commit—source, lockfiles, runtime or
   compiler bumps, and configuration.
3. Classify the fault:
   - **Direct defect:** New logic is wrong -> fix it.
   - **Interface incompatibility:** New component is valid, but an unchanged
     peer expects the old contract -> align the interface.
   - **Exposed latent hole:** Changed timing, load, or size uncovered a
     pre-existing defect -> plug the hole, not just the caller.

## 4. Structured Audit Trail Template

Keep a running digital log for any investigation lasting more than 10 minutes:

```markdown
## Context
- Commit / Artifact: <sha, image tag, or build ID>
- Environment & Toolchain: <OS, runtime/compiler versions, target env, flags>
- Quantified Symptom: <exact error, rate/magnitude, duration, UTC window>

## Known Good vs. Known Bad
- Good: <exact command/input/state that succeeds>
- Bad: <exact command/input/state that fails>

## Experiment Log (One Variable Per Row)
| # | Single Change / Probe | Prediction | Observed Result | Reverted? |
|---|---|---|---|---|
| 1 | Check deployed SHA & config | Matches commit X | Stale build Y running | N/A |
| 2 | Log sequence IDs at stage B | IDs monotonic | Duplicate ID on retry | Yes (probe) |
```

## 5. Causal Fix Verification and Process Hardening

### The Re-Break / Re-Fix Proof

Incidental tweaks during debugging (cleared caches, changed test order, leftover
flags) often hide bugs locally while shipping broken code. For code and design
fixes:

1. Run the original reproducer with **only** the intended fix -> passes.
2. Revert **only** the fix (identical harness, seed, and env) -> fails again.
3. Reapply the fix -> passes again.

*(Skip re-breaking for one-off destructive operational repairs where rollback
would cause outage or data loss.)*

### Verifying Intermittent Fixes Without Statistical Traps

Passing 25 retries proves little if a bad patch merely shifted failure rate from
1-in-10 to 1-in-30. Instead, force or observe the **exact triggering sequence**
and confirm the system handles it cleanly; if you still cannot reproduce,
compare old vs. new builds under the original scenario and ship targeted field
instrumentation rather than closing as "cannot repro."

### Root Cause and Systemic Prevention

Reject symptom masks (`sleep`, blind retries, silent catches). Fix the root
cause, add a deterministic regression test for the exact trigger, and close the
process gap (types, assertions, CI checks, or built-in observability).
