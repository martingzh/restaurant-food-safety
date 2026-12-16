# 0001. User-initiated inspection search in Chrome

**Status:** Accepted product direction in issue #14. Browser and data feasibility pending.

## Context and decision

A diner deciding where to eat needs the official inspection history for a particular location. The [listing feasibility review](https://github.com/martingzh/restaurant-food-safety/issues/3#issuecomment-7762985757) found no documented grant for the end-to-end automatic integration. Site-specific extraction and placements would also increase maintenance. Independent manual search works across sites but requires retyping or pasting the restaurant name.

Use Chrome’s native selection menu to prefill an editable draft in the native side panel. Pressing **Search** sends the submitted text and optional user-chosen geography to the project API. Manual search uses the same form. Show candidates with distinguishing information and require explicit facility selection before showing findings, even for a single candidate.

## Trade-offs and safeguards

The diner saves retyping and can edit an accidental selection before transmission. The extra steps require menu discovery, query review and location confirmation. A name can be unique in an incomplete dataset while identifying the wrong branch. Candidate confirmation and evidence-backed record attribution address different risks.

The design removes site adapters, site grants and page injection. Use only native Chrome APIs and the exact HTTPS API origin. Search and report traffic still require protected ingress, bounded server work and review of provider logs and cost. Update Store disclosures and verify the pre-install consent path. Keep selected text local until submission and treat it as untrusted. [Chrome context menu](https://developer.chrome.com/docs/extensions/reference/api/contextMenus) · [Chrome side panel](https://developer.chrome.com/docs/extensions/reference/api/sidePanel) · [Store disclosure requirements](https://developer.chrome.com/docs/webstore/program-policies/disclosure-requirements)

## Verification and reconsideration

Use an unpacked synthetic browser prototype to verify the menu gesture, window isolation, safe fallback and zero requests before submission. Use labeled records and volunteer tasks to measure identity retrieval and choice separately from official record attribution. Revisit the interaction if diners cannot reliably find or distinguish the intended location, Chrome lifecycle behavior prevents safe handoff, or Store review requires a change. Rerun the privacy and permission review before any expansion to other surfaces.
