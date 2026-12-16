# Staged development and release roadmap

**Version:** 0.3 | **Date:** 2026-12-15 | **Status:** Proposed implementation sequence; no phases completed

Each phase includes security design, implementation, negative tests and evidence review. No phase is complete solely because the happy path works. See PRD.md for product gates and ARCHITECTURE.md for the security matrix. No calendar estimates or hosting commitments are assumed.

| Phase | Deliverables | Exit gate |
|---|---|---|
| 0 — Technical feasibility | Santa Clara source capability report, identity fixtures, local sizing, website policy review, threat model and proposed deployment ADR | Authorized access and reuse, verified coverage under the PRD, one named viable automatic integration with documented policy evidence, measured storage and load, and a proposed ADR documenting origin isolation feasibility, abuse controls and spending limits within budget. Maintainer reviews the evidence before Phase 1 |
| 1 — Data foundation | Go connectors, canonical PostgreSQL schema, staged ingestion, deterministic normalization/classification, source provenance, conservative matching, correction persistence | Idempotency, stale/outage, malicious source, role isolation, parameterized queries and restore tests pass; benchmark matching fixtures |
| 2 — Private Chrome build | Proposed WXT/TS/React client, framework-neutral core, one approved site adapter, inline placement where allowed, separately permitted floating fallback, manual search and filtering, optional permissions, feedback UI, hosted API | E2E navigation, no stale cross-restaurant reports, hostile DOM/message tests, revocation and manual search without page access, minimal permissions, privacy network/log review, protected ingress prototype and independent Go validation, API abuse controls |
| 3 — Extensibility validation | Second authority (San Francisco preferred), shared connector abstractions, source coverage metadata, classification differences, verified correction workflow | Second authority works without core rewrite; source/license verified; matching and ownership-change tests pass; private beta feedback reviewed |
| 4 — Public release readiness | Production configuration, accessibility, privacy and security policies, contributor guides, Apache-2.0 license, store listing, security/quality testing | All PRD gates met; no unresolved exploitable critical/high vulnerabilities; backup/restore, rollback, origin-bypass, controlled load/abuse, quota cutoff and incident exercise complete; approved site policies and store review |
| 5 — Incremental expansion | Additional Bay Area authority and website adapters; Firefox/Edge/Safari support when practical; improved freshness | Each source/site/browser independently passes data, permission, policy, privacy and security gates; stay within approved budget |

## Security gates on every pull request and release
- Design changes that alter trust boundaries, permissions, data collection or endpoint access require threat-model review.
- CI checks: unit/integration tests, lint/type checks, dependency scanning, secret scanning, static analysis, lockfiles and pinned actions. Production credentials unavailable to untrusted contributor workflows.
- Feature-specific negative tests: hostile pages, forged messages, invalid input, unauthorized writes, abuse/quota limits, source poisoning, incorrect attribution and privacy leakage.
- Release: review SBOM/dependency findings, manifest and permissions, provider logs, TLS, trusted proxy configuration, origin isolation, role grants, backups, global quota and spending protections, incident process and rollback; document unresolved risks and their owner. No unresolved exploitable critical/high vulnerabilities.

## Before exposing an API

Keep public reads and restricted feedback writes separate. Require an authenticated origin behind a managed edge/WAF and gateway, with route and method allowlists, request bounds, endpoint and global quotas, independent Go validation, concurrency limits and scoped database roles. Verify origin isolation, trusted forwarding headers, quota cutoff, emergency disable and spending controls in authorized local or staging environments. Never expose an unprotected development origin.

## Tracking and review

[GitHub Issues](https://github.com/martingzh/restaurant-food-safety/issues) holds actionable work. The maintainer uses GitHub Projects for status and priority under [AGENTS.md](../AGENTS.md#9-backlog-and-continuous-improvement). New work enters Inbox. Only the maintainer approves Ready. Link verification and independent review evidence to the issue and proposed PR. Keep vulnerabilities and private feedback out of public issues.

## Budget and governance
Start at $0/month, target initial ceiling of $10/month. No upgrade without maintainer approval. Provider selection waits for measured data and load. The maintainer approves consequential decisions. Review community contributions and restrict production access. Operational health metrics are aggregate and do not retain consumer lookup history.

## Outstanding decisions
Project name, hosting provider, measured data size, authorized automated integrations, verified reuse terms, edge/gateway provider capabilities, origin authentication, precise rate limits and retention, severity mapping, feedback response capacity and exact additional authority remain open. Record these in ADRs or source inventory as evidence becomes available.

## Phase 0 evidence and handoff

Verify the [history requirements](PRD.md#historical-coverage) for each feed. Document any differences between closure and reopening periods. A shortfall in inspection or violation coverage requires a maintainer decision. For each candidate site, record the [permitted operations and placements](PRD.md#website-eligibility). A hypothetical partner or a synthetic page alone cannot establish eligibility.

Use an approved disposable schema for sizing. Record the data window, hardware, workload, failure cases and reproducible results. Distinguish local measurements from projected demand and deferred deployment checks. Run negative tests on every exercised path. If evidence rules out a required capability, stop dependent work and report the decision needed.

Treat PRD.md as product scope, ARCHITECTURE.md as the technical/security baseline, DATA_SOURCES.md as an unverified candidate inventory, and this file as the implementation sequence. Start with Phase 0: produce a source capability report, measured sizing, labeled entity-resolution fixtures, a deployment/edge feasibility ADR and a threat model. Do not provision infrastructure, enable automatic integrations, publish data or deploy publicly before the corresponding approval and validation gates. Use synthetic or authorized fixtures; no production secrets or consumer data. Keep decisions and evidence in the repository; ask the maintainer before changing product scope, privacy or budget.
