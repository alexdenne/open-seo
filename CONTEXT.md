# Domain Context & Glossary: OpenSEO (`alexdenne/open-seo`)

Pure domain language only. No implementation details, file paths, or sprint plans. Every spec, ticket, test name, PR, and UI label uses these exact terms.

---

## Core entities

### Organization
- **Definition:** The tenant, membership, and billing boundary that owns Projects, team invitations, scoped MCP credentials, and credit balances.
- **Boundary:** An Organization is not a Project (one Organization owns many Projects) and not a User (one User can belong to multiple Organizations via invitation).
- **Forbidden synonyms:** Workspace (when referring to a single website), Team Account, Project Group.

### Project
- **Definition:** A domain-and-country-scoped SEO workspace holding saved keywords, rank trackers, site audits, AI visibility prompts, connected Google properties, and saved reports for one website in one target country.
- **Boundary:** A Project is not an Organization and not an individual crawl run; the same domain tracked in two countries is two distinct Projects.
- **Forbidden synonyms:** Site Account, Tenant, Organization.

### Keyword Opportunity
- **Definition:** A search query evaluated for a target country or local area (city, county, or region) with volume, trend, cost-per-click, and optional difficulty and search-intent metadata.
- **Boundary:** Distinct from a Tracked Keyword (which is monitored on a schedule for live ranking positions) and from a Saved Keyword (which persists national-level metrics in a Project list).
- **Forbidden synonyms:** Tracked Term, Rank Row, Search Signal.

### Tracked Keyword
- **Definition:** A saved query assigned to a Project's rank tracker and checked on a schedule for organic search or Google Maps positions in a specified location.
- **Boundary:** Always carries an explicit target location and historical run records; not a one-off keyword research result.
- **Forbidden synonyms:** Research Query, Seed Keyword.

### Site Audit
- **Definition:** A bounded crawl and rule evaluation of a Project's pages that extracts technical signals, flags severity-ranked issues with plain-English remediation steps, and classifies WAF or bot blocks honestly.
- **Boundary:** Distinct from a single-page Lighthouse speed check or an external backlink crawl; partial or blocked crawls do not emit false orphan or 404 findings.
- **Forbidden synonyms:** Health Score, Full Site Mirror, Security Scan.

### AI Visibility Prompt
- **Definition:** A user question evaluated across AI answer engines to track whether a brand is mentioned, which sources are cited, and which competitors the model actually named across rolling time windows.
- **Boundary:** Distinct from a traditional search Keyword Opportunity; prompts are classified as branded or non-branded and report only brands named in actual answers.
- **Forbidden synonyms:** Search Query, SEO Keyword, Brand Mentions Feed.

### Report
- **Definition:** A self-contained, sandboxed HTML deliverable saved to a Project by a workflow or AI agent, designed for in-app viewing and browser print export without executable scripts or external resource loads.
- **Boundary:** Distinct from raw table CSV exports and from a public website page; when shared in hosted mode via a capability link, the link stays non-indexed and revocable.
- **Forbidden synonyms:** Dashboard Page, Hosted Landing Page, Static Blog Post.

### MCP Connection
- **Definition:** An organization-scoped OAuth grant or API key that lets an external AI client invoke OpenSEO tools and guided SEO skills on behalf of an authorized member.
- **Boundary:** Bound permanently to the single Organization active at grant or key creation; revoking membership invalidates the connection immediately.
- **Forbidden synonyms:** Global API Token, Personal Admin Key, Webhook Secret.

### Deployment Mode
- **Definition:** The operational and authentication posture under which an OpenSEO instance runs: self-hosted Cloudflare Access, self-hosted password, trusted local no-auth, Every App Gateway, or hosted multi-tenant.
- **Boundary:** Determines whether multi-user invitations, public report share links, and hosted credit billing exist; self-hosted BYOK modes use the operator's own provider key with zero SaaS markup.
- **Forbidden synonyms:** Pricing Tier, License Plan, Environment Stage.

---

## Lifecycle states & invariants

- **Tenant isolation:** Every Project, saved keyword, audit, report, Google integration, and MCP tool invocation belongs to one verified Organization and fails closed when membership or authorization is absent.
- **Fail-closed spend control:** Hosted billable provider calls verify credit balance before execution and meter provider-reported spend afterward; cost-doubling clickstream refinement stays opt-in by default.
- **Blocked-crawl honesty:** When a target website challenges or blocks the crawler with a firewall response, the Site Audit records and explains the block instead of misreporting missing pages or phantom broken links.
- **Sandboxed report containment:** Every saved Report renders in an opaque-origin sandbox with scripts, cookies, storage, and external fetches blocked, and revoking a share link or archiving a Project removes public access cleanly.
- **Dual-dialect persistence:** Every product entity and migration behaves consistently across both SQLite and Postgres backends.
- **Commercialization Hold on this fork:** Hosted multi-tenant SaaS launch, live billing activation, public marketing deploys, and automated marketing emails remain inactive unless explicitly unlocked by owner governance approval.

---

## Rejected framings

- **Do not call a WAF-blocked crawl "404 errors" or "site downtime":** Mislabeling bot challenges as broken pages destroys operator trust on the first run.
- **Do not call Google-Ads-only country keyword rows "low-difficulty keywords":** Non-Labs countries carry unknown difficulty and unknown intent and must state that explicitly.
- **Do not call self-hosted BYOK usage "free unlimited SEO data":** Self-hosting eliminates SaaS subscription fees and markup, while the operator still pays DataForSEO directly per request.
- **Do not call an Organization a "Project":** Billing, invitations, and MCP credential scopes bind to Organizations, while domains and countries bind to Projects.
- **Do not call this fork under Commercialization Hold a "public SaaS launch":** While the hold is active, the fork serves private self-hosted BYOK workflows and upstream-compatible engineering only.
