---
name: debugging-discipline
description: >-
  Systematic software debugging workflow and evidence-first triage discipline
  grounded in David J. Agans's nine rules. Use when investigating failing tests,
  production incidents, regressions, race conditions, flaky or intermittent
  failures (Heisenbugs), or any bug where guesswork has stalled progress.
---

# Debugging Discipline

Debugging is a systematic discipline of direct observation, controlled
experimentation, and causal proof—not intuition or shotgun patching. Grounded in
David J. Agans's *Debugging: The 9 Indispensable Rules for Finding Even the Most
Elusive Software and Hardware Problems*, this workflow keeps engineers and
coding agents from chasing imagined causes or shipping unverified masks.

## The Nine Rules (Operational Summary)

| # | Rule | Operational Discipline |
|---|---|---|
| 1 | **Understand the system** | Read specs, source, and architecture before guessing. Know what "normal" looks like and what your diagnostic tools can—and cannot—observe. Treat internal docs and sample code with skepticism. |
| 2 | **Make it fail** | Build a deterministic reproducer from a clean starting state. Stimulate intermittent triggers without causing unrelated faults. Never claim to fix a bug you could not make fail. |
| 3 | **Quit thinking and look** | Observe low-level runtime evidence (logs, traces, queries, memory, packets) before theorizing. Use hypotheses only to decide *where* to look next—never to patch blind. |
| 4 | **Divide and conquer** | Binary search the failing range across layers, inputs, or commits (`git bisect`). Start at the bad end and walk upstream. Fix known masking bugs first. |
| 5 | **Change one thing at a time** | Isolate one variable per experiment. Revert every failed edit immediately. Compare failing runs against an identical known-good baseline ("differencing"). |
| 6 | **Keep an audit trail** | Record exact actions, order, UTC timestamps, commit/toolchain versions, and quantified symptoms immediately—never trust memory, especially on intermittent failures. |
| 7 | **Check the plug** | Verify basic prerequisites and your tools first: right branch, deployed artifact, target environment, config, startup initialization, and a control test of your instrumentation. |
| 8 | **Get a fresh view** | Break cognitive ruts by asking a peer or revisiting docs with symptom focus. Report **raw facts and symptoms, never theories**, so you do not drag helpers into your rut. |
| 9 | **If you didn't fix it, it ain't fixed** | Verify under the original failure sequence. Toggle only the fix (revert -> fails again, reapply -> passes) to prove causality. Fix the root cause and the process, not the symptom. |

## Fast Triage Loop

Follow this sequence whenever a defect is non-trivial or an initial check fails:

1. **Check the plug (Rule 7):** Confirm you are inspecting the actual failing
   commit, build artifact, runtime environment, configuration, and feature
   flags. Verify your probe works (for example, an unconditional log line or
   known-good test assertion proving your code executes).
2. **Capture the baseline and start an audit trail (Rule 6):** Write down the
   exact failure signature, quantified severity/duration, timestamps, and
   build/toolchain versions before modifying anything.
3. **Make it fail on demand (Rule 2):** Create the smallest reliable reproducer
   from a known clean state using real failing inputs rather than a simulated
   guess. If intermittent, automate repetition or amplify/control one suspect
   variable at a time.
4. **Quit thinking and look (Rule 3):** Inspect actual runtime state at the
   failure point—full error payloads, request/response traces, DB rows,
   register/memory values, or wire bytes. Re-trigger after adding ad hoc
   instrumentation to confirm the probe did not mask the bug.
5. **Divide and conquer (Rule 4):** Start at the bad end (corrupted output or
   error boundary) and split the pipeline, call stack, input, or commit history
   in half. Move upstream until a single transition turns good state into bad.
   If you hit an assumed boundary with no transition, widen the range.
6. **Change one thing at a time (Rule 5):** Test one hypothesis per run. If it
   does not resolve the failure, revert it immediately so side effects cannot
   stack. Diff full logs between an identical passing case and failing case.
