# Comments, Naming, Evolution & Review

Use these practices to compare designs before coding, write comments that
define abstractions, choose unambiguous names, keep code obvious, evolve legacy
systems strategically, and review pull requests effectively.

## Design It Twice

Your first design idea for any nontrivial module is rarely the best—even for
experienced engineers. Treat "design it twice" as standard engineering hygiene:

1. **Generate 2–3 radically different approaches** for each major interface, implementation, or decomposition decision. Include a second option even when one approach feels obvious; analyzing a weak option exposes hidden constraints.
2. **List concrete pros and cons** using level-appropriate criteria:
   - **Interfaces**: optimize caller ease of use first, then simplicity, generality, and ability to support an efficient implementation.
   - **Implementations**: optimize simplicity and performance.
3. **Synthesize**: pick the winner, merge the strongest traits across options, or let shared flaws drive a cleaner third design (e.g., flaws in line-oriented and single-char text APIs reveal the range-oriented API).
4. **Timebox sensibly**: spending 1–2 hours comparing designs for a module is tiny against days or weeks of implementation and maintenance.

## Write Comments First & Document What Is Not Obvious

Reject the four common excuses against comments: *"good code is self-documenting"*
(declarations omit informal contracts; forcing readers into implementations
destroys abstraction and breeds shallow micro-functions), *"no time"* (typing
comments takes ~5–10% of total time and saves far more), *"comments rot"*
(avoidable with proximity and deduplication), and *"comments are worthless"*
(only poorly written ones).

### The Comments-First Sequence

1. Write the module/class interface comment defining its high-level abstraction.
2. Write signatures and interface comments for the key public methods, leaving bodies empty; iterate until the abstraction is crisp.
3. Declare key fields/instance variables with comments simultaneously.
4. Fill in method bodies, adding implementation comments only where helpful.

**Design canary (`Hard to Describe`)**: judge interface complexity by its
documentation. If a complete, clear interface comment for a method or variable
must be long or explain internal mechanics, the abstraction is shallow or
muddled—refactor before implementing.

### Four Comment Categories & Rules

Guiding rule: **describe what is not obvious from adjacent code**, using
**different words** than the entity name. Apply the **first-time reader test**:
if someone seeing only the adjacent code could write the exact same comment,
delete or rewrite it.

- **Interface comments** *(required on modules/public methods)*: define the abstraction—behavior, preconditions, argument/return constraints, side effects, exceptions, and ambiguous states in observable terms (e.g., whether a call blocks). Never leak internal implementation details (**Implementation Documentation Contaminates Interface**); omit internal crash recovery if it is invisible to callers.
- **Data structure members** *(required on non-trivial fields)*: think **nouns, not verbs**—describe what the field *represents*, not how code mutates it. Add low-level precision: units, inclusive/exclusive bounds, what `null`/`None` implies, resource ownership, and **invariants** ("always non-empty", "sorted ascending").
- **Implementation comments** *(use sparingly)*: explain *what* a major code block or complex loop accomplishes at a higher level (omit on short obvious methods) and *why* non-obvious logic or bug workarounds exist (reference issue IDs rather than duplicating bug reports; clarify "how we get here").
- **Cross-module comments**: document cross-cutting rules once in a natural shared anchor (e.g., a shared status enum) or a central `designNotes` document with brief pointers from dependent modules.

```python
# BAD: Repeats code, exposes generic tuple, omits units/bounds/null semantics
class RateLimiter:
    # The window size
    window: int
    # Gets limits
    def check(self, key: str) -> tuple[bool, int]: ...

# GOOD: Interface abstraction, precise field nouns/invariants, named return type
@dataclass(frozen=True)
class QuotaDecision:
    allowed: bool
    retry_after_ms: int  # 0 when allowed is True; >= 1 when throttled

class RateLimiter:
    """Enforces fixed-window per-key request budgets with thread-safe updates."""
    # Window duration in milliseconds; invariant: strictly > 0.
    window_ms: int

    def check(self, key: str) -> QuotaDecision:
        """Consumes one token for `key` if budget remains in the current window.
        Never blocks; resets counters lazily on first call past window expiry."""
```

## Naming, Consistency & Obvious Code

### Choosing Names

A name is an abstraction that must paint a clear mental image of what an entity
is—and what it is not.

