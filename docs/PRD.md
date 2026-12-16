# Food Safety Browser Extension — Product Requirements Document

**Version:** 0.3 | **Date:** 2026-12-15 | **Status:** Discovery baseline; pending technical validation | **Working title:** Food Safety Browser Extension (name TBD)

## 1. Problem and objective
Consumers discover restaurants on existing websites but must often leave those websites to find fragmented official inspection, closure and permit records. Provide a free, open-source, privacy-first Chrome extension that automatically presents concise, source-backed food safety information in the existing browsing flow. The product informs; it does not certify safety, rank restaurants or recommend whether to dine.

## 2. Confirmed product decisions
- Free for consumers; no ads, accounts, tracking, subscriptions or commercial expansion in scope. Apache-2.0 source license; data rights assessed separately.
- Geographic boundary: nine San Francisco Bay Area counties; staged release. Develop/private test Santa Clara County, validate extensibility with at least one additional authority (San Francisco preferred), then launch and expand incrementally. Coverage is explicit by regulatory authority, not assumed from county boundaries.
- All public-facing food establishments where official records allow identification: restaurants, food trucks, bakeries, cafes, boba shops, grocery food facilities and similar operations. Only inspected/regulated units supported where separable.
- Chrome first; architecture portable to other browsers and extension frameworks. Individual establishment pages first; no search-result overlays in MVP.
- Hosted, centrally cleaned and classified data; lightweight extension. Daily ingestion initially, configurable by source. Progressive spending: start at $0/month, target $10/month initial ceiling, approval before increases.
- Prefer automatic inline summaries on approved individual listings. A floating indicator requires separate permission for that placement. Manual search with geographic filtering works without access to the current website.
- Prefer three years of inspection and violation history, with a two-year minimum for each. Report closure and reopening coverage separately. Preserve verified older unresolved closures. Do not inherit records from previous operators. Present both latest inspection and serious historical findings, prioritizing serious incidents. Anonymous correction channel. Security at every boundary and every development phase.

## 3. Personas and core journeys
| Persona | Need | Journey |
|---|---|---|
| Consumer browsing a listing | Know significant documented findings quickly | Open listing → automatic indicator → optional details/source |
| Consumer searching independently | Find a facility even without a listing | Toolbar → name/address/permit search → filter geography → select report |
| Consumer or operator disputing a record | Correct a false association or stale finding | Report → review payload → explicitly submit → maintainer verifies |
| Maintainer/contributor | Extend coverage safely | Add source/site/browser adapter → validate fixtures → review → deploy |

## 4. Functional requirements (P0 unless marked otherwise)
| ID | Requirement | Acceptance example |
|---|---|---|
| FR-01 | Identify the establishment locally from an approved individual listing, then request a report with minimum necessary identifiers | Navigation clears the old report. Unapproved pages trigger no listing extraction, lookup or indicator |
| FR-02 | Prefer a concise, nonmodal, dismissible inline summary. Use a floating fallback only where separately permitted | No focus theft, obstruction or branding confusion. If neither placement is permitted, offer manual search only |
| FR-03 | Show official latest inspection outcome/date when available, alongside serious historical findings with year | Passed latest inspection and 2025 rodent closure both visible; reopening explicit |
| FR-04 | Show unresolved official closures prominently, distinguish historical resolved closures, major and routine findings | No reopening recorded ≠ verified currently closed; freshness always available |
| FR-05 | Expand to inspection and violation history, closure and reopening dates, official grades, permit status and regulation references where available | Link each finding to its authoritative source. Show the verified period for each record type and flag gaps |
| FR-06 | Provide manual search by name/address and permit ID where available; county/city filter and location-disambiguated results | Duplicate names show addresses; user selects facility; no search history |
| FR-07 | Match conservatively; ambiguous candidates require selection, unsupported or unmatched records get neutral states | No automatic attribution to uncertain match; no-records never green |
| FR-08 | Separate permitted facilities and operating periods; new operators start fresh | Prior operator closure not inherited even at identical address |
| FR-09 | Provide anonymous correction reports for identity, ownership, freshness, interpretation, missing data and technical issues | Explicit submission, no mandatory contact; preview minimal payload |
| FR-10 | Verified corrections persist across sync, with evidence and review history | Repeat ingestion does not reintroduce fixed association; regression test added |
| FR-11 | Settings: global automatic toggle, individual integrations, optional permissions, dismissal, local preferences | Manual search needs no listing-site access. Revocation stops page access and removes pending or visible results |
| FR-12 | Show source freshness and coverage; preserve last known good data on failure | API outage or stale source renders unavailable/stale rather than clean status |
| FR-13 | Support all available public-facing facility types including mobile units | Use permit/name and other corroboration where address alone insufficient |
| FR-14 | Search-result overlays, expanded geographic coverage and other browsers | Deferred after MVP; no advanced explorer initially |

### Website eligibility

Before enabling an integration, document the host and listing type, applicable terms and policies, review date, evidence links and maintainer decision. Assess each operation separately, including reading listing fields, sending minimum identifiers, and displaying inline or floating content. Browser permissions and user consent are also required. They cannot override site restrictions.

Use only approved operations. If permission is unclear, missing or withdrawn for a required step, disable that path. If no approved path remains, allow only user-entered toolbar search without reading the page. Reassess when policies or integration behavior change.

### Historical coverage

