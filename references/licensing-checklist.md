# Licensing Checklist

Licensing debt is legal/compliance risk hiding in code and dependencies: a missing LICENSE file that blocks redistribution, a GPL-licensed package transitively linked into proprietary software, an incompatible combination of direct dependencies. Unlike most debt, licensing issues can result in actual legal exposure — cease-and-desists, forced open-sourcing of proprietary code, or contract violations.

This is not legal advice. The checklist catches *signals* that warrant attention; resolving a serious licensing question requires counsel.

---

## 0. Applicability

Apply to every project. Calibrate to context:

- **Open source / public code** — strict about LICENSE presence, clear about compatibility.
- **Proprietary / closed-source commercial** — strict about *imports*; a GPL dep in the tree is a serious finding.
- **Internal tooling** — moderate; a missing LICENSE is minor (no external consumers) but dependency license tracking still matters.
- **Libraries published to registries** — strictest of all. The license IS part of the product.

---

## 1. Project-Level License

- [ ] `LICENSE` or `LICENSE.md` file exists in the repo root. Missing file on a public repo is high-severity (legally ambiguous — US copyright default is "all rights reserved," which means anyone using the code is technically infringing).
- [ ] The LICENSE file contains a recognized license text (MIT, Apache 2.0, GPL-3.0, BSD-3-Clause, ISC, MPL-2.0, Unlicense, CC0, proprietary with explicit terms). Custom licenses are a red flag.
- [ ] Copyright line includes a meaningful holder name and a sensible year range (not `2019` for a project still active in 2026).
- [ ] The LICENSE matches the license declared in the manifest (`package.json` `license`, `pyproject.toml` license, `.csproj` `PackageLicenseExpression`, `Cargo.toml` license, etc.). Drift between manifest and LICENSE file is debt.
- [ ] For monorepos: consistent license across packages, unless intentionally mixed (document the reason).

## 2. Source File Headers

- [ ] If the project's license requires it (GPL, Apache 2.0 commonly; MIT does not require), source files include a license header comment.
- [ ] Header year is plausible (not missing, not a hardcoded year from 5+ years back on newly-added files).
- [ ] Mixed license headers within the project without a clear reason (some files MIT, some Apache) = debt.

## 3. Third-Party Dependency Licenses

This is the highest-risk category for most repos — a dependency's license transitively affects the project.

- [ ] Every direct dependency has a known, allowed license per the project's policy. Flag any with `UNKNOWN`, `UNLICENSED`, or `NO LICENSE` in the registry.
- [ ] No GPL-licensed dependency in a codebase that intends to be proprietary or permissively-licensed. GPL is copyleft — it can require the consuming code to also be GPL. AGPL is the strictest; particularly dangerous for web services.
- [ ] No LGPL dependencies without an awareness check (LGPL usually fine for dynamic linking / npm, but static linking obligations vary).
- [ ] No dependencies with incompatible terms (e.g., shipping a GPL-3 dep alongside an Apache-2 dep is usually compatible; shipping GPL-2-only alongside Apache-2 is not — Apache-2 → GPL-3 only).
- [ ] Source-available-but-not-OSS licenses identified: BSL (Business Source License), SSPL, Elastic License 2.0, Confluent Community License. These are restrictive for commercial redistribution.
- [ ] Dual-licensed dependencies: the project has chosen which license it's using, and this is documented.

## 4. Transitive Concerns

- [ ] If a dependency-scanning tool has been run (e.g., `license-checker`, `pip-licenses`, `cargo-deny`, `dotnet-licenses`, `go-licenses`, SCA tools like Snyk/FOSSA), review its report.
- [ ] Transitive dependencies (deep in the tree) that change license between versions — a v1→v2 upgrade that relicensed is worth calling out.
- [ ] Any transitive with `UNLICENSED` should fail the finding check.

## 5. Attribution and NOTICE Files

- [ ] If any dependency uses a license requiring attribution (Apache 2.0 `NOTICE`, BSD-style requiring copyright line in distributions), the project's distribution includes it.
- [ ] For apps/SaaS: "Open Source Notices" page or equivalent exists, generated from the dependency tree, and is served to users.
- [ ] `THIRD_PARTY_NOTICES.md` or similar exists for products that ship binaries to end users.

