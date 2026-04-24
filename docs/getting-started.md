# Getting Started

This guide gets you from "I just cloned the pack" to "findings.md is on my desk" in five minutes.

---

## 1. Install the pack

The pack is a directory of markdown files. There's nothing to build or compile — installation is copying the files into a location your AI coding harness reads as skill/agent definitions.

### Option A — Clone into your project

If you want the pack available only in one project:

```bash
cd /path/to/your/project
git clone https://github.com/jjw013/tech-debt-skill.git .tech-debt-skill
```

Most harnesses will pick up skills from subdirectories; see your harness's instructions below.

### Option B — Clone globally

If you want the pack available in every session:

```bash
git clone https://github.com/jjw013/tech-debt-skill.git ~/.tech-debt-skill
```

Then point your harness at it via its skill/plugin configuration.

### Option C — Per-harness specific paths

Some harnesses have opinionated directories:

- **Claude Code** — copy or symlink `skills/` and `agents/` into `~/.claude/plugins/tech-debt-skill/` (or your project's `.claude/` directory).
- **Cursor** — configure the pack's path as a rule source in `.cursor/rules/`.
- **Cline** — place in `.cline/skills/` or whatever your version uses.

See the harness's own docs for skill-discovery paths.

---

## 2. Verify the install

Open a session with your AI coding harness in a project directory. Ask:

> "What skills are available from the tech-debt pack?"

You should see at least these four skill names in the response:

- `using-tech-debt-skills`
- `tech-debt-audit`
- `tech-debt-tickets`
- `tech-debt-fix`

If you don't, check the harness's skill-discovery settings and the path you installed to.

---

## 3. First run — audit a codebase

From within the project you want to audit, say:

> "Run a tech debt audit on this repository."

The agent should invoke `using-tech-debt-skills` (the router), which will invoke `tech-debt-audit`. It will:

1. Confirm the repo path and output path (default: `./findings.md`).
2. Confirm the category scope (default: all 10).
3. Ask whether it may run audit-style tooling if available (`npm audit`, `pip-audit`, etc.).
4. Sweep the codebase, producing a structured `findings.md` at the root.
5. Summarize and offer the downstream fork: TICKETS, FIX, or STOP.

### Copy-pasteable prompts

**Claude Code:**
```
I want to do a tech-debt audit. Use the tech-debt-audit skill against this project and produce findings.md at the root. You may run read-only audit tooling if available.
```

**Cursor / Cline / Aider / others:**
```
Run the tech-debt-audit skill on this project. Produce findings.md. Don't install anything or modify source files.
```

---

## 4. Path 1 — Convert findings to tickets

After the audit, if you said "tickets", the agent invokes `tech-debt-tickets`, which:

1. Reads `findings.md`.
2. Looks for a user template at `./ticket-template.md`. If present, uses it; if not, uses the pack's default.
3. Writes one markdown file per finding into `./tech-debt-tickets/`.
4. Asks whether to push to a ticketing API. **It never pushes without explicit consent.**

### Using your own ticket template

Drop a `ticket-template.md` file at your project root. Use `{{placeholder}}` substitution — see [templates/ticket-template.example.md](../templates/ticket-template.example.md) for the full list of placeholders and four example formats (Jira, GitHub, Linear, wiki-frontmatter).

Minimal template:

```markdown
# {{title}}

**Severity:** {{severity}} • **Effort:** {{effort}}
**Location:** {{location}}

{{description}}

## Fix

{{suggested_fix}}

## Risk if unfixed

{{risk_if_unfixed}}
```

---

## 5. Path 2 — Apply fixes

After the audit, if you said "fix", the agent invokes `tech-debt-fix`, which:

1. Validates `findings.md` against the schema.
2. Asks: *direct modification* (branches + PRs) or *patches only* (diff files to apply manually).
3. Classifies findings into three tiers:
   - **Tier A:** auto-candidates. Batched with group-level review.
   - **Tier B:** per-finding consent required.
   - **Tier C:** human leads. Skill produces a plan; it never modifies code.
4. Groups Tier A findings by non-overlapping file sets.
5. Dispatches (parallel on capable harnesses, sequential elsewhere) — one branch and one PR per group.
6. **Never merges. Never force-pushes. Never works on main/master/trunk.** No exceptions.

### Expected output

```
tech-debt/deps-api       branch with 3 commits, PR #42 opened (draft)
tech-debt/docs-readme    branch with 1 commit,  PR #43 opened (draft)
tech-debt/dead-legacy    branch with 1 commit,  PR #44 opened (draft)
tech-debt-plans/TD-019-plan.md  (Tier C — credential rotation; human leads)
```

Review each PR, run your usual tests, merge at your pace.

---

## 6. Re-auditing

When you're done fixing (or a month later), re-run the audit. `findings.md` is regenerated from scratch; IDs may renumber.

```
Re-run tech-debt-audit on this repo.
```

The pack does not attempt to track resolution status across audits — a clean findings.md means the audit found no debt, not "all prior findings were fixed."

---

## 7. Troubleshooting

### "The skill isn't being triggered."

- Verify the install path with `ls` on your harness's skill directory.
- Try invoking the skill name directly: "Use the tech-debt-audit skill."
- Some harnesses need a session restart after adding skills.

### "findings.md validation failed in the tickets/fix skill."

- Don't hand-edit `findings.md`. Re-run the audit.
- If the audit skill itself produced an invalid file, that's a bug — open an issue.

### "The fix skill wouldn't auto-apply a finding I wanted auto-applied."

- Check the finding's `auto_fixable` field (`true`/`false`) and its `severity`.
- Check whether the target file is under a guarded path (`auth/`, `crypto/`, `payments/`, `migrations/`).
- Critical-severity findings are always human-led; this is non-configurable.

### "My harness doesn't support parallel sub-agents."

- The fix skill falls back to sequential processing automatically. See [docs/harness-compatibility.md](./harness-compatibility.md) for capability matrix.

### "I don't want the audit to check category X."

- At the "Confirm scope" step, tell the agent to skip it — it goes into `categories_skipped` with your reason.

---

## 8. Next Steps

- Review individual SKILL.md files to understand each workflow in depth.
- Read the [harness compatibility matrix](./harness-compatibility.md) for your specific harness's feature support.
- Open an issue on GitHub with bug reports, new harness additions to the matrix, or checklist gaps you've found.
