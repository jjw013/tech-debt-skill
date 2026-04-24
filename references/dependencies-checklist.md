# Dependencies Checklist

Dependencies are the most measurable form of technical debt: every pinned version has a date, a changelog, and (increasingly) a CVE feed. This checklist captures the classes of dependency debt — version lag, end-of-life packages, known vulnerabilities, unused or duplicated declarations, lockfile hygiene, and transitive risks — across the ecosystems an AI agent is likely to encounter.

Use this checklist when the category `dependencies` is in scope for an audit. Every finding produced from this checklist must cite a file (usually a manifest like `package.json`, `*.csproj`, `requirements.txt`) and, where relevant, a specific line.

---

## 0. Ecosystem Detection (run first)

Identify which manifest files exist in the repo. Only run the relevant subsections below.

- [ ] `package.json` → Node.js (npm / pnpm / yarn / bun — determined by the lockfile name)
- [ ] `requirements.txt`, `pyproject.toml`, `Pipfile`, `poetry.lock`, `uv.lock` → Python
- [ ] `*.csproj`, `*.fsproj`, `packages.config`, `Directory.Packages.props` → .NET
- [ ] `go.mod` → Go
- [ ] `Cargo.toml` → Rust
- [ ] `Gemfile` → Ruby
- [ ] `composer.json` → PHP
- [ ] `pom.xml`, `build.gradle`, `build.gradle.kts` → JVM
- [ ] `pubspec.yaml` → Dart/Flutter

If multiple manifests exist (e.g., monorepo with both Node and Python), run the subsections for each. In the audit, record which manifests were scanned in the top-level `audit_scope`.

---

## 1. Direct Dependency Health

Concerns: version currency, EOL status, maintenance signals.

- [ ] Every direct dependency's latest-published version compared to the pinned version. Flag any that lag by a major version or by more than 18 months.
- [ ] Any pinned dependency whose upstream project is archived, deprecated, or marked "looking for maintainers" on its registry page.
- [ ] Any pinned dependency past its documented end-of-life (e.g., Node.js LTS cycle, Python version, .NET version).
- [ ] Any pinned dependency that has not had a release in 24+ months AND is not stable/feature-complete by the author's own statement.
- [ ] Any direct dependency pinned with an overly-loose range (`*`, `latest`, `^0.x.y` combined with production use) that allows non-reproducible installs.
- [ ] Any direct dependency installed from a Git URL, tarball, or filesystem path without a version tag — fragile and ungrep-able.

## 2. Known Vulnerabilities

Concerns: CVEs, GHSA advisories, SCA tool output.

- [ ] If an audit tool is available in the repo (`npm audit`, `pnpm audit`, `pip-audit`, `cargo audit`, `dotnet list package --vulnerable`, `bundler-audit`, `govulncheck`), describe invoking it if permitted. If not permitted, document how the user would run it.
- [ ] If a Dependabot / Renovate / Snyk / SCA report is present in the repo or CI config (`.github/dependabot.yml`, `renovate.json`, existing advisory files), read and incorporate findings — do not duplicate the tool's work.
- [ ] For any dependency version known to be affected by a high-or-critical CVE (verify against GHSA or equivalent public advisory when possible), file a finding with severity `critical` or `high`.
- [ ] Any package that has been unpublished or taken over by a different maintainer (npm typosquatting, Python malicious packages). Flag as `critical` if detected.
- [ ] Any lockfile entry that resolves to a package hosted on an untrusted or private-looking registry URL (`https://registry.internal`, IP-based URLs) unchecked by a `.npmrc`/`.pypirc`/equivalent — supply-chain risk.

## 3. Unused / Duplicate / Redundant Declarations

Concerns: install bloat, attack surface, SCA noise.

- [ ] Every declared direct dependency has at least one import or reference in the source tree. Tools like `depcheck` (Node) or `deptry` (Python) describe how to probe for this. Manual fallback: grep for the package name across `src/`, `lib/`, `apps/`.
- [ ] No two packages in the tree provide overlapping functionality (e.g., `lodash` + `underscore`, `moment` + `dayjs`, `axios` + `node-fetch` both widely used). Flag as debt with `suggested_fix` consolidating.
- [ ] No package declared in both `dependencies` and `devDependencies` (Node) or equivalent split.
- [ ] No package declared multiple times at different version specifiers within the same manifest.
- [ ] No peer dependency missing from direct deps when it's actually used at runtime.

## 4. Transitive Dependency Concerns

Concerns: deep-tree vulnerabilities, duplicated transitives, bad resolutions.

