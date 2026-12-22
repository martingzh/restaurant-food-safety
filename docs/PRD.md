# Food Safety Browser Extension — Product Requirements Document

**Version:** 0.4 | **Date:** 2026-12-15 | **Status:** Discovery baseline; pending technical validation | **Working title:** Food Safety Browser Extension (name TBD)

## 1. Problem and objective
Consumers discover restaurants on existing websites but must often leave those websites to find fragmented official inspection, closure and permit records. Provide a free, open-source, privacy-first Chrome extension that lets diners look up source-backed inspection records for a specific location while browsing. The product informs; it does not certify safety, rank restaurants or recommend whether to dine.

## 2. Confirmed product decisions
- Free for consumers; no ads, accounts, tracking, subscriptions or commercial expansion in scope. Apache-2.0 source license; data rights assessed separately.
- Geographic boundary: nine San Francisco Bay Area counties; staged release. Develop/private test Santa Clara County, validate extensibility with at least one additional authority (San Francisco preferred), then launch and expand incrementally. Coverage is explicit by regulatory authority, not assumed from county boundaries.
- All public-facing food establishments where official records allow identification: restaurants, food trucks, bakeries, cafes, boba shops, grocery food facilities and similar operations. Only inspected/regulated units supported where separable.
- Browser extension only, starting with desktop Chrome. Keep the architecture portable to other browsers and extension frameworks. The extension uses Chrome’s native context menu and side panel.
- Hosted, centrally cleaned and classified data; lightweight extension. Daily ingestion initially, configurable by source. Progressive spending: start at $0/month, target $10/month initial ceiling, approval before increases.
- The primary journey starts with a name the diner selects on an individual listing. Choosing **Look up food inspections** starts the search without a separate form submission. Selection from a results list is useful where available. The toolbar opens the same panel for independent manual search.
- Prefer three years of inspection and violation history, with a two-year minimum for each. Report closure and reopening coverage separately. Preserve verified older unresolved closures. Do not inherit records from previous operators. Present both latest inspection and serious historical findings, prioritizing serious incidents. Anonymous correction channel. Security at every boundary and every development phase.

## 3. Personas and core journeys
| Persona | Need | Journey |
|---|---|---|
| Diner deciding where to eat | Compare official records for places under consideration | Select name → choose **Look up food inspections** → confirm facility → read report alongside earlier choices |
| Consumer searching independently | Find a facility even without a listing | Toolbar → name/address/permit search → filter geography → select report |
| Consumer or operator disputing a record | Correct a false association or stale finding | Report → review payload → explicitly submit → maintainer verifies |
| Maintainer/contributor | Extend coverage safely | Add source or browser adapter → validate fixtures → review → deploy |

## 4. Functional requirements (P0 unless marked otherwise)
| ID | Requirement | Acceptance example |
|---|---|---|
| FR-01 | The native selection command opens the panel and starts one lookup after a valid selection reaches the invoking window’s panel | Highlighting, menu dismissal, navigation, toolbar opening, invalid selection and failed handoff generate zero lookup requests |
| FR-02 | Automatically add each confirmed location to the current panel until it closes. Allow removing one location or clearing the comparison | After confirming A and B, both reports show official names, addresses and source links. Reopening starts empty |
| FR-03 | Lead with significant official history. Show the latest inspection outcome and date where available and label missing information explicitly | Show a 2025 rodent closure with its verified reopening alongside a later satisfactory inspection. Preserve original classifications and use repeat labels only with documented evidence |
| FR-04 | Show unresolved official closures prominently, distinguish historical resolved closures, major and routine findings | No reopening recorded ≠ verified currently closed; freshness always available |
| FR-05 | Expand to inspection and violation history, closure and reopening dates, official grades, permit status and regulation references where available | Link each finding to its authoritative source. Show the verified period for each record type and flag gaps |
| FR-06 | Support independent toolbar search by name, address or permit ID where available, using the same panel and optional city/county filter | The default scope displays all supported areas. Geography comes from the diner’s choices |
| FR-07 | Require explicit facility selection before displaying findings, even for a singleton. Candidates show official name, address with suite where available, and city. Use authority, permit ID or operating period when verified and needed | Same-name branches are distinguishable where evidence permits. For unresolved identity, invite refinement and withhold findings. Explain limits for unsupported areas and zero results |
| FR-08 | Separate permitted facilities and operating periods; new operators start fresh | Prior operator closure not inherited even at identical address |
| FR-09 | Provide anonymous correction reports for identity, ownership, freshness, interpretation, missing data and technical issues | Explicit submission, no mandatory contact; preview minimal payload |
| FR-10 | Verified corrections persist across sync, with evidence and review history | Repeat ingestion does not reintroduce fixed association; regression test added |
| FR-11 | Keep the active lookup separate from confirmed locations. Offer manual entry if selection is unavailable | A newer command or manual entry discards pending selections and cancels superseded candidate work while keeping confirmed entries visible. Clear and close discard pending work. Ignore late replies for discarded work, removed entries and closed panels. Keep windows isolated |
| FR-12 | Show source freshness and coverage; preserve last known good data on failure | API outage or stale source renders unavailable/stale rather than clean status |
| FR-13 | Support all available public-facing facility types including mobile units | Use permit/name and other corroboration where address alone insufficient |
| FR-14 | Expanded geographic coverage and other browsers | Deferred after MVP; no advanced explorer initially |

