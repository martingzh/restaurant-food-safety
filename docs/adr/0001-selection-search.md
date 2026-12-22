# 0001. User-initiated inspection search and comparison in Chrome

**Status:** Revised product direction approved by the maintainer for issue #14. Browser and data feasibility pending.

## Context and decision

Diners need the official history for a specific location while deciding where to eat. The [listing feasibility review](https://github.com/martingzh/restaurant-food-safety/issues/3#issuecomment-7762985757) found no documented grant for the full automatic integration. Website adapters would also add maintenance. Manual entry works without page access and remains available.

Use a desktop Chrome extension with a native selection menu and side panel. Invoking **Look up food inspections** authorizes one search with validated selected text after delivery to the current panel. Confirm the location even for a singleton before requesting findings. Show significant official history with the latest dated inspection and verified resolutions. Add confirmed locations to a comparison that lasts until the panel closes. Selection on individual listings is sufficient. Automatic page reading and mobile apps are outside the MVP.

## Trade-offs and safeguards

Immediate search saves a click per lookup. It removes the chance to edit a selection before transmission. Disclose the behavior before use, reject invalid selections locally and send nothing if the panel handoff fails. A private name can still look like a restaurant name. Keep the comparison in panel memory and separate from active searches. Use native APIs and access only the project’s HTTPS API origin. The existing search and report endpoints suffice. Repeated comparisons add ordinary reads within the existing ingress, resource and budget controls.

## Verification and reconsideration

Verify one lookup per accepted command, no lookup on highlight or failed handoff, window isolation, cancellation, close and reopen, and manual fallback. Test Maps listing selection with submission disabled and verify data attribution separately. Revisit the design if diners cannot select or distinguish locations reliably, panel cleanup fails on a supported version, or the Store disclosures and consent requirements cannot be met. The maintainer evaluates usefulness during real desktop dining decisions. Existing release safeguards still apply.

## Decision history

- **2026-12-16.** The [original approval in issue #14](https://github.com/martingzh/restaurant-food-safety/issues/14#issuecomment-7763237942) required an editable local preview and a separate **Search** action so diners could correct a selection before sharing it. The first draft cleared the prior report on a new lookup.
- **2026-12-22.** Before the draft merged, the maintainer approved immediate submission from the menu and a comparison that keeps confirmed locations until the panel closes. This amendment supersedes the preview and single-report behavior while retaining explicit facility confirmation.