## 6. Contribution Agreements

- [ ] For OSS projects expecting contributions: `CONTRIBUTING.md` addresses how contributors license their work (DCO sign-off, CLA, or inherent-under-repo-license).
- [ ] For proprietary projects accepting external contributions: CLA process documented.
- [ ] For internal projects with multi-company collaboration: licensing agreement is on file (outside the repo but referenced).

## 7. Patent Clauses

- [ ] Apache 2.0 includes an explicit patent grant; check whether the project cares.
- [ ] React's old BSD+Patents license issue is historical — not a concern in current React (MIT) — but a good reminder: dependencies' license terms change.
- [ ] Any explicit patent-retaliation clauses in dependencies (FSFULLR, some Apache-derived) that might conflict with the project's patent strategy.

## 8. License Metadata in Manifests

- [ ] `package.json` has a `license` field set to a valid SPDX identifier. `"UNLICENSED"` is valid for intentionally-unlicensed private packages; empty or `"SEE LICENSE IN FILE"` is weaker.
- [ ] `pyproject.toml` `[project].license` populated.
- [ ] `.csproj` includes `<PackageLicenseExpression>` or `<PackageLicenseFile>` for published packages.
- [ ] `Cargo.toml` has `license` or `license-file`.
- [ ] `go.mod` doesn't carry license metadata by design (use a LICENSE file); verify the LICENSE file is there.

## 9. Special Concerns

- [ ] Fonts, images, audio, video in the repo have licenses compatible with distribution. A permissively-licensed codebase with a Creative Commons NC font in `assets/` is a debt (and in some cases an infringement).
- [ ] Generated code from an AI tool / template — assess whose terms apply. Increasingly relevant.
- [ ] Code copied from Stack Overflow / similar — most answers are CC BY-SA 3.0/4.0, which attaches obligations.
- [ ] Test fixtures that include copyrighted data (sample PDFs, sample images) — check provenance.

---

## 10. Tooling (Describe, Don't Auto-Run)

- **License-checker** (`license-checker` npm, `pip-licenses`, `cargo-deny check licenses`, `dotnet-licenses`, `go-licenses report`) — dump dependency licenses.
- **FOSSA, Snyk License, WhiteSource / Mend, Fossa** — commercial SCA + license tools.
- **REUSE tool** (reuse-lint) — verifies every file has license metadata in compliance with REUSE spec.
- **ScanCode Toolkit** — open-source license detection that's more thorough than header grep.
- **ClearlyDefined.io** — aggregated license data for published packages.

---

## 11. What a Finding Looks Like

```yaml
id: TD-050
category: licensing
severity: high
effort: s
scope: repository
evidence: "No LICENSE file at repo root. package.json does not declare a license field. Repo is public on GitHub."
tags: [missing-license, public-repo]
auto_fixable: false
risk_if_unfixed: "Public repo without a license grants no usage rights to anyone by default (all rights reserved). Anyone using/forking the code is legally in a gray area. Blocks OSS adoption; may also conflict with the intent of publishing the project."
```

**Description** — What's missing or misaligned.
**Rationale** — Why it matters in *this* repo's context (public vs. private, library vs. service, commercial vs. OSS).
**Suggested fix** — "Add a LICENSE file with [specific license]; update `package.json` `license` field to match." Never auto-pick a license for the user — that's a project-level decision.

`auto_fixable: false` for virtually all licensing findings. Choosing a license is a human decision; replacing an incompatible dep is usually a larger scope change.

---

## 12. What Is NOT Licensing Debt

- Preferences among equivalent permissive licenses (MIT vs. BSD-2 vs. ISC). Pick one; don't churn.
- Comments like "add license header to files" on a codebase whose license (MIT) doesn't require them.
- The fact that a dependency has a different license than the project — compatibility is what matters, not sameness.
- Compliance-framework checkboxes unrelated to actual licensing obligation.
- Historical license changes in dependencies unless they affect the current resolved version.
