# `findings.md` Schema — v1.0

This is the **authoritative contract** for the `findings.md` artifact produced by `tech-debt-audit` and consumed by `tech-debt-tickets` and `tech-debt-fix`. Any change to this schema is a breaking change and must be propagated to all three workflow skills in the same commit.

---

## File Overview

A single markdown file with two parts:

1. **Top-level YAML frontmatter** — metadata about the audit run (project, date, totals).
2. **Body** — zero or more *findings*, each delimited by a heading of the form `## TD-NNN: <title>` followed by a fenced YAML block with structured fields and free-form markdown sections below.

Findings are self-contained. A parser can split the body on `^## TD-` to get individual records.

---

## 1. Top-Level Frontmatter

Required on every `findings.md`. All fields shown are required unless marked optional.

```yaml
---
schema_version: "1.0"              # MUST equal "1.0" for this schema
project: "cashmoney"               # Short project name (usually repo/dir name)
project_root: "/abs/path/to/repo"  # Absolute path at time of audit
audit_date: "2026-04-23"           # ISO 8601 date (UTC)
audit_scope: "full repository"     # Free-form human-readable scope description
audit_skill_version: "tech-debt-audit@0.1"   # Version tag of the skill that produced this
categories_covered:                # Which of the 10 categories were actually run
  - dependencies
  - documentation
  - bugs-and-logic
  - performance
  - security
  - test-coverage
  - dead-code
  - accessibility
  - todo-fixme
  - licensing
categories_skipped:                # Categories deliberately skipped + reason
  accessibility: "no UI detected in project"
summary:
  total_findings: 12
  by_severity:                     # All four keys required; value is count (0 allowed)
    critical: 1
    high: 3
    medium: 5
    low: 3
  by_category:                     # Only categories with ≥1 finding
    dependencies: 5
    documentation: 2
    security: 3
    dead-code: 2
notes: |                           # Optional — free-form audit-wide notes
  Project uses pnpm workspaces; dependency audit covered all workspace packages.
---
```

### Rules
- `schema_version` locks this format. Downstream skills reject anything other than `"1.0"`.
- `audit_date` is a date, not a datetime — stable across time zones.
- `categories_covered` + `categories_skipped` keys must together cover all 10 categories. No overlap.
- `summary.by_severity` must have all four keys (critical/high/medium/low) even if the count is 0.
- `summary.by_category` omits categories with 0 findings.
- `total_findings` must equal the sum of `by_severity` values AND the sum of `by_category` values.

---

## 2. Findings Body

Each finding is a section. Exactly this shape:

````markdown
## TD-001: jsonwebtoken has known CVE (CVE-2022-23541)

```yaml
id: TD-001
category: security
severity: critical
effort: s
file: apps/api/package.json
line: 23
evidence: "jsonwebtoken@8.5.1 pinned in dependencies"
tags: [auth, cve, dependency-upgrade]
auto_fixable: false
risk_if_unfixed: "Signature validation bypass in certain configurations — auth can be forged."
```

**Description**

The version of `jsonwebtoken` pinned in `apps/api/package.json` is affected by CVE-2022-23541 (published 2022-12-22). This package sits in the auth path of the API service.

**Rationale**

Signature bypass in auth is a critical risk in any service exposed to untrusted clients. The `apps/api` service is internet-facing per `docker-compose.yml`.

**Suggested fix**

Upgrade `jsonwebtoken` to `^9.0.0`. This is a major-version bump — the signature algorithm default changed (HS256 no longer accepts `none`). Review token issuance and verification paths before rolling out. Requires human confirmation per `tech-debt-fix` guardrails.
````

### Finding YAML fields

| Field | Type | Required | Values / Notes |
|---|---|---|---|
| `id` | string | yes | `TD-NNN` format. Sequential from `TD-001`. Zero-padded to 3 digits. Must match the number in the heading. |
| `category` | enum | yes | One of: `dependencies`, `documentation`, `bugs-and-logic`, `performance`, `security`, `test-coverage`, `dead-code`, `accessibility`, `todo-fixme`, `licensing`. |
| `severity` | enum | yes | One of: `critical`, `high`, `medium`, `low`. |
| `effort` | enum | yes | One of: `xs`, `s`, `m`, `l`, `xl`. T-shirt size of the fix. |
| `file` | string | conditional | Repo-relative path. Required unless the finding is repo-wide (e.g., "no LICENSE file"). For repo-wide, omit and set `scope: repository` instead. |
| `line` | integer OR quoted string | optional | Single line: bare integer (e.g. `line: 23`). Line range: **must be a quoted string** (e.g. `line: "23-47"`) — unquoted `23-47` is ambiguous to YAML parsers. Omit if not applicable. |
| `scope` | enum | conditional | One of: `file` (default when `file` present), `module`, `repository`. Use `repository` instead of `file` for repo-wide findings. |
| `evidence` | string | yes | One-line, concrete — what the agent actually observed. No speculation. |
| `tags` | list of strings | optional | Free-form labels. Convention: kebab-case. |
| `auto_fixable` | boolean | yes | `true` only if the fix meets ALL criteria in §3 below. When in doubt, `false`. |
| `risk_if_unfixed` | string | yes | One sentence describing concrete harm if this stays in the codebase. |

### Finding body sections

Three required markdown sections, in this order, after the YAML block:

