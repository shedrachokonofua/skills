# The Nine Rules Playbook for Software Debugging

Detailed operational guidance for each of David J. Agans's nine rules,
translated from *Debugging* to modern software, distributed systems, and
agent-assisted engineering. Return to [../SKILL.md](../SKILL.md) for the
high-level triage loop.

## 1. Understand the System

You cannot recognize an anomaly if you do not know what normal looks like.
Bugs cluster in the parts of a system you do not understand.

- **Read authoritative specifications first:** Check API contracts, protocol
  specs, database isolation semantics, language/runtime guarantees, and
  library behavior—including edge-case parameters that look minor until they
  bite. Do not trust memory for pinouts, error codes, defaults, or timeouts.
- **Map the architectural road map:** Know the data flow and trust boundaries
  between clients, proxies, services, queues, workers, and storage so you can
  place test points accurately.
- **Take internal docs and samples with a bag of salt:** Specs, comments, and
  vendor examples can be wrong or omit error recovery, yet reading them still
  reveals what the authors *intended* to build—and bugs frequently live in the
  gap between intent and implementation.
- **Understand translation layers:** Know how compilers, bundlers, ORMs,
  serializers, and runtimes transform source into execution (struct padding,
  floating-point rounding, SQL query plans, event-loop microtasks).
- **Know each tool's blind spots:** A step-through debugger exposes logic bugs
  but destroys real-time/concurrency timing; a profiler exposes timing hotspots
  but not logic errors; sampled traces miss rare tail events unless triggered
  correctly. Configure capture triggers and ring buffers so crash context is
  preserved before buffers overwrite.

## 2. Make It Fail

Watching the failure happen while instrumentation is attached turns mystery
into mechanics.

- **Start from a known clean state:** Document every precondition (schema
  version, seed data, config, cold vs. warm cache) and exact input sequence.
- **Prefer the real failing setup over guessed simulations:** Simulating a
  *guessed* failure mechanism locally usually fails to reproduce or triggers a
  brand-new distracting bug. Re-creating on a second environment is useful
  only to confirm a design defect—and must still trigger the same symptom.
- **Stimulate intermittent bugs carefully:** Automate repetition, increase load,
  or control environmental variables (clock, concurrency, latency, memory
  limits). Never over-amplify to the point of breaking something unrelated and
  masking the real defect.
- **Resolve "that can't happen" with live reproduction:** When someone says a
  failure is impossible, they are usually right about their *assumed mechanism*
  and wrong about the failure's existence. Reproduce the reported sequence in
  front of them to expose the real path.

## 3. Quit Thinking and Look

There are always more ways for a system to break than even strong engineers
can imagine. High-level symptoms (HTTP 500, checksum failure, timeout, UI
freeze) hide wildly different low-level mechanisms.

- **Look directly at low-level state:** Inspect wire payloads, exact SQL
  statements and row versions, stack/heap state, syscall errors, and raw
  structured logs rather than deducing causes from surface messages.
- **Iterate observation until candidates collapse:** Do not stop at the first
  red log line; drill down step by step until only a tiny set of lines or
  interactions could produce what you actually see.
- **Use guesses only to aim your next probe:** Form a hypothesis to decide what
  to inspect next—then confirm it with data before writing a fix.
- **Guard against the observer effect:** Adding logging, debug builds, or
  breakpoints alters timing and memory layout. Start from the exact failing
  revision and re-trigger the failure after instrumenting to prove you did not
  hide the bug.

## 4. Divide and Conquer

This is the only rule that directly locates the defect; the other eight exist
to make binary search reliable.

- **Satisfy both prerequisites of binary search:** (1) Know the full range—if
  unsure, treat the entire system as the range and widen immediately if your
  search pins against an assumed boundary; (2) verify each midpoint test
  cleanly distinguishes *good* from *bad*.
- **Start at the bad end and walk upstream:** Multiple inputs and subsystems
  converge like tributaries into a river. Auditing healthy upstream inputs
  wastes hours; start where output is visibly corrupt and inspect branch/join
  points moving upstream.
- **Inject known test patterns:** Feed distinctive, easy-to-spot payloads to
  see exactly which stage corrupts or drops data—and confirm the bug still
  reproduces with the synthetic pattern before trusting it.
