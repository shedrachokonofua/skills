# Integration Tests, Test Anatomy & Banned Antipatterns

Practical rules for database integration suites, AAA test structure, fixture
reuse, and eliminating the six classic unit-testing antipatterns.

## 1. Integration Test Scope & Read/Write Asymmetry

Integration tests sit above unit tests in the Test Pyramid to verify humble
controllers and managed out-of-process dependencies:

- **What to cover:** Test the **longest happy path** traversing all
  out-of-process dependencies (DB + unmanaged adapters), plus edge cases that
  unit tests cannot verify (e.g., unique constraints, transaction rollback,
  serialization). Add 1–2 overarching end-to-end tests only as a post-deploy
  sanity check.
- **Writes vs. Reads:** Test **write** operations thoroughly — write bugs
  corrupt persistent state and external systems. Skip trivial read queries;
  test only complex or business-critical reads via integration tests against a
  real DB (prefer plain SQL over heavy ORM layers for complex read paths).
- **Do not unit-test repositories or event dispatchers in isolation:**
  Repositories sit in the controller quadrant (low complexity, out-of-process
  dependency). Standalone repository tests carry high upkeep cost and duplicate
  coverage already provided by controller integration tests. Extract pure
  mapping algorithms into standalone factories if complex; otherwise cover
  repositories and ORM mappings through controller integration tests.

## 2. Database Integration Testing Discipline

### Prerequisites
- Keep **database schema and reference data** in version control.
- Prefer **migration-based delivery** over state-based diffing once in
  production: migrations explicitly handle data motion (transforming live rows)
  that schema diffs cannot reliably infer.
- Give every developer a **dedicated local DB instance** (never share one DB
  across developers or CI runs) using the **same DBMS vendor** as production
  (minor version/edition differences are usually acceptable; switching vendors
  such as SQLite-for-Postgres causes dialect lies and false confidence).

### Transaction & Context Isolation (3 Separate Contexts per Test)
- Production mutations must execute **atomically** (single transaction / Unit
  of Work committed only at the end of the happy path; infrastructure disposes
  and rolls back on error or early return). For document stores without
  cross-document transactions, align each mutation to one aggregate document.
- **NEVER reuse the same DB context / ORM session across Arrange, Act, and
  Assert.** Each phase must open and dispose its **own** unit of work (minimum
  three contexts per integration test). Reusing one context diverges from
  production and lets ORM first-level caching return stale in-memory objects,
  masking missing commits or broken mappings.

### Test Data Lifecycle & Cleanup Strategy
- **Run DB integration tests sequentially** in a dedicated test collection
  (keep unit tests parallel). Avoid per-test container orchestration unless
  suite runtime is a severe bottleneck; a single local DB instance cleaned
  between sequential tests minimizes maintenance cost.
- **Clean transactional data at the BEGINNING of each test**, not at the end,
  and **never** wrap tests in an uncommitted rollback transaction:
  - *Why not rollback?* An outer transaction alters isolation/locking semantics,
    diverges from production commit paths, and can hide transaction bugs.
  - *Why not end-of-test teardown?* Aborted runs or crashes skip teardown and
    poison subsequent tests.
  - *How to clean:* Execute explicit, FK-ordered `DELETE` statements inside a
    base `IntegrationTest` setup hook before Arrange. Delete **only**
    transactional tables — preserve migration-managed reference/lookup tables.

```typescript
// Separate DB contexts for Arrange, Act, and Assert + clean-at-start
beforeEach(async () => {
  await db.exec("DELETE FROM order_items; DELETE FROM orders; DELETE FROM users;");
});

test("changing_email_persists_user_and_publishes_domain_event", async () => {
  const user = await createUser({ email: "old@corp.test" }); // Context 1 (Arrange)
  const busSpy = new BusSpy();

  const result = await executeController(                    // Context 2 (Act)
    (ctx) => new UserController(ctx, busSpy).changeEmail(user.id, "new@corp.test")
  );

  expect(result).toBe("OK");
  const saved = await queryUser(user.id);                    // Context 3 (Assert)
  expect(saved.email).toBe("new@corp.test");
  busSpy.shouldHaveSentExactly(`EMAIL_CHANGED:${user.id}:new@corp.test`);
});
```

## 3. AAA Anatomy, Naming & Fixture Reuse

- **Arrange–Act–Assert (AAA):** Name the target `sut` to separate it visually
  from dependencies. Separate sections with blank lines (use comments only when
  a large integration test needs internal whitespace).
- **Single Act:** Keep Act to **one line** for business logic. Multi-line Acts
  signal leaked implementation details / broken encapsulation. Multiple Acts
  are banned in unit tests (only tolerated in slow E2E tests where external
  sandbox state flows step-by-step).
