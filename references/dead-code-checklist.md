# Dead Code Checklist

Dead code is code that the application cannot reach, that no other code references, or that exists only to preserve a long-gone use case. Its debt cost is cognitive: every reader has to decide whether this code matters, every maintainer has to consider whether changes ripple into it, every security scanner reports on it. The fix is deletion — and the risk of the fix is that the code wasn't actually dead.

This checklist catches obvious dead code. Non-obvious dead code (reachable via reflection, string-referenced, consumed over RPC from an out-of-repo caller) is why deletion is rarely auto-fixable without human judgment.

Every finding cites specific code. "The project has dead code" is not a finding.

---

## 0. Applicability

Apply to every project. Tune aggressiveness to project size and confidence:

- **Mature monorepo with strong test coverage** — deletion suggestions are relatively safe.
- **Early-stage project with code churning weekly** — be more cautious; what looks dead may be pre-wired for an upcoming feature.
- **Libraries with external consumers** — deletion of exported symbols is a breaking change regardless of internal usage. Never mark these `auto_fixable: true`.

---

## 1. Unused Exports

The clearest signal: something is exported but nothing imports it.

- [ ] For each exported symbol in library-style modules (`index.ts`, `__init__.py`, package root), confirm at least one importer. Cross-reference with dependent repos if the package is consumed externally — if so, exports are the public API and dead-detection requires external consumer knowledge.
- [ ] Tree-shaker / bundler unused-export reports (Rollup, esbuild, webpack with `usedExports`, Vite) incorporated if available.
- [ ] Language-specific tooling output incorporated if available: `knip` / `ts-prune` / `unimport` (TS/JS), `vulture` (Python), `go vet` / `deadcode` (Go), `cargo udeps` (Rust — nightly).
- [ ] Stub exports (`export const foo = null`) flagged if callers are missing or equally stub.

## 2. Unused Functions, Classes, Variables (Internal)

Within a module, is everything used?