### Browser access and release eligibility

Use Chrome’s menu selection event on ordinary HTTP(S) documents and skip editable contexts. Reject empty, oversized or unsuitable selections locally without truncating them. A validated command submits only the selected query. Manual searches submit the typed query and any chosen geography. Use only the selection and routing metadata needed for the invoking window. No page DOM access, automatic extraction, navigation monitoring, URL-based identification, script injection or website host grants. Before release, verify the native workflow, narrow permissions, privacy disclosures and consent against the packaged build and service. [Chrome Web Store disclosures](https://developer.chrome.com/docs/webstore/program-policies/disclosure-requirements)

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
| NFR-01 | Record-to-facility/operator attribution precision ≥99.5% on a representative labeled release set, with zero observed false closure attributions. Report sample size, confidence intervals, coverage and abstention. Measure candidate retrieval and volunteer branch choice separately. A user click supplies no ground truth |
| NFR-02 | 100% displayed findings traceable to official records; provenance, publication/inspection date, last successful sync, verified dates and gaps by record type available. |
| NFR-03 | P95 search API <500 ms warm. Measure menu command → candidates or manual submission → candidates and facility choice → report separately, targeting P95 <1.5 s each under defined normal conditions. Exclude decision time. Track cold starts separately. Summary target <10 KB compressed and cached display <100 ms where applicable. |
| NFR-04 | Nightly sync, weekly reconciliation where feasible, retries, per-source isolation, idempotency and atomic publication; correct stale states; no loss of last valid snapshot. |
| NFR-05 | No accounts, persistent user IDs, browsing history or lookup logs. Keep comparisons in panel memory only. Minimal establishment query only; no full URLs, HTML or unrelated page data; explicit feedback exception with retention policy. |
| NFR-06 | Chrome MV3, packaged code, and least privilege. Use native context menu and side panel with host access limited to the project’s exact HTTPS API origin. Verify Store privacy declarations and permission justifications against packaged behavior |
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
Paid features, user profiling, reviews, proprietary safety scores, restaurant recommendations, mobile apps and mobile sharing, separate restaurant discovery, automatic listing extraction, push alerts, universal website inspection, nationwide expansion at launch, user-generated allegations as findings, and direct database access by consumers.

## 7. Risks, validation and decisions pending
- Data access, freshness, historical completeness, reuse rights and authority boundaries must be validated per source (DATA_SOURCES.md).
- Validate Chrome gesture delivery and panel lifecycle in Phase 0. Source aliases, shared addresses and missing suite or permit information can make a facility impossible to distinguish. Test name-only candidates and safe abstention before release. See the [MVP decision](adr/0001-selection-search.md).
- Hosting provider (Cloudflare edge is a candidate, not a commitment), database size, exact rate limits, correction retention and maintainer response target, severity mapping and project name remain TBD. San Francisco is preferred second authority, not guaranteed.
- Proposed maintainer-led governance: review all corrections, classification and production access; publish code and policy; keep unreviewed feedback private. Validate operational capacity before launch.
- Before public release, the maintainer uses the private build repeatedly in real desktop dining decisions and judges whether it makes comparing official findings useful. Retain volunteer usability tests and synthetic service checks. Measure identity recognition, correct branch choices, safe abstention and task completion. The project collects no install or usage telemetry.
- Public reads and restricted feedback writes are intentionally accountless; the public API is not authenticated by extension ID or bundled keys. Separate authenticated maintainer and ingestion operations. Availability during attacks is best effort, not guaranteed.

## 8. Dependencies
ARCHITECTURE.md (security controls, system design), DATA_SOURCES.md (source inventory), ROADMAP.md (phase gates). This document records requirements, not completed implementation or compliance certification.
