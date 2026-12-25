# Bay Area data source inventory and feasibility

**Version:** 0.5 | **Date:** 2026-12-25 | **Status:** Santa Clara published terms reviewed. Other authorities preliminary. No sample ingestion or measured coverage.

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

**[Issue #2](https://github.com/martingzh/restaurant-food-safety/issues/2) review, 2026-12-25.** Source inventory and schema observations date to 2026-12-22. The strongest case for reuse concerns individual County facts. No samples were collected, records requested or retention policy adopted.

**Maintainer decision, 2026-12-25.** For the free Chrome extension, use published terms to assess the four public DEH feeds. Do not seek separate written permission from the County. No such requirement was found in the reviewed sources. How Tyler's general terms apply to exports and API access remains unresolved. Sampling, recurring collection and publication still require project approval.

The County of Santa Clara Department of Environmental Health (DEH) oversees [retail food safety](https://data.sccgov.org/stories/s/Ensuring-Food-Safety-in-Santa-Clara-County-by-Part/s6j5-3xd2/) across Santa Clara County, including restaurants, markets, schools, events, trucks and carts. This describes regulatory scope. Inclusion of every facility type, municipality or special jurisdiction (including airports) in each source remains unverified.

#### What the published rules support

**Records access.** The [California Public Records Act, §§7922.570–585](https://leginfo.legislature.ca.gov/faces/codes_displayText.xhtml?article=3.&chapter=1.&division=10.&lawCode=GOV&part=3.&title=1.) provides for requests for identifiable, nonexempt electronic records. Extraction or programming can incur charges. Agencies need not reconstruct unavailable electronic records. These provisions establish no recurring API service.

**Open data.** [Government Code §7922.680](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202120220AB473) requires a qualifying local agency that voluntarily posts public records on a resource it calls open data to make them downloadable, machine-readable and free of charges and restrictions impeding reuse or redistribution. The [County identifies its Socrata portal as open data](https://data.sccgov.org/stories/s/Open-Data-in-Santa-Clara-County/eujc-kz27/). Voluntary posting of each dataset remains unconfirmed. Do not assume this rule covers the separate SCCDineOut site or records supplied on request.

**Facts and expression.** [Individual facts](https://www.copyright.gov/register/tx-databases.html) can be separated from protected writing or original selection and arrangement. The federal government exclusion in [17 USC §105](https://www.copyright.gov/title17/92chap1.html) does not automatically cover [local government works](https://www.copyright.gov/comp3/chap300/ch300-copyrightable-authorship.pdf#page=38). This favors independently formatting dates, codes and outcomes over reproducing narratives, photos or whole reports. Copyright alone does not resolve access terms, attribution or privacy.

The [open data portal](https://data.sccgov.org/) links to the [County terms](https://www.santaclaracounty.gov/terms-of-use). The [acceptable use policy, §§2–5](https://www.santaclaracounty.gov/county-santa-clara-acceptable-use-policy) generally treats County information as public domain unless marked otherwise and allows lawful copying and distribution. **Prohibited** uses include unauthorized access, disruption and using third-party material without the owner's required permission. The [security policy](https://www.santaclaracounty.gov/county-santa-clara-security-policy) also bars bypassing controls.

The catalog metadata below reported read access and no dataset license. Preserve the provider, source URL, version and review date. No mandatory credit format was found. The [County disclaimer, §§A–D](https://www.santaclaracounty.gov/county-santa-clara-disclaimers-policy) warns of changes without notice and includes indemnification for claims and expenses to the extent allowed by law. Its application to each service and the exposure this creates need maintainer review.

#### Download method and unresolved terms

- The [County signup page](https://data.sccgov.org/signup) references [Tyler's terms](https://www.tylertech.com/terms). Under “Restrictions on Use” the general terms restrict automated **and manual** copying or monitoring, personal data collection and certain uses of information about others. Conflicting service-specific terms take precedence. Free distribution or manual export alone does not resolve this.
- The [Data & Insights agreement](https://www.tylertech.com/client-terms/data-insights-software-as-a-service-license-agreement) assigns public data licensing to the client. It describes the vendor–client relationship. It does not prove which agreement the County signed or establish a public user's exception to Tyler's restrictions.
- [SODA3 guidance](https://support.socrata.com/hc/en-us/articles/43491231777047-Using-the-SODA3-API) documents full public exports at `https://data.sccgov.org/api/v3/views/{id}/export.csv` without authentication. Queries and filtered exports require authentication or an app token. [Throttling](https://dev.socrata.com/docs/app-tokens.html) can return HTTP 429. No numeric County quota or express override of the copying restriction was verified. No export was tested.

#### Recommendations by source

Each row uses the evidence above and the linked source notices. **Conditional** means the County terms and open-data rule support the use if applicable, subject to lawful acquisition, field rights and privacy. **Unknown** means evidence is insufficient. **Hold** is a project recommendation pending review. A documented export is a technical capability.

| Source and provider | One-time / recurring access | Retention after expiry | Transformation | Public API | [#5](https://github.com/martingzh/restaurant-food-safety/issues/5) now |
|---|---|---|---|---|---|
| DEH [BUSINESS](https://data.sccgov.org/api/views/vuw7-jmjk) and [FEED_INFO](https://data.sccgov.org/api/views/itys-r3sp) | Hold both | Conditional facts | Conditional IDs and feed dates | Conditional facility facts, exclude contacts | Check identity and freshness fields |
| DEH [INSPECTIONS](https://data.sccgov.org/api/views/2u2d-8jej) and [VIOLATIONS](https://data.sccgov.org/api/views/wkaa-4ccv) | Hold both | Conditional facts | Conditional dates, codes and results | Conditional summaries, narrative rights unknown | Plan joins |
| DEH [facility reports](https://eservices.sccgov.org/facilityinspection) and [closure list](https://eservices.sccgov.org/facilityinspection/Closure/) | Manual viewing only, bulk route unknown | Unknown | Unknown | Unknown | Consult official pages only |
| Consumer and Environmental Protection Agency (CEPA) [2017 inspections](https://data.sccgov.org/api/views/vip6-hb5z) and [2017 closure reasons](https://data.sccgov.org/api/views/pd7p-fb62) | Hold both | Conditional facts | Conditional dates and scores | Reason text and operator identity unresolved | Check historical fields |
| CEPA Information Services [2018](https://data.sccgov.org/api/views/c9cs-92dy), [2019](https://data.sccgov.org/api/views/ifjh-c2wb) and DEH Information Services [2020](https://data.sccgov.org/api/views/qgpi-33gi), [2021](https://data.sccgov.org/api/views/4k9d-9aaq) restaurant inspections | Hold both | Conditional facts | Conditional dates and scores | Conditional facts after operator verification | Check historical fields |

**Private sample.** After [#4](https://github.com/martingzh/restaurant-food-safety/issues/4), resolve the access terms and indemnification risk with the maintainer. Prefer one bounded sampling run with field selection per approved dataset. Propose facility and inspection IDs, dates, results, scores, violation codes, critical flags and feed version. Omit phone numbers, emails, comments and precise coordinates. Review identifying fields separately for operator tests. Agree on size, access, expiry and deletion of local copies before collection. A full download to avoid authentication would collect unnecessary fields.

**Recurring collection and publication.** Obtain separate decisions on scheduled access, limits, retention and public fields. A private test settles none of these. Require a supported route, bounded retries, verified operator, coverage, corrections and provenance before publication. If original finding text cannot be retained as envisaged in [the architecture](ARCHITECTURE.md), escalate that conflict. No confirmed prohibition yet rules out scheduled ingestion into the project database.

#### Published coverage

The [DEH feed description](https://data.sccgov.org/stories/s/SCC-DEH-Food-Facility-Inspections-Data/8ptb-6646/) describes daily updates to all four datasets and a rolling two-year snapshot under FEED_INFO. It provides no independent continuity guarantee. [SCCDineOut](https://eservices.sccgov.org/facilityinspection) warns of possible lag and dates its inspection data. It gives no separate closure or reopening refresh schedule.

| Record | Stated history and cadence | What remains unverified |
|---|---|---|
| Inspections | Daily feed, two-year snapshot described above | Actual dates and gaps. A red result records a closure at inspection time. |
| Violations | Same daily feed, no separate window stated | No event date in the violation schema. Verify `VIOLATIONS.inspection_id` against `INSPECTIONS.inpsection_id` (displayed as `inspection_id`) before assigning dates. |
| Closures | [Closure list](https://eservices.sccgov.org/facilityinspection/Closure/) states six months of activity, cadence unknown | Completeness and older unresolved orders. A red result alone cannot establish current status. |
| Reopenings | Reopen dates appear alongside listed closures, independent window and cadence unknown | A blank date establishes neither ongoing closure nor reopening. |

**Archives.** The annual inspection tables above have placard and score fields but no violation details or reopening dates. The 2017 closure table lists suspension date, facility name and reason. No update schedule, intervening archive establishing a third consecutive year, or complete register of outstanding orders surfaced in the [County catalog](https://data.sccgov.org/browse?q=inspection). The [DEH public records process](https://deh.santaclaracounty.gov/i-want/request-public-records) is a possible route for older orders, subject to separate approval and review of any response.

**Corrections and withdrawals.** [California Health and Safety Code §113725.3(a), (c), (e)](https://leginfo.legislature.ca.gov/faces/codes_displayText.xhtml?article=&chapter=1.&division=104.&lawCode=HSC&part=7.&title=) covers online inspection reporting, including major violations and applicable closure periods. It requires correction within 48 hours **after the enforcement agency determines a material error**. This gives no deadline from a consumer complaint and no guarantee of propagation to each feed. No source-specific correction log or withdrawal signal was found for any of the four record types.

**Coverage decision.** Seek three years each for inspections and violations. Neither meets the [two-year minimum](PRD.md#historical-coverage) on verified evidence yet. After authorization, #5 must measure both independently, report closure and reopening ranges separately and escalate short or unverified core coverage before enabling Santa Clara.

#### How the same cases affect retention

These are paper scenarios for the scheduled importer, database and API. No consumer lookup triggers a County request.

- **Inspection.** A private test could join an inspection date to a critical code. For public display, verify the operator and retain the source ID, version, date, original classification and permitted supporting evidence. BUSINESS lacks operator periods. A matching address alone cannot establish continuity. If the row ages out, distinguish expiry from withdrawal. If DEH later corrects the code, verify and apply the change, invalidate cached results and reconcile corrections before republishing a restored backup.
- **Closure.** An eight-month-old closure may fall outside the six-month list. Preserve a verified unresolved order for its operator without asserting current closure. Under [§114405](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=HSC&sectionNum=114405.), suspension and revocation have different permit remedies. Verify the order and any resolution. A permit change alone supplies no reopening date. A later official reopening belongs with the original event after identity checks. Never transfer it to a successor.

| Option under review | After expiry and during recovery | Privacy, correction and cost |
|---|---|---|
| Minimal | Keep approved facts and supporting evidence. Discard raw input after validation. Cannot replay missing fields. | Least exposure. Check that evidence still supports disputed findings and corrections. |
| Hybrid | Also keep restricted snapshots temporarily. Replay within the approved period, then rely on retained evidence. | More exposure. Enforce expiry across backups and prevent replay of superseded facts. |
| Complete archive | Retain original inputs long term for reprocessing. Old files cannot establish later outcomes. | Highest exposure. Requires rights to all retained content and a way to handle corrections, withdrawals and deletion across every copy. |

**Cost illustration.** If one compressed full snapshot is 100 MB per day, raw storage after import is zero for minimal, 3 GB for a hypothetical 30-day hybrid and 36.5 GB per 365 days for a complete archive. Decimal units exclude normalized records, indexes, backups and deduplication. Neither size nor duration is a measured value or approved limit.

**Decision for the maintainer.** Compare minimal evidence against the need to replay disputed records. Short-term replay could justify hybrid storage if permitted. A complete archive would need a demonstrated long-term need and rights covering original content. No duration beyond feed expiry was established. Keep the baseline architecture unless a confirmed restriction prevents it from meeting requirements.

#### Optional questions for the County (unsent)

Contacting the County or requesting records requires separate maintainer authorization.

1. Is there a documented export for closures and reopenings? What access limits apply?
2. How does DEH communicate corrections, withdrawals, operator changes and deletion instructions, including for archived records?
3. Are three consecutive years of inspections and violations, older outstanding orders, reinstatements and reopening dates available with stable identifiers? Which facilities or jurisdictions are excluded?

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
