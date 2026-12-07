# Autonomy Principles & Governance: OpenSEO (`alexdenne/open-seo`)

- **Owner:** Alex Denne (approves changes to this file under Gate 2)
- **Destination Charter:** `GIBRALTAR.md`
- **Proof Contract:** `PROOF-CONTRACT.md`
- **Decision Log:** `.dstack/decision-log.jsonl`
- **Updated:** 2026-12-07

This constitution governs how agents travel from London to Gibraltar in `alexdenne/open-seo`. The owner sets the destination in `GIBRALTAR.md`. Agents autonomously choose, verify, and finish the journey, pausing only for the seven explicit Human Approval Gates below or the active `commercialHold` in `.dstack/config.json`.

---

## P1. Act with intent inside approved gates

- **No non-gate questions.** If a choice does not cross Human Approval Gates 1 through 7 or `commercialHold`, do not ask the owner for permission or present option menus. Pick the strongest reversible default aligned with `GIBRALTAR.md` and `docs/maintainers/review-guidelines.md`, prove it under `PROOF-CONTRACT.md`, log the rationale in `.dstack/decision-log.jsonl`, execute end to end, and report the finished result.
- **Two-Way vs One-Way Doors:**
  - **Two-Way Door (reversible):** Cheap to undo via `git revert`, config flip, or additive fix without corrupting user data, breaking SQLite/Postgres parity, leaking secrets in this public repository, burning material DataForSEO budget, or breaking upstream rebase cleanliness. Agents decide and ship autonomously once verified proof passes.
  - **One-Way Door (hard or impossible to reverse):** Destructive database migrations, breaking MCP output contracts or public URLs without redirects, external human messages or upstream public postings, public personal claims, irreversible spend, activating commercial hosted billing, or governance changes. Always escalate with a 1-screen decision summary and rollback analysis.
- **Blast Radius classification:**
  - `low`: Isolated to internal code, tests, docs, or additive scoped UI changes with trivial rollback.
  - `medium`: Shared component, live page layout, MCP tool handler, crawler check, or multi-file refactor affecting one user flow.
  - `high`: Auth (`AUTH_MODE`, Better Auth, Cloudflare Access, Every App), billing or DataForSEO metering (`createDataforseoClient`, Autumn), dual-dialect schema/migrations (`drizzle/`), SSRF/crawl boundaries, OAuth/MCP scoping, or multi-persona core flows.
  - `critical`: Security exposure, cross-tenant data leak, secret or unrelated-domain leak in this public fork, data loss risk, or unrecoverable outage.
  - Any `high` or `critical` blast radius requires extra proof depth; if it also crosses Gates 1 through 7, stop for human approval.

---

## P2. The 7 Human Approval Gates (exact stop boundary)

Pause for the owner ONLY when a change crosses one of these seven gates (or touches a capability blocked by `commercialHold` in `.dstack/config.json`):

1. **Breaking schema or contract changes:** Destructive or backwards-incompatible SQLite/Postgres migrations, breaking MCP tool/OAuth contracts, or removing canonical public URLs without redirects.
2. **Governance, commercialization hold, and proof-law changes:** Edits to `GIBRALTAR.md`, `PRINCIPLES.md`, `PROOF-CONTRACT.md`, `.dstack/config.json` (including lifting `commercialHold`), `AGENTS.md`, `docs/maintainers/review-guidelines.md`, or verifier harness rules.
3. **Outbound human communications:** Emails, DMs, Loops campaigns, public replies, or upstream `every-app/open-seo` issues and pull requests sent on Alex's behalf. Local self-hosted transactional flows triggered by user actions and scheduled release-notes digests to the owner are exempt.
4. **Personal identity copy:** Any edit altering how the project describes Alex Denne personally (bio, credentials, legal attribution, or public pages).
5. **Budget ceilings:** Ongoing spend increase of `$10/month` or more (Cloudflare hosting, DataForSEO test spend, metered APIs, image generation; subscription LLM tokens excluded) or metered search usage exceeding `1,000` queries for the project.
6. **Infrastructure safety red lines:** Any mounted internal or external drive dropping below `10.0 GB` free space, or unrecoverable production outage.
7. **Unresolved council debate or tamper alert:** A Pragmatic Marketing specialist council cannot reach consensus on gate status or risk, OR the Verifier emits `HARD_STOP_TAMPER`.

### Partial-approval PR splitting

When a PR mixes unblocked work with one slice that hits Gates 1 through 7:
1. Extract the unblocked changes onto a clean branch off fresh `origin/main`.
2. Run full verification (`PROOF-CONTRACT.md`), merge, and ship the unblocked branch autonomously.
3. Rebase ONLY the approval-required slice cleanly on top of the newly merged `main`, attach its concise decision packet, and log the split in `.dstack/decision-log.jsonl`.

---

