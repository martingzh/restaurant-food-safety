# Phase 0 threat model and privacy assessment

**Design review, 2026-12-27.** [Issue #4](https://github.com/martingzh/restaurant-food-safety/issues/4) asks whether the proposed system can protect diner activity, official records, private corrections, release credentials and the operating budget. The walkthroughs below trace synthetic cases through the documented design. Runtime controls, provider settings and sample handling still need evidence. The maintainer decides whether to authorize a sample and, separately, whether Phase 1 may start.

The [product requirements](PRD.md), [selection decision](adr/0001-selection-search.md), [architecture](ARCHITECTURE.md), [source review](DATA_SOURCES.md) and [draft privacy policy](../PRIVACY.md) establish the boundaries below. Revisit the assessment when a source, permission, endpoint, provider or retention practice changes.

## Where data crosses a boundary

| Path and authority | Minimum data and privilege | Lifetime, access and disposal |
|---|---|---|
| Webpage → Chrome menu → worker → invoking window’s panel | A page can supply misleading or private text. Accept only an eligible native gesture, bounded selection and local window/session routing. Ignore page, link, frame and tab URLs. No page reads or navigation monitoring. | Keep the handoff local and transient. Discard rejected, failed or superseded commands. Worker restart must not replay them. |
| Panel → managed edge/gateway → Go search or report → read-only database role | Send validated selected text, or explicitly submitted manual identifiers and optional chosen geography. A confirmed candidate authorizes a canonical facility ID read. Validate independently in Go. Send no comparison list, cookies or user identifier. | Panel memory holds candidates and confirmed entries. Remove, clear or close discards the affected entries. Shared cache may hold bounded public reports by facility and data version. Invalidate corrected reports. No persistent client or service lookup history. |
| Network → edge, origin and provider operations | A provider sees network metadata. An IP plus a report path can identify a diner’s lookup even without a request body. Limit operator access and collect aggregate health metrics. | Disable body, query, full path/ID and identifying error or trace logs across layers. Separate short-lived abuse counters from lookups. Verify retention, export, deletion and provider-controlled logs before launch. |
| Official source → isolated importer → staging → canonical records | Importer alone fetches approved endpoints with bounded parsing. Validate identity, operating period, coverage and provenance before publishing. Separate ingestion, migration and read grants. | Preserve last valid records on failure. Raw retention and permitted fields require source-specific approval. Restrict encrypted backups, apply approved expiry and reconcile corrections on restore. |
| Diner → feedback insert → private review → verified correction | Preview IDs, version, reason and optional details/evidence about one selected record. No other locations, attachments or automatic URL fetch. Separate submit, review and publish privileges. | Restrict and redact submissions. Approve access, retention, backup expiry and deletion before accepting feedback. Draft privacy allows optional contact; decide its necessity and handling before collecting it. Keep correction provenance separate from diner activity. |
| Contributor → untrusted PR → CI → approved release | Treat contributor code and dependencies as untrusted. CI gets scoped read access; restrict publish, migration and administrative credentials to authorized workloads or maintainers. | Keep secrets out of artifacts and logs. Scope, expire or rotate credentials; restrict release evidence, security audit records and backups to their operational purpose. Review artifact and log retention before activation. |

## Synthetic walkthroughs and expected outcomes

1. **Selection.** A diner highlights “Example Café” in window A. Highlighting, navigation and dismissing the menu send zero requests. Invoking the menu hands text to A’s validated panel and causes exactly one search. Even a single candidate requires confirmation before the report read. A plausible private name may pass validation. Before install, explain precisely when text leaves the device; check store disclosures, consent and panel copy against the packaged extension.
2. **Rejected or stale delivery.** An editable field, oversized text, panel-open failure or an older handoff overtaken by a newer action produces zero searches for that command. Switching tabs or opening window B cannot redirect A’s results. Closing A clears its comparison; reopening starts empty and ignores pending replies. Closing cannot recall a submitted request.
3. **Manual lookup.** Open the toolbar panel, type a permit ID, choose a city and press Search. Typing sends nothing. The submitted query returns identity candidates only. Confirm two facilities in sequence and each report joins the comparison locally. Removing one must prevent a late reply from restoring it.
4. **Source failure.** An incomplete Santa Clara update contains a shared address and lacks reopening evidence. Quarantine the failed batch, keep the last valid publication with its date and coverage, and alert the ingestion operator. Neither a new operator’s identity nor a current closure follows from that address or missing date.
5. **Correction.** A diner previews a report about facility A while also comparing B. Only A’s submitted feedback enters private review. The reviewer checks official evidence before publishing a versioned correction, invalidates cached A and reconciles restored copies. Unverified submissions cannot change the public record.
6. **Outage.** If the database times out or global work limits are reached, bound work and return a neutral unavailable or throttled response. The panel must never imply a clean inspection. The operator checks aggregate failure counts and restores service within limits without reconstructing diner queries.

## Evidence register

Each row names the role responsible for producing evidence. The maintainer owns approval. Phase numbers follow the [roadmap](ROADMAP.md). All runtime evidence below is pending. Record sanitized results against the corresponding issue or PR. Report sensitive details through [private security reporting](../SECURITY.md).

| Control | Phase and owner | Negative check and evidence to retain |
|---|---|---|
| SEC-01 | 0 prototype / 2 extension | Render markup-like input as text; record fixture output and packaged CSP inspection. |
| SEC-02 | 0 / 2 extension | Reject unknown messages, senders and destinations before network access; retain assertion results. |
| SEC-03 | 0 / 2 extension | Inspect packaged permissions and exercise editable/unsupported pages; record zero page reads and manual fallback. |
| SEC-04 | 0 / 2 extension | Test two windows, reordered gestures, restart and immediate reopen; capture request counts and panel state. |
| SEC-05 | 2 / 4 operations | Reject invalid certificates and plaintext fallback; retain transport settings and isolated test results for service and DB. |
| SEC-06 | 1 data / 2 API | Submit mistyped and oversized fields; verify fixed parameterized query shapes, rejection and sanitized errors. |
| SEC-07 | 2 API | Exceed per-route budgets in controlled tests; record bounded work, cache growth, deadlines and 429 responses. |
| SEC-08 | 1 / 2 API | Attempt private review/write with read-only identity; record denials for every private operation. |
| SEC-09 | 1 data / 4 operations | Test prohibited grants and restricted DB reachability; record role matrix and encrypted backup restore. |
| SEC-10 | 0 sampling / 1 ingestion | Reject off-list redirects, malformed and partial batches; record unchanged valid publication and idempotent replay. |
| SEC-11 | 2 feedback | Submit duplicate or unsupported allegations; record throttling, private review and unchanged public version. |
| SEC-12 | 0 prototype / 2 extension and operations | Capture synthetic accepted and rejected flows, inspect provider logs for synthetic identifiers and compare disclosures to shipped behavior. |
| SEC-13 | Before implementation CI / 4 release maintainer | Review fork workflow permissions, pinned dependencies and secret isolation; retain scan results and release inventory. |
| SEC-14 | Before privileged operations / 4 maintainer | Review denied publisher access and rehearse revocation; retain redacted access and rotation evidence. |
| SEC-15 | 2 staging / 4 release maintainer | Reject unapproved release paths and rehearse rollback; retain artifact provenance and recovery result. |
| SEC-16 | 1 ingestion / 2 panel | Simulate stale feed and API timeout; retain last valid version and neutral display evidence. |
| SEC-17 | 4 maintainer | Tabletop a compromised publishing credential; record containment, notification decision and recovery gaps privately. |
| SEC-18 | 2 feedback / 4 maintainer | Inspect preview versus submitted fields and restricted reads; verify expiration/deletion including backup handling. |
| SEC-19 | Before API exposure / operations | In authorized staging verify origin access only through the protected gateway and trusted forwarding configuration; retain sanitized results. |
| SEC-20 | 2 API | Reject invalid method, size, type and semantics independently at gateway and isolated Go handler; record both outcomes. |
| SEC-21 | 0 sizing / before exposure / operations | Exercise aggregate quotas, bounded DB pool, emergency cutoff and recovery; retain measured cost assumptions and effective capacity settings. |

[#15](https://github.com/martingzh/restaurant-food-safety/issues/15) owns empirical Chrome 116 and current-version checks, including close detection and selection usability. Phase 0 document checks establish coverage of controls. Local measurements, staging configuration and release exercises establish their effectiveness at the indicated gates.

## Hosting screen before a provider decision

For the architecture’s candidate Cloudflare edge plus a managed Go origin and database, evaluate the exact plan and every public endpoint. An outbound tunnel is a candidate origin route. Verify that the origin has no independently reachable public route. WAF rate-limit features vary by plan; a per-client rule alone cannot demonstrate a service-wide work ceiling. Candidate remains unverified. [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) · [Rate limiting rules](https://developers.cloudflare.com/waf/rate-limiting-rules/)

Apply the same screen to an integrated managed gateway and private origin. Require evidence of origin isolation, independent Go validation, restricted DB networking and role grants, global and endpoint quotas, bounded capacity, emergency disable, and minimized provider logs including path IDs. For either configuration, list charges for rejected traffic, compute, storage, logs, backup and egress. A billing alert alone leaves exposure. Hold a candidate if mandatory controls or effective cutoff cannot be demonstrated within the $0 start and $10/month initial target. [#8](https://github.com/martingzh/restaurant-food-safety/issues/8) owns dated plan comparisons, measured assumptions from #7, residual costs and the proposed deployment ADR.

## Proposed private sample checklist for #5

Use this checklist for a single bounded run. The [source review](DATA_SOURCES.md#santa-clara-rights-and-coverage) records the maintainer’s decision to assess published terms. The checklist is a proposal; each collection decision belongs to the maintainer.

- Before fetching, resolve access terms and indemnification for the selected dataset and route. Record purpose, approved endpoint, reviewer and decision.
- Choose only fields needed for the test, such as facility and inspection IDs, dates, result, violation code, critical flag and feed version. Review identifying fields separately for operator tests. Exclude contacts, comments and precise coordinates.
- Specify datasets, row and byte ceilings, time limit, retry limit and stop conditions. Record the approved values before the run. Reject unexpected redirects, formats or schema changes.
- Name the authorized reader, restricted local location, any temporary copies and a deletion date. Exclude raw samples from Git, shared logs, sync and backups unless explicitly approved. On failure, inventory and remove partial files under the same rules.
- Record counts, gaps and join quality in sanitized evidence. Delete inputs, temporary exports and derived identifying rows at expiry, and record who verified deletion. Escalate unknown coverage or operator identity. Recurring collection, long-term retention and publication require separate decisions.
