# Gibraltar Charter: OpenSEO (`alexdenne/open-seo`)

- **Owner:** Alex Denne
- **Status:** Draft (awaiting owner `"Yes, that is Gibraltar."` sign-off)
- **Commercialization & Hosted SaaS Posture:** HOLD (Pre-All-Clear; private self-hosted BYOK SEO workspace and upstream-clean MIT fork only; live multi-tenant SaaS launch, Autumn/Stripe billing activation, public marketing deploys, and automated Loops marketing emails stay OFF until Alex explicitly lifts `commercialHold` at Gate 2)
- **Upstream Relationship:** Public MIT-licensed fork of `every-app/open-seo` (currently synced to `v0.1.24`, commit `0c04886f`)
- **Last reviewed:** 2026-12-07
- **Governance companion:** `PRINCIPLES.md`, `PROOF-CONTRACT.md`, `CONTEXT.md`, `AGENTS.md`, `docs/maintainers/review-guidelines.md`

This file defines **Gibraltar**: the concrete, falsifiable endstate `alexdenne/open-seo` exists to reach. The owner sets this destination. Agents choose and execute the journey from London to Gibraltar, escalating only when a decision crosses Human Approval Gates 1 through 7 in `PRINCIPLES.md`, touches the Commercialization Hold, or threatens arrival.

---

## 1. The Day-After-Arrival Press Release (Working Backwards)

### Headline
Alex's OpenSEO Fork Runs as a Reliable, Self-Hosted Pay-as-You-Go SEO and AI Visibility Workspace Connected Directly to Coding Agents Over MCP

### Sub-headline
Self-hosting founders, AI coding agents, and small growth teams replace $129+/month SEO subscriptions with a clean, dual-dialect Cloudflare or Docker deployment backed by their own DataForSEO key, transparent per-call spend, and clean upstream syncs with `every-app/open-seo`.

### Opening paragraph
London, 2027. `alexdenne/open-seo` operates as a disciplined, zero-subscription self-hosted SEO and AI Visibility workspace built on the MIT-licensed OpenSEO codebase. Operators deploy cleanly on Cloudflare Workers (behind Cloudflare Access or Better Auth) or Docker standalone (`celld`, RustFS, SSRF-pinned `crawl-gateway`, and Nginx), pay DataForSEO directly with zero SaaS markup, connect Claude Code, Codex, and Cursor over scoped MCP credentials to run 12 canonical SEO skills, and produce sandboxed printable HTML reports while keeping fork customizations isolated and rebaseable against `upstream/main`.

