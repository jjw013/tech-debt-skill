# Performance Checklist

Performance debt is code that uses disproportionately more CPU, memory, network, or wall-clock time than the task requires — and where a reasonable engineer, on reading it, would write a different version. This checklist catches the *patterns* that reliably cause performance problems, not every micro-optimization opportunity.

The debt-evaluator persona still applies: no speculation. "This might be slow" is not a finding. "This function issues N queries inside a loop over user rows; for a typical user it's 50+ queries" is a finding.

Every finding cites a file and line. If you can't point at code, you don't have a performance finding — you have a question for a profiler.

---

## 0. Applicability

- **Backend / server / service code** — run sections 1–5.
- **Frontend / web / mobile UI code** — run sections 1 (partial), 4, 6, 7.
- **Data pipelines / batch jobs** — run sections 1, 2, 5.
- **Libraries** — most of the checklist applies; libraries are performance contracts.
- **Scripts, tooling, dev-only code** — only run section 1 for egregious cases.

Scope is always observable from code — don't benchmark in this skill's pass.

---

## 1. Loop and Iteration Patterns

- [ ] No N+1 query pattern: a DB/RPC/HTTP call inside a loop that iterates over prior query results. The classic `for user in users: user.orders = fetch_orders(user.id)` should use a join, batch fetch, or DataLoader.
- [ ] No repeated recomputation of a loop-invariant expression. E.g., `for (let i = 0; i < items.length; i++) { const re = new RegExp(pattern); ... }` constructs the regex every iteration.
- [ ] No unbounded loops over user-controlled input without a guard. `while (input.hasMore())` without a max-iteration fallback is an accidental DoS vector.
- [ ] No accidental quadratic behavior from nested `.find()` / `.includes()` / `indexOf()` where a Set/Map would be O(1).
- [ ] No repeated sorting of the same list in the same function (sort once, reuse).
- [ ] No list construction by repeated concatenation in O(n²) languages (`list = list + [x]` in Python, string concatenation in a loop in older Java/JS).

## 2. Database Access Patterns

- [ ] Queries inside a request handler use indexes. Specifically: `WHERE` clauses and `JOIN` keys map to indexed columns. If you can't tell from the code, the query is debt until proven otherwise.
- [ ] No `SELECT *` in a hot-path query (amplifies read size, breaks when columns are added).
- [ ] No ORM `.all()` / `.load_all()` on a table with unbounded growth.
- [ ] Batch writes use a bulk-insert path, not a loop of inserts.
- [ ] Transactions are scoped tightly — no multi-second transaction wrapping HTTP or remote calls.
- [ ] Connection pool size is configured for the expected concurrency (default 5 on Django / SQLAlchemy is often a bottleneck in production).
- [ ] Read-heavy queries consider caching (Redis, in-process LRU) when the data is read >> written. Not every table needs caching, but the ones that do should be obvious.

## 3. Network and I/O Hot Paths

- [ ] No synchronous I/O (reads, writes, RPCs) on the event loop / request thread in frameworks that require async. `readFileSync` in Node, blocking calls in asyncio Python.
- [ ] No sequential external calls that could be parallelized. `await a(); await b(); await c();` where a/b/c are independent — use `Promise.all` or equivalent.
- [ ] HTTP clients reuse connections (keep-alive enabled, connection pool configured). A new socket per request is a classic bottleneck.
- [ ] Timeouts are set on every external call. Unbounded waits are the most common production performance bug.
- [ ] Retry logic has exponential backoff and a cap. Unbounded retries turn a blip into an outage.
- [ ] File reads on hot paths use streams, not `readFile` into memory, for files that can grow.

## 4. Memory and Allocation

- [ ] No obvious memory leaks: listeners not removed, timers not cleared, caches that only grow, request-scoped objects retained globally.
- [ ] No loading of full datasets into memory when streaming would work (CSV parsing, log processing, large API responses).
- [ ] Object pools / buffer reuse for very hot paths where allocation dominates.
- [ ] In frontend: no ever-growing in-memory state tied to route changes (state held on `window.__CACHE__` that never invalidates).
- [ ] In long-running processes: no per-request allocation that compounds (e.g., appending to a shared array on every request).

