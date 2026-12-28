# Engineering architecture and security requirements

**Version:** 0.5 | **Date:** 2026-12-27 | **Status:** Proposed design, not implemented or audited

## 1. Architecture decisions
A hosted PostgreSQL database and lightweight Go modular monolith centralize sanitization, normalization, deterministic classification, entity resolution, corrections and summary generation. Separate API and scheduled ingestion entrypoints share domain code. TypeScript + React + WXT is the proposed Chrome MV3 client stack, with framework-neutral modules. GitHub Actions is a candidate scheduler, not a committed provider. Avoid microservices, Redis, Kubernetes, paid geocoding and commercial APIs initially. Hosting remains TBD after sizing. A managed DDoS/WAF perimeter and lightweight gateway are required for public deployment; Cloudflare is the preferred candidate, not a vendor commitment. Gateway and edge functions may share one managed service. The Go origin independently enforces request and domain validation. No local bulk dataset downloads; only ephemeral session response cache, no persistent lookup history.

```mermaid
flowchart TD
  W[Chrome context menu gesture] --> B[Extension service worker]
  B -->|Validated selection for the invoking window| P[Native side panel]
  P --> S[Comparison in panel memory]
  T[Toolbar manual entry] --> P
  P -->|HTTPS command or manual search, confirmed facility report or explicit feedback| C[Managed edge: DDoS protection and WAF]
  X[Other public callers] --> C
  C --> GW[Gateway: routes, limits, validation, quotas]
  GW -->|Authenticated TLS / private ingress| A[Go API: independent validation]
  A -->|Read-only role| D[(Canonical PostgreSQL)]
  A -->|Restricted feedback insert role| Q[(Private feedback queue)]
  G[Approved government sources] --> I[Scheduled ingestion workload]
  I --> V[Raw staging and validation]
  V --> N[Normalize classify deduplicate]
  N -->|Ingestion role| D
  M[Authenticated maintainer] --> R[Private review and evidence verification]
  Q --> R
  R -->|Audited correction role| D
```

The public edge and gateway are logical layers, not necessarily separate deployments. The database and origin must not be reachable through an unprotected alternate public URL. Admin, ingestion and migration paths are separate from public consumer routes.

Feedback is a separate trust boundary, even if deployed in the same monolith. Consumer requests never invoke ingestion, correction or admin operations. Cache public reports by canonical ID and data version; invalidate on correction/sync; bounded TTL and size. No user-specific shared cache. Avoid caching raw identity queries or feedback. Restrict access to raw staging and private feedback.

## 2. Modularity and contracts
- Source connectors handle transport/pagination/retries (Socrata, authorized exports, others); jurisdiction adapters map official schemas and declare coverage and capability metadata. Implement only required connectors initially.
- Canonical domain holds establishment identity, operating period, inspection events, violations, permits, closures/reopenings, provenance and presentation rules.
- Use Chrome MV3 with contextMenus and sidePanel. The static selection menu applies to HTTP(S) documents and skips editable contexts. Chrome 116 is the feasibility baseline for opening the panel directly from the menu gesture. Accept only bounded selected text and routing metadata. Ignore page, frame, link and tab URLs. Use no content scripts, website grants, activeTab, clipboard permission, script injection or navigation listeners. Allow cross-origin HTTPS requests only to the project API origin.
- Browser adapters isolate permissions, messaging, storage and scheduler; WXT entrypoints glue these to portable packages. API contracts versioned via OpenAPI/JSON Schema, generated or validated in Go/TS. Presentation components depend on typed data, not backend storage.
- Proposed repo: `apps/extension`, `packages/{domain,contracts,ui,browser-adapters}`, `backend/{cmd/api,cmd/ingest,internal/domain,internal/api,internal/ingestion,internal/connectors,internal/jurisdictions,internal/store,internal/review}`, `schemas`, `migrations`, `tests/fixtures`, `docs`, `.github/workflows`. No requirement to split every package before needed.

The selection command authorizes one search after local validation and successful delivery to the current panel. Bind the handoff to the current command and window. A newer command, opening manual search, clearing the panel or closing it invalidates pending handoffs and superseded searches. Discard abandoned or expired selections. Never replay a selection after a restart. Manual entry still requires **Search**. Confirm a facility before requesting findings, even for one candidate. See the [MVP decision](adr/0001-selection-search.md).