- **Multiple Assertions:** Valid when checking several outcomes of **one** unit
  of behavior. If Assert grows bloated, look for a missing value abstraction.
- **ZERO `if` statements in any test (no exceptions).** Branching in unit or
  integration tests means the test verifies multiple scenarios and hides bugs.
  Split into separate tests or parameterized cases (keep positive and negative
  cases separate when behavior is not obvious from inputs).
- **Behavioral Naming:** Write plain English in indicative mood describing a
  domain fact, words separated by underscores, **never** including the SUT
  method name:
  - Bad: `test_isDeliveryValid_returnsFalse_forPastDate`
  - Good: `delivery_with_a_past_date_is_invalid`
- **Fixture Reuse:** Never share mutable fixtures in test constructors or
  `beforeEach` hooks (couples tests and hides setup context). Instead, write
  **private factory methods (Object Mothers)** with default parameters inside
  the test class. Move factories to shared helper modules only when duplication
  becomes painful — and **never** put factories into the base `IntegrationTest`
  class (reserve base classes solely for universal hooks like DB cleanup).
  Extract Act context wrappers and Assert helpers to keep tests short; the
  extra local DB round-trips are a worthwhile trade for maintainability.

## 4. Banned Testing Antipatterns & Exact Fixes

| Antipattern | Why It Fails (Four Pillars) | Exact Fix |
|---|---|---|
| **1. Unit-testing private methods** | Couples directly to internals (zero refactoring resistance). | Test indirectly via public API. If unreachable or too complex despite solid public coverage, either delete dead code or extract a dedicated testable class. *(Rare exception: ORM private constructors tested via reflection or precondition-checked public ctor.)* |
| **2. Exposing private state solely for tests** | Widens API surface; tests get special privileges production code lacks. | Keep state private; assert the downstream observable effect production code actually consumes (e.g., calculated discount instead of private `_status`). |
| **3. Leaking domain knowledge into tests** | Re-implementing the production formula in assertions scores ~0 on refactoring resistance; teams blindly copy-paste new formulas on failure. | Hardcode expected outputs calculated independently (domain spec, spreadsheet, or captured baseline output when refactoring legacy code). |
| **4. Code pollution (`isTest` switches in prod)** | Mixes test and production paths; risks invoking test branches in prod. | Remove switches; define an interface with separate production and fake test implementations. |
| **5. Mocking concrete classes (partial mocks)** | Violates Single Responsibility Principle — one class mixes domain logic with unmanaged I/O. | Split into an interface-backed gateway (mockable) + pure domain calculator (tested directly) via Humble Object. |
| **6. Ambient static time (`Date.now()` / static clock)** | Static clock holder creates shared state between tests (turns unit tests into integration tests) and risks Act/Assert clock drift. | **Pass time as a plain value** to domain methods (preferred). Where DI frameworks disallow values, inject a `Clock` interface at the controller boundary and pass `clock.now()` as a plain value downward. |

### Concrete Fix: Ambient Time & Leaked Domain Knowledge (Python)

```python
# BAD: Ambient clock + re-implemented production formula in assertion
def test_expired_subscription_bad():
    Clock.set_static_now(datetime(2025, 1, 10))          # shared static state!
    sub = Subscription(expires_at=datetime(2025, 1, 9))
    assert sub.is_active() is (sub.expires_at > Clock.now())  # leaks formula!

# GOOD: Explicit plain value input + hardcoded independent expectation
def test_subscription_past_expiration_date_is_inactive():
    sut = Subscription(expires_at=date(2025, 1, 9))

    is_active = sut.is_active(as_of=date(2025, 1, 10))

    assert is_active is False
```

### Concrete Fix: Mocking Concrete Classes → Humble Object (TypeScript)

```typescript
// BAD: Partial mock of concrete class mixing external I/O with domain calculation
// vi.spyOn(sut, "fetchBaseRate").mockResolvedValue(10); // SRP violation!

// GOOD: Split unmanaged gateway interface from pure domain calculator
interface ShippingRateGateway {
  fetchBaseRate(region: string): Promise<number>;
}

function calculateDeliveryFee(baseRate: number, weightKg: number): number {
  return weightKg > 10 ? baseRate * 1.5 : baseRate; // output-based unit test!
}

class DeliveryController {
  constructor(private readonly gateway: ShippingRateGateway) {}
  async quote(region: string, weightKg: number): Promise<number> {
    const baseRate = await this.gateway.fetchBaseRate(region);
    return calculateDeliveryFee(baseRate, weightKg);
  }
}
```
