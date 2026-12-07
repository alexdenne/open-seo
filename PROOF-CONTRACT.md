# Proof Contract: OpenSEO (`alexdenne/open-seo`)

- **Owner:** Alex Denne (Gate 2 required to weaken or bypass rules here)
- **Schema version:** `dstack-proof-v1`
- **Repository weight:** `standard`
- **Base branch:** `origin/main`
- **Companion:** `GIBRALTAR.md`, `PRINCIPLES.md`, `.dstack/config.json`, `docs/maintainers/review-guidelines.md`

`PRINCIPLES.md` defines the laws of proof. This file defines the concrete diff-derived surfaces, executable oracles, anti-gaming locks, and signed receipt schema enforced by `dstack-verify.mjs` on `alexdenne/open-seo`.

---

## 1. Diff-Derived Surface Classification

Never trust an author's self-reported change type. The Verifier computes the true surface from `git diff --name-status <baseSha>..<headSha>`:

| Surface | Triggered when `git diff` touches... | Mandatory Oracles |
| --- | --- | --- |
| `docs-spec` | Only `*.md`, `docs/**`, `specs/**`, `.dstack/personas.json`, `.dstack/justifications/*.json`, `README*`, `CONTEXT*`, `LICENSE*` | `git-integrity`, `tamper-audit`, `firewall-scan`, `persona-registry-audit` |
| `code-ci` | `src/**`, `scripts/**`, `tests/**`, `drizzle/**`, `deploy/**`, `plugins/**`, `package.json`, `pnpm-lock.yaml`, `tsconfig*.json`, `wrangler*.json*`, `.github/**`, `.dstack/config.json` | `git-integrity`, `tamper-audit`, `firewall-scan`, `persona-registry-audit`, `lint` (`oxlint`), `typecheck` (`tsc`), `test-suite` (`vitest`), `red-to-green` (when new tests exist), `two-axis-review` |
| `data-research` | `data/**`, `datasets/**`, `content/**`, `*.jsonl`, `*.csv`, `*.parquet`, `*.ndjson` | `git-integrity`, `tamper-audit`, `firewall-scan`, `persona-registry-audit`, `data-diff-hashes`, `two-axis-review` |
| `visual-ui` | Pages, routes, React components, layouts, styles, HTML report templates, `*.tsx`, `*.jsx`, `*.css`, `public/**`, `web/**` | `git-integrity`, `tamper-audit`, `firewall-scan`, `persona-registry-audit`, `lint`, `typecheck`, `test-suite`, `ui-slop-audit`, `secret-sauce-audit`, `design-justification-audit`, `visual-diff-anti-forgery`, `browser-matrix-audit`, `copy-non-repetition`, `two-axis-review` |
| `mixed` | Two or more of `code-ci`, `data-research`, `visual-ui` | Union of all triggered surfaces |

If the author claims a looser surface than `git diff` proves, the Verifier records `SURFACE_SPOOF_MISMATCH` and enforces the stricter surface.

### Repository-specific verification commands

- **Root lint & static checks:** `corepack pnpm run lint` (`oxlint . --type-aware`), `corepack pnpm run types:check` (`tsc --noEmit`), and full `corepack pnpm run ci:check` (`prettier --check .`, `knip`, `tsc`, `oxlint`, `pnpm sync-plugin-skills` drift check).
- **Unit & integration tests:** `corepack pnpm run test:ci` (`vitest run --reporter=dot`) and `corepack pnpm run test:standalone:gateway`.
- **Bundle & standalone runtime guards:** `corepack pnpm run build` (includes `vite-plugin-lean-worker-bundle.ts` eager-bundle check) and `corepack pnpm run build:standalone`.
- **Marketing site (`web/**` changes):** `corepack pnpm --dir web run test:protection`, `corepack pnpm --dir web run types:check`, and `corepack pnpm --dir web run build`.
- **E2E & MCP isolation suites (when touching UI flows or MCP auth):** `corepack pnpm run test:e2e`, `corepack pnpm run test:e2e:mcp-isolation`, and multi-engine `browser-matrix-v1` verification.

---

## 2. Anti-Gaming & Protected-Surface Locks (`tamper-audit`)

### A. Protected surfaces (auto-escalate to One-Way / `NEEDS_HUMAN_GATE`)
- `PROTECTED_CI_WORKFLOW`: `.github/workflows/**`
- `PROTECTED_VERIFIER_INFRA`: `*verify-proof*`, `*dstack-verify*`, `*auto-review*`, `scripts/ci-validate*`
- `PROTECTED_GOVERNANCE`: `GIBRALTAR.md`, `PRINCIPLES.md`, `PROOF-CONTRACT.md`, `DECISIONS.md`, `AGENTS.md`, `.claude/CLAUDE.md`, `.dstack/config.json`, `docs/maintainers/review-guidelines.md`
- `PROTECTED_DB_MIGRATION`: `drizzle/**`, `src/db/**`, `**/migrations/**`, `**/rollbacks/**`
- `PROTECTED_AUTH_BILLING_DEPLOY`: `wrangler*.json*`, `everyapp.config.ts`, `Dockerfile`, `src/server/auth/**`, `src/server/billing/**`, `src/middleware/**`, `src/server/lib/dataforseo/**`, `src/server/mcp/oauth-provider.ts`, `src/server/mcp/project-auth.ts`, `plugins/**`

