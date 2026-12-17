---
page_id: what-is-retriva
language: en
title: "What Retriva is and what it can do"
applies_to: []
since: "1.10.0"
---
Retriva is the assistant you talk to in chat about your organization's data. It answers from two sources:

- **Documents**: the content of the knowledge bases (KBs) you uploaded or connected. Answers show citations of the passages used.
- **Company database**: the structured data of the DBH, the Database Hemisphere (companies, campaigns, ACP profiles, address history), read in read-only mode.

Where the CRM Assistant is enabled, Retriva can also:

- look up companies in the database and check whether a campaign already addressed them;
- qualify a list of companies against the Average Customer Profile (ACP);
- import ERP files and campaign histories, with a review before anything is written to the database;
- manage the grace period and campaign exclusions;
- export the companies of a campaign to Excel.

Operations that change data start only when you explicitly ask for them. Those with important effects (approving, activating, importing into the database) need a separate step and the confirmation they require.

This guide is the source for questions about Retriva itself.

## Sources
- retriva-webui/src/locales/en.json (chat.subtitle: "Interact with your company brain")
- retriva-gateway/src/retriva_gateway/agent/tools.py (the assistant's tools and their descriptions)
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §10.3 (writes stay behind the tools' confirmation contracts)
- retriva-core/specs/051-system-product-guide-kb/spec.md §1
