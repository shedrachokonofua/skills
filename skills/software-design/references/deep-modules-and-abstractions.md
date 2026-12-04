# Deep Modules, Information Hiding & Decomposition

Use these rules when designing module boundaries, choosing API surfaces,
deciding whether to merge or split code, and eliminating cross-layer leakage.

## Deep vs. Shallow Modules & True Abstractions

Treat every unit with an interface and implementation—function, class, package,
or service—as a **module**. Its **interface** has two parts:

- **Formal**: signatures, parameter/return types, public fields, and declared errors (compiler-checked).
- **Informal**: high-level behavior, preconditions, call-ordering constraints, side effects, and ownership (typically larger than the formal part; captured only in comments).

Measure **module depth** as benefit (functionality hidden) relative to cost
(interface complexity imposed on callers):

- **Deep modules** hide vast internal complexity behind minimal interfaces—such as Unix file I/O (`open`, `read`, `write`, `lseek`, `close` hiding disk layout, caching, permissions, and devices) or a garbage collector (zero interface, shrinking the system's overall interface by removing manual `free`).
- **Shallow modules** have interfaces nearly as complex as their implementations (e.g., 1-line helpers like `addNullValueForAttribute(attr)` wrapping `data.put(attr, null)`). They add an interface to learn without hiding complexity.
- **Reject classitis**: breaking code into many tiny classes/methods multiplies system-level interfaces and boilerplate (e.g., forcing callers to wrap `FileInputStream` → `BufferedInputStream` → `ObjectInputStream`). Combine common defaults—make buffering automatic and separate rare opt-out controls so **effective complexity** covers only common usage.

### True vs. False Abstractions (Decide What Matters)

An abstraction simplifies an entity by omitting *unimportant* details. It fails in two ways:
1. **Including unimportant details** (treating too much as important) → **Overexposure** and higher cognitive load.
2. **Omitting important details** → **False abstraction** and unknown unknowns (e.g., a file system hiding flush/durability semantics that databases depend on).

Emphasize what matters through prominence, repetition, and architectural centrality; hide and de-emphasize everything else.

## Information Hiding vs. Information Leakage

Each module should encapsulate specific design decisions—data structures, file
or wire formats, algorithms, or workload assumptions—so changing a decision
affects only that module.

- **`private` is not hiding**: exposing private fields via reflexive getters/setters leaks internal representation just like public fields. Never return mutable internal collections (`getParams(): Map<string, string>`); expose higher-level queries that hide storage, URL decoding, and type conversion.
- **Supply automatic defaults** (partial information hiding): classes should "do the right thing" without being asked (e.g., deriving response protocol version from the request and auto-populating response `Date` headers, with separate override methods only for rare callers).
- **Hunt back-door leakage**: two modules silently sharing knowledge of a file or message format—even without exposing it in public signatures—create hidden coupling. Fix by merging the modules or extracting one deep module whose interface abstracts the format away.
- **Eliminate temporal decomposition**: structuring modules around runtime execution order (`ReadFile` → `Modify` → `WriteFile`) leaks format knowledge into both reader and writer. Organize modules around **knowledge encapsulated**, putting format reading and writing in the same module.
- **Hide inside modules too**: scope each private helper to encapsulate one capability and minimize how many methods read/write each instance variable.
- **Guardrail**: never hide information callers genuinely need; minimize external dependency through automation/defaults first, then expose what remains cleanly.

```typescript
// BAD: Shallow getter leaks internal Map, invites mutation, pushes parsing up
class HttpRequestBad {
  private params = new Map<string, string>();
  getParams(): Map<string, string> { return this.params; } // representation leaked
}

// GOOD: Hides storage, merges query/body params, decodes & parses internally
class HttpRequest {
  private params = new Map<string, string>();
  getParameter(name: string): string { /* lookup + decode */ return ""; }
  getIntParameter(name: string): number { /* parse + validate */ return 0; }
}
```

## Somewhat General-Purpose Modules & Special Cases

Over-specialization is the single largest source of avoidable complexity. Aim
for **somewhat general-purpose** modules: implement the functionality you need
today behind an interface general enough to support multiple uses without
becoming awkward for current callers.

```typescript
// BAD: Over-specialized TextBuffer leaks UI concepts (Cursor, Selection, keys)
interface TextBufferBad {
  backspace(cursor: Cursor): void;
  deleteForward(cursor: Cursor): void;
  deleteSelection(selection: Selection): void;
}

// GOOD: Somewhat general-purpose primitives; UI specialization stays in UI layer
interface TextBuffer {
  insert(pos: Position, text: string): void;
  delete(start: Position, end: Position): void;
  advancePosition(pos: Position, numChars: number): Position;
}
// UI backspace: buffer.delete(buffer.advancePosition(cursor, -1), cursor);
```

### Three Balance Questions

1. **What is the simplest interface covering all current needs?** Reducing method count without bloating arguments usually yields a deeper, more general API.
2. **In how many situations will this method be used?** A method built for one call site is a red flag for over-specialization.
3. **Is this API easy to use for today's needs?** If callers write loops around single-character `insertChar`/`deleteChar`, you over-generalized—provide range operations.

### Separate General & Special Code; Eliminate Special Cases

- **Push specialization up** (application/UI rules stay in top-level callers) or **down** (backend/device quirks live behind a uniform interface—e.g., a generic `History` undo stack managing `Action { undo(); redo() }` implementations plus `addFence()` grouping, where `TextBuffer` owns only its own `UndoableInsert`/`UndoableDelete` actions).
- **Make the normal case absorb edge cases**: remove boolean presence flags and `null` branches by picking a representation where the normal path handles empty/edge states uniformly:

```typescript
// BAD: Special-case flag forces null/exists checks in every caller
type SelectionBad = { hasSelection: false } | { hasSelection: true; start: Pos; end: Pos };

// GOOD: Empty selection (start == end) needs zero special-case checks
type Selection = { start: Pos; end: Pos }; // copy/delete of 0 chars is a natural no-op
```

## Different Layer, Different Abstraction

As an operation crosses layers, the abstraction must change (e.g., byte-stream
file → fixed-size block cache → device driver). Adjacent layers sharing the same
abstraction signal broken decomposition.

- **Pass-through methods**: forwarding arguments to a nearly identical signature adds interface overhead with zero functionality. Fix by (1) exposing the lower layer directly to callers, (2) redistributing responsibilities cleanly, or (3) merging the layers.
- **When identical signatures are legitimate**: **dispatchers** (selecting among many handlers by routing rules) and **polymorphic implementations** at the same layer (multiple drivers implementing one interface without calling one another).
- **Treat decorators/wrappers skeptically**: decorators accumulate shallow boilerplate and pass-throughs. Before wrapping, check if you can add the feature to the base class, merge it into the specific caller, fold it into an existing decorator, or build an independent peer class. Reserve wrappers for adapting unmodifiable external APIs.
- **Interface != internal representation**: if a text class stores lines internally, exposing `getLine`/`putLine` forces every caller to split and join lines. Expose character-range operations so the gap between interface and storage delivers real depth.

### Eliminating Pass-Through Variables

Threading configuration or credentials (`tlsCert`) through intermediate methods
that never use them couples every middle layer. Avoid mutable globals (they
prevent multiple independent instances in tests). Prefer sharing via an existing
common object or an **immutable `Context`** stored on major objects and passed
only at construction:

```go
// BAD: Intermediate layers forced to accept and forward unused tlsCert
func handleJob(req Request, tlsCert *x509.Certificate) error {
    return runPipeline(req, tlsCert) // forwards tlsCert to openSocket
}

// GOOD: Store system-wide immutable state in Context, injected in constructors
type Context struct {
    TLSCert *x509.Certificate // immutable after startup; safe across goroutines
    Metrics *CounterRegistry
}

type Worker struct{ ctx *Context }
func NewWorker(ctx *Context) *Worker { return &Worker{ctx: ctx} }
func (w *Worker) HandleJob(req Request) error { return w.runPipeline(req) }
```

Guardrail: keep `Context` disciplined and immutable so it never degrades into a
mutable grab-bag with nonobvious dependencies or data races.

## Better Together or Better Apart?

Subdivision is not free: it adds interfaces, object-wiring code, physical
separation (forcing readers to flip between files), and duplication.

| Decision | Apply When |
| --- | --- |
| **Combine modules/methods** | They share knowledge or format; are used together **bidirectionally** (unlike block cache + hash table, which is one-way); overlap conceptually; simplify the interface via defaults or fewer handoffs; eliminate nontrivial **Repetition**; or are **Conjoined Methods** that cannot be understood apart |
| **Separate modules/methods** | Pieces are unrelated; general-purpose mechanism is mixed with special-purpose policy (**Special-General Mixture**); or extracting a subtask yields an independently understandable, simpler abstraction |

### Rules for Splitting Methods

- **Depth beats length**: never split solely for an arbitrary line limit ("split any method > 20 lines"). A readable, cohesive 100-line method with a simple signature is deep; chopping it into tiny interdependent helpers creates **conjoined methods**.
- **Valid split 1 (extract subtask)**: pull out a cleanly separable child method where neither parent nor child needs the other's implementation to be understood.
- **Valid split 2 (split caller-visible API)**: break an unfocused method into simpler peer methods *only* when most callers need just one of them—never when callers must call both and shuttle state between them.
- **Repetition check**: extract repeated code only if the snippet is nontrivial and the replacement helper has a simpler signature than the duplicated logic. For repeated error-exit cleanup inside one function, prefer single-exit cleanup blocks (`defer` in Go, RAII/Drop in Rust, `finally`, or cleanup labels in C) over duplicating teardown or creating parameter-heavy helpers.