For each authority, prefer a rolling three years of inspections and violations. Accept a shorter verified period of at least two years for each when three years are unavailable. Measure feed coverage independently of how long an individual facility or operator has existed. Escalate shorter or unverified core coverage before enabling that authority.

Closure and reopening histories may be shorter and may differ. Show each record type's verified date range, known gaps and freshness. Mark unavailable coverage explicitly. Preserve older, officially documented unresolved closures for the correct operating period. A missing reopening proves neither that a facility remains closed nor that it reopened.

### Indicator decision policy
- Red requires official evidence of an unresolved closure. Show the record date and freshness. Use neutral wording when resolution is unknown.
- Amber: documented serious historical closure or officially major finding, show reason/year and documented resolution.
- Neutral: routine findings summarized with expandable records; unknown, missing, unsupported, stale or ambiguous results clearly distinguished.
- Green requires an official satisfactory outcome or verified absence of recorded violations within an explicitly covered scope. Gaps cannot support a clean-history claim. Show serious historical records alongside the latest outcome. Never imply a safety guarantee.
- Preserve official severity separately from our presentation priority; do not invent severity for unclassified records. Use icons and words in addition to color. Multiple serious findings may use a compact count with expandable details; exact truncation rules TBD via UX tests.

## 5. Nonfunctional requirements and release gates
| ID | Proposed target / gate |
|---|---|
| NFR-01 | Matching precision ≥99.5% on a representative labeled test set; report coverage/abstention separately; zero observed false closure attributions in release set. Sample size and confidence intervals must be documented; not a guarantee. |
| NFR-02 | 100% displayed findings traceable to official records; provenance, publication/inspection date, last successful sync, verified dates and gaps by record type available. |
| NFR-03 | P95 lookup/search <500 ms warm; P95 end-to-end display <1.5 s in defined normal conditions; cached display <100 ms; summary target <10 KB compressed. Track cold starts separately. |
| NFR-04 | Nightly sync, weekly reconciliation where feasible, retries, per-source isolation, idempotency and atomic publication; correct stale states; no loss of last valid snapshot. |
| NFR-05 | No accounts, persistent user IDs, browsing history or lookup logs. Minimal establishment query only; no full URLs, HTML or unrelated page data; explicit feedback exception with retention policy. |
| NFR-06 | Chrome MV3, least privilege, documented site and operation approval, revocable host access and packaged code only. Isolate site, browser and framework logic. |
| NFR-07 | WCAG AA contrast, keyboard access, no color-only status or obstructive indicators. |
| NFR-08 | Security controls and negative tests in ARCHITECTURE.md must pass each phase; no unresolved exploitable critical/high vulnerabilities at public release. |
| NFR-09 | $0/month target; $10 initial ceiling; spending alerts and hard limits where supported, graceful quota failure. |
| NFR-10 | At least two validated authority adapters, reusable connector infrastructure, versioned API contracts and contributor documentation. |
| NFR-11 | Provider portability, backups and tested restore; automated dependency, secret and security scans; no production secrets in extension/repository. |
| NFR-12 | No AI-based classifications or fabricated data; deterministic rules and correction auditability. |
| NFR-13 | Public API must traverse managed DDoS/WAF protection and a gateway with route allowlists, request bounds and rate limiting. Direct public origin access must be blocked; verify all alternate endpoints. |
| NFR-14 | Go independently validates all inputs, enforces authorization, deadlines and bounded database work; no reliance on edge validation or secrets embedded in the extension. |
| NFR-15 | Denial-of-wallet controls: endpoint and global quotas, bounded capacity, emergency route disable and cost alerts/caps where available. Quota exhaustion must produce a neutral temporary unavailable state. |
| NFR-16 | Controlled abuse/load, gateway bypass, forwarded-header spoofing and independent backend validation tests must pass before release. Minimize temporary abuse metadata and never retain consumer lookup history. |

## 6. Non-goals
Paid features, user profiling, reviews, proprietary safety scores, restaurant recommendations, mobile app, push alerts, universal website inspection, nationwide expansion at launch, user-generated allegations as findings, and direct database access by consumers.

## 7. Risks, validation and decisions pending
- Data access, freshness, historical completeness, reuse rights and authority boundaries must be validated per source (DATA_SOURCES.md).
- Google Maps and Yelp are unverified candidates. Evaluate an opt-in listing partner if needed. Public MVP requires at least one approved automatic integration meeting the website eligibility rules. Manual search alone does not meet this gate.
- Hosting provider (Cloudflare edge is a candidate, not a commitment), database size, exact rate limits, correction retention and maintainer response target, severity mapping and project name remain TBD. San Francisco is preferred second authority, not guaranteed.
- Proposed maintainer-led governance: review all corrections, classification and production access; publish code and policy; keep unreviewed feedback private. Validate operational capacity before launch.
- Product success measured through volunteer usability testing and synthetic service checks, not tracking consumers. Measure two-second glance comprehension, false matches and task completion. No install telemetry added by project.
- Public reads and restricted feedback writes are intentionally accountless; the public API is not authenticated by extension ID or bundled keys. Separate authenticated maintainer and ingestion operations. Availability during attacks is best effort, not guaranteed.

## 8. Dependencies
ARCHITECTURE.md (security controls, system design), DATA_SOURCES.md (source inventory), ROADMAP.md (phase gates). This document records requirements, not completed implementation or compliance certification.
