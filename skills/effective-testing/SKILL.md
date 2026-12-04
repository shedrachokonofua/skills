---
name: effective-testing
description: >-
  Write, review, and refactor high-value unit and integration tests using
  Vladimir Khorikov's first-principles testing methodology: the Four Pillars
  and CAP-like trade-off, Classical vs. London isolation, observable behavior
  over implementation details, output-based > state-based > communication-based
  styles, managed vs. unmanaged dependency boundaries, the Four Quadrants and
  Humble Object refactoring, real-database integration hygiene, and eliminating
  brittle testing antipatterns. Use whenever authoring tests, reviewing test
  suites, debugging flaky or brittle tests, deciding what to mock, or
  restructuring production code for testability.
---

# Effective Testing

Treat tests as a **maintenance liability**, not a free asset. The sole goal of
automated testing is sustaining long-term delivery speed against software
entropy; keep a test only when its regression-protection value exceeds its
upkeep cost.

## 1. Evaluate Every Test with the Four Pillars

Test value is multiplicative — a zero in any pillar makes the test worthless:

```text
Value = Protection against Regressions
      × Resistance to Refactoring
      × Fast Feedback
      × Maintainability
```

Apply the CAP-like trade-off in strict priority order:

1. **Maximize Resistance to Refactoring first (non-negotiable, binary).** A
   test that fails when you refactor internals without changing observable
   behavior produces false positives and destroys trust in the suite. Never
   compromise this pillar.
2. **Maximize Maintainability.** Keep tests concise, self-contained, and free
   of unnecessary external dependencies.
3. **Slide between Protection against Regressions and Fast Feedback.** Put
   complex business logic in fast unit tests and cross-boundary wiring in a
   small number of slower integration tests.

Treat code/branch coverage solely as a **negative indicator** (low coverage
signals blind spots; high coverage proves nothing when assertions are missing
or ignore implicit state changes).

See [references/four-pillars-and-styles.md](references/four-pillars-and-styles.md)
for the CAP trade-off analysis, Classical vs. London school comparison,
observable-behavior rules, and the three testing styles.

## 2. Decide Where and How to Test

Classify production code by **complexity/domain significance** and **number of
mutable or out-of-process collaborators**, and classify external dependencies
by **visibility to external systems**:

| Target | Classification | Test Strategy | Test Doubles |
|---|---|---|---|
| Domain model & algorithms | High complexity, few collaborators | Heavy **unit tests** (prefer Output-based > State-based) | Real in-process collaborators; **no mocks** |
| Trivial code (getters, 1-line ctors) | Low complexity, few collaborators | **Do not test** (maintenance liability) | None |
| Humble controllers / orchestration | Low complexity, many collaborators | Thin **integration tests** (longest happy path + edge cases) | Real managed deps; mocks only for unmanaged deps |
| Overcomplicated code | High complexity, many collaborators | **Refactor first** via Humble Object / Functional Core | Split into pure domain logic + thin controller |
| Managed dependency (your own DB) | Out-of-process, private to your app | **Real DB instance** in integration tests; verify final state | **Never mock** (if real DB unavailable, skip integration test) |
| Unmanaged dependency (SMTP, bus, payment) | Out-of-process, externally visible | Assert backward-compatible contract in integration tests | **Mock / handwritten spy** at the very system edge |
| Hybrid dependency (shared DB) | Both private and externally read tables | Real DB for internal tables; mock/contract-check visible part | Split boundary by external visibility |

## 3. Non-Negotiable Operational Rules

### Isolation & Observable Behavior
- **Isolate tests from each other, not classes from collaborators** (Classical
  school). Replace only shared mutable or out-of-process dependencies; use real
  in-process domain objects.
- **Test observable behavior, never implementation details.** Observable
  behavior is strictly an operation or state that helps a client achieve a goal.
  If a client must call multiple methods on a class to achieve one goal, the
  API is leaking implementation details — encapsulate it.
- **Rank styles: Output-based > State-based > Communication-based.** Refactor
  core logic toward pure functions (Functional Core / Imperative Shell) so
  tests verify return values without side effects or mock setup.

### Mocks, Stubs & Boundaries
- **Distinguish Mocks (outgoing commands) from Stubs (incoming queries).**
  Verify outgoing side effects on mocks; supply canned inputs with stubs.
  **Never assert interactions on stubs** — that is overspecification.
- **Mock only unmanaged dependencies at the very system edge.** Verify the
  exact payload/contract sent to the outermost adapter you own, check exact
  call counts, and assert no unexpected calls occurred. Prefer handwritten
  spies over mocking frameworks at edges.
- **Do not create single-implementation interfaces** except to mock unmanaged
  out-of-process dependencies. Inject managed dependencies (repositories, DB
  contexts) as concrete classes.
- **Keep controllers thin when logic interleaves with I/O.** Split decisions
  into granular steps and use **CanExecute / Execute** validation plus
  **Domain Events** (recorded by the domain, dispatched by the controller) to
  avoid pushing external dependencies into domain classes.

See [references/mocks-dependencies-and-architecture.md](references/mocks-dependencies-and-architecture.md)
for test-double rules, edge spies, the Four Quadrants, and CanExecute/Domain
Events patterns.

### Integration Tests, AAA Structure & Banned Antipatterns
- **Use a separate DB context / unit of work per AAA phase** (Arrange, Act,
  Assert) so ORM caching never masks persistence bugs.
- **Clean transactional database state at the start of each test** with
  explicit FK-ordered deletes (leaving migration-managed reference data intact)
  and run DB integration tests sequentially. Never wrap tests in an uncommitted
  rollback transaction.
- **Enforce strict AAA anatomy:** name the target `sut`, keep Act to a single
  call for business logic, allow multiple assertions for one behavior, and
  **forbid `if` statements in all tests with zero exceptions**.
- **Name tests in plain domain English** using indicative mood (`delivery_with_past_date_is_invalid`),
  omitting the SUT method name.
- **Reuse fixtures via private factory methods (Object Mothers)** inside the
  test class — never shared mutable state in constructors/`beforeEach`, and
  never stuff factories into a base test class.
- **Eliminate all six Chapter 11 antipatterns:** never unit-test private
  methods, expose private state solely for tests, re-implement production
  algorithms in assertions, add `isTest` flags to production code, mock
  concrete classes, or read ambient static time (`Date.now()`) instead of
  passing an explicit timestamp or clock.

See [references/integration-tests-and-antipatterns.md](references/integration-tests-and-antipatterns.md)
for database lifecycle mechanics, AAA/factory refactoring, and exact before/after
fixes for every banned antipattern.

## 4. Quick Audit Workflow

When reviewing or repairing a test suite:
1. Delete or rewrite tests coupled to internals (private helpers, SQL strings,
   in-process mock chains, stub call assertions).
2. Remove tests covering trivial one-liners; focus unit tests on high-complexity
   or domain-critical branches.
3. Extract pure algorithms out of overcomplicated classes (Humble Object) so
   new unit tests use the output-based style.
4. Replace mocked repositories/DBs with a real integration test covering the
   longest happy path against the same DBMS vendor as production.
5. Push remaining unmanaged mocks to the outermost owned adapter and verify
   exact counts plus absence of extra calls.