Keep the active search separate from confirmed locations in panel memory. A new lookup cancels superseded candidate work. A report can update only its own still-present entry. A duplicate confirmation brings the existing entry into view. Removing an entry, clearing the comparison or closing the panel invalidates affected requests and ignores late replies. Keep previous confirmed locations visible during a new search or an unrelated report failure. Never send the comparison as a list.

## 3. Data model and lifecycle
Tables: `jurisdictions`, `sources`, `facilities`, `operating_periods`, `facility_identifiers`, `inspections`, `violations`, `closures`, `permits` (when verified), `sync_runs`, `verified_corrections`, private `feedback`. Source-scoped IDs and stable canonical IDs; explicit source and event dates, version, last verified timestamp, original finding text/classification, links and coverage metadata. Unique constraints on source identifiers and deduplication keys; never match an operator by address alone. Closure resolution is explicit and not inferred from a missing row. Preserve verified unresolved closures beyond the display period for the correct operator. Define raw snapshot retention by data license and need.

Track verified coverage dates, gaps and publication cadence separately for inspections, violations, closures and reopenings by source and authority. Apply the [PRD history requirements](PRD.md#historical-coverage) to coverage, independently of the last successful import or an individual facility's event dates. Preserve a documented closure event even when resolution is unknown. A record aging out of a rolling feed cannot establish withdrawal, reopening or continued closure. Validate corrections and withdrawals against authoritative evidence before changing published findings.

Nightly: fetch approved source → stage → schema and semantic checks → map/dedupe → verify corrections → transactionally publish → update checkpoint/cache version. Use incremental sync if reliable, otherwise snapshot reconciliation; detect withdrawals and source corrections. Full reconciliation weekly where feasible. Failure preserves last known good data and flags source freshness. Do not advance checkpoint for failed imports. Per-source timeouts, retry/backoff/jitter, concurrency guards and maximum payload/decompression limits. Source publication cadence distinct from sync time. Use source-aware stale thresholds. Database backup and restore test required.

## 4. Proposed API contract
| Endpoint | Method | Authorization | Purpose |
|---|---|---|---|
| /v1/search | POST | Public, bounded | Submitted name/address/permit and optional city/county. Return capped identity-only candidates and coverage context |
| /v1/facilities/{id}/report | GET | Public, read-only | Canonical official public record detail |
| /v1/feedback | POST | Public, restricted insert | Explicitly submitted structured correction |
| /healthz | GET | Minimal public or internal | Generic liveness only; no secrets |
| Maintainer review/correction | Internal tool or restricted endpoint | MFA-backed identity, scoped authorization | Review evidence and apply verified corrections |
| Ingestion and migrations | Non-public workload | Separate scoped credential | Import or migrate only |

Keep free-text queries in POST bodies. Disable body, query and identifier logging at every layer. No persistent API keys or signing secrets shipped to clients. Public client IDs, Origin/CORS and obfuscation are not authentication. CORS allow only needed origins where applicable; verify legitimate extension behavior but assume arbitrary non-browser callers. Read API returns public allowlisted fields only; no raw SQL, arbitrary filters, user-supplied fetch URLs, private feedback or admin data. Validate both requests and responses; bounded pagination, query cost and concurrency. Use context deadlines, parameterized SQL, generic errors, no stack traces. Rate-limit at ingress and endpoint, return 429 with retry hints; cap global consumption and cost; exact limits TBD after measurement. Disable redirect to arbitrary URLs and protect against SSRF. Public report links only approved HTTPS source destinations; treat all strings as untrusted.

## 4.1 Protected ingress and defense-in-depth

### Request processing and trust boundaries

| Layer | Mandatory responsibilities |
|---|---|
| Managed edge (Cloudflare candidate) | Volumetric DDoS mitigation; WAF; HTTPS enforcement; reject prohibited routes/methods and obvious abuse before reaching origin; no interactive challenge on normal extension JSON requests |
| Gateway (managed edge rules and/or Worker) | Allowlist API paths and methods; validate content type, request size and cheap structural constraints; enforce endpoint-specific and aggregate quotas, concurrency and timeouts; return bounded errors; authenticate origin requests |
| Go origin | Independently enforce all safety-relevant input constraints even if gateway permits a request; strict typed decoding, size/length bounds, field semantics, supported jurisdiction, bounded result count, authorization, deadlines, safe output and parameterized SQL |
| PostgreSQL | Restricted connectivity; authenticated TLS; scoped roles, connection limits, statement deadlines, indexed bounded queries and transactional writes |

No public request may bypass the gateway. Prefer private connectivity or a tunnel, authenticated origin connections or a provider-enforced firewall; verify the concrete deployment prevents bypass via provider-default hostnames, direct IPs, alternate ports and IPv6. TLS alone is not origin authentication. If using a shared origin credential, inject it at the gateway, strip caller-supplied copies, store it only in a secret manager and rotate it; never expose it to the extension. Trust forwarded client IP headers only from verified proxies; strip or replace caller-supplied values. CORS, extension IDs and embedded keys are not authentication. A public read API remains callable by arbitrary clients by design.

### Initial resource limits (illustrative, not production guarantees)

| Resource | Starting value | Enforcement |
|---|---:|---|
| Consumer read requests per IP | 60/min | Gateway + backend fallback |
| Search requests per IP, within the read limit | 30/min | Gateway + backend fallback |
| Feedback submissions per IP | 5/hour | Gateway + backend fallback |
| Search body | 4 KiB | Gateway and Go before decoding |
| Feedback body | 8 KiB | Gateway and Go before decoding |
| Search input | 200 characters | Go; cheap gateway check if supported |
| Search results | 25 max | Go and SQL |
| Backend request deadline | 5 s | Gateway/Go; align upstream timeout |
| DB statement timeout | 2 s | Go/DB |
| DB connection pool | 10 per initial process | Go/DB; account for replica count |
| Backend in-flight requests | 50 per initial process | Go; also enforce global budget |

Tune via controlled load testing and account for shared IPs, mobile networks, IPv6 and legitimate bursts. Per-IP limits alone do not stop distributed abuse. Use aggregate request/work budgets, bounded instance counts, queue lengths, connection pools, per-route cost weighting and circuit breakers. A local per-process limiter is not a global limiter; enforce global quotas at a suitable shared/managed boundary or explicitly cap total instance capacity. Do not assume free WAF plans supply enough independent endpoint rules. Verify provider limits and select the simplest implementation that satisfies the release gates. Use 429 + Retry-After when throttled, 413 for oversized bodies, 405 for unsupported methods, 415 for invalid content type, 400 for invalid input and 503 for temporary overload. The client should use bounded backoff/jitter, no retry storms and a neutral unavailable state. Keep routine extension searches free of interactive challenges.

### Denial-of-wallet and privacy
- Establish hard spend caps where supported, budget alerts, global quota cutoffs, fixed maximum capacity and a maintainer-controlled emergency disable switch for expensive routes; alerts alone are not caps. Measure all billable paths including edge/worker execution, origin compute, database, egress, logs and feedback storage. If hard caps are unavailable, document residual exposure and enforce application/provider resource caps before public launch.
- Apply inexpensive rejection before cache/DB work; use bounded shared caches for public reports by canonical ID and data version, not browsing queries or user identities. Do not let untrusted keys cause unbounded cache growth. Invalidate on corrections; do not cache private responses or errors that would leak state. Use short-lived, minimal abuse counters; document IP handling/retention at the edge and origin. Never retain lookup history or log request bodies, full URLs or restaurant identities. If operational security requires temporary network metadata, separate it from queries and restrict access/retention.
- Feedback has its own write quotas, length bounds and moderation; no automatic correction, no server-side fetching of arbitrary evidence URLs, no attachments initially. Public reads cannot use write roles. Admin authentication/MFA, authorization and audit trails are separate.
- Protect availability without overpromising: no architecture guarantees immunity from DDoS or zero charges. Graceful temporary unavailability is preferable to uncontrolled costs or misleading safety indicators.

### Verification before deployment
Run authorized tests only against local/staging or explicitly approved infrastructure. Test oversized/malformed/slow requests, wrong methods/content types, invalid fields, forged forwarding headers, direct-origin access and alternate hostnames, distributed synthetic traffic, feedback abuse, query deadlines and connection exhaustion. Verify both gateway rejection and independent Go rejection; test global quotas, emergency disable, budget alarms, 429/503 behavior, recovery, cache invalidation and no consumer query data in logs. Record configuration and reproducible evidence. Do not simulate volumetric attacks against third-party services.

## 5. Security threat model and verification matrix
See the [Phase 0 threat model and privacy assessment](THREAT_MODEL.md) for walkthroughs, data handling, evidence owners and open gates.

Assets: browser privileges, consumer privacy, public record integrity, correction data, production credentials, release signing/publishing accounts, infrastructure budget and availability. Adversaries: malicious web pages, compromised dependency/source, abusive API callers, spam/false correction submitters, compromised maintainer account. Trust boundaries: native selection gesture→service worker→local panel→network→API→DB; government source→ingestion→canonical DB; feedback→review→publication; contributor→CI→deployment. Revisit on every new source, browser surface, endpoint, permission or provider.

| ID | Threat / boundary | Required mitigation | Verification / release evidence |
|---|---|---|---|
| SEC-01 | Page/script injection | Treat selected text and API strings as data; use text rendering, no unsafe HTML/eval, restrictive CSP, packaged code only; validate external links | Malicious HTML/URL fixtures; inspect MV3 package/CSP |
| SEC-02 | Privilege escalation through extension messaging | Typed allowlisted commands, sender/tab/frame validation, payload bounds, no arbitrary fetch or privileged action proxy; no external messaging unless justified | Forged sender, arbitrary command/URL and iframe tests |
| SEC-03 | Excess host access | Use the native selection event and restrict host permissions to the project HTTPS API origin | Inspect the packaged manifest. Exercise ordinary pages, editable contexts and unsupported surfaces. Verify toolbar fallback and zero page reads |
| SEC-04 | Stale or cross-window attribution | Bind each accepted selection to the invoking window and active panel session. Keep confirmed entries separate from pending candidates. Discard undelivered selections, ignore late responses for discarded entries and never replay after worker restart | Exercise out-of-order handoffs, repeated gestures, two windows, tab changes, failed handoff, removal, clear, close and immediate reopen with replies pending |
| SEC-05 | Interception | HTTPS only, certificate validation, TLS to DB, no insecure fallback; HSTS where applicable | Transport configuration and rejection tests |
| SEC-06 | SQL injection / unsafe inputs | Typed schema, size/format bounds, parameterized SQL, fixed query shapes, sanitized errors | Fuzzing, injection tests, error response checks |
| SEC-07 | Resource exhaustion / cost abuse | Rate/size/time/concurrency limits, bounded search and cache, cost controls; privacy-preserving short-lived abuse state only as necessary | Load and oversized-request tests; quotas/429 verified |
| SEC-08 | Privilege bypass / data leak | Public routes allowlisted; no private feedback exposure; distinct maintainer/workload auth, deny-by-default roles | Unauthenticated/unauthorized negative tests for every private operation |
| SEC-09 | DB compromise | Restricted network access, TLS, encrypted storage/backups, separate read, feedback insert, ingestion, review and migration roles; no client DB access | Role privilege tests, network exposure review, restore exercise |
| SEC-10 | Data poisoning / source SSRF | Allowlisted HTTPS government endpoints/redirects; no arbitrary URLs, schema validation, source ID/coverage checks, staged publishing and rollback | Malformed data, hostile redirect, duplicate and partial-import tests |
| SEC-11 | False correction/spam | Explicit minimal payload, input limits, throttling, no attachments initially; manual evidence verification; audit changes; no auto-publish | Spam, unauthorized correction and audit regression tests |
| SEC-12 | Browsing disclosure | The menu command submits validated selected text. Manual search submits typed identifiers and chosen geography. Report requests use the selected canonical facility ID. Ignore event URLs and exclude page context, comparison state, cookies and tracking. Retain no lookup history. Disable body, query and identifier logging, review ingress/CDN/provider log retention and keep feedback separate | Network capture and log configuration audit; synthetic privacy tests for exactly one search on accepted commands and zero before invocation or after failed handoff. Verify pre-install disclosure and consent |
| SEC-13 | Supply-chain compromise | Lockfiles, pinned CI actions by full SHA, review dependency changes, SCA/SAST/secret scans, SBOM, least privilege CI, untrusted PRs never receive prod secrets | CI evidence, dependency audit, workflow permissions review |
| SEC-14 | Credentials/account takeover | Secret manager, scoped and rotated credentials, short-lived OIDC where supported, MFA/passkeys for maintainers and store publisher, protected release branches/environments | Secret scan, account/access review, credential rotation rehearsal |
| SEC-15 | Deployment compromise | Separate dev/staging/prod, reviewed migration and release artifacts, protected production approval, trusted store distribution, rollback procedure | Staging security regression and rollback rehearsal |
| SEC-16 | Outage or compromised source | Last known good validated records; source staleness display, alert maintainers, disable affected source/feature safely | Test failed ingestion, corrupt snapshots, API outages and different coverage periods. Verify gaps never imply clean history or current closure |
| SEC-17 | Incident response | SECURITY.md private disclosure contact; triage, contain, revoke/rotate, repair, notify as applicable and document incident | Tabletop exercise before public release |
| SEC-18 | Feedback privacy | Store only submitted record IDs, reason, version, optional details/evidence; exclude other compared locations and automatic page data; redact sensitive content; defined access/retention/deletion | Payload review and restricted access tests; retention policy before release |
| SEC-19 | Edge bypass / volumetric DDoS | Managed edge/WAF, all public routes through protected gateway, private/authenticated origin, trusted proxy headers | Verify alternate origin hostnames/IPs/ports fail; spoofed proxy headers rejected; review provider DDoS configuration |
| SEC-20 | Gateway validation bypass | Go independently validates size, method, content type, schema, semantics and authorization; strict decoder and bounded work | Send invalid requests through gateway and directly to isolated backend test harness; assert rejection at both layers |
| SEC-21 | Distributed resource and cost exhaustion | Global budgets plus per-route/IP limits, concurrency/pool/deadline caps, quota cutoffs, emergency disable, bounded caching | Controlled synthetic multi-client load, quota exhaustion, circuit breaker, billing controls and recovery evidence |

Do not promise absolute anonymity: infrastructure receives ordinary network metadata and may retain it. Minimize and document provider logging, short-lived abuse controls and retention; do not claim protections that cannot be verified. Prefer aggregate service health metrics rather than user tracking. Rate limiting is not a reason to retain consumer lookup history.

## 6. Security development lifecycle
Design: threat model, data flow and permissions review per feature. Implement: secure defaults, code review, tests. CI: lint, unit/integration, dependency/secret scanning (e.g. govulncheck, npm ecosystem audit, static analysis), generated SBOM, pinned workflows and least privilege. Pre-release: E2E attack cases, API negative tests, synthetic privacy checks, load tests, production configuration review, restore/rollback test and policy review. Block release on unresolved exploitable critical/high vulnerabilities; record any lower severity risk acceptance with owner and mitigation. Re-evaluate dependencies periodically and on reports. This is a proposed self-maintained program, not external penetration-test certification.

## 7. Operational and governance controls
Provider selection must support protected ingress and origin isolation, budget cap or graceful cutoff, restricted DB access, TLS, encrypted backups, minimum logging, scoped secrets and portable exports. Verify actual free-tier limitations (cold starts, storage, scheduling, backup). Use separate identities for CI, ingestion, API read, feedback, reviewers and migrations. Store audit records for corrections/security operations without consumer lookup activity. Maintainer-led governance proposed, community PRs reviewed before merging; no direct production access. Publish SECURITY.md, PRIVACY.md, contribution guides, data and correction policies. Apache-2.0 code license; data terms independent.

## 8. References (security baseline)
- Chrome extension security: https://developer.chrome.com/docs/extensions/develop/security-privacy/stay-secure
- Chrome messaging: https://developer.chrome.com/docs/extensions/develop/concepts/messaging
- Chrome Web Store policies: https://developer.chrome.com/docs/webstore/program-policies/policies/
- Chrome limited use: https://developer.chrome.com/docs/webstore/program-policies/limited-use
- OWASP API Security Top 10: https://api-security.owasp.org/editions/2023/en/0x00-header/
- Cloudflare DDoS protection (candidate): https://developers.cloudflare.com/ddos-protection/
- Cloudflare WAF rate limiting (candidate): https://developers.cloudflare.com/waf/rate-limiting-rules/
- GitHub Actions secure use: https://docs.github.com/en/actions/reference/security/secure-use

## 9. Open decisions
Provider selection (including edge/gateway plan, origin authentication mechanism and quota support), actual budgets and data size, exact rate limits/TTL, abuse-state retention, feedback retention, maintainer identity solution, raw retention, source-specific severity rules and stale thresholds are implementation validation items. No actual security tests, deployment or legal policy approval have occurred.