- [ ] Private functions / methods with no internal callers — dead.
- [ ] Module-level constants / variables with no references — dead.
- [ ] Class fields / properties with no reads or only writes — dead (either the field doesn't do its job, or it's dead).
- [ ] Parameters that are unused (and the language doesn't require them for signature compatibility).
- [ ] Imports that are never used after a refactor (`import X from 'y'` where X is not referenced).

## 3. Unreachable Branches

- [ ] Conditionals where one branch is statically unreachable: `if (false)`, `if (DEBUG_FLAG)` where the flag is a compile-time constant set to false.
- [ ] `switch` cases for enum values that no longer exist.
- [ ] Code after a guaranteed early return / throw / `os.exit()`.
- [ ] `catch` clauses for exception types the `try` block can never throw.
- [ ] `else` branches that are provably unreachable from the preceding condition.
- [ ] Feature-flagged code where the flag has been universally off in production for > a release cycle and no ramp plan exists.

## 4. Orphaned Modules / Files

- [ ] Files in `src/` not imported anywhere.
- [ ] Scripts in `scripts/` / `bin/` whose invocations aren't in docs, CI, package.json scripts, or Makefiles.
- [ ] Migration files that were never run (in projects with migration frameworks).
- [ ] SQL / schema files with no `.up` counterpart or no production application.
- [ ] Docker/Compose services defined but never started (no docs reference, no CI job spins them up).

## 5. Commented-Out Code

- [ ] Blocks of commented-out code longer than ~20 lines. Git preserves history; commented blocks rot.
- [ ] Commented-out code with no explanation (`// this used to work, not sure why removed`).
- [ ] Commented-out code with the explanation "keep for reference" — reference is in git, not source. Delete.

## 6. Legacy Code Paths

Code that existed for a migration that's now complete, or a feature that got removed.

- [ ] Compatibility shims for framework versions the project no longer supports.
- [ ] Migration-helper code (one-time runs, post-deploy scripts) still present months after the migration.
- [ ] Feature-flag-gated old implementations where the new implementation has been stable for many release cycles.
- [ ] A/B-test branches where the experiment has long concluded.
- [ ] "Fallback" code paths for dependencies that are no longer in the tree.

## 7. Unused Configuration and Assets

- [ ] Environment variables referenced nowhere in the code. Cross-reference `.env.example` entries with grep.
- [ ] Configuration keys in `config/` that no code reads.
- [ ] Feature flags defined in a flag system but not referenced in code (the flag cost is real).
- [ ] Image / font / asset files not referenced by any HTML, CSS, or import.
- [ ] Translation keys in `locales/` not used by any view / component.
- [ ] Docker tags / images referenced in `Dockerfile` or `docker-compose.yml` but not actually used.

## 8. Deprecated Symbols with No Remaining Callers

If the code has been marked `@deprecated` / `DeprecationWarning` / `#[deprecated]` and no callers remain, it's ready to delete.

- [ ] Deprecated public API with no external-consumer evidence of use.
- [ ] Deprecated internal function with all internal callers migrated.
- [ ] Deprecation notices pointing to replacements that no longer exist (double debt).

---

## 9. Detection Techniques (Describe, Don't Auto-Run)

For each subsection, the audit skill should describe the tooling or grep strategy the agent would use if permitted:

- **Cross-reference grep.** For a symbol `foo`, search the codebase for `foo` occurrences excluding its definition. Zero matches → candidate.
- **Import graph.** For TS/JS, build a crude import graph from file headers. Files that no one imports (other than entry points) are candidates.
- **Coverage reports (if available).** Lines never hit by any test may be dead. BUT: uncovered is not synonymous with dead — there may be production paths the tests don't exercise.
- **Language tooling.** List the tool (`knip`, `vulture`, etc.) — describe what it reports and how to interpret.
- **Static analysis hints.** Compiler warnings (`-Wunused-*` in C++, `noUnusedLocals` in tsconfig, `--strict-dead-code` in some linters) aggregated.

The audit is read-only; it does not delete anything. It produces candidates.

---

## 10. What a Finding Looks Like

```yaml
id: TD-038
category: dead-code
severity: low
effort: xs
file: apps/api/src/legacy/exporter.ts
evidence: "File exports exportUsersAsCsv; grep across apps/, packages/, scripts/, .github/ returns zero callers. Git log shows last non-trivial edit was 14 months ago; commit message suggests it was for a one-off migration."
tags: [orphaned, legacy-migration]
auto_fixable: false
risk_if_unfixed: "30 lines of code that nobody maintains, reviews, or tests — but every new engineer still reads through wondering if it's load-bearing."
```

**Description** — What's unreachable/unused and where.
**Rationale** — Why it's debt (cognitive cost, maintenance surface, bitrot risk).
**Suggested fix** — "Delete file X" — but mark `auto_fixable: false` unless the removal is provably safe (e.g., unused local variable flagged by the compiler).

---

## 11. What Is NOT Dead-Code Debt

- Defensive code with unreachable-*in-practice* branches that guard against future changes (`default:` in an exhaustive switch, for instance).
- Public API of a library — "unused" means the library has no consumers you can see; the intent of a library is to be consumed externally.
- Framework-required stubs (`componentDidMount` with an empty body may be needed by subclass pattern).
- Tests that are currently skipped for a known flakiness issue (that's test-coverage debt, not dead code).
- Code marked with a clear comment and active plan to bring online ("TODO: wire up X flow in Q2").
- Feature-flagged code in the middle of a ramp — check the ramp plan, not the code.

## 12. Risk Rules for `auto_fixable`

Set `auto_fixable: true` ONLY when ALL hold:
- The symbol is not exported from any package root, entry point, or published index.
- The language/tooling reports it as unused with high confidence (compiler flag, not a heuristic).
- No string references (the symbol name does not appear in strings — reflection, dynamic dispatch, metadata).
- No test file references.

When in doubt: `false`. Deletion is a one-way operation without tests backing it.
