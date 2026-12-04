# Four Pillars, Testing Schools, Observable Behavior & Styles

Foundational decision criteria for judging any automated test (unit,
integration, or end-to-end) and choosing the highest-value unit testing style.

## 1. Goal of Testing & Coverage Discipline

The goal of unit testing is **enabling sustainable growth** by catching
regressions as complexity accumulates. Improved design is a useful side effect,
not the primary goal — easily testable code is a good negative indicator of bad
design, but a poor positive indicator of good design.

**Coverage metrics are a negative indicator only:**
- Low coverage (e.g., <60%) reliably flags under-tested code.
- High or 100% coverage proves nothing: compact refactors (ternary operators)
  inflate line coverage, assertion-free tests pass by not throwing, implicit
  state changes (mutated fields/properties) go unverified, and hidden branches
  inside external libraries (`int.parse`, regexes, drivers) are invisible to
  local coverage counters.
- Never enforce rigid numeric coverage targets; they create perverse incentives
  to write low-value tests that bloat maintenance cost.

## 2. The Four Pillars & CAP-Like Trade-Off

Every automated test scores on four attributes whose **product** is its value:

1. **Protection against regressions** — scales with amount of code executed,
   complexity of that code, and its domain significance.
2. **Resistance to refactoring** — degree to which you can refactor internals
   without triggering false positives (red tests when behavior did not break).
   False positives train teams to ignore failures and avoid refactoring.
3. **Fast feedback** — execution speed enabling runs on every code change.
4. **Maintainability** — how easy the test is to understand (size, clarity) and
   run (absence of flaky or heavy out-of-process infrastructure).

### The Mutual-Exclusivity Trade-Off

Like the CAP theorem in distributed systems, **Protection against Regressions,
Resistance to Refactoring, and Fast Feedback are mutually exclusive** — no
single test maximizes all three:

| Test Archetype | Regression Protection | Refactoring Resistance | Fast Feedback | Verdict |
|---|---|---|---|---|
| End-to-End test | Max | Max | Min (also poor Maintainability) | Keep 1–2 post-deploy smoke checks |
| Trivial test (1-line getter) | Min | Max | Max | **Delete** (zero value) |
| Brittle test (coupled to internals) | High | **Zero** | Max | **Delete or rewrite** (false positives) |
| Well-designed Unit test | Good (on complex core) | **Max** | **Max** | Bulk of the test pyramid |
| Well-designed Integration test | **Max** | **Max** | Moderate | Thin layer for controllers + real DB |

**CAP Mapping & Rule:**
- **Resistance to Refactoring ≈ Partition Tolerance (non-negotiable, binary).**
  A test either couples to implementation details or it does not. Never concede
  "a little" refactoring resistance.
- **Maintainability** is mostly orthogonal (except E2E tests, which carry high
  runtime setup costs) — maximize it alongside refactoring resistance.
- **Protection against Regressions (Consistency) vs. Fast Feedback (Availability)**
  is the only legitimate slider: dial toward Fast Feedback for domain unit
  tests and toward Protection for integration tests.

## 3. Classical (Detroit) vs. London Schools

Both schools agree a unit test verifies a small piece of code, runs quickly,
and runs in isolation. They diverge on what **isolation** and **unit** mean:

| Dimension | Classical School (Recommended) | London School (Avoid by Default) |
|---|---|---|
| What is isolated? | **Tests** isolated from each other (parallel-safe) | **SUT class** isolated from all collaborators |
| Definition of a unit | A **unit of behavior** (one or several classes) | A **unit of code** (usually one class) |
| Replaced with test doubles | Only **shared mutable** or **out-of-process** dependencies | **All** dependencies except immutable value objects |
| Real collaborator in test | Still a **unit test** | Considered an integration test |
| Failure attribution | Cascading failures are informative when run frequently | Pinpoints a single class, at the cost of fragility |

**Dependency Taxonomy:**
- **Shared dependency:** shared between tests so one test alters another's
  outcome (e.g., database, filesystem, static mutable field).
- **Private dependency:** created fresh per test — either **mutable** (domain
  collaborator) or **immutable** (value object).
