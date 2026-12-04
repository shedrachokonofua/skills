---
name: software-design
description: >-
  Manage software complexity when designing, implementing, refactoring, or
  reviewing code. Apply deep modules, information hiding, somewhat
  general-purpose interfaces, error-free semantics, design-it-twice
  alternatives, high-signal comments, and Red Flag diff audits. Use when
  structuring modules, designing APIs or classes, simplifying error handling,
  refactoring tangled code, or reviewing diffs for structural complexity.
---

# Software Design

Minimize structural complexity—anything that makes software hard to understand
and modify. Working code is only the baseline; your primary deliverable is a
clean, obvious design that facilitates future changes.

## Core Strategic Workflow

Complexity accumulates incrementally through dozens of small compromises. Adopt
a **strategic programming** mindset: invest **10–20% of development time**
continuously in clean abstractions, upfront documentation, and repairing design
flaws as soon as they appear. Reject **tactical programming** ("just get it
working") and never act as a **tactical tornado** who ships fast by leaving
structural messes for teammates.

1. **Diagnose where complexity hurts most**: Total system complexity weights
   each module by how often developers touch it (`C = sum(c_p * t_p)`). Isolate
   unavoidable complexity in rarely modified internals.
2. **Design it twice**: Before coding any major interface, class, or subsystem,
   sketch 2–3 radically different alternatives and compare trade-offs explicitly.
3. **Write comments first**: Draft module, public method, and field comments
   before implementing bodies. Treat long or awkward comments as an early design
   canary.
4. **Build deep, somewhat general-purpose modules**: Hide maximum functionality
   behind the narrowest, simplest interface that serves current needs cleanly.
5. **Pull complexity downward & eliminate special cases**: Absorb hard decisions
   inside implementations, compute sensible defaults, and define errors out of
   existence where callers do not need them.
6. **Leave modified code cleaner**: Refactor existing structures toward the
   design you would choose if building with the new requirement from scratch.
   Structure increments around **abstractions**, not just features.

## Complexity Diagnostics

| Symptom | Root Cause | Concrete Remedy |
| --- | --- | --- |
| **Change amplification** — one small change edits many files | **Dependencies** — shared knowledge leaked across modules | Encapsulate the decision in one deep module; expose a single obvious API |
| **Cognitive load** — high mental effort to make a safe change | **Dependencies + Obscurity** — wide interfaces, boilerplate, inconsistent rules | Collapse shallow layers; pull complexity down; supply sensible defaults |
| **Unknown unknowns** *(worst)* — unclear what to edit or what invariant exists | **Obscurity** — hidden coupling, false abstractions, vague names, missing docs | Simplify structure first; document invariants, units, and side effects |

Line count is not a measure of complexity: shorter code with high cognitive load
is more complex than slightly longer, obvious code.

## Non-Negotiable Design Rules

- **Optimize interfaces for common usage**: make defaults handle the 90% case
  automatically; isolate rare overrides so typical callers never see them.
- **Prefer a simple interface over a simple implementation**: take extra care
  inside the module so every caller's code stays clean.
- **Separate general-purpose from special-purpose code**: push feature-specific
  policy up to top-level callers or push backend quirks down behind a uniform
  interface.
- **Change abstractions across every layer**: adjacent layers with matching
  abstractions indicate redundant wrappers or misplaced responsibilities.
- **Design for ease of reading, not ease of writing**: spend an extra minute on
  named structs, precise identifiers, and clear comments so every future reader
  succeeds on their first guess.
- **Separate what matters from what does not**: emphasize essential invariants
  and contracts; hide incidental details.

## Antipatterns → Exact Fixes

| Antipattern | Why It Fails | Exact Fix |
| --- | --- | --- |
| **Classitis / shallow wrappers** (chaining stream + buffer classes, 1-line helpers) | Adds interfaces without hiding complexity; boilerplate accumulates | Merge closely related layers; enable common behavior (like buffering) by default |
| **Temporal decomposition** (splitting `Read`/`Process`/`Write` into separate classes) | Leaks shared format knowledge across execution stages | Decompose by **knowledge hidden**; keep format parsing and serialization together |
| **Over-specialized APIs** (`backspace`, `deleteKey`, `deleteSelection`) | Leaks caller/UI concepts downward; creates single-use shallow methods | Expose somewhat general-purpose primitives (`insert`, `delete(start, end)`) |
| **Pass-through methods** forwarding identical signatures | Adjacent layers share the same abstraction; doubles maintenance surface | Expose lower layer directly, redistribute responsibilities, or merge classes |
| **Pass-through variables** threaded through intermediate signatures | Forces unrelated layers to know about deep configuration | Share via an existing common object or an immutable `Context` passed to constructors |
| **Over-defensive exceptions** (throwing on missing delete target or clamped range) | Expands every caller's interface with rarely tested recovery code | Redefine semantics so normal flow absorbs edge cases (idempotent delete, overlapping slice) |
| **Exporting tuning knobs** for internal policies (e.g., static retry delay) | Pushes complexity upward onto every caller and operator | Compute dynamically inside the module; expose knobs only when domain intent lives with callers |
| **Splitting methods by line count** (e.g., "every function < 20 lines") | Creates **conjoined methods** readers must jump between | Keep related logic together; split only for independent subtasks or cleaner caller APIs |
| **Generic containers & vague names** (`Pair<K, V>`, `block`, `status`, `data`) | Forces readers to trace declarations and call sites; breeds silent bugs | Define small named domain types; choose precise, consistent identifiers (predicates for booleans) |
| **Delayed or code-repeating comments** (`// increment count`) | Adds clutter without explaining abstractions or intent; drifts fast | Write interface/field comments first capturing abstraction, invariants, units, and *why* |

## Error-Handling Escalation Ladder

Throwing errors is easy; handling them dominates complexity and breeds bugs.
Apply these four techniques in order to shrink handler count:

1. **Define errors out of existence**: redefine semantics so edge inputs are valid normal cases (idempotent delete, clamped range slice, Unix open-file unlink).
2. **Mask at a low level**: resolve transient or unimportant failures internally so higher layers remain unaware (e.g., transport retransmission).
3. **Aggregate upward (or promote rare errors)**: let sibling errors propagate to one top-level request handler; promote rare minor errors into an existing major recovery path.
4. **Just crash (fail fast)**: log diagnostics and abort on rare, unrecoverable failures (e.g., OOM, broken internal invariants) when appropriate for the application.

*Guardrail*: never mask or define away failures that callers genuinely need in order to remain correct.

## Code Review Red Flags Checklist

Complexity and obviousness are judged strictly by the **reader**, never the
author. Run a four-pass audit on every diff—(1) module depth & boundaries,
(2) leakage & layer abstraction, (3) errors & config knobs, (4) naming,
comments & obviousness—and block or refactor on any red flag:

- [ ] **Shallow Module**: Interface is nearly as complex as its implementation.
- [ ] **Information Leakage**: The same design decision or format appears in multiple modules (watch especially for silent back-door leakage).
- [ ] **Temporal Decomposition**: Module boundaries mirror execution order instead of encapsulated knowledge.
- [ ] **Overexposure**: Common API usage forces callers to learn rarely used features or options.
- [ ] **Pass-Through Method**: Method merely forwards arguments to another method with a similar signature.
- [ ] **Repetition**: Nontrivial logic repeats across call sites because the right abstraction is missing.
- [ ] **Special-General Mixture**: Application-specific policy is tangled inside general-purpose infrastructure.
- [ ] **Conjoined Methods**: Understanding one method's body requires reading another method's body simultaneously.
- [ ] **Comment Repeats Code**: Comment adds nothing a first-time reader cannot read from adjacent code.
- [ ] **Implementation Documentation Contaminates Interface**: Public/interface docs describe internal mechanics callers should not depend on.
- [ ] **Vague Name**: Identifier is too broad (`count`, `block`, `flag`) to convey a clear mental image.
- [ ] **Hard to Pick Name**: Struggling to name an entity cleanly indicates blurred or overloaded responsibilities.
- [ ] **Hard to Describe**: Complete documentation for a method or field must be long and convoluted.
- [ ] **Nonobvious Code**: Quick reading does not yield an accurate first guess about behavior (e.g., generic tuples, mismatched types, undocumented callbacks, violated expectations).

## Deep-Dive References

Load only the reference matching your current task:

- **Structuring modules, boundaries, and APIs** → [references/deep-modules-and-abstractions.md](references/deep-modules-and-abstractions.md)
  Deep vs. shallow modules, true vs. false abstractions, information hiding/leakage, somewhat general-purpose design, distinct layer abstractions, pass-through elimination, and join-vs-split rules.
- **Taming complexity, errors, configuration, and hot paths** → [references/complexity-errors-and-interfaces.md](references/complexity-errors-and-interfaces.md)
  Complexity math, strategic vs. tactical investment, pulling complexity downward, configuration discipline, defining errors out of existence, exception masking/aggregation/promotion/crashing, and critical-path performance.
- **Writing docs, naming, evolving legacy code, and reviewing diffs** → [references/comments-evolution-and-review.md](references/comments-evolution-and-review.md)
  Design-it-twice protocol, write-comments-first workflow, interface vs. implementation comments, naming precision/consistency, code obviousness, strategic modification, and evaluating OO/Agile/TDD practices.
