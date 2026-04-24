# tech-debt-skill

A harness-agnostic skill pack for AI coding agents that audits a codebase for technical debt across ten categories, then either writes tickets or dispatches parallel fixes — all with human-in-the-loop on anything that matters.

Works in Claude Code, Cursor, Cline, Aider, Codex, Continue.dev, Roo Code, and (probably) wherever else a skill/rule system loads markdown files.

---

## What it does

```
  ┌────────────────────────┐
  │ using-tech-debt-skills │  ← meta-skill: routes you to the right workflow
  └───────────┬────────────┘
              │
     ┌────────▼─────────┐
     │  tech-debt-audit │   ← sweeps 10 categories, produces findings.md
     └────────┬─────────┘
              │
    ┌─────────┴──────────┐
    ▼                    ▼
┌─────────────────┐  ┌────────────────┐
│tech-debt-tickets│  │ tech-debt-fix  │
└─────────────────┘  └────────────────┘
       │                      │
       │                      ▼
       │              One branch per group
       │              Never auto-merges
       │              Tier A/B/C by risk
       ▼
Ticket markdown — paste into Jira,
GitHub, GitLab, Linear — or use your
own template at ./ticket-template.md
```

## The ten audit categories

1. **Dependencies** — outdated, EOL, CVE-affected, unused packages
2. **Documentation** — missing README, module docs, ADRs, stale comments
3. **Bugs & logic** — null-handling, off-by-one, swallowed errors, race conditions
4. **Performance** — N+1, sync I/O on hot paths, memory leaks, unbounded loops
5. **Security** — committed secrets, injection, auth gaps, misconfiguration
6. **Test coverage** — critical paths untested, missing edge cases, brittle tests
7. **Dead code** — unused exports, unreachable branches, orphaned modules
8. **Accessibility** — WCAG violations (UI projects only)
9. **TODO / FIXME** — stale / uncontextualized / high-risk inline markers
10. **Licensing** — missing LICENSE, incompatible deps, attribution gaps

Each category has its own checklist in [references/](./references/). The audit loads them on demand based on project-type detection — accessibility doesn't run if there's no UI, .NET dependency checks don't run on a pure Node repo.

---

## Quickstart

### Claude Code (native plugin install)

In any Claude Code session:

```
/plugin marketplace add jjw013/tech-debt-skill
/plugin install tech-debt-skill@jjw013-tech-debt
```

That's it. Skills and agents register automatically; no paths to configure.

### Other harnesses (Cursor, Cline, Aider, Codex, Continue, Roo)

Clone the pack to a location your harness can discover as skill/rule content:

```bash
# Per-project
git clone https://github.com/jjw013/tech-debt-skill.git /path/to/project/.tech-debt-skill

# Global
git clone https://github.com/jjw013/tech-debt-skill.git ~/.tech-debt-skill
```

Then point your harness's skill/rule system at the installed directory. See [docs/getting-started.md](./docs/getting-started.md) for per-harness paths and [docs/harness-compatibility.md](./docs/harness-compatibility.md) for which capabilities work where.

### First run

In any agent session:

> "Run a tech debt audit on this repo."

You'll get a structured `findings.md` at the project root, a summary of what was found, and a fork: tickets or fix.

---

## Design Principles

- **Harness-agnostic.** Skill bodies describe capabilities (*spawn a sub-agent*, *create a branch*), not tool names. Works in any harness that can read files, search, and write — see [docs/harness-compatibility.md](./docs/harness-compatibility.md) for the matrix.

- **Separable.** Audit, tickets, and fix are three skills. Use one, two, or all three. The `findings.md` artifact is the contract between them.

- **Human-in-the-loop by default.** Nothing auto-merges. No secrets land in tickets. Credential rotations are always human-led. The fix skill classifies findings into tiers A/B/C so autonomy scales to risk.

- **Evidence over speculation.** Every finding cites a file, a line, or a concrete observation. No "this code seems messy" findings. The `debt-evaluator` persona enforces this; read it at [agents/debt-evaluator/SKILL.md](./agents/debt-evaluator/SKILL.md).

