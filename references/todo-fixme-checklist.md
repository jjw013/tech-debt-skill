# TODO / FIXME / HACK Checklist

Inline `TODO` / `FIXME` / `HACK` / `XXX` / `NOTE` markers are a specific debt class: they are the engineering team's own admission of unfinished or knowingly compromised code, sitting in source where a reader trips over them but no tracking system ever files them. This checklist audits these markers for staleness, uncontextualized scope, and risk — and specifically flags high-risk markers that should never have been merged without follow-up.

This category is small and fast. Its findings usually have low-to-medium severity individually but aggregate into a useful picture of technical hygiene.

---

## 0. Applicability

Apply to every project. Run the full checklist — there's no gating.

---

## 1. Inventory

- [ ] Grep for case-insensitive markers across the source tree: `TODO`, `FIXME`, `XXX`, `HACK`, `KLUDGE`, `TEMP`, `TBD`, `WIP`, `DONTFIX`, `OPTIMIZE`, `WTF`. Exclude documentation directories that legitimately discuss these markers (`docs/`, `README.md`) and vendored dependencies.
- [ ] Record count per marker type and file distribution. A project with 500 TODOs is qualitatively different from one with 5.
- [ ] For Godot / Unity, also include `# TODO`, `#region TODO`, and inline property-inspector notes if the project uses them.

## 2. Staleness Signals

An older marker is more likely to be dead. Evaluate:

- [ ] For each marker, determine how old it is (git blame on the line). If the last touch is over 1 year ago and there's no tracking link, flag as stale.
- [ ] Markers that reference a deprecated library, framework version, or service that the codebase has already migrated off of — the TODO is about a past state.
- [ ] Markers that reference a person who no longer owns the code (author left the team / changed roles).
- [ ] Markers whose referenced ticket / issue is closed or missing (if the marker has a link, follow it).

## 3. Context and Actionability

A good TODO tells the reader three things: what, why, and when/by whom.

- [ ] Markers that contain only the word "TODO" with no description. Useless — debt.
- [ ] Markers without author / date attribution where the convention of the codebase is to include them.
- [ ] Markers without enough context for someone other than the author to act. `// TODO: fix this` tells the reader nothing.
- [ ] Markers without a linked issue/ticket ID when one is expected (the team uses Jira/GitHub Issues and most TODOs have links — the unlinked ones are debt).

## 4. High-Risk Markers That Slipped Through

- [ ] `// HACK` / `// KLUDGE` comments explaining a workaround that's still in place. These are load-bearing warnings that often predict future bugs.
- [ ] `// XXX` / `// WTF` — these usually mean the author hit something unexplained. Needs investigation, not indefinite acceptance.
- [ ] `// FIXME` next to code that handles money, auth, or safety-critical paths.
- [ ] `// TODO: security` / `// TODO: handle error` / `// TODO: race condition` — explicit acknowledgment of unfixed known issues.
- [ ] Commented-out code blocks immediately following a TODO/FIXME (the author left the "fix" half-done).
- [ ] Markers in tests (`// TODO: flaky`, `// FIXME: this always passes`) — tests that claim to test but don't.

## 5. Patterns Disguised as Markers

- [ ] `// TEMP` code that has outlived "temporary" by a wide margin (common: debug prints, quick instrumentation).
- [ ] `// DEBUG` / `console.log` / `print` statements left in production code. Cross-reference with `bugs-and-logic-checklist.md`.
- [ ] `// WIP` left in a merged branch (either the work is complete and the tag lies, or the work isn't complete and the merge was premature).
- [ ] `// DONTFIX` or equivalent — these deserve attention: either they're right (document why) or they're wrong (needs fixing).

---

## 6. What a Finding Looks Like

```yaml
id: TD-046
category: todo-fixme
severity: medium
effort: s
file: apps/api/src/auth/verify.ts
line: 34
evidence: "Line 34: // FIXME: token validation is incomplete — accepts expired tokens in dev mode. Author (from blame): @alice 18 months ago. No linked issue."
tags: [high-risk, auth, stale]
auto_fixable: false
risk_if_unfixed: "Authentication is not fully validating tokens. If the dev-mode flag ever leaks to production config (deploy-time error), expired tokens are accepted. 18 months with no movement suggests it's forgotten, not in-progress."
```

**Description** — The marker text, location, age, author.
**Rationale** — Why this specific marker matters (what it guards, what happens if ignored).
**Suggested fix** — Either (a) resolve the underlying issue, (b) file a tracked ticket and update the marker to reference it, or (c) remove the marker if the condition no longer applies. Do NOT auto-delete markers — they exist for a reason until proven otherwise.

For aggregate findings (project has 200 TODOs), use `scope: repository` and summarize rather than file 200 individual findings:

```yaml
id: TD-047
category: todo-fixme
severity: low
effort: l
scope: repository
evidence: "247 TODO/FIXME markers across 89 files. 62 have no linked issue. Median age (git blame) of markers is 11 months. 14 markers contain 'security' or 'auth' keywords."
tags: [aggregate, hygiene]
auto_fixable: false
risk_if_unfixed: "Marker sprawl; no team process to retire them. Future engineers treat all markers as noise and miss the high-risk ones."
```

---

## 7. What Is NOT TODO / FIXME Debt

- Markers in third-party / vendored code the project doesn't maintain.
- Markers that are clearly scoped and tracked (link to current open issue, recent edit, active owner) — these are *working notes*, not debt.
- `// Note:` used for genuine documentation of non-obvious logic (belongs to `documentation-checklist.md`).
- Reasonable WIP markers inside a feature branch that's still in development (audit merged/main code, not active work).
- Style-preference bikeshedding about TODO format ("should say `// TODO(username):` instead of `// TODO:`") — that's a convention decision, not debt.

---

## 8. Severity Guidance

- **Low:** Stale or context-free markers in non-critical code.
- **Medium:** High-risk-keyword markers (`security`, `auth`, `race`, `money`) without linked tickets. High-volume aggregate findings.
- **High:** Marker explicitly flags a known production bug in a critical path that's been unfixed for more than a release cycle.
- **Critical:** Reserved for markers that document active known security or data-correctness issues (rare — when found, they usually belong in `security-checklist.md` or `bugs-and-logic-checklist.md` cross-filed).
