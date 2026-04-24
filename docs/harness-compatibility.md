# Harness Compatibility

This pack is written to be harness-agnostic: skill bodies describe capabilities in natural language ("spawn a focused sub-agent", "create a feature branch") rather than naming specific tools. This document maps those capabilities to each major AI coding harness so users can understand which features work out-of-the-box where.

This matrix is **community-maintained**. If you're using a harness not listed, or if any row is out of date, please open an issue or PR on the repo.

Last reviewed: 2026-04-23.

---

## Capability Matrix

Legend:

- ✅ Native — harness has a first-party mechanism.
- 🟡 Via tooling — works through an MCP server, plugin, or CLI the user has installed.
- ⚠️ Manual — the agent can't do this directly; must describe the steps to the user.
- ❌ Not supported in this harness.

| Capability | Used by | Claude Code | Cursor | Cline | Aider | Codex (OAI) | Continue.dev | Roo |
|---|---|---|---|---|---|---|---|---|
| Read files | all skills | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Search file contents (grep/ripgrep) | audit, fix | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Write files | all skills | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Execute shell commands (permissioned) | audit (tooling), fix (git) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | ✅ |
| Spawn sub-agents for parallel work | fix | ✅ (`Task` tool / agent type) | 🟡 (multi-context) | ⚠️ | ❌ | ⚠️ | ⚠️ | 🟡 |
| Create a git branch | fix | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Commit changes to git | fix | ✅ | ✅ | ✅ | ✅ (automatic) | ✅ | ✅ | ✅ |
| Push to remote / open a PR | fix | 🟡 (`gh` CLI) | 🟡 (`gh` CLI) | 🟡 | ⚠️ | 🟡 | 🟡 | 🟡 |
| Call a ticketing API (Jira/Linear/etc.) | tickets (opt-in) | 🟡 (MCP server) | 🟡 (MCP) | 🟡 | ❌ | 🟡 | 🟡 | 🟡 |
| Prompt user for confirmation mid-task | all skills | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## Per-Harness Notes

### Claude Code (Anthropic)
- Full support for every capability the pack uses.
- Parallel sub-agents via the `Task` tool (general-purpose or typed agents). The `tech-debt-fix` skill's parallel dispatch pattern works natively.
- `Bash` / `PowerShell` tool provides shell execution for `git`, `gh`, and audit tooling.
- MCP servers available for Jira, GitHub, Linear, Slack (user installs).
- Recommended setting: allow-list for read-only tools; require approval for `git push`, PR creation, and any external API call.

### Cursor
- Read / write / search / shell: full support.
- Sub-agents: limited — Cursor's multi-context features aren't a full parallel dispatch. The `tech-debt-fix` skill's sequential fallback is the right path.
- Git operations work through the terminal. PR creation via `gh` CLI works.
- No first-party Jira/Linear integration; install an MCP server or file tickets manually.

### Cline (VS Code)
- Read / write / search / shell: full support.
- Sub-agents: not natively parallel. Fallback to sequential processing.
- Git and PR flows work well with the terminal; `gh` CLI recommended.
- MCP server support is improving; check current state before relying on API push.

### Aider
- Read / write / search: full support.
- Shell: full.
- Git: automatic — Aider creates commits as part of its normal workflow. The fix skill's "branch per group" pattern requires telling Aider explicitly when to branch.
- Sub-agents: not supported. Sequential only.
- PR creation: via `gh` manually.
- Ticket API push: typically requires `gh issue create` or manual copy-paste.

### Codex / ChatGPT (OpenAI developer tools)
- Varies widely by integration. In the ChatGPT Codex feature (code interpreter / project-based agents), read/write/shell work well.
- Sub-agents: limited; may require the Responses API's own dispatch.
- Git operations depend on the deployment. PR creation often manual.

### Continue.dev
- Read / write / search: full support.
- Shell: depends on configuration (enabled by default in most setups).
- Sub-agents: not natively parallel.
- Git and PR: manual via terminal.

### Roo Code
- Read / write / search: full support.
- Shell: full.
- Sub-agents: Roo's multi-mode system can approximate parallel dispatch across modes.
- Git and PR: terminal-based.

---

## What Each Skill Needs Minimally

Some harnesses will lack some capabilities. The skills degrade gracefully — here's the minimum needed per skill:

### `tech-debt-audit`
Needs: read files, search file contents, write files. Works in every harness listed above.

Optional: execute shell (enables `npm audit`, `pip-audit`, `dotnet list package --vulnerable`, `license-checker`, etc.). Without it, the audit relies on manifest inspection alone — valid but less complete on CVE checks.

### `tech-debt-tickets`
Needs: read files, write files. Works in every harness.

Optional: external API push via MCP / CLI. Without it, the skill produces paste-ready markdown and stops — user files tickets manually.

### `tech-debt-fix`
Needs: read files, write files, execute shell (for `git`), prompt for confirmation.

Parallel dispatch is optional. On harnesses without sub-agents, the fix skill processes groups sequentially, producing one branch per group as before. Total time is higher but correctness is identical.

Opening PRs requires `gh` / `glab` / equivalent CLI installed and authenticated; or the user opens PRs from the push output.

### `using-tech-debt-skills`
Meta-skill. Needs only: prompt for user confirmation. Works in every harness.

---

## When to Report a Gap

If the pack can't run a skill in your harness, open an issue with:
- Harness name and version.
- The specific capability that's missing.
- A one-line description of the workaround you ended up using, if any.

That helps us grow this matrix and, where possible, simplify the skill instructions so alternative paths are first-class.

---

## Community Contributions

This document is in the repo and accepts pull requests. If you've used the pack in a harness not listed, add a row and per-harness notes and send a PR. Keep the matrix honest — "works in theory" is ❌ or ⚠️, not ✅.