## 5. Computational Complexity

- [ ] No O(n²) or worse where linear/log-linear is achievable for known-bounded inputs. The common culprit is nested iteration over the same collection.
- [ ] Cryptographic / hashing operations are done with appropriate algorithms (bcrypt/argon2 for passwords — not MD5/SHA1; intentionally slow is the *point* for passwords but wrong elsewhere).
- [ ] Recursion on user-bounded input does not risk stack overflow. Convert to iteration if the bound is large.
- [ ] Regex patterns are not exponentially-backtracking on adversarial input (`(a+)+$` style). ReDoS.

## 6. Frontend / Browser Specific

- [ ] No layout thrashing: batched DOM reads before writes, not interleaved.
- [ ] Images have explicit dimensions (`width`/`height` or `aspect-ratio`) to avoid CLS.
- [ ] Heavy computations moved off the main thread (Web Worker, `requestIdleCallback`).
- [ ] Large lists virtualized (react-window, react-virtual, native virtualization).
- [ ] No `useEffect` / `useMemo` with missing or overly-broad dependency arrays causing re-runs every render.
- [ ] `React.memo` / `useMemo` / `useCallback` used for expensive subtrees — but not sprinkled reflexively (that's its own debt).
- [ ] Context providers don't re-render the whole tree on every update (split contexts if needed).
- [ ] Bundle size: no import of a full library for a single helper (`import _ from 'lodash'` vs `import debounce from 'lodash.debounce'`).
- [ ] Static assets cached with long-lived URLs (fingerprinted file names + `Cache-Control: immutable`).

## 7. Core Web Vitals (User-Facing Web)

- [ ] LCP: largest image / hero text loaded without waiting on hydration or render-blocking scripts.
- [ ] INP / FID: primary interactive handlers do not do more than a few ms of work; heavy stuff deferred.
- [ ] CLS: images, ads, embeds, fonts, and dynamically-inserted content reserve layout.
- [ ] Third-party scripts (analytics, tag managers) loaded async / deferred and not blocking first paint.

## 8. Build and Development Loop

- [ ] Build times are tracked; a build that takes 10+ minutes for a small service is debt.
- [ ] Incremental compilation works (tsc --incremental, go build cache, cargo's default).
- [ ] Test suite runtime tracked; tests that take longer than a few minutes compound across every push.

---

## 9. What a Finding Looks Like

```yaml
id: TD-031
category: performance
severity: high
effort: m
file: apps/api/src/orders/list.ts
line: 47
evidence: "Line 47 loops over fetched orders and calls fetchCustomer(order.customerId) inside — N+1. Average listing returns 50 orders, yielding 51 DB queries per request."
tags: [n-plus-one, database]
auto_fixable: false
risk_if_unfixed: "List endpoint p95 latency is dominated by sequential DB round-trips. Scales linearly with page size; a 200-order page issues 200+ queries."
```

**Description** — Observable pattern in code.
**Rationale** — Why it hits in production (scale, concurrency, input shape).
**Suggested fix** — Concrete: "Add a batch-load helper that issues one `SELECT ... WHERE customerId IN (?,?,...)` after the main query", "Replace sequential awaits on lines 47-51 with Promise.all".

---

## 10. What Is NOT Performance Debt

- Micro-optimizations without evidence of impact (`for` loops vs `.forEach` — file nothing unless it's in a profiled hot path).
- Style preferences for "faster" patterns that aren't actually faster in practice.
- Architecture-level rewrites. "Move to microservices for performance" is out of scope; file as a repo-wide architectural concern only if there's a specific current-version bottleneck.
- Theoretical worst cases unreachable from any input the application accepts.
- Bugs — they go in `bugs-and-logic-checklist.md` even if they happen to also be slow.