- **Fix known masking bugs right away:** When multiple bugs coexist, a known
  defect or noise source (uninitialized fields, broken retries, noisy health
  checks) obscures the primary fault. Fix confirmed defects immediately, while
  avoiding detours into speculative or cosmetic cleanups.

## 5. Change One Thing at a Time

Treat debugging like a controlled experiment.

- **Mutate one variable, then observe:** Changing two things at once makes
  causality unknowable and risks canceling or masking effects.
- **Revert failed experiments immediately:** Leaving a failed fix in place can
  silently introduce a second failure that looks identical to the first.
- **Recognize the shotgun signal:** If you feel tempted to tweak three settings
  at once, you cannot see the target—stop changing code and add visibility.
- **Diff failing vs. passing baselines:** Keep machine, build, config, and
  inputs identical except for the trigger, then compare full logs/traces side
  by side.
- **Trace regressions without blaming blindly:** Bisect to the first failing
  version, then check whether the new change (a) introduced a bug, (b) is
  valid but incompatible with an unchanged interface, or (c) exposed a latent
  pre-existing hole—in which case, plug the hole, not just the caller.

## 6. Keep an Audit Trail

Human (and agent context-window) memory drops the subtle detail that turns out
to be the trigger.

- **Log every step in sequence:** Record what you ran, in what order, and the
  exact outcome as you go, in a searchable digital log.
- **Quantify symptoms precisely:** Replace "it got slow" or "it errored" with
  exact error codes, counts, latency magnitude, duration, and synchronized UTC
  timestamps so external reports align with distributed service logs.
- **Annotate logs with external context:** Record deployments, traffic spikes,
  scheduled jobs, user actions, and build/toolchain versions (compilers,
  runtimes, lockfiles)—not just source commits.

## 7. Check the Plug

Bizarre behavior frequently stems from violated foundational assumptions rather
than exotic defects.

- **Verify foundation factors first:** Confirm the running commit/container
  tag, build freshness (no stale cache or uncompiled artifact), target
  environment/database, configuration values, permissions, network
  reachability, and feature flags.
- **Verify explicit startup initialization:** Never assume implicit defaults or
  warm state; check migrations, seed state, caches, and lifecycle hooks.
- **Test the test tool:** Validate diagnostic tools against a known-good state
  (for example, confirm a log statement prints unconditionally, verify test
  assertions actually fail when broken, check tool default flags). Remember
  that compilers, frameworks, and libraries are written by engineers and can
  harbor bugs too.

## 8. Get a Fresh View

Staring at one theory puts you at the bottom of a cognitive rut.

- **Seek fresh perspective early:** Asking for help is a sign of engineering
  rigor, providing an unbiased view, domain expertise, and pattern memory.
- **Report facts and symptoms, never theories:** State what happened, exact
  conditions, what is deterministic vs. intermittent, and what you observed.
  Withhold your pet theory so you do not pull the helper into the same rut;
  if you are the helper, interrupt theories and ask for raw observations.
- **Re-read docs with symptom focus:** Returning to specifications after seeing
  the concrete failure often reveals a clause you skimmed right past earlier.
  Evaluate advice critically—true experts offer concrete search hints, not
  vague buzzwords, and even experts can be mistaken.

## 9. If You Didn't Fix It, It Ain't Fixed

Never close an investigation on confidence alone.

- **Test under the original failing conditions:** Re-run the exact reproducer
  or triggering sequence that originally failed.
- **Prove causality with the re-break / re-fix cycle:** For software and design
  fixes, remove *only* the intended fix and verify the bug returns, then
  reapply it and verify the bug disappears. Incidental changes made during
  debugging often hide bugs locally while shipping broken code to users.
- **Reject magical disappearance:** Intermittent bugs do not heal themselves;
  environmental conditions changed. Compare old vs. new builds or ship targeted
  instrumentation to catch the next occurrence.
- **Fix the root cause and the process:** Replacing a blown fuse without fixing
  the short blows the next fuse. Eliminate the underlying fault, add a
  regression test, and update design/CI guardrails so the defect class cannot
  silently re-enter.
