# Draft privacy policy

The project is in technical feasibility. This draft describes the planned extension and hosted lookup service. We will verify the deployed behavior and publish the applicable policy before public release.

## Selected text and manual search

When you choose **Look up food inspections** from Chrome’s context menu, the extension uses the text you selected to fill an editable draft in its side panel. Press **Search** to send the edited query and any city or county you choose to the project’s lookup service. Review the draft for private or unrelated text before submitting it. You can also type a query in the side panel.

The extension discards unused selection drafts and ignores page, frame, link and tab URLs supplied with browser events. It does not inspect pages or monitor navigation. The service is designed to operate without accounts, ads, tracking identifiers, browsing histories or retained search history. Before release, we will verify the Store and in-panel disclosures, consent flow, and Limited Use statement against the shipped behavior.

## Network metadata

Requests can expose ordinary network metadata, such as an IP address, to hosting and security providers. The design calls for minimizing provider logs and separating any temporary abuse-prevention data from lookup details. We will publish the providers and applicable logging, access and retention practices after verifying them.

## Correction feedback

You will be able to preview a correction report and choose whether to submit it. The report may contain the relevant record identifiers, a reason, a version and optional details or evidence. The extension will keep contact details optional and will exclude unrelated page data. Authorized maintainers will review feedback privately before making a correction. Do not include personal information or credentials in a report.

Before release, the maintainer will approve and document the providers, retention and deletion practices, and a contact for privacy questions. Vulnerability disclosures follow the [security reporting procedure](SECURITY.md).