7. **Get a fresh view when stalled (Rule 8):** If two consecutive hypotheses
   fail to narrow the range, stop theorizing. Summarize only observed facts,
   exact repro steps, and what you ruled out; re-read component docs focused on
   the exact symptom or bring in fresh eyes.
8. **Prove the fix and harden the process (Rule 9):**
   - Run the original failing sequence against the fix and confirm it passes.
   - **Causality check:** Revert *only* the fix (keeping the test harness and
     environment identical) and confirm the failure returns; reapply and
     confirm it passes.
   - Add an automated regression test covering the exact trigger and address
     any systemic gap (validation, invariant, CI check, or observability).

## Red-Flag Anti-Patterns (Stop Immediately)

- **Shotgun editing:** Changing multiple files, flags, or dependencies in one
  attempt. Feeling the urge to shotgun means you lack visibility—stop editing
  and add instrumentation.
- **Stacking failed patches:** Keeping an unsuccessful edit "just in case." A
  second broken change masks the first and turns one bug into two.
- **Treating silence as a fix:** Declaring a flaky test or intermittent bug
  "resolved" after a handful of passing retries without reproducing the exact
  triggering sequence.
- **Symptom masking:** Adding arbitrary `sleep()` calls, blind retries, wider
  timeouts, or catch-and-ignore blocks without explaining the underlying fault.
- **Simulating a guessed cause:** Writing a synthetic stress test for a *guessed*
  failure mode instead of reproducing the real reported sequence; it either
  never fails or creates a new distracting failure.
- **Poisoning fresh eyes:** Opening a help request with "I think the cache is
  corrupt" instead of raw symptoms, timelines, and conditions.
- **Skipping the obvious:** Debugging complex concurrency or framework internals
  before verifying that the right binary is running, services are initialized,
  and configuration matches expectations.

## Quick Unblock Matrix

| Stuck Situation | Rule to Apply | Immediate Next Action |
|---|---|---|
| Works locally, fails in target env | **Check the plug + Make it fail** | Diff commit SHA, artifact digest, runtime config, and replay real captured inputs against the failing build. |
| Added logging and the bug vanished | **Quit thinking and look (Heisenbug)** | Branch from the exact failing build, switch to lightweight toggleable tracing, and re-trigger before trusting output. |
| Two patches failed to fix it | **Change one thing + Audit trail** | Revert both patches immediately, diff full logs of a passing vs. failing run, and list single-variable experiments. |
| Flaky CI test passes on rerun | **Make it fail + Ain't fixed** | Log every pass/fail run, extract binary always/never invariants, and verify against the exact triggering sequence. |
| Regression after a recent deploy | **Divide and conquer** | Run `git bisect` to the first bad commit, then check for interface incompatibility or an exposed latent defect. |
| Going in circles on one theory | **Get a fresh view** | Write down only raw symptoms, timelines, and repro steps (zero theories), then re-read specs or ask a peer. |

## When Guessing First Is Acceptable

Agans allows exactly one narrow exception to observing before fixing: when a
suspected cause is **both highly probable and trivially cheap to test and
revert** (like swapping a suspect light bulb). Even then, confirm the old
component actually failed ("shake the bulb")—if the quick check does not fix
the issue, revert it immediately and return to direct observation.

## Reference Playbooks

Load the relevant reference when going deeper into a phase:

- [references/nine-rules-playbook.md](references/nine-rules-playbook.md) —
  Detailed operational breakdown of all nine rules translated to modern
  software systems, tool limitations, and common diagnostic traps.
- [references/isolation-repro-and-verification.md](references/isolation-repro-and-verification.md) —
  Tactical guide for minimal deterministic reproducers, Heisenbugs and
  intermittent failures, instrumentation hygiene, binary search/`git bisect`,
  structured audit trails, and causal fix verification.
