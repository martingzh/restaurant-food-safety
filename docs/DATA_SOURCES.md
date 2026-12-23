# Bay Area data source inventory and feasibility

**Version:** 0.5 | **Date:** 2026-12-22 | **Status:** Santa Clara published terms reviewed. Other authorities preliminary. No sample ingestion or measured coverage.

## 1. Geographic scope and staged plan
The eventual scope is all nine Bay Area counties. Regulatory authority boundaries must be verified separately (Berkeley operates independently of Alameda County; other special jurisdictions, including airport or municipal authorities, require investigation). Public launch requires Santa Clara and at least one additional validated authority, preferably San Francisco. No claims of county-wide coverage until verified.

| Authority | Candidate official source | Preliminary feasibility / next step |
|---|---|---|
| Santa Clara | [Feed description](https://data.sccgov.org/stories/s/SCC-DEH-Food-Facility-Inspections-Data/8ptb-6646/), [SCCDineOut](https://eservices.sccgov.org/facilityinspection) | [Rights and coverage review](#santa-clara-rights-and-coverage). Resolve sampling conditions before measuring continuity or joins. |
| San Francisco | [DataSF](https://data.sf.gov/d/tvy3-wexg), [inspection lookup](https://inspections.myhealthdepartment.com/san-francisco) | Strong candidate; monthly publication previously identified; verify historical range, closures, permit fields and license |
| Berkeley | [Inspection dataset](https://data.cityofberkeley.info/Health/Restaurant-Inspections/izax-e46a) | Structured candidate; validate current publication, completeness, closure records and municipal boundary |
| Marin | [Open data](https://data.marincounty.gov/), [inspection portal](https://cdaportal2.marincounty.org/FoodInspectionSearch) | Promising; verify current machine-readable endpoints and complete event coverage |
| Sonoma | [Inspection dataset](https://data.sonomacounty.ca.gov/d/8r44-w5qd) | Promising; verify schema, current publication, closure and permit records |
| San Mateo | [MyEHS](https://smchealth.org/division/divisions/environmental-health-services/my-ehs-portal/), [open data](https://data.smcgov.org/) | Investigate current authorized bulk export and whether open-data catalog is current |
| Contra Costa | [Inspection search](https://hsdmobile.cchealth.org/ffinspectionsearch/) | Search portal identified; verify authorized bulk feed, history and closure reconciliation |
| Napa | [Inspection program](https://www.napacounty.gov/1912/Food-Facility-Inspections) | Portal identified; verify bulk data and operator continuity |
| Solano | [Environmental Health](https://www.solanocounty.gov/government/resource-management/environmental-health), [Accela portal](https://aca-prod.accela.com/SOLANOCO/GeneralProperty/PropertyLookUp.aspx?TabName=APO&isFoodFacility=Y) | Verify authorized export or documented API, source IDs and historical coverage |
| Alameda (excluding Berkeley) | [Inspection program](https://health.alamedacountyca.gov/program/food-safety-program-inspection-results/) | Previously identified system migration / unavailable online results; recheck current availability or request official export |

This inventory consolidates earlier discovery findings, not a fresh verification of every link or current system status. Socrata/SODA is a promising reusable connector for multiple open data portals; verify each endpoint, schema, pagination and terms. Publicly viewable does not necessarily mean bulk access or redistribution is allowed. No access-control bypass or unauthorized scraping.

### Santa Clara rights and coverage

**Reviewed 2026-12-22 for [#2](https://github.com/martingzh/restaurant-food-safety/issues/2).** This date applies to all evidence below. [#5](https://github.com/martingzh/restaurant-food-safety/issues/5) can inspect public documentation and schemas and consult public reports manually. **Hold sample downloads, storage, normalization and publication** pending the decisions below. This review used published sources only. No samples were collected or records requested.

The County of Santa Clara Department of Environmental Health (DEH) oversees [retail food safety](https://data.sccgov.org/stories/s/Ensuring-Food-Safety-in-Santa-Clara-County-by-Part/s6j5-3xd2/) across Santa Clara County, including restaurants, markets, schools, events, trucks and carts. This describes regulatory scope. Inclusion of every facility type, municipality or special jurisdiction (including airports) in each source remains unverified.

#### Access and reuse

The [open data portal](https://data.sccgov.org/) links to the [County terms](https://www.santaclaracounty.gov/terms-of-use). The [acceptable use policy, §§2–5](https://www.santaclaracounty.gov/county-santa-clara-acceptable-use-policy) generally treats County information as public domain unless marked otherwise and allows lawful copying and distribution. **Prohibited** uses include unauthorized access, disruption and using third-party material without the owner's required permission. The [security policy](https://www.santaclaracounty.gov/county-santa-clara-security-policy) also bars bypassing controls.

The linked catalog metadata reports read access and no specific license for the datasets below. Preserve the listed provider, source URL and review date. No mandatory credit format was found. The [County disclaimer, §§A–D](https://www.santaclaracounty.gov/county-santa-clara-disclaimers-policy) covers accuracy, changes without notice and indemnification. It identifies SCCgov.org as affiliated, but application of the portal's reuse terms to SCCDineOut reports is unconfirmed.

| Source and provider | Bulk access | Retention | Transformation | Redistribution | #5 can do now |
|---|---|---|---|---|---|
| DEH [BUSINESS](https://data.sccgov.org/api/views/vuw7-jmjk), [INSPECTIONS](https://data.sccgov.org/api/views/2u2d-8jej), [VIOLATIONS](https://data.sccgov.org/api/views/wkaa-4ccv), [FEED_INFO](https://data.sccgov.org/api/views/itys-r3sp) | Export documented, bulk permission unconfirmed | Conditional copy, duration unspecified | Unknown | Conditional | Compare schemas and plan joins |
| DEH [facility reports](https://eservices.sccgov.org/facilityinspection) and [closure list](https://eservices.sccgov.org/facilityinspection/Closure/) | Unknown, no documented bulk route found | Unknown | Unknown | Unknown | Manual reference only |
| Consumer and Environmental Protection Agency (CEPA) [2017 inspections](https://data.sccgov.org/api/views/vip6-hb5z) and [2017 closure reasons](https://data.sccgov.org/api/views/pd7p-fb62) | Export documented, bulk permission unconfirmed | Conditional copy, duration unspecified | Unknown | Conditional | Check historical fields |
| CEPA Information Services [2018](https://data.sccgov.org/api/views/c9cs-92dy), [2019](https://data.sccgov.org/api/views/ifjh-c2wb) and DEH Information Services [2020](https://data.sccgov.org/api/views/qgpi-33gi), [2021](https://data.sccgov.org/api/views/4k9d-9aaq) restaurant inspections | Export documented, bulk permission unconfirmed | Conditional copy, duration unspecified | Unknown | Conditional | Check historical fields |

**Conditional** applies only to lawful copies of County material with no contrary notice. **Unknown** means the reviewed sources do not settle the operation. Neither status approves project use. For each catalog ID above, [Socrata documents](https://dev.socrata.com/docs/endpoints.html) the export pattern `https://data.sccgov.org/api/v3/views/{id}/export.csv` and authenticated or token-based queries. No export was tested or recurring access terms confirmed.

**Before sampling**, the maintainer must review the indemnification risk and confirm the applicable terms, approved access method and limits, permitted fields, local retention period and basis for normalization. Exclude unverified third-party content and unnecessary personal information, especially free text. Decide redistribution separately before sharing samples or reports. Do not scrape SCCDineOut or contact DEH without authorization.

#### Published coverage

The [DEH feed description](https://data.sccgov.org/stories/s/SCC-DEH-Food-Facility-Inspections-Data/8ptb-6646/) describes daily updates to all four datasets and a rolling two-year snapshot under FEED_INFO. It provides no independent continuity guarantee. [SCCDineOut](https://eservices.sccgov.org/facilityinspection) warns of possible lag and dates its inspection data. It gives no separate closure or reopening refresh schedule.

| Record | Stated history and cadence | What remains unverified |
|---|---|---|
| Inspections | Daily feed, two-year snapshot described above | Actual dates and gaps. A red result records a closure at inspection time. |
| Violations | Same daily feed, no separate window stated | No event date in the violation schema. Verify `VIOLATIONS.inspection_id` against `INSPECTIONS.inpsection_id` (displayed as `inspection_id`) before assigning dates. |
| Closures | [Closure list](https://eservices.sccgov.org/facilityinspection/Closure/) states six months of activity, cadence unknown | Completeness and older unresolved orders. A red result alone cannot establish current status. |
| Reopenings | Reopen dates appear alongside listed closures, independent window and cadence unknown | A blank date establishes neither ongoing closure nor reopening. |

**Archives.** The annual inspection tables above have placard and score fields but no violation details or reopening dates. The 2017 closure table lists suspension date, facility name and reason. No update schedule, intervening archive establishing a third consecutive year, or complete register of outstanding orders surfaced in the [County catalog](https://data.sccgov.org/browse?q=inspection). The [DEH public records process](https://deh.santaclaracounty.gov/i-want/request-public-records) is a possible route for older orders, subject to separate approval and review of any response.

**Corrections and withdrawals.** For all four record types, the County disclaimer allows for changes or removal without notice. No source-specific correction log, withdrawal signal or timing commitment was found. Verify changes against official evidence. Expiry or disappearance alone proves no withdrawal or resolution. Preserve verified older unresolved orders for the correct operator. BUSINESS lacks operating periods, so matching an address alone is insufficient.

**Coverage decision.** Seek three years each for inspections and violations. Neither meets the [two-year minimum](PRD.md#historical-coverage) on verified evidence yet. After authorization, #5 must measure both independently, report closure and reopening ranges separately and escalate short or unverified core coverage before enabling Santa Clara.

## 2. Per-source acceptance checklist
- [ ] Confirm responsible authority, geographic boundaries, facility types, mobile units and gaps.
- [ ] Document the official URL, approved access method, terms, license and attribution. Record dated evidence for bulk access, retention, transformation and redistribution separately.
- [ ] Verify dates, continuity, gaps, publication cadence and corrections for each record type. Distinguish rolling expiry from withdrawal or outage. Apply the [PRD coverage rules](PRD.md#historical-coverage).
- [ ] Identify stable establishment and event IDs, operator/permit periods, names, addresses, suite numbers, mobile identifiers and official report links.
- [ ] Map official grades, classifications, violation descriptions, closure reasons and reopenings separately. Record whether the source explicitly designates repeat findings. Keep the original classification and its evidence. Check for older unresolved orders independently. Missing events cannot prove a clean history, current closure or reopening.
- [ ] Verify whether permit status is authoritative, current and safe to display. No inference from a missing record.
- [ ] Measure counts, raw/normalized/compressed bytes, DB index size, import time, update volume, and estimated read load.
- [ ] Test paginated fetch, schema drift, duplicate records, missing rows, corrections, hostile input, source outages and rollback.
- [ ] Document the official names and aliases, addresses, suites, permit IDs and operator periods available for distinguishing candidates. Measure missing fields. Use labeled selected-text and manual-search fixtures for chains, shared addresses, food trucks, renames and operator changes. Include cases requiring refinement or abstention.
- [ ] Publish source capability matrix and known limitations; only enable validated fields and geography.

## 3. Proof-of-concept outputs
For Santa Clara, use authorized samples and report counts and gaps by period and record type. Seek three years of inspections and violations, accepting at least two verified years of each. Document any shorter closure and reopening windows independently, including unknown dates and unavailable feeds. Preserve verified older unresolved orders. Measure storage and indexes on an approved disposable PostgreSQL schema. Separate measured local read performance from estimated consumer demand. Determine if source IDs reliably join inspection, violation, facility and closure datasets. Record data freshness, missingness, duplicates, corrections and operator ambiguity. Validate official links and license. Produce a normalized sample, deterministic classification mappings and a labeled matching fixture set. Repeat for the second authority in Phase 3 to demonstrate schema independence.

No dataset sizes, matching precision or hosting costs have been measured yet. Do not select a production hosting plan or promise comprehensive coverage until the proof of concept is complete.

## 4. Security and data integrity
Use approved source hosts, HTTPS, constrained redirects, bounded time/size/decompression and strict schema checks. Treat official text as untrusted input and render it safely. Stage data, preserve provenance, verify anomalies and publish atomically. Separate source-level failures. Store raw data only as needed and allowed. Review data publication for private or irrelevant fields; expose only approved public fields. Keep verified corrections audited and distinct from official findings. See ARCHITECTURE.md for security tests and threat model.

Selected and typed queries are transient search inputs. The published establishment identities and historical associations come from official records and verified corrections. Evaluate candidate retrieval independently of record attribution.

## 5. Separation from the public request path
Government fetching runs only in a separately authorized scheduled ingestion workload; consumer lookup and feedback requests never initiate arbitrary fetches or government API calls. Restrict ingestion egress to approved sources, validate redirects and bound request/decompression time and size, and keep ingestion credentials separate from API credentials. Source-specific rate limits and retries must not consume the public API resource budget. Include upstream failure, malicious data and source schema drift tests in Phase 0/1.
