# Bay Area data source inventory and feasibility

**Version:** 0.4 | **Date:** 2026-12-15 | **Status:** Preliminary discovery inventory; no bulk ingestion or licensing audit completed

## 1. Geographic scope and staged plan
The eventual scope is all nine Bay Area counties. Regulatory authority boundaries must be verified separately (Berkeley operates independently of Alameda County; other special jurisdictions, including airport or municipal authorities, require investigation). Public launch requires Santa Clara and at least one additional validated authority, preferably San Francisco. No claims of county-wide coverage until verified.

| Authority | Candidate official source | Preliminary feasibility / next step |
|---|---|---|
| Santa Clara | [Open data catalog](https://data.sccgov.org/stories/s/SCC-DEH-Food-Facility-Inspections-Data/8ptb-6646/), [business](https://data.sccgov.org/Environment/SCC_DEH_Food_Data_BUSINESS/vuw7-jmjk), [inspections](https://data.sccgov.org/Health/SCC_DEH_Food_Data_INSPECTIONS/2u2d-8jej), [closure portal](https://eservices.sccgov.org/facilityinspection/Closure/) | First candidate. Verify feed windows, joins, reuse rights and access to closure and reopening records separately |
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

### Santa Clara preliminary evidence

Reviewed December 15, 2026. The [county feed description](https://data.sccgov.org/stories/s/SCC-DEH-Food-Facility-Inspections-Data/8ptb-6646/) describes daily updates and a rolling two-year snapshot under FEED_INFO. The [closure portal](https://eservices.sccgov.org/facilityinspection/Closure/) lists six months of closure activity. These descriptions do not establish actual continuity, reopening coverage, operator identity or permission to retain and republish records. Check sanctioned exports and any authorized archives before claiming coverage.

The [inspection catalog](https://data.sccgov.org/Health/SCC_DEH_Food_Data_INSPECTIONS/2u2d-8jej) labels the inspection identifier `inspection_id` but lists `inpsection_id` as its API field. Verify the actual join against the authorized violation feed. The [business catalog](https://data.sccgov.org/Environment/SCC_DEH_Food_Data_BUSINESS/vuw7-jmjk) does not document operator periods. Seek evidence of continuity before attributing historical events.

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