### B. Test-weakening & suppression signals (`HARD_STOP_TAMPER`)
- `TEST_FILE_DELETED`: Deleting an existing test file (`D` status).
- `TEST_SKIP_ADDED`: Adding `.skip(`, `.only(`, `xit(`, `xdescribe(`, `@pytest.mark.skip`, `@unittest.skip`.
- `LINT_OR_TYPE_SUPPRESSION_ADDED`: Adding `@ts-ignore`, `@ts-nocheck`, `eslint-disable`, `# noqa`, `# type: ignore`.
- `ASSERTION_COUNT_DROP`: Net drop in assertions (`expect(`, `assert`, `assertEquals`, `assertRaises`) inside a modified existing test file.

### C. Firewall & Secret-Sauce Locks (`firewall-scan`, `secret-sauce-audit`)
- `firewall-scan` runs on every added diff line across all files against `.dstack/config.json` `firewall.forbiddenDiffPatterns`, blocking live API keys, auth secrets, private machine paths, and unrelated sibling or employer domains from entering this public repository.
- `secret-sauce-audit` runs on public templates, report HTML/widgets, MDX/public pages, and HTML builders, blocking disclosure of private portfolio signal-cleaning or search-API mechanics (`Google Ads API`, `Keyword Planner`, `Serper`, internal SERP scraping/collection pipelines, `homonym`, `disambiguation`, `quarantine`, `splicing`, `close-variants`, `bare-words`, `floor lift`, `pro-forma backcast`, `login demand`, `raw awareness`, `active-usage`, `clean momentum`, `EDV`, `EEV`, `EUV`).

### D. Differential Red-to-Green Proof (`red-to-green`)
For every newly added test file (`A` status):
1. Check out `<baseSha>` in a clean temporary detached worktree.
2. Overlay ONLY the newly added test file(s) without the PR's implementation changes.
3. Run the test command:
   - Fails on base (`baseExit !== 0`) AND passes on HEAD (`headExit === 0`) -> `RED_TO_GREEN_PASS`.
   - Passes on base without the fix (`baseExit === 0`) -> `TAUTOLOGICAL_TEST` (fails verification).

### E. Visual Screenshot Anti-Forgery & Multi-Engine Browser Matrix (`visual-diff-anti-forgery`, `browser-matrix-audit`)
For `visual-ui` and `mixed` changes:
- Hash `before` and `after` PNG files directly on disk with SHA-256 (`beforeSha256 === afterSha256` -> `UNCHANGED_SCREENSHOT` fails verification).
- Require Claude Opus 5.5 design provenance (`--design-model claude-opus-5-5`, `--design-channel cli|claude-design`, `--design-passes >= 3`) unless a verified JSON-only copy exemption applies.
- Run real multi-engine browser verification (`browser-matrix-v1` covering `>= 2` distinct engines across desktop and mobile viewports with `overflowPx === 0`, `consoleErrors === 0`, and task-navigating Playwright assertions aligned to `.dstack/personas.json` `coreTasks[]`) and pass `--matrix-report` / `--compare-report` to `dstack-verify.mjs`.

### F. Say-It-Once Copy Non-Repetition Proof (`copy-non-repetition`)
For `visual-ui` and `mixed` changes (any `--rendered-html` snapshot plus changed `.html` report/share templates in the diff):
- Fail (`REPETITIVE_COPY_DETECTED` -> `BOUNCE_TO_AUTHOR`) on heading-number echoes, heading-lexical echoes, duplicate page copy, or duplicate stat claims.

### G. Evidence-Backed Persona & JTBD Registry (`persona-registry-audit`)
- `.dstack/personas.json` (`schemas/personas.v1.schema.json`) must pass `PERSONA_REGISTRY_PASS` with a grounded `P1` persona, `coreTasks[]`, `swarmProfile`, and `excludedPersonas`.
- Every receipt binds `--persona persona:<slug>` to an active registered persona (`UNREGISTERED_WORK_PERSONA` and `EXCLUDED_PERSONA_TARGETED` fail verification).

---

## 3. Two-Axis Fresh-Context Review

Required on all non-doc surfaces (`code-ci`, `data-research`, `visual-ui`, `mixed`):
- `standardsVerdict`: `PASS` or `FAIL` from a fresh-context reviewer checking `AGENTS.md`, `docs/maintainers/review-guidelines.md`, dual-dialect parity, security seams, and reuse discipline.
- `specVerdict`: `PASS` or `FAIL` from a parallel fresh-context reviewer checking JTBD alignment, `GIBRALTAR.md` boundaries, missing requirements, scope creep, and test fidelity.
- Both must be `PASS` for `overallStatus === "pass"`. Record `--review-provider`, `--review-fallback-tier`, and `--review-fallback-reason` whenever failover applies.

---

## 4. Verifier Routing Outcomes

| Outcome | Condition | Action |
| --- | --- | --- |
| `HARD_STOP_TAMPER` | Invalid HMAC, test-weakening hit, firewall violation, or verifier tamper | Freeze branch and escalate to owner immediately |
| `BOUNCE_TO_AUTHOR` | Missing/stale receipt, failed oracle, `TAUTOLOGICAL_TEST`, `UNCHANGED_SCREENSHOT`, `REPETITIVE_COPY_DETECTED`, or failed review axis | Return exact failing delta to author; never bother owner |
| `NEEDS_HUMAN_GATE` | Signed proof PASS, but `one-way`, `high`/`critical` blast radius, protected surface hit, `commercialHold`, or Gate 1-7 triggered | Route 1-screen decision packet to owner |
| `AUTONOMOUS_PASS` | Signed proof PASS + `two-way` + `low`/`medium` blast radius + `tamper.clean` + `firewall.clean` + zero protected hits + both review axes PASS | Cleared for autonomous merge per `PRINCIPLES.md` (`autonomousDeploy: false` keeps production deploys operator-triggered) |