- **Customizable tickets.** Drop a `ticket-template.md` at your project root; the skill uses it wholesale. See [templates/ticket-template.example.md](./templates/ticket-template.example.md) for placeholder reference and four sample formats (Jira, GitHub, Linear, wiki).

---

## Pack Layout

```
tech-debt-skill/
├── README.md                        this file
├── LICENSE                          MIT
├── skills/
│   ├── using-tech-debt-skills/      meta-skill router
│   ├── tech-debt-audit/             workflow: audit → findings.md
│   ├── tech-debt-tickets/           workflow: findings.md → tickets
│   └── tech-debt-fix/               workflow: findings.md → PRs
├── agents/
│   ├── debt-evaluator/              persona for audit
│   ├── technical-writer/            persona for tickets
│   └── senior-engineer/             persona for fix
├── references/
│   ├── dependencies-checklist.md
│   ├── documentation-checklist.md
│   ├── bugs-and-logic-checklist.md
│   ├── performance-checklist.md
│   ├── security-checklist.md
│   ├── test-coverage-checklist.md
│   ├── dead-code-checklist.md
│   ├── accessibility-checklist.md
│   ├── todo-fixme-checklist.md
│   └── licensing-checklist.md
├── templates/
│   ├── findings.schema.md           contract between skills
│   ├── ticket.template.md           default ticket format
│   └── ticket-template.example.md   placeholder reference + 4 sample formats
└── docs/
    ├── getting-started.md
    └── harness-compatibility.md
```

---

## Skills

| Skill | Purpose | Persona |
|---|---|---|
| `using-tech-debt-skills` | Routes user to the right workflow | — |
| `tech-debt-audit` | Produces `findings.md` from codebase inspection | `debt-evaluator` |
| `tech-debt-tickets` | Converts `findings.md` into ticket markdown | `technical-writer` |
| `tech-debt-fix` | Applies fixes on branches from `findings.md` | `senior-engineer` |

Each skill file follows a consistent structure: Overview, When to Use, Persona Adopted, Process, Rationalizations, Red Flags, Verification.

---

## Guardrails the fix skill will not bend

- Never merges a PR.
- Never force-pushes.
- Never works on `main` / `master` / `trunk`.
- Never modifies files outside the repo root.
- Never auto-patches files under `auth/`, `crypto/`, `payments/`, `migrations/`, or similarly sensitive paths.
- Never performs major-version dependency bumps autonomously.
- Never deletes code without existing test coverage (or explicit per-finding approval).
- Never handles critical-severity findings without human confirmation.

These are hardcoded in [skills/tech-debt-fix/SKILL.md](./skills/tech-debt-fix/SKILL.md). The user can request additional restrictions but cannot opt out of these.

---

## Compatibility

See [docs/harness-compatibility.md](./docs/harness-compatibility.md) for the per-harness capability matrix. Short version:

- **Claude Code**: full support including parallel sub-agents.
- **Cursor / Cline / Continue / Roo**: full except parallel sub-agents — the fix skill falls back to sequential.
- **Aider**: full except sub-agents. Opens PRs via `gh` CLI.
- **Codex / ChatGPT agents**: varies by integration.

If your harness isn't listed, the matrix is community-maintained — PRs welcome.

---

## Contributing

Contributions welcome:

- **Harness support rows** — if you used the pack in a harness not in the matrix, open a PR adding a row and per-harness notes.
- **Checklist improvements** — new concerns, better subsection structure, ecosystem-specific additions.
- **Ticket template examples** — if you've built a template for a specific tracker/tool, add it to `templates/ticket-template.example.md` or as a new example file.
- **Bug reports** — especially schema-validation edge cases, or findings the audit misses on a known class of debt.

Design philosophy the pack holds to — please keep PRs aligned:
- Harness-agnostic (no tool names in skill bodies).
- Evidence over speculation.
- Human-in-the-loop by default.

---

## License

MIT — see [LICENSE](./LICENSE).