### Problem solved
Independent operators and agent-driven teams face a poor choice between $129+/month bloated SEO suites and fragile one-off scripts:
- Primary product documentation (`README.md`, `docs/DATAFORSEO_API_KEY.md`, `docs/SELF_HOSTING_CLOUDFLARE.md`, `docs/SELF_HOSTING_DOCKER.md`) documents the core pay-as-you-go wedge: bring your own DataForSEO key on Cloudflare Workers or Docker standalone and pay only for actual queries, rank checks, and audits.
- Site audit PM research (`docs/maintainers/site-audit-pm-research.md`, 2026-06-09) documents how indie founders on Vercel, Cloudflare, and Netlify hit WAF bot-blocking false 403s on cloud crawlers, need honest "we were blocked" diagnosis with owner allowlist guidance, and need engine-portable SQL audit checks paired with agent-actionable MCP `how_to_fix` remediation payloads.
- Keyword routing and multi-user specs (`docs/maintainers/specs/0004-keyword-data-source-routing.md`, `0011-multi-user-organizations.md`, `0012-dynamic-reports.md`, `0014-public-share-links.md`, `0017-mcp-credential-scope.md`) document concrete operational needs: country-aware provider routing (DataForSEO Labs plus Keywords Data fallback for non-Labs countries and city-level local volume), opt-in clickstream refinement so default keyword spend stays half as expensive, organization-bound MCP credentials, and sandboxed HTML reports.
- *Fork-level operational hypothesis (validated through Alex's own self-hosted usage):* maintaining a `dstack`-governed fork with strict SQLite/Postgres parity, fail-closed metering, and upstream-clean branches lets Alex self-host safely, test workflow refinements locally, and contribute clean fixes back upstream without drift or accidental commercial exposure.

### How it works in plain English
1. An operator deploys OpenSEO to their own Cloudflare account (with Cloudflare Access or email/password auth) or runs the Docker standalone Compose stack with their own `DATAFORSEO_API_KEY` and optional Google Search Console, Google Analytics, and Google Maps credentials.
2. In the app, the operator creates a country-scoped project for a website, runs keyword research (with cost-doubling clickstream refinement kept opt-in), tracks organic and Google Maps rankings on a schedule, monitors 28-day AI visibility prompts filtered by branded and non-branded queries, and runs site audits that flag WAF blocks honestly instead of reporting phantom 404s.
3. From Claude Code, Codex, Cursor, or ChatGPT, the operator connects over MCP (OAuth 2.1 or scoped API key bound to one organization), checks estimated API costs before scheduled runs, executes live keyword, GSC, GA4, backlink, and audit tools, and saves self-contained HTML reports directly to the project.
4. Team members review reports in a locked-down sandboxed viewer (scripts, cookies, and storage blocked) and print or export clean findings.
5. **Commercial hosted layer (OFF until owner all-clear):** Multi-tenant public SaaS launch, live Autumn or Stripe billing, public `web/` marketing deployments, and automated Loops marketing emails remain parked behind `commercialHold` unless Alex explicitly lifts the hold at Gate 2.

### Customer quote (target reality)
> "I spun up OpenSEO on my own Cloudflare account with my DataForSEO key in ten minutes, connected Claude Code over MCP, checked our 28-day AI prompt visibility and GSC quick wins for pennies, and printed a clean audit report without paying another $129/month subscription." (Self-hosting founder running three web properties)

### Natural frequency & return loop (consideration)
OpenSEO combines **weekly scheduled monitoring** (organic rank tracking, Google Maps rank tracking, 28-day AI Visibility prompt runs, and scheduled site audit deltas) with **episodic project work** (keyword research bursts, competitor gap checks, backlink reviews, and technical audit sprints).

Genuine return triggers come from scheduled crawl and rank-delta changes inside the operator's own workspace or explicit agent queries over MCP. While `commercialHold` is active, zero automated outbound marketing emails, Loops drips, or manufactured engagement nudges run from this fork.

---

## 2. The Five Hardest FAQs

### External FAQs (operator, contributor, skeptic)
1. **Why run OpenSEO instead of Semrush, Ahrefs, or raw DataForSEO API scripts?**
   Semrush and Ahrefs charge $129+/month whether you run five queries or five thousand, while raw scripts leave you without persistent rank history, project scoping, GSC/GA4 joins, sandboxed HTML reports, or OAuth-secured MCP tools. OpenSEO gives operators pay-as-you-go DataForSEO economics inside a clean Cloudflare Workers or Docker app with 30+ instrumented MCP tools and 12 synced agent skills.
2. **What is the catch, price, or commercial posture of `alexdenne/open-seo`?**
   OpenSEO is MIT-licensed open-source software (copyright Ben Senescu / Every App). In self-hosted modes, there is zero SaaS markup: operators pay DataForSEO directly (DataForSEO requires a $50 minimum top-up after its $1 test credit). On `alexdenne/open-seo`, hosted multi-tenant SaaS billing (Autumn/Stripe), public marketing deployments, and Loops marketing automation remain explicitly OFF under `commercialHold` unless Alex grants a Gate 2 commercial all-clear.
3. **What happens when a site audit is blocked, an API call fails mid-parse, or a database migration diverges between SQLite and Postgres?**
   Crawlers classify 403/challenge responses honestly as blocked rather than logging phantom 404s, outbound URLs pass strict SSRF validation with manual redirects, hosted billing fails closed before paid calls and meters provider-reported spend through a single seam, and CI plus `PROOF-CONTRACT.md` enforce SQLite/Postgres schema parity, lean Worker startup bundles, and behavioral tests on every risky path.

### Internal FAQs (owner, engineer, red team)
4. **What is the single likeliest reason this fork fails to reach Gibraltar?**
   **Silent fork drift from `every-app/open-seo`, accidental credential or sibling-project leaks in a PUBLIC repository, or breaking SQLite/Postgres and plugin-skill parity.** Countermeasures: keep fork governance isolated to `.dstack/`, root charter files, and `docs/agents/issue-tracker.md` so rebasing onto `upstream/main` stays trivial; enforce `firewall-scan` with self-safe patterns blocking live API keys and unrelated domains on every PR; and keep `pnpm run ci:check`, `pnpm run test:ci`, `pnpm vite build` (eager-bundle guard), `pnpm build:standalone`, and `pnpm sync-plugin-skills` green.
5. **What irreversible bets are we locking in now, and what stays reversible?**
   - **Three locked One-Way bets:** (1) **Fail-closed security and tenant isolation** (organization-scoped auth, `withMcpProjectAuth`, SSRF screening via `normalizeAndValidateStartUrl` and `crawl-gateway`, sandboxed zero-script HTML report rendering, and zero live secrets in this public fork), (2) **SQLite and Postgres dual-dialect schema parity** (every hand-authored schema change ships matching D1/SQLite and Postgres definitions and migrations), and (3) **MIT upstream compatibility and Commercialization Hold** (keep `alexdenne/open-seo` clean, public-safe, and non-commercial until an explicit Gate 2 decision).
   - **Everything else stays Two-Way:** UI layout refinements (via Opus 5.5), individual MCP tool formatting improvements, report starter templates, skill instruction refinements, local deployment choices (Cloudflare vs Docker standalone vs Every App Gateway), and optional fork-specific enhancements.

---

## 3. Brand Archetype, Voice & Hard Firewalls

- **Brand archetype:** **Quiet Craftsperson** (plain-spoken, flat, honest engineering tool; shows exact numbers, exact API costs, and honest "we were blocked" states with zero hype or suite bloat).
- **Commercial posture:** **Freemium open-source codebase operating under an active Commercialization Hold (`commercialHold.active: true`).** Self-hosted BYOK usage (Cloudflare Workers, Docker standalone, or local dev) and upstream-clean engineering work are active; hosted multi-tenant SaaS launch, Autumn/Stripe billing activation, public `web/` marketing deploys, and automated Loops emails stay blocked until Alex grants an explicit Gate 2 all-clear.
- **Narrative voice (docs, release notes, user-facing explanations):** Plain, concise, actionable English. Error messages read as direct instructions because both humans and AI agents act on them verbatim (`docs/maintainers/specs/0012-dynamic-reports.md`). Zero AI-slop filler or exaggerated claims.
- **Factual voice (governance, specs, tables, audit output):** Formal, readable **US-English**, exact counts, dated primary sources, and zero visible freshness stamps on public pages or reports (machine-readable timestamps only where required by schema).
- **Public Report & Web Signal Non-Disclosure Rule (enforced by `secret-sauce-audit`):**
  - OpenSEO's authenticated workspace legitimately displays standard SEO metrics from DataForSEO, GSC, and GA4.
  - Public-facing shared reports (`/s/<token>`), report widgets, and `web/` pages MUST NEVER leak private portfolio research mechanics or internal signal-cleaning plumbing: `Google Ads API`, `Keyword Planner`, `Serper`, internal SERP scraping/collection pipelines, `homonym`, `disambiguation`, `quarantine` ledgers, `splicing`, `close-variants`, `bare-words`, `floor lift`, `pro-forma backcast`, `login demand`, `raw awareness`, `active-usage`, `clean momentum`, or internal acronyms (`EDV`, `EEV`, `EUV`).
- **Hard firewalls (must NEVER enter diffs or built output in this PUBLIC repository):**
  - Zero references, domains, tokens, or data from unrelated sibling or external employer projects.
  - Zero live credentials or secrets (DataForSEO, Better Auth, Google OAuth, Google Maps, crawler access, Loops, OpenRouter, Serper, or Google Ads developer credentials, private keys, Stripe live keys, or GitHub personal access tokens).
  - Zero personal local filesystem paths or private volume names.
  - Zero accidental dispatches of upstream production workflows (`deploy:prod`, `deploy:web` pointing at `bensenescu/open-seo`).
- **Personal attribution boundary (Gate 4):** Any public bio, credentials, or named attribution describing Alex Denne in public web pages, docs, or release artifacts requires explicit Gate 4 approval.

---

## 4. Personas & Priority Jobs to Be Done (JTBD)

P1 wins every tie. Every row below mirrors `.dstack/personas.json` (`dstack.personas.v1`) and binds to GitHub `persona:*` labels and Playwright E2E `coreTasks[]`.

| Priority | Label | Persona | Primary Job to Be Done (from their perspective) | Evidence source | Arrival signal (observable) |
| --- | --- | --- | --- | --- | --- |
| **P1** | `persona:self-host-operator` | Self-Hosting Founder and Indie Operator | "When I run keyword research, rank tracking, backlink checks, and site audits for my own websites, I want a self-hosted pay-as-you-go workspace backed by my own DataForSEO key, so I make SEO decisions without $129+/mo subscriptions." | `README.md`; `docs/SELF_HOSTING_CLOUDFLARE.md`; `docs/SELF_HOSTING_DOCKER.md`; `docs/maintainers/site-audit-pm-research.md` | Operator runs OpenSEO cleanly on Cloudflare or Docker, completes country-scoped keyword research, AI visibility tracking, and site audits with visible spend control |
| **P2** | `persona:ai-agent-builder` | AI Coding and SEO Agent User | "When I ask Claude Code, Codex, or Cursor to audit my site, research keywords, or pull GSC opportunities, I want organization-scoped MCP tools with cost estimates and structured output, so the agent acts on live data rather than guessing." | `plugins/openseo/README.md`; `docs/maintainers/specs/0012-dynamic-reports.md`; `docs/maintainers/specs/0017-mcp-credential-scope.md` | MCP client authenticates to one bound organization, runs instrumented tools with valid output schemas, and saves a sandboxed HTML report via `save_report` |
| **P3** | `persona:seo-consultant-team` | SEO Freelancer and Small Growth Team | "When I track multiple client domains across countries and share audit or keyword findings with stakeholders, I want clear country disambiguation, non-billing teammate access, and clean printable or revocable reports, so clients review decisions without needing an account." | `docs/maintainers/specs/0011-multi-user-organizations.md`; `docs/maintainers/specs/0014-public-share-links.md`; `docs/maintainers/specs/0004-keyword-data-source-routing.md` | Team member switches cleanly across multi-country projects without billing access, prints or revokes client reports, and sees honest labels for non-Labs countries |

### Explicitly excluded personas (do not build for these)
- **`persona:enterprise-agency-suite-buyer`:** Enterprise SEO agencies demanding 300-check Screaming Frog parity, multi-million-URL distributed crawls, residential proxy evasion, or complex seat hierarchies (`docs/maintainers/site-audit-pm-research.md`).
- **`persona:blackhat-scraper-abuser`:** Automated bots or free-tool abusers scraping DataForSEO credits or probing internal SSRF addresses (`docs/maintainers/review-guidelines.md`, `SECURITY.md`).
- **`persona:unsolicited-saas-reseller`:** Commercial resellers expecting a live paid multi-tenant SaaS, ad-driven marketing funnel, or automated email drips from this fork while `commercialHold` is active.

---

## 5. Technical, Data & Quality Gibraltar (Definition of Done)

Arrival is proven only when every row below passes an executable check or dated primary-source audit.

| Area | Gibraltar Endstate Requirement | Falsifiable Proof Oracle |
| --- | --- | --- |
| Architecture | Single TypeScript/React 19/TanStack Start codebase supporting Cloudflare Workers (D1/KV/R2/DO/Workflows), Docker standalone (`celld` + RustFS + `crawl-gateway`), and Every App Gateway (`AUTH_MODE=everyapp`), with lean eager Worker startup bundles and synced Claude/Codex/Cursor plugin skills (`repoWeight: "standard"`). | `corepack pnpm run ci:check`, `corepack pnpm run test:ci`, `corepack pnpm vite build` (eager-bundle guard), `corepack pnpm build:standalone`, `corepack pnpm run test:standalone:gateway`, and `pnpm sync-plugin-skills` drift check all exit `0`. |
| Data & Truth | Normalized relational product data with strict SQLite (D1/celld) and Postgres schema/migration parity, explicit `withPgClient` / `pgStep` scopes, atomic `runBatch` writes, honest missing-field labels on Google-Ads-only countries (`keywordDifficulty: null`, `intent: "unknown"`), honest bot-block classification on site audits, and accurate answer-named competitor attribution in AI Visibility. | Schema-parity and repository tests pass in `corepack pnpm run test:ci`; Drizzle migrations exist in both `drizzle/sqlite/` and `drizzle/pg/`; behavioral tests cover changed persistence and query paths. |
| UX & Design | Focused, uncluttered workflows authored through 3+ reductive Claude Opus 5.5 passes for any fork UI change, using existing Base UI + Tailwind v4 tokens (`src/client/components/ui/`), real domain data first, zero AI slop, zero heading-body repetition, and clean responsive layouts on desktop (`1440px` / Edge `1366px`) and mobile (`390px` WebKit + throttled Android). | `dstack-verify.mjs` passes `ui-slop-audit`, `secret-sauce-audit`, `design-justification-audit`, `copy-non-repetition`, `visual-diff-anti-forgery` (Opus 5.5 provenance `>= 3` passes), and `browser-matrix-audit` (`>= 2` engines, `overflowPx === 0`, `consoleErrors === 0`, task-navigating Playwright assertions). |
| Distribution / Public Report Hygiene & SEO | Self-contained HTML reports (`save_report`) render inside locked-down opaque-origin sandboxes (`default-src 'none'`, zero scripts) and print cleanly; hosted share links (`/s/<token>`) stay `noindex` and fail closed to `404` on revocation or archive; `web/` free tools enforce abuse and daily spend protection without disclosing internal portfolio research mechanics. | `pnpm --dir web run test:protection`, `pnpm --dir web run types:check`, and `pnpm --dir web run build` exit `0` when `web/` changes; `secret-sauce-audit` returns `0` hits across public templates and reports. |
| Security & Privacy | Per-request organization and project authorization (`requireProjectContext`, `withMcpProjectAuth`), fail-closed billing (`createDataforseoClient`, server-authored Autumn calls), strict SSRF screening (`normalizeAndValidateStartUrl`, manual redirects, `crawl-gateway`), safe external link rendering (`getSafeExternalUrl`), encrypted OAuth tokens at rest, and zero live secrets or unrelated domains in this public repository. | `firewall-scan` returns `0` hits; MCP isolation, auth, billing, and SSRF tests pass (`test:ci`, `test:standalone:gateway`, `test:e2e:mcp-isolation`); security-sensitive diffs receive manual security review (`docs/maintainers/review-guidelines.md`). |
| Autonomous Completion Loopback | Every fork PR and verification run writes exact-SHA proof receipts (`.dstack/proofs/*.proof.json`) and decision records (`.dstack/decision-log.jsonl`) so autonomous completion rate (`AUTONOMOUS_PASS` vs `NEEDS_HUMAN_GATE` vs `BOUNCE_TO_AUTHOR` vs `HARD_STOP_TAMPER`), persona coverage across P1-P3, and upstream sync health feed back into `/dstack-ladder` and the cross-repo Gibraltar portfolio view. | Portfolio telemetry parses `.dstack/proofs/*.proof.json`, `.dstack/decision-log.jsonl`, and GitHub PR state with `0` schema errors and tracks completion-rate trend per cycle. |

- **Irreversible specs / ADRs locked:** Existing upstream design records live in `docs/maintainers/specs/` (`0001` through `0018`); add new fork-specific irreversible ADRs under `docs/adr/NNNN-*.md` only when a fork choice is hard to reverse and genuine trade-offs apply.
- **Domain glossary:** `CONTEXT.md`

---

## 6. Anti-Goals & Hard Out-of-Scope Boundaries

Reject PRs, issues, or proposals that pull toward any item below unless Alex explicitly redraws Gibraltar at Gate 2:

1. **No hosted multi-tenant SaaS launch, live billing activation, or marketing sends while Commercialization Hold is active:** Never activate Autumn/Stripe paid plans, deploy public marketing websites, trigger upstream `deploy:prod`/`deploy:web` workflows, or enable automated Loops campaigns from `alexdenne/open-seo` without explicit Gate 2 approval.
2. **No silent fork divergence that breaks upstream syncs:** Never perform speculative repo-wide rewrites, rename upstream directories, or modify upstream `plugins/` versions unnecessarily; keep fork governance cleanly separated so `git rebase upstream/main` stays low-friction.
3. **No secrets, private credentials, or sibling/employer domain leaks in this public fork:** Never commit `.env.local`, `.dev.vars`, DataForSEO keys, Google OAuth secrets, local home-directory paths, or references to unrelated projects.
4. **No weakening of tenant isolation, SSRF protection, SQLite/Postgres parity, or fail-closed billing:** Never trust client-supplied organization/user IDs, follow untrusted redirects automatically, skip either SQL dialect in migrations, or bypass `createDataforseoClient` on billable paths.
5. **No enterprise crawler bloat or residential proxy evasion:** Refuse 300-check desktop parity, residential proxy networks that disguise crawler identity, or multi-million-URL infrastructure rewrites that break the lean Workers and `celld` architecture (`docs/maintainers/site-audit-pm-research.md`).
6. **No public disclosure of private portfolio keyword-pipeline internals:** Public shared reports and `web/` pages must never expose Google Ads API, Keyword Planner, Serper, homonym/disambiguation/quarantine/splicing forensics, or internal acronyms (`EDV`, `EEV`, `EUV`).

---

## 7. Calibrated Autonomy, Budget & Risk Comfort

Full rules live in `PRINCIPLES.md` and `.dstack/config.json`. Summary of calibrated boundaries for `alexdenne/open-seo`:

- **Commercialization Hold:** `commercialHold.active: true` blocks hosted SaaS launch, Autumn/Stripe billing activation, public marketing deploys, Loops marketing emails, and upstream production workflow dispatches until Alex explicitly lifts the hold (Gate 2).
- **Monthly recurring spend ceiling (Gate 5):** `$10/mo` incremental recurring spend (hosting, metered APIs, DataForSEO test spend, image generation; subscription LLM tokens excluded).
- **Metered API / search ceiling (Gate 5):** `1,000` metered queries per project (Pragmatic Marketing council cap: `2` queries per specialist agent per question). Keep `includeClickstreamData` opt-in so default DataForSEO research costs stay half as expensive.
- **Legal / reputational risk posture:** `balanced` (strict security, MIT license attribution, and public-repo hygiene; no unauthorized scraping or proxy evasion).
- **Autonomous merge & deploy:** `autonomousMerge: true` behind verified `PROOF-CONTRACT.md` receipts for clean Two-Way Doors (once `GIBRALTAR.md` is signed off); `autonomousDeploy: false` (operator triggers Cloudflare/Docker self-host deploys deliberately and never runs upstream `deploy:prod`/`deploy:web`).
- **External messaging policy:** Outbound human messages and upstream public PR comments/issues require Gate 3 approval; automated local transactional flows and owner daily release digests remain exempt.
- **Local resource guardrails:** Disk free floor `10.0 GB` (Gate 6); swap ceiling `25.0 GB`.

---

## 8. Waypoints & Kill Criteria

| Waypoint | Target Outcome (Customer-Visible) | Blocking Dependencies | Kill / Redraw Signal |
| --- | --- | --- | --- |
| **W1: Governed Fork Baseline** | `GIBRALTAR.md` signed off by Alex, `dstack` verification and firewall rules green on `main`, and clean upstream sync workflow verified against `every-app/open-seo`. | Owner Gate 2 sign-off on this charter | Upstream sync conflicts repeatedly require >30 minutes of manual conflict resolution per release, or any secret/domain leak hits the public fork. |
| **W2: Verified Private Self-Host & MCP Loop** | Alex's private BYOK self-hosted deployment (Cloudflare Workers or Docker standalone) passes P1 keyword, site-audit, AI visibility, and P2 MCP tool + `save_report` workflows end to end with predictable DataForSEO spend. | W1 | Monthly DataForSEO spend exceeds budget unexpectedly due to unguarded calls, or self-hosted auth/MCP OAuth breaks across updates. |
| **W3: Sustained Gibraltar Arrival** | Multi-project SEO monitoring, sandboxed reporting, and upstream-compatible fixes run smoothly with high `AUTONOMOUS_PASS` completion, zero parity regressions across SQLite/Postgres and plugin skills, and explicit decision on whether `commercialHold` stays permanent or lifts. | W2 | Core workflows are abandoned in favor of upstream hosted OpenSEO or another tool for 60+ days (triggering fork archival instead of ongoing maintenance). |

---

## Owner Sign-Off

- [ ] Every section above is falsifiable with zero unexamined placeholders.
- [ ] Owner confirmed: **"Yes, that is Gibraltar."** (Date: pending owner sign-off)
