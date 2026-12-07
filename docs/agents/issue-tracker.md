# Issue Tracker Workflow (`alexdenne/open-seo`)

- **Tracker:** GitHub Issues via `gh` CLI (note: GitHub disables Issues by default on forks, so `alexdenne/open-seo` currently has Issues disabled; enable fork-local Issues with `gh repo edit alexdenne/open-seo --enable-issues` if desired, or track fork tasks via Draft PRs and file upstream defects against `every-app/open-seo` only with Gate 3 approval)
- **Repository:** `alexdenne/open-seo` (MIT fork of `every-app/open-seo`)
- **Default branch:** `main` (`delete_branch_on_merge: true` enabled)

## Framing & Required Labels

Every fork issue and pull request follows **Two-Layer JTBD framing** (`PRINCIPLES.md` P4):
1. **Persona & user outcome:** Plain-English outcome from an active persona in `.dstack/personas.json`.
2. **Behind the scenes (enabler):** Concise technical, schema, MCP, or workflow mechanism.

Apply labels consistently so release digests and persona-neglect audits stay accurate across all three active personas:

| Dimension | Required Labels |
| --- | --- |
| Persona (`.dstack/personas.json`) | `persona:self-host-operator`, `persona:ai-agent-builder`, `persona:seo-consultant-team` |
| Door Type | `door:two-way` (autonomous merge behind `PROOF-CONTRACT.md`) or `door:one-way` (Human Gate required) |
| Work Type | `type:epic`, `type:story`, `type:spec`, `type:standards`, `design`, `bug` |
| Queue / Readiness | `ready-for-agent`, `needs-definition`, `needs-breakdown`, `needs-decision`, `standalone`, `upstream-candidate` |

## Branch, Worktree & Upstream Sync Lifecycle

- **One task, one branch, one worktree:** Branch `<area>/<slug>` off fresh `origin/main` inside an isolated worktree without dirtying the shared checkout.
- **Automated merge cleanup:** GitHub `delete_branch_on_merge` removes newly merged remote branches automatically.
- **Weekly remote branch audit:** Run `node ~/.gemini/config/plugins/dstack/scripts/dstack-branch-audit.mjs --repo alexdenne/open-seo` (dry run first, then `--apply` to archive-before-delete stale merged/closed branches into `refs/archive/branches/`).
- **Upstream sync discipline:** Keep fork governance isolated to `.dstack/`, root charter files, `docs/agents/issue-tracker.md`, and the `## dstack` pointer in `AGENTS.md` so syncing `upstream/main` (`every-app/open-seo`) stays clean and predictable.
- **Daily worktree rebase & local hygiene:** Rebase open worktrees onto `origin/main` daily and prune clean merged worktrees to keep disk free `>= 10.0 GB` (Gate 6) and swap `< 25.0 GB`. Repository weight is `standard`.
