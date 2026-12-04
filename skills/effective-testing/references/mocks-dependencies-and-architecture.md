# Mocks, Dependency Boundaries & Testable Architecture

Operational rules for test doubles, managed vs. unmanaged out-of-process
dependencies, edge mocking, the Four Quadrants, Humble Object refactoring,
and controller conditional logic.

## 1. Mocks vs. Stubs & Command-Query Separation (CQS)

Collapse the five classic test-double labels into **two functional roles**:

| Role | Includes | Interaction Direction | CQS Mapping | Verification Rule |
|---|---|---|---|---|
| **Mock** | Mock (framework), Spy (handwritten) | **Outgoing** (SUT mutates dependency / triggers external side effect) | **Command** (side effect, returns void/ack) | Emulate **and examine** (assert calls) |
| **Stub** | Stub, Dummy (null/placeholder), Fake (in-memory stand-in) | **Incoming** (dependency feeds data to SUT) | **Query** (returns value, no side effect) | Emulate **only — NEVER assert calls** |

- Do not confuse the mocking *tool* (`vi.fn()`, `MagicMock`, `Mock<T>`) with
  the *role*. One tool can produce either a mock or a stub.
- If a single test double serves both roles (returns canned query data on
  method A and verifies an outgoing command on method B), classify it as a
  **mock** — and assert **only** on the command method, never on the query.
- **Asserting interactions on stubs is overspecification (anti-pattern):**
  calls to a stub are a *means* to gather input, not an observable end result.

```typescript
// BAD: Overspecification — asserting on an incoming query (stub)
const repoStub = { getUserCount: vi.fn().mockReturnValue(42) };
const report = sut.buildSummary(repoStub);
expect(repoStub.getUserCount).toHaveBeenCalledTimes(1); // FRAGILE! Remove this.
expect(report.totalUsers).toBe(42);

// GOOD: Stub supplies input; assert only the observable outcome
const repoStub = { getUserCount: () => 42 };
const report = sut.buildSummary(repoStub);
expect(report.totalUsers).toBe(42);
```

## 2. Managed vs. Unmanaged Out-of-Process Dependencies

Distinguish **intra-system** communications (between your own classes —
implementation details; **never mock**) from **inter-system** communications
(crossing the application boundary). Split out-of-process dependencies by
external visibility:

| Dependency Type | External Visibility | Contract Status | Integration Test Treatment | Injection Type |
|---|---|---|---|---|
| **Managed** (your own database, private file store) | Accessible **only** via your app | Implementation detail — clients only see final state | Use a **real instance**; assert final state independently | Concrete class (no single-impl interface) |
| **Unmanaged** (SMTP server, message bus, payment gateway, third-party webhook) | Observed by **other systems** | Observable behavior — must stay backward-compatible | **Mock / handwritten spy** at the very edge | Owned adapter interface |
| **Hybrid** (shared DB read by other apps) | Some tables/views are external, rest private | Visible schema = contract; private tables = detail | Mock/contract-check visible boundary; real DB for internal tables | Split by visibility |

**Hard Rules:**
- **Never mock your own database.** Mocking a managed dependency destroys
  refactoring resistance and adds zero regression protection over unit tests.
  If policy or cost truly prevents running a real DB instance, **skip the
  integration test** and invest in thorough unit tests instead.
- **Avoid single-implementation interfaces (YAGNI).** A 1:1 `IFoo`/`Foo` pair
  is not a genuine abstraction and does not loosen coupling. Introduce an
  interface only when (a) multiple real implementations already exist, or
  (b) you must mock an **unmanaged** out-of-process dependency.

## 3. Mocking Best Practices at the System Edge

1. **Restrict mocks to integration tests of controllers.** Domain unit tests
   should not contain mocks because domain classes should not depend on
   out-of-process systems.
2. **Verify at the very edge of the system.** Mock the *last* wrapper before
   the external SDK/transport (e.g., `IBus`), not an intermediate domain helper
   (`IMessageBus`). External consumers observe the serialized payload/wire
   contract, not your internal class calls — asserting the final payload
   increases both regression protection and refactoring resistance.
   - *Exception — support logging:* For human-read logs (`IDomainLogger`),
     support engineers care that an event was logged, not exact formatting;
     mocking the domain-level logger interface is sufficient. Do not test
     diagnostic/developer-only logs at all.
3. **Prefer handwritten spies over mocking frameworks at edges.** A handwritten
   spy records sent messages into a list, enables reusable assertion helpers,
   and acts as an independent auditor of production serialization code.
4. **Verify exact call counts AND absence of unexpected calls.** Backward
   compatibility cuts both ways: omitting an expected message and emitting an
   extra spurious message both break downstream consumers.