- **Be precise (neither too vague nor too narrow)**: replace generic terms (`count`, `block`, `data`, `x`/`y`, `status`, `result` in void functions) with concrete nouns (`numActiveSessions`, `fileBlock`, `diskBlock`, `charIndex`, `lineIndex`). Avoid overly narrow names (`selection` on a method operating on any `range`). Name booleans as **predicates** (`cursorVisible`, not `blinkStatus`).
- **Apply the 3 consistency rules**: (1) always use the same name for a given concept, (2) never reuse it for another concept, and (3) keep its meaning narrow enough that every instance shares behavior (reusing `block` for logical file blocks and physical disk blocks caused a 6-month corruption bug; use distinct types too). Prefix pairs when needed (`srcFileBlock`, `dstFileBlock`).
- **Cut extra words**: drop filler nouns (`fileObject`), Hungarian type prefixes (IDEs surface types), and redundant class-name prefixes inside fields. Short names (`i`, `j`) are fine only when declaration-to-use span is a few lines; readability is judged by readers, not writers.
- **Heed `Hard to Pick Name`**: if you cannot find a concise, crisp name, the entity likely mixes multiple responsibilities—refactor it.

### Consistency

Consistency delivers cognitive leverage: **similar things are done in similar
ways, and dissimilar things in different ways** (never force mismatched tasks
into the same name or pattern). Apply across naming, style, multi-implementation
interfaces, idioms, and invariants.

- Follow **"When in Rome"**: inspect surrounding code and match existing conventions before inventing new ones.
- Document global conventions centrally, document local invariants inline, and enforce syntactic rules with automated formatters/linters plus strict code review.
- **Resist changing conventions**: consistency almost always outweighs a marginally "better" style. Change an established convention *only* with significant new information *and* team commitment to migrate **every** old site so zero mixed styles remain.

### Make Code Obvious

Design software for **ease of reading, not ease of writing**. Obvious code lets
a reader make a fast, accurate first guess without deep analysis:

- Use blank lines and alignment to expose structure in both code and parameter docs.
- **Ban generic containers** (`Pair`, `Tuple[int, bool]`): define small named structs/classes with self-explanatory fields.
- **Match declaration and allocation types** when concrete performance or thread-safety properties matter to readers (avoid hiding `ArrayList` behind `List` if callers rely on random-access traits).
- **Compensate for indirect or surprising behavior**: document event-driven callbacks with *when* and *on which thread* they fire, and flag any violation of reader expectations (e.g., `main` returning while background threads keep the process alive).

```typescript
// BAD: Undocumented callback hides control flow; generic tuple obscures meaning
class RpcWatcherBad {
  onFailed(): [number, boolean] { return [this.term, false]; }
}

// GOOD: Explicitly states invocation trigger/thread and returns named structure
interface RpcOutcome { term: number; retryable: boolean; }
class RpcWatcher {
  /** Invoked on the transport dispatch thread when a transport error aborts an RPC. */
  onFailed(): RpcOutcome { return { term: this.term, retryable: false }; }
}
```

## Modifying Existing Code, Diff Audits & Evaluating Trends

- **Stay strategic on every edit**: reject the "smallest possible diff" reflex, which layers special cases until systems rot. Refactor so the result resembles a clean design made with the new requirement in mind—improve structure slightly on every touch. If a hard deadline forces a short-term compromise, find the cleanest feasible middle ground and schedule cleanup.
- **Keep comments fresh without duplication**: place interface comments right beside implementations (where edits happen), push implementation comments down to the narrowest scope (farther comments must stay more abstract), never redocument one module inside its callers, and link to external specs instead of copying them. Put durable rationale **in code comments, not solely in commit messages**—future maintainers rarely search git logs before reverting a subtle fix.

| Diff Smell in Code Review | Required Reviewer Action |
| --- | --- |
| Minimal `if` patch bolted onto an existing module | Request structural refactor so the new requirement fits naturally |
| Crucial "why" lives only in PR description / commit log | Move durable rationale into an inline code comment beside the logic |
| Public doc leaks internals or takes paragraphs to explain | Flag **Shallow Module** / **Hard to Describe**; simplify interface first |
| Reviewer cannot predict behavior in one quick read | Flag **Nonobvious Code**; rename, use named types, or document trigger/invariants |

- **Judge engineering trends by complexity impact**:
  - **OO & inheritance**: favor **interface inheritance** (one interface, many implementations deepens the abstraction) and **composition** over **implementation inheritance** (if unavoidable, isolate parent state from subclass mutation).
  - **Agile & incremental delivery**: build increments around **abstractions**, not just features; once an abstraction is needed, design it cleanly.
  - **Testing**: comprehensive unit tests enable fearless refactoring. Avoid strict TDD for greenfield class design (it nudges tactical feature hacking); *do* write a failing regression test first when fixing bugs.
  - **Patterns & accessors**: apply design patterns only when they fit cleanly; avoid automatic getters/setters that add shallow clutter and break information hiding.