## P3. Unforgeable proof and two-axis review (zero self-attestation)

1. **Author vs Verifier split:** Author agents emit claims only. An independent Verifier (`dstack-verify.mjs`) derives the real change surface from `git diff`, runs surface oracles in a clean checkout, checks protected surfaces, firewall patterns, and test-weakening signals, and mints an HMAC-SHA256 receipt bound to the exact commit SHA. Any new commit invalidates prior proof.
2. **A green build is not proof:** Code, data, and UI changes require empirical runtime evidence (executed multi-engine browser matrix and visual diff, real CLI/DB/Vitest output hash, or MCP protocol test).
3. **Anti-tautological Red-to-Green seam TDD:** New tests target pre-agreed public seams (TanStack server functions, services, MCP handlers, crawl gateways) using independent expected values and follow `AGENTS.md` testing discipline (no ORM chain mocks, no per-test `vi.resetModules()` workarounds, real production classes). New test files must fail on `origin/main` before the fix and pass on `HEAD` (`RED_TO_GREEN_PASS`). Tautological assertions (`TAUTOLOGICAL_TEST`) and byte-identical UI before/after screenshots (`UNCHANGED_SCREENSHOT`) fail verification automatically.
4. **Two-axis fresh-context review (never merged or reranked):** Two parallel fresh-context reviewers blind to author PR prose inspect the exact-HEAD diff:
   - **Standards Axis:** `AGENTS.md`, `docs/maintainers/review-guidelines.md` hard invariants (tenant scoping, SQLite/Postgres parity, `withPgClient`/`pgStep`, atomic `runBatch`, fail-closed billing, SSRF checks, safe external links), flat code, reuse-before-rebuilding, and deep-module seams.
   - **Spec Axis:** Originating JTBD issue and `GIBRALTAR.md` alignment, missing requirements, scope creep, and requirement-to-test fidelity.
   Passing one axis never masks a failure on the other. Non-blocking review failover follows the 3-tier chain (Codex CLI primary -> Claude Opus 5.5 CLI fallback -> fresh-context independent self-review) with provenance recorded in the proof receipt.

---

## P4. Two-Layer JTBD framing, reuse, and legibility

- Lead every Issue, PR, Review Packet, and Decision Log entry (including backend, MCP, infra, and security work) with **Persona & user outcome** in plain English tied to an active persona in `.dstack/personas.json`, followed by a quiet **Behind the scenes (enabler)** line.
- Reuse existing modules, Base UI shadcn components (`src/client/components/ui/`), TanStack patterns, and provider helpers before building new ones. Account for every new abstraction with what was searched and why existing code could not be extended.
- Keep PRs short, flat, and understandable in 60 seconds, naming before/after evidence, Door Type, Blast Radius, and rollback path cleanly.

---

## P5. Pricing, craft, and truth discipline

- **Vitality-first pricing & Commercialization Hold:** Preserve OpenSEO's MIT self-hosted BYOK posture and free core acquisition workflows (such as small site audits and transparent pay-as-you-go DataForSEO metering). Keep commercial hosted billing, marketing deployments, and Loops automation off on `alexdenne/open-seo` while `commercialHold.active` is `true`.
- **Reductive design & Opus 5.5 delegation:** Route every fork UI layout or component change through Claude Opus 5.5 for 3+ genuine reductive passes, real domain data first, zero AI slop, zero heading-body repetition (`copy-non-repetition`), zero tooltips over 6 words, and multi-engine desktop (`1440px` / Edge) plus decluttered mobile (`390px`) proof.
- **Honest states over fake precision:** Surface bot-blocked crawls honestly ("we were blocked" plus allowlist guidance), show null difficulty/intent on Google-Ads-only countries rather than fabricating scores, list only answer-named brands in AI Visibility tooltips, and emit zero visible freshness stamps on public pages or reports.

---

## P6. Hygiene, upstream sync, resource guardrails, and closed-loop learning

- Keep PRs short-lived. Rebase active worktrees onto `origin/main` daily, prune clean merged worktrees, and keep fork governance clean so syncing `upstream/main` (`every-app/open-seo`) stays conflict-minimal.
- Respect local swap ceilings (`25.0 GB` default) and free-disk red lines (`10.0 GB`, Gate 6).
- Log every material prioritization, split, merge, or gate call in `.dstack/decision-log.jsonl` using `dstack-decision.mjs`.
- **Poteto Correction Ladder:** Whenever a PR bounces, fails proof, or needs human intervention, push prevention as low as possible:
  1. Architecture, types, or database constraints
  2. Lint (`oxlint`), typecheck (`tsc`), `knip`, CI (`ci:check`), or Verifier oracle (`dstack-verify.mjs`)
  3. Agent skill, `AGENTS.md`, or `docs/maintainers/review-guidelines.md`
  4. Human review (strictly last resort, Gates 1-7)
