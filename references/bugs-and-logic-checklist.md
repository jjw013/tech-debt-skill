# Bugs and Logic Checklist

Bugs and logic issues are the most direct form of debt: code that produces wrong answers, corrupts state, or crashes under conditions the author didn't anticipate. This checklist covers the bug *patterns* a reviewer can catch by reading code — null-handling, error paths, off-by-one, races, silent swallowing, unsafe assumptions. It does not try to enumerate every bug in the codebase (tests and production find those) — it catches *patterns that reliably produce future bugs*.

Every finding must cite a specific file and line (or line range). Never file a bug finding you can't reproduce from reading the code.

---

## 0. Applicability

Apply to every project. The concrete subsections depend on language/paradigm:

- **Typed languages (TypeScript, C#, Rust, Go)** — emphasize section 1 (null/undefined) and section 4 (error handling) per the language's idiom.
- **Dynamic languages (Python, Ruby, JavaScript w/o types)** — emphasize section 2 (type drift) and section 5 (input validation at boundaries).
- **Concurrent / async code** — emphasize section 6 (races) wherever you see Promise/goroutine/task/async.
- **Systems / low-level code** — emphasize section 7 (resource lifecycle).

---

## 1. Null / Undefined / Optional Handling

Most "it crashed on me" bugs trace back here.

- [ ] Every function that can receive a nullable input has an explicit branch for the null case — not a silent implicit comparison.
- [ ] Optional chaining (`?.`) or equivalent is used at the *first* potentially-null boundary, not sprinkled defensively after it's already too late.
- [ ] No function assumes its arguments are non-null when the caller's signature allows null.
- [ ] Default values are applied at one consistent layer (at the boundary or at the function signature), not multiple times in conflict.
- [ ] Array/list access does not assume non-empty. Index 0 after `.find()` / `.first()` / `array[0]` is a red flag without a length check.
- [ ] Optional chaining followed by a non-optional operation (`obj?.method().prop`) — the trailing part crashes if the chain short-circuited.

## 2. Type Drift and Coercion

Especially in dynamic / gradual-typing languages.

- [ ] No `== null` where `=== null` or `=== undefined` was intended (JS) — captures both is occasionally desired but usually accidental.
- [ ] No implicit string-number coercion in arithmetic. `"3" + 4 = "34"` in JS bites juniors; `int("3") + 4` can raise in Python.
- [ ] No boolean coercion of user input without explicit validation (`if (req.body.foo)` treats empty string as false — intentional? accidental?).
- [ ] Functions that receive `any` / `object` / dynamic input validate the shape before dereferencing.
- [ ] JSON parsing produces typed output (via schema validation like zod, pydantic, attrs); never trusts `JSON.parse()` result directly at security boundaries.

## 3. Off-By-One and Boundary Errors

- [ ] Loop bounds: `<` vs `<=` chosen deliberately. Comments nearby usually betray uncertainty.
- [ ] `slice(start, end)` / `substring(start, end)` — end is exclusive in most languages; inclusive in a few. Correct use confirmed.
- [ ] Array / string lengths are not off-by-one against the index calculation.
- [ ] Pagination: `offset + limit` calculations match the DB's zero-vs-one indexing.
- [ ] Date/time range queries: `start <= x < end` (half-open) vs `start <= x <= end` (closed) chosen consistently for the codebase.
- [ ] String indexing in languages where len-in-bytes != len-in-chars (Go, Rust, Python 2 legacy, JS for surrogate pairs).

## 4. Error Handling Paths

- [ ] No empty `catch { }` blocks. Every caught error is either re-thrown, logged with context, or handled with a documented fallback.
- [ ] No `catch` that swallows errors and returns a success sentinel (`return null`, `return []`). Breaks caller's ability to distinguish "no results" from "query failed".
- [ ] Caught errors are re-thrown or wrapped with context that identifies *where* (which operation, which input) — not just `throw e;` which loses the stack's semantic meaning.
- [ ] Async code does not silently drop rejections (unhandled promise rejection, floating futures, fire-and-forget goroutines without a handler).
- [ ] Try/catch scope is tight. A 200-line `try` block with one `catch` cannot distinguish which operation failed.
- [ ] Errors in cleanup paths (`finally` / `defer` / `using` / `with`) do not mask the original error.

## 5. Input Validation at Boundaries

- [ ] Every HTTP handler / RPC entry / CLI entry / queue consumer validates inputs against a schema at the boundary.
- [ ] Internal functions trust typed inputs from validated boundaries — don't re-validate at every layer (noise) but don't skip validation at the boundary either.
- [ ] Numeric inputs have explicit range checks (not just "is a number").
- [ ] String inputs that index into allow-lists (user roles, feature flags) are validated against the allow-list *before* branching on them.
- [ ] Dates parsed from user input use strict parsing — permissive date parsers (e.g., `new Date("garbage")` → `Invalid Date`, not a throw) mask bugs.

## 6. Concurrency and Race Conditions

- [ ] Shared mutable state is either (a) protected by a lock/mutex/transaction, (b) modified atomically via a concurrent-safe primitive, or (c) confined to a single owner. None of the three? That's a race.
- [ ] Check-then-act patterns (`if !exists { create }`) in multi-writer systems either use upsert/transaction or are explicitly documented as best-effort.
- [ ] Async initialization: any state initialized in an async constructor / setup function is not read before that finishes (common in test setup that uses it before it resolved).
- [ ] Cancellation / timeout propagation: long-running operations respect `AbortSignal` / `context.Context` / `CancellationToken`, not just the top-level timeout.
- [ ] No fire-and-forget Promise/goroutine in a request handler. They outlive the handler and drop errors.
- [ ] Connection pool, file handle, or socket lifetime tied to request scope — not held globally without a release mechanism.

## 7. Resource Lifecycle

- [ ] Files, network sockets, database transactions, temporary files, and subprocess handles are closed on ALL paths (including error paths). `try/finally`, `using`, `with`, `defer`.
- [ ] Long-lived consumers (queue workers, pub/sub subscribers) have shutdown handling — graceful close on SIGTERM.
- [ ] Timers / intervals / watchers are cleared on component unmount / server shutdown.
- [ ] Event listeners are removed on teardown (memory leak via detached DOM nodes is the classic front-end version).

## 8. Unsafe Language-Specific Idioms

- [ ] **JavaScript / TypeScript:** `==` vs `===`, `parseInt` without radix, `Object.freeze` expected but not used, Proxy edge cases, mutating default arguments.
- [ ] **Python:** mutable default arguments (`def f(x=[])`), late-binding in closures, `except:` bare catch, string formatting inconsistencies.
- [ ] **Go:** nil interface vs nil value, slice capacity reuse surprises, goroutine with captured loop variable (pre-1.22), deferred resource release with shadowed error.
- [ ] **Rust:** `unwrap()` in non-prototype code, `clone()` hiding an unintended ownership model, `unsafe` blocks without safety comments.
- [ ] **C#:** `async void`, mixing sync and async (`.Result` / `.Wait()` on a Task), implicit IDisposable not wrapped in `using`, equality of reference types vs records.

---

## 9. What a Finding Looks Like

```yaml
id: TD-014
category: bugs-and-logic
severity: high
effort: s
file: apps/api/src/checkout.ts
line: 142
evidence: "catch block on line 142 is empty; the failure path returns success to the client"
tags: [error-handling, swallowed-error]
auto_fixable: false
risk_if_unfixed: "Payment failures are invisible to users and monitoring. Money moves, order doesn't create, or vice versa."
```

**Description** — What the bug pattern is, concretely.
**Rationale** — How it actually bites (concrete failure mode, not theoretical).
**Suggested fix** — Specific: "Log the error, re-throw as `CheckoutFailed`, surface as HTTP 500 to caller" — not "add better error handling".

Bugs are almost never `auto_fixable: true` — the fix requires understanding intent. Set `true` only for mechanical cases (e.g., a missing `await` where every caller uses it).

---

## 10. What Is NOT Bugs-and-Logic Debt

- Style preferences disguised as bugs ("this uses a for-loop instead of .map").
- Performance issues — `performance-checklist.md`.
- Security bugs (auth, injection, XSS) — `security-checklist.md`. Some overlap; when in doubt, file under security with a cross-ref.
- "I wouldn't write it this way" without a concrete failure mode.
- Cosmetic code — formatting, dead code, TODO comments — owned by other checklists.
- Edge cases that haven't come up AND aren't reachable from any entry point the audit can trace. File coverage gaps under `test-coverage-checklist.md` instead.