- [ ] Any transitive dependency with a known vulnerability that a lockfile override could resolve (e.g., `npm overrides`, `pnpm.overrides`, `resolutions` in package.json, `NuGet.config` central package management). Flag with `suggested_fix` explaining the override.
- [ ] Any transitive dependency resolved to multiple versions in the lockfile, substantially inflating bundle/install size. For JS: check `node_modules` or lockfile for duplicated versions of the same package.
- [ ] Any transitive dependency whose license is incompatible with the project's license (cross-check with `licensing-checklist.md`).

## 5. Lockfile Hygiene

Concerns: reproducibility, merge conflicts, drift.

- [ ] Lockfile exists and is checked in (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `poetry.lock`, `Gemfile.lock`, `Cargo.lock`, `uv.lock`).
- [ ] Lockfile matches the manifest: no dependency in the manifest is absent from the lockfile, and no lockfile entry refers to a manifest dep that's been removed.
- [ ] For Node: a single lockfile type (don't commit both `package-lock.json` and `yarn.lock`).
- [ ] Lockfile is not in `.gitignore` (common mistake in older templates).

## 6. Deprecated or Unmaintained Packages

Concerns: packages marked deprecated by maintainers or by the registry.

- [ ] npm / PyPI / NuGet / RubyGems / crates.io deprecation warnings surfaced during install. If a deprecation message is visible in CI logs or a recent install, flag it.
- [ ] Packages known to be "deprecated in favor of X" (e.g., `request` → `node-fetch`/`axios`/`undici`, `moment` → `date-fns`/`dayjs`, `body-parser` built into Express 5+). File a finding with the recommended successor.
- [ ] Packages that have been forked by a more active maintainer and the upstream fork is effectively the community standard (e.g., `node-sass` → `sass`).

## 7. Ecosystem-Specific Checks

### Node.js
- [ ] `engines` field declares a Node version range that is currently supported (not `>=12`).
- [ ] If the project uses ESM, no CJS-only dependencies that break in pure-ESM mode.
- [ ] Workspace/monorepo: every workspace package has its internal dependencies declared with `workspace:*` (pnpm) / `workspace:^` (yarn) / explicit versions (npm workspaces) — not floating `latest`.

### .NET
- [ ] `TargetFramework` (or `TargetFrameworks`) matches a currently-supported .NET version (not `netcoreapp2.1`, `net461`, etc.). Check against Microsoft's .NET support lifecycle.
- [ ] `PackageReference` items use specific versions or ranges, not empty version attributes (which resolve to any).
- [ ] If `Directory.Packages.props` exists (central package management), no individual project overrides versions without documentation.
- [ ] Godot-specific: `Godot.NET.Sdk` version matches the Godot editor version installed. Mismatch is a frequent source of "works in editor, broken in build" bugs.

### Python
- [ ] Lockfile exists (not just `requirements.txt` with loose pins). If the project uses pip-tools, `requirements.lock` or compiled `requirements.txt` should be present.
- [ ] Python version pinned in `pyproject.toml` or `.python-version` and matches a currently-supported interpreter.
- [ ] No dependency installed via `pip install <url>` in a README/Dockerfile — not reproducible.

### Go
- [ ] `go.sum` is committed.
- [ ] `go.mod` declares a Go version matching CI.

### Rust
- [ ] `Cargo.lock` is committed for binaries (not required for libraries).
- [ ] No `[patch]` overrides that have outlived their original upstream fix.

---

## 8. What a Finding Looks Like

A conformant dependency finding:

```yaml
id: TD-003
category: dependencies
severity: high
effort: s
file: apps/api/package.json
line: 29
evidence: "lodash.merge listed in dependencies; no import found via grep across apps/api/"
tags: [unused, dependency-cleanup, node]
auto_fixable: true
risk_if_unfixed: "Increases install size, expands supply-chain attack surface, noise in SCA scanning."
```

**Description** — 1–3 sentences on what the debt is.
**Rationale** — Why this matters in *this* repo specifically.
**Suggested fix** — Concrete command or edit. If a major version bump, mark `auto_fixable: false`.

---

## 9. What Is NOT Dependency Debt

To keep this category focused, these are out of scope here (covered by other checklists):

- Secrets committed to `.env` or similar → `security-checklist.md`.
- Missing LICENSE file → `licensing-checklist.md`.
- Dependency-shaped TODO comments ("TODO: upgrade this") → covered here, but the TODO itself is in `todo-fixme-checklist.md`.
- Performance cost of a specific dependency choice (e.g., "moment is huge") → call it out as dependency debt (deprecated, has successor) but the perf angle belongs to `performance-checklist.md`.