5. **Reject the "one mock per test" myth.** A unit of behavior may legitimately
   touch multiple unmanaged dependencies (e.g., message bus + domain logger);
   the mock count matches the unmanaged dependencies involved in that operation.
6. **Only mock types you own.** Wrap third-party unmanaged SDKs in thin
   anti-corruption adapters and mock your adapter — not the library's raw
   types. *Exception:* do **not** wrap in-process or managed libraries (date
   APIs, internal ORMs) just to mock them.

```typescript
// Handwritten spy at the very system edge (outermost bus adapter)
class BusSpy implements MessageBusAdapter {
  readonly sent: string[] = [];
  send(payload: string): void { this.sent.push(payload); }

  shouldHaveSentExactly(...expected: string[]): void {
    expect(this.sent).toEqual(expected); // enforces exact count, order, and no extra calls
  }
}
```

## 4. The Four Quadrants & Humble Object Refactoring

Plot every class/method on two orthogonal axes:
- **Y-axis — Complexity / Domain Significance:** cyclomatic complexity
  (`1 + branching points`, where compound predicates like `a && b` count as
  multiple branches) OR business criticality (simple but money-critical code
  still sits high).
- **X-axis — Collaborators:** count of **mutable** or **out-of-process**
  dependencies. *Implicit static calls count as collaborators; immutable value
  objects do not.*

```text
High Complexity /  │  DOMAIN MODEL & ALGORITHMS    │  OVERCOMPLICATED CODE
Domain Significance│  -> Unit test heavily (best   │  -> REFACTOR IMMEDIATELY!
                   │     ROI; output/state-based)  │     Split into Core + Shell
───────────────────┼───────────────────────────────┼────────────────────────────
Low Complexity /   │  TRIVIAL CODE                 │  CONTROLLERS (Humble)
Domain Significance│  -> Do not test               │  -> Few integration tests
                   └───────────────────────────────┴────────────────────────────
                        Few Collaborators                Many Collaborators
```

**Code must be either deep (complex) or wide (many collaborators), never both.**
Apply the **Humble Object** pattern (or **Functional Core / Imperative Shell**)
to evacuate the top-right quadrant:
- Extract all branching logic into a pure functional core or isolated domain
  model with **zero** out-of-process dependencies.
- Leave behind a thin, humble controller/shell that fetches data, delegates
  decisions to the domain, and persists/dispatches outcomes.
- *Functional vs. Hexagonal Architecture:* Functional Architecture pushes *all*
  side effects out of an immutable core into the mutable shell (enabling
  output-based testing everywhere). Hexagonal Architecture permits in-memory
  state mutations inside the domain layer while still forbidding out-of-process
  calls from the domain (tested via state-based unit tests). Prefer Functional
  where performance/data-size allows; fall back to Hexagonal when upfront
  loading of all data is impractical.

## 5. Conditional Logic in Controllers: CanExecute & Domain Events

When a business operation needs conditional intermediate I/O (e.g., query extra
data or publish a bus event only if a rule holds), you face a **trilemma** —
you can pick at most two of:
1. **Domain model testability** (zero out-of-process deps in domain)
2. **Controller simplicity** (no branching in controller)
3. **Performance** (avoid unnecessary I/O round-trips)

**Best Trade-Off:** Keep **domain testability** and **performance**; accept
minimal orchestration branching in the controller by splitting decision-making
into granular steps, mitigated by two patterns:

1. **`CanExecute` / `Execute` Pattern:** Encapsulate precondition checks in the
   domain (`canChangeEmail()` returns error/ok; `changeEmail()` enforces the
   same precondition defensively). The controller checks `canExecute` before
   fetching extra data without duplicating business rules.
2. **Domain Events:** Record immutable, past-tense events inside the domain
   entity only when meaningful state transitions occur. After saving, the
   controller dispatches recorded events to the unmanaged message bus.
   - *Unconditional DB writes* (managed) are fine (an ORM skips unchanged rows),
     but *unconditional bus messages* (unmanaged) violate external contracts —
     always gate unmanaged notifications with domain events.

```python
@dataclass(frozen=True)
class EmailChangedEvent:
    user_id: int
    new_email: str

class User:
    def can_change_email(self) -> str | None:
        return "Email already confirmed" if self.is_email_confirmed else None

    def change_email(self, new_email: str, company: Company) -> None:
        if err := self.can_change_email():
            raise ValueError(err)
        if self.email == new_email:
            return  # no meaningful change -> no domain event emitted
        self.email = new_email
        self.user_type = company.classify(new_email)
        self.domain_events.append(EmailChangedEvent(self.id, new_email))
```

Unit tests verify `User.change_email` directly — asserting state transitions
and `user.domain_events == [EmailChangedEvent(...)]` with **zero mocks**.
A single integration test verifies the controller persists state to the real DB
and dispatches events to the edge `BusSpy`.