1. **`**Description**`** — What the debt is. 1–3 sentences.
2. **`**Rationale**`** — Why this matters in *this* codebase. References other findings or project context if relevant.
3. **`**Suggested fix**`** — Concrete next action. References specific code paths, library versions, or commands where applicable.

### Heading rules

- Format: `## TD-NNN: <title>` — exactly one colon between the ID and title.
- The `TD-NNN` in the heading MUST match `id` in the YAML block.
- Title is a short noun phrase or imperative. Match `jsonwebtoken has known CVE (CVE-2022-23541)` or `Upgrade eslint 6 → 9` shape.
- No trailing period in title.

---

## 3. `auto_fixable` Criteria

Set `auto_fixable: true` **only if ALL of these hold**:

- [ ] Fix is contained to one file or a set of files with no semantic interdependencies.
- [ ] Fix is patch-level or minor-version for dependencies (never major).
- [ ] Fix does not touch files under paths the fix skill treats as high-risk (`auth/`, `crypto/`, `payments/`, `migrations/`, anything handling PII).
- [ ] Fix does not delete code.
- [ ] Fix does not require choosing between multiple valid approaches (no judgment calls).

If any checkbox fails, set `auto_fixable: false` and describe the fix in the Suggested fix section for a human or supervised agent.

---

## 4. Validation

A conforming `findings.md`:

1. Starts with exactly one top-level YAML frontmatter block (between `---` lines).
2. Has `schema_version: "1.0"` in the frontmatter.
3. Has `summary.total_findings` equal to the count of `## TD-` headings in the body.
4. Has every finding ID unique and sequential from TD-001.
5. Has every YAML block parse as valid YAML.
6. Has every finding contain all three required markdown sections (Description, Rationale, Suggested fix).
7. Has every `category` in a finding appearing in the top-level `categories_covered`.
8. Has every `file` path resolvable relative to `project_root` (when `scope != repository`).

The `tech-debt-audit` skill self-checks all eight rules before writing. The `tech-debt-tickets` and `tech-debt-fix` skills re-verify rules 1–6 before proceeding and abort with a clear error if any fail.

---

## 5. Example — Complete Minimal `findings.md`

````markdown
---
schema_version: "1.0"
project: "cashmoney"
project_root: "/c/Users/joewo/Desktop/cashmoney"
audit_date: "2026-04-23"
audit_scope: "full repository"
audit_skill_version: "tech-debt-audit@0.1"
categories_covered:
  - dependencies
categories_skipped:
  documentation: "v0.1 scope limited to dependencies"
  bugs-and-logic: "v0.1 scope limited to dependencies"
  performance: "v0.1 scope limited to dependencies"
  security: "v0.1 scope limited to dependencies"
  test-coverage: "v0.1 scope limited to dependencies"
  dead-code: "v0.1 scope limited to dependencies"
  accessibility: "v0.1 scope limited to dependencies"
  todo-fixme: "v0.1 scope limited to dependencies"
  licensing: "v0.1 scope limited to dependencies"
summary:
  total_findings: 2
  by_severity:
    critical: 0
    high: 1
    medium: 1
    low: 0
  by_category:
    dependencies: 2
---

## TD-001: Upgrade eslint 6 → 9

```yaml
id: TD-001
category: dependencies
severity: medium
effort: s
file: apps/web/package.json
line: 41
evidence: "eslint@^6.8.0 in devDependencies; eslint@6 is EOL as of 2022"
tags: [dev-dependency, eol]
auto_fixable: false
risk_if_unfixed: "No security patches since 2022; new config APIs unavailable; blocks other lint-ecosystem upgrades."
```

**Description**

The `apps/web` package pins `eslint@^6.8.0`. ESLint 6 reached end-of-life in 2022.

**Rationale**

No new security patches, and the flat-config system introduced in 9 is required for several plugins the team has flagged as wanted.

**Suggested fix**

Upgrade to `eslint@^9`. Migrate `.eslintrc` to flat config (`eslint.config.js`). Plugin compatibility should be checked — `eslint-plugin-react` 7.33+ supports flat config. This is a major bump, so human confirmation required.

## TD-002: Remove unused `lodash.merge`

```yaml
id: TD-002
category: dependencies
severity: high
effort: xs
file: apps/api/package.json
line: 29
evidence: "lodash.merge listed in dependencies but no import found in apps/api/**"
tags: [unused, dependency-cleanup]
auto_fixable: true
risk_if_unfixed: "Increases install size and attack surface; noise in SCA scanning."
```

**Description**

`lodash.merge` is declared as a direct dependency of `apps/api` but is not imported anywhere in `apps/api/`.

**Rationale**

Unused dependencies are pure debt — they consume install time, increase attack surface for supply-chain issues, and show up as noise in SCA/audit tools.

**Suggested fix**

Remove `lodash.merge` from `apps/api/package.json` dependencies. Re-run `npm install` to update the lockfile. No code changes required.
````

---

## 6. Change Policy

- This schema is versioned. The current version is **1.0**.
- Breaking changes bump the major version and require touching all three workflow skills (`tech-debt-audit`, `tech-debt-tickets`, `tech-debt-fix`) in the same commit, along with this file.
- Additive changes (new optional fields, new severity value) bump the minor version and update the three skills to accept (but not require) the new field.
- Downstream skills reject `findings.md` files with a higher major version than they know about, with a clear error.