- **Out-of-process dependency:** runs outside the application process. Usually
  shared, though even an immutable out-of-process service (e.g., read-only
  remote catalog) is stubbed in unit tests for speed.

**Why Classical wins:** London-style mocking couples tests to intra-class wiring
(destroying resistance to refactoring) and masks over-coupled dependency graphs
by making bloated constructors easy to stub instead of prompting refactoring.

## 4. Observable Behavior vs. Implementation Details

A piece of code is **observable behavior** if and only if it does at least one
of the following for its immediate client:
1. Exposes an **operation** (calculation, side effect, or both) that directly
   helps the client achieve a goal.
2. Exposes **state** that directly helps the client achieve a goal.

Everything else is an **implementation detail**. Observability is relative to
the immediate client (domain layer's observable behavior serves application
services; application services' observable behavior serves external callers — a
fractal boundary). *Note:* low-level utility/infrastructure libraries do not
trace directly to single business use cases, so apply this heuristic primarily
to domain and application-service code.

**API Leak Detector (Rule of Thumb):**
If a client must call **more than one operation** on a class to achieve a
single goal, the class is leaking implementation details and risking invariant
violations. Collapse the multi-step sequence into one well-encapsulated
operation ("Tell, Don't Ask") and make helper steps private.

```typescript
// BAD: Leaks implementation detail (caller must remember two steps)
const normalized = user.normalizeName(rawName);
user.name = normalized;

// GOOD: Single encapsulated operation enforcing the invariant
user.rename(rawName); // normalizes internally; normalizeName is private
```

Because a well-designed public API coincides strictly with observable behavior,
proper encapsulation **structurally prevents** tests from coupling to internals.

## 5. The Three Styles of Unit Testing

| Style | What It Verifies | Refactoring Resistance | Maintainability | Priority |
|---|---|---|---|---|
| **1. Output-based** | Return value of a pure function (no hidden inputs/outputs) | **Best** (couples only to the SUT call) | **Best** (short, zero setup) | **1st choice** |
| **2. State-based** | Final state of SUT, collaborator, or managed DB after Act | Good (broader API surface than output-based) | Medium (more assertion boilerplate) | **2nd choice** |
| **3. Communication-based** | Calls from SUT to collaborators via mocks | Lowest unless strictly limited to external edges | Worst (verbose mock/verify setup) | **Last resort** |

*Caveat on Output-based:* Output-based testing loses its resistance to
refactoring if the function under test is itself an exposed implementation
detail rather than part of observable behavior.
*Caveat on State-based mitigations:* Assertion helper methods only pay off when
widely reused; adding value-equality semantics to an entity that is not
conceptually a value object causes code pollution.

### Refactoring Toward Output-Based Testing (Rust Example)

```rust
// BEFORE (Communication-based / stateful): mutates filesystem directly inside logic
// Testing requires mocking a FileSystem trait and asserting write calls.

// AFTER (Output-based functional core): returns a data decision with zero side effects
#[derive(Debug, PartialEq)]
pub struct FileUpdate {
    pub file_name: String,
    pub new_content: String,
}

pub fn add_audit_record(
    files: &[AuditFile],
    visitor: &str,
    visited_at: &str,
    max_entries: usize,
) -> FileUpdate {
    let sorted = sort_by_index(files);
    let record = format!("{visitor};{visited_at}");
    match sorted.last() {
        Some(f) if f.lines.len() < max_entries => FileUpdate {
            file_name: f.name.clone(),
            new_content: [f.lines.as_slice(), &[record]].concat().join("\n"),
        },
        _ => FileUpdate {
            file_name: format!("audit_{}.txt", sorted.len() + 1),
            new_content: record,
        },
    }
}

#[test]
fn new_audit_file_is_created_when_current_file_overflows() {
    let files = vec![
        AuditFile::new("audit_1.txt", vec!["Alice;2025-04-06T16:30:00"]),
        AuditFile::new("audit_2.txt", vec!["Bob;2025-04-06T16:40:00"]),
    ];

    let update = add_audit_record(&files, "Cara", "2025-04-06T18:00:00", 1);

    assert_eq!(
        update,
        FileUpdate {
            file_name: "audit_3.txt".into(),
            new_content: "Cara;2025-04-06T18:00:00".into(),
        }
    );
}
```
