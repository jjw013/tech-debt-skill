# Documentation Checklist

Missing or stale documentation is debt because it multiplies onboarding cost, amplifies bus-factor risk, and creates knowledge asymmetry that silently bends team decisions. This checklist captures the documentation debt that shows up most often in real codebases: missing README, module-level silence, stale inline comments, ADRs that should exist but don't, and API surfaces without reference docs.

Every finding from this checklist must cite a file (or explicitly use `scope: repository` for repo-wide gaps). A finding of "the code is undocumented" with no specific target is not a finding — it's a rant.

---

## 0. Applicability

This category applies to every repo. There is no "skip documentation audit" option — even internal tools benefit from minimal docs. The depth scales with audience:

- **Public / OSS projects** — need README, install, usage, contributing, license header references. Run every section below.
- **Internal product code** — need README, architecture sketch, ADRs for major decisions, API docs for anything consumed by other teams. Skip sections 6 (public-only concerns) unless explicitly in scope.
- **Scripts and one-offs** — need a header comment explaining intent. Skip sections 2–6.

Determine which by reading the README (if any) and the repo visibility. Record the determination in the audit `notes`.

---

## 1. README Presence and Adequacy

The README is the single highest-leverage doc. Missing or empty README is almost always high-severity.

- [ ] `README.md` or equivalent exists in the repo root.
- [ ] README is more than 2 lines. (A repo with a 13-byte README, like `cashmoney` currently, is effectively un-documented.)
- [ ] README opens with a one-sentence description of what the project does.
- [ ] README includes install/setup instructions sufficient for a new machine.
- [ ] README includes at least one example of intended use (a command, a function call, a screenshot).
- [ ] README lists runtime prerequisites (language version, services, API keys needed).
- [ ] README links to deeper docs (ADRs, API docs, contributing) if they exist, or states they don't.
- [ ] README is reachable from the project root (not buried under `docs/readme.md` while the root has no README).

## 2. Module- and Package-Level Documentation

One level down from the README: are individual modules/packages explained?

- [ ] Each top-level directory that holds code (e.g., `apps/api/`, `packages/shared/`) has a README or a module-level doc comment explaining its purpose and public interface.
- [ ] Monorepo packages each have their own README — not just a top-level one.
- [ ] Package `description` field in manifests (`package.json`, `pyproject.toml`, `.csproj`) is populated with something meaningful (not empty, not the default template placeholder).

## 3. Architecture and Decisions (ADRs)

If a team has made design decisions that a future reader would otherwise have to reverse-engineer, those deserve a written record.

- [ ] A `docs/architecture.md`, `ARCHITECTURE.md`, or equivalent exists if the project has more than one component or service.
- [ ] A `docs/adr/`, `decisions/`, or similar directory exists if the project is more than a few weeks old and has multiple engineers.
- [ ] Any obviously non-default technical choice (custom job queue, custom auth, self-written framework pieces, a non-obvious database choice) has a corresponding ADR or `architecture.md` section. If not, file a finding with `scope: repository`.
- [ ] ADRs, if present, are dated and have a status (proposed / accepted / superseded). Undated ADRs are debt.

## 4. Public-API Reference Docs

If the code is consumed by external callers (library, SDK, HTTP API, CLI), reference documentation is not optional.

- [ ] Every exported function/class in a library package has a docstring / doc-comment covering its purpose, parameters, return value, and error behavior.
- [ ] For HTTP APIs: an OpenAPI / Swagger / similar schema exists and is checked into the repo, OR a route-by-route markdown reference exists.
- [ ] For CLIs: `--help` output is comprehensive, and a usage section exists in the README.
- [ ] SDK usage examples are runnable without additional context (copy-paste + install works).

## 5. Inline Comments on Non-Obvious Code

Comments are debt both when absent (on genuinely tricky code) and when present (stale, misleading, or redundant).

- [ ] Any function with non-obvious logic, historical context, or workarounds has a comment explaining *why*. "Why" over "what" — the code shows what.
- [ ] Any magic number or hard-coded value whose meaning is domain-specific has a comment or a named constant.
- [ ] Any `// HACK` / `// TODO` / `// FIXME` without an issue link, date, or author is debt (cross-ref with `todo-fixme-checklist.md`).
- [ ] No comment contradicts the code it annotates. (Tools can't catch this reliably — read representative samples.)
- [ ] No commented-out code more than 20 lines. Either the code is live or it's deleted — git preserves history.

## 6. Public-Project Specifics

For OSS / public-facing repos:

- [ ] `CONTRIBUTING.md` exists with guidance on reporting issues, submitting PRs, and code-style expectations.
- [ ] `CODE_OF_CONDUCT.md` exists if the project has multiple external contributors.
- [ ] LICENSE file present (cross-ref with `licensing-checklist.md`).
- [ ] Issue / PR templates in `.github/` or equivalent, if using GitHub/GitLab/Bitbucket.
- [ ] A changelog (`CHANGELOG.md` or release notes in GitHub Releases) that's been updated within the last release cycle.

## 7. Generated or Hosted Docs

If documentation is generated (TypeDoc, JSDoc, Sphinx, mdBook, Docusaurus, Storybook, etc.):

- [ ] The generation tooling is documented (how to rebuild docs locally).
- [ ] Generated docs are not committed to main — either gitignored or in a separate branch/site.
- [ ] The doc build is wired into CI, so stale docs are detected (a doc build that fails on every push is debt).
- [ ] Hosted doc URL, if any, is referenced in the README.

---

## 8. What a Finding Looks Like

```yaml
id: TD-027
category: documentation
severity: high
effort: m
scope: repository
evidence: "README.md is 13 bytes and contains only '# cashmoney'; no install or usage instructions"
tags: [readme, onboarding]
auto_fixable: false
risk_if_unfixed: "New engineers (and the author returning in 6 months) have no starting point; onboarding requires synchronous knowledge transfer every time."
```

**Description** — What's missing / wrong / stale.
**Rationale** — Why it matters in this specific project.
**Suggested fix** — Concrete: "Add a README with sections X, Y, Z." Or "Update `apps/api/src/queue.ts` comment on line 47 which says X but the code now does Y." Do NOT auto-generate doc content — that's a judgment call; mark `auto_fixable: false` almost always.

---

## 9. What Is NOT Documentation Debt

- Missing inline `//` comments on self-explanatory code. "More comments" is not a goal.
- Style disagreements about doc format (Markdown vs. reStructuredText) unless actively causing problems.
- Old docs that are still correct. Age alone isn't debt.
- Absence of end-user product documentation (user manuals, marketing pages) — that's product debt, not code debt.
- Missing `CHANGELOG.md` for a pre-1.0 exploratory project. Contextual — ask the debt-evaluator values: does this cause real harm now?
