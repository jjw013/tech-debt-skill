# Test Coverage Checklist

Test-coverage debt is not "low coverage percentage." A repo can have 90% coverage and still be debt-riddled if the tested paths are the easy ones and the critical paths are untested. Conversely, a repo with 40% coverage and a tight test suite on its core logic may be well-positioned. This checklist captures the *shape* of test debt: untested critical paths, missing edge cases, brittle or slow tests, tests that deceive more than they protect.

Every finding should point at either specific untested code (a file and range) or a specific test quality issue (a test file, the behavior it fails to validate, and why that matters).

---

## 0. Applicability

Apply to every project with any production-intent code. Calibrate scope:

- **Library / SDK** — coverage is a product-quality signal. Hold to the highest bar.
- **Service / API** — prioritize integration tests over unit coverage percentages.
- **UI / Frontend** — smoke tests on happy paths, component tests for reusable primitives, E2E for critical flows.
- **Scripts and one-offs** — skip unless the script has grown into a production pipeline.

Determine the type from the repo's manifest(s) and README.

---

## 1. Test Suite Existence

Before asking about coverage, confirm tests exist at all.

- [ ] A test directory exists (`tests/`, `__tests__/`, `test/`, `*_test.go`, `Tests/`).
- [ ] At least one test file is present and non-trivial.
- [ ] Test runner invocation documented in the README or package scripts (`npm test`, `pytest`, `dotnet test`, `go test ./...`, `cargo test`).
- [ ] Tests actually run in CI — check `.github/workflows/`, `.gitlab-ci.yml`, `azure-pipelines.yml`, etc.
- [ ] A repo with NO tests and a production deployment is a critical-severity finding at `scope: repository`.

## 2. Critical Path Coverage

These paths need tests regardless of overall coverage metrics.

- [ ] **Auth flows** — login, logout, session refresh, password reset, MFA challenge, account lockout. Each positive and negative case.
- [ ] **Payment / money-moving logic** — charge, refund, retry-after-failure, idempotency. Test for double-charge scenarios explicitly.
- [ ] **Permission / authorization checks** — admin-only operations, horizontal access prevention. Test the deny path.
- [ ] **Data validation at boundaries** — schema rejection for malformed input at every public entry.
- [ ] **State transitions** — any state machine (order → paid → shipped → refunded) tested for each legal and illegal transition.
- [ ] **Data migrations** — every migration has a test that runs up AND down on representative fixtures.
- [ ] **Background jobs / queue consumers** — happy path, poison message handling, retry-exhaustion path.

## 3. Edge Cases

Missing edge cases create latent bugs that production discovers first.

- [ ] Empty collections — functions handling lists tested with `[]`.
- [ ] Single-element collections (off-by-one territory).
- [ ] Max-size inputs for bounded fields.
- [ ] Null / undefined / missing optional fields.
- [ ] Timezone edge cases for date logic (UTC midnight, DST transitions, timezone-less strings).
- [ ] Concurrent / race scenarios where ordering matters.
- [ ] Network failure simulation for external-call paths (timeout, 5xx, malformed response).
- [ ] Unicode / non-ASCII input for string-handling code.

## 4. Test Quality — The "Is It Really Testing Something?" Check

Tests that pass without actually verifying behavior are worse than no tests — they create false confidence.

- [ ] Assertions actually assert. No `expect(result).toBeDefined()` as the only check on a complex return value.
- [ ] Negative assertions where needed (`expect(sideEffect).not.toHaveBeenCalled()`), not just positive.
- [ ] No tests that catch all exceptions and assert nothing — silently passing when the tested code throws.
- [ ] No tests where the mock returns the exact value the test expects, making the test a tautology.
- [ ] No `test.skip` / `xit` / `@Ignore` / `#[ignore]` / `t.Skip` without a linked issue or deadline for re-enablement.
- [ ] Snapshot tests are paired with meaningful diffs on failure — not used as lazy assertion replacement for critical logic.
- [ ] Test names describe *behavior*, not implementation (`"rejects when price is negative"` vs `"calls validatePrice"`).

## 5. Mocking and Isolation

- [ ] Mocks replace what's genuinely external (network, filesystem, clock). Not mocks of internal collaborators where the integration is the point.
- [ ] No over-mocking that removes the test's teeth (the mocked component is the one you needed to test).
- [ ] Time-dependent code tested with a fake clock / `freeze_time` / dependency-injected time source.
- [ ] Flaky tests identified and either fixed or quarantined with a clear reason.
- [ ] Shared test fixtures isolated — no test depends on execution order.

## 6. Integration and End-to-End Coverage

Unit tests alone miss integration bugs. A project with 100% unit coverage and no integration tests is debt.

- [ ] At least one smoke/integration test exercises the request/response path end-to-end (HTTP handler → service → DB → response).
- [ ] Critical user flows (signup, primary action, payment) have an E2E test — Playwright, Cypress, Appium, or equivalent.
- [ ] Database tests use a real DB (or a faithful in-memory equivalent), not a mocked ORM.
- [ ] External-service integration tests use contract testing (Pact) or recorded fixtures (VCR-style), not unvalidated mocks.

## 7. Test Performance and Feedback Loop

- [ ] Full test suite runtime is fast enough that engineers actually run it locally. Rough target: under 5 minutes for most projects.
- [ ] Unit test runtime is under 30s for the common case. Slower = developer doesn't run it on save = regressions land.
- [ ] Parallel test execution configured where the framework supports it.
- [ ] Slow tests tagged / separated so fast feedback is available.
- [ ] No tests that depend on wall-clock sleep (`sleep(5)` as a synchronization mechanism).

## 8. Coverage Reporting (When Configured)

- [ ] Coverage reports are generated in CI.
- [ ] Coverage deltas are visible on PRs.
- [ ] Coverage thresholds enforced where meaningful (but don't worship the number).
- [ ] No coverage-for-its-own-sake tests that exercise lines without asserting behavior.

---

## 9. What a Finding Looks Like

```yaml
id: TD-022
category: test-coverage
severity: high
effort: m
file: apps/api/src/checkout/
evidence: "No test files under apps/api/src/checkout/ or apps/api/tests/; grep for 'checkout' in tests returns zero hits. Checkout path touches payment and inventory."
tags: [critical-path, missing-tests, payment]
auto_fixable: false
risk_if_unfixed: "Payment logic has no regression safety net. Any change (including dependency upgrades) risks silent correctness failures that reach customers."
```

**Description** — What's missing, which path, which behaviors.
**Rationale** — Why this path's coverage matters in this codebase (criticality, change frequency, blast radius of a bug).
**Suggested fix** — Concrete: "Add an integration test that mocks the payment provider and asserts ... " — not "improve test coverage".

---

## 10. What Is NOT Test-Coverage Debt

- A coverage percentage that's lower than some team's arbitrary goal, when the tested code IS the critical code.
- Missing tests for trivial getters/setters / DTOs.
- Absence of 100% branch coverage on defensive code whose branches are unreachable.
- Missing tests on experimental / unused code (fix the dead code, then decide on tests).
- "Add a test for X because X has a bug" — that's a bugs-and-logic finding; the missing test is the smaller problem.
- Performance benchmarks. Important, but different category (or unscored here).
