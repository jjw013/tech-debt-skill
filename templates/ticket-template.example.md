# Custom Ticket Template — Example

This file is a **guide for users who want to override the default ticket format**. Copy this as a starting point into your project root as `ticket-template.md`.

---

## How the override works

When the `tech-debt-tickets` skill runs, it checks — in order:

1. `ticket-template.md` at the project root (the root of the repo being audited, same dir as `findings.md`).
2. A path explicitly passed as `--template <path>` when the skill is invoked.
3. Fallback: the pack's default at `templates/ticket.template.md`.

The first match wins. You don't need any configuration file — just drop the file and the skill uses it wholesale.

---

## Available placeholders

Every `{{placeholder}}` in your template is replaced for each finding. The full list:

| Placeholder | Source | Example |
|---|---|---|
| `{{id}}` | Finding's YAML `id` | `TD-001` |
| `{{title}}` | Finding's heading text (after the `ID:`) | `Upgrade eslint 6 → 9` |
| `{{category}}` | Finding's `category` | `dependencies` |
| `{{severity}}` | Finding's `severity` | `high` |
| `{{effort}}` | Finding's `effort` | `s` |
| `{{auto_fixable}}` | Finding's `auto_fixable` | `true` / `false` |
| `{{file}}` | Finding's `file` | `apps/api/package.json` |
| `{{line}}` | Finding's `line` (string or empty) | `23` or `"12-20"` |
| `{{location}}` | Skill-rendered: `file:line` / `file` / `(repository-wide)` | `apps/api/package.json:23` |
| `{{evidence}}` | Finding's `evidence` | (quoted observation from finding) |
| `{{tags}}` | Finding's `tags`, comma-separated | `auth, cve, dependency-upgrade` |
| `{{risk_if_unfixed}}` | Finding's `risk_if_unfixed` | (text from finding) |
| `{{description}}` | Body of the `**Description**` section | (markdown, multi-line) |
| `{{rationale}}` | Body of the `**Rationale**` section | (markdown, multi-line) |
| `{{suggested_fix}}` | Body of the `**Suggested fix**` section | (markdown, multi-line) |
| `{{project}}` | Top-level `project` from `findings.md` | `cashmoney` |
| `{{audit_date}}` | Top-level `audit_date` | `2026-04-23` |
| `{{audit_skill_version}}` | Top-level `audit_skill_version` | `tech-debt-audit@1.0` |

Unknown placeholders are replaced with an empty string. The skill prints a warning so typos aren't silent.

---

## Example 1 — Jira-friendly markdown

Good for teams that paste tickets into Jira. Jira handles markdown headings and bold reasonably.

```markdown
h2. {{title}}

*Finding*: {{id}} ({{category}}/{{severity}}, effort: {{effort}})
*Where*: {{location}}

h3. Context

{{description}}

h3. Why we care

{{rationale}}

h3. Done when

(fill in during refinement — use suggested approach below as a starting point)

{{suggested_fix}}

----
_Auto-filed from audit {{audit_date}}. Risk if unfixed_: {{risk_if_unfixed}}
```

## Example 2 — GitHub Issue with checklist

```markdown
## {{title}}

**Severity:** `{{severity}}` • **Effort:** `{{effort}}` • **Category:** `{{category}}`
**Location:** `{{location}}`

---

### What's the debt

{{description}}

### Why it matters in this repo

{{rationale}}

### How to fix

{{suggested_fix}}

### Definition of done

- [ ] Suggested approach implemented
- [ ] Test coverage updated
- [ ] PR reviewed and merged
- [ ] `{{id}}` removed from next audit run

> **Evidence** (from audit): {{evidence}}
```

## Example 3 — Linear-style short-form

Linear tends toward shorter tickets. Focus on the what and the done-state.

```markdown
# {{title}}

**Severity:** {{severity}}  •  **Effort:** {{effort}}

**{{location}}**

{{description}}

### Acceptance

- [ ] {{suggested_fix}}
- [ ] No regression in related tests

---
Traceability: finding {{id}} from audit {{audit_date}}.
```

## Example 4 — Internal-wiki format with YAML frontmatter

If your docs/wiki uses frontmatter for metadata:

```markdown
---
title: "{{title}}"
type: tech-debt
category: {{category}}
severity: {{severity}}
effort: {{effort}}
source: "findings.md:{{id}}"
tags: [{{tags}}]
---

# {{title}}

{{description}}

## Rationale

{{rationale}}

## Approach

{{suggested_fix}}

## Risk

{{risk_if_unfixed}}
```

---

## Tips

- **Keep placeholders on their own line for multiline fields.** `{{description}}`, `{{rationale}}`, `{{suggested_fix}}`, and `{{evidence}}` can span multiple lines — put them alone on a line to preserve formatting.
- **Test your template with one finding first.** Have the skill render a single ticket with your draft template before committing to the full run.
- **Ticket filename is not configurable from the template** — the skill always writes `tech-debt-tickets/{{id}}--{{slug(title)}}.md`. If you need different filenames, open a feature request.
- **If you need fields not in the placeholder list**, the finding may not carry them. Open a feature request; in the meantime you can omit the placeholder and fill manually.
- **Don't commit `ticket-template.md` unless the whole team agreed** — it changes the format of every future ticket the skill produces.
