---
page_id: acp-and-icp
language: en
title: "ACP and ICP: what is the difference"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
**ICP** (Ideal Customer Profile) was the earlier name. Since 2026-09 the concept is called **ACP** (Average Customer Profile), because that describes better what the profile contains.

The ACP is a structured, evidence-backed, versioned description of the **recurring characteristics** of the organizations used as positive reference examples: companies that were customers, leads or prospects.

The ACP does **not** say who the ideal customer is, the most profitable or the most desirable one, and it is not a commercial strategy. **ACP fit** answers one question only: *how strongly does this company resemble the recurring characteristics of the active profile?*

- There is one active ACP for your organization. Every operation uses it, whichever KB is selected in the chat.
- Past versions remain available; at most one is active.
- A qualification binds to the version active when it starts and does not change until it finishes.

## Sources
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md (decision, definition, invariants, fit semantics)
- retriva-crm-assistant/README.md (one active ACP; a qualification binds to the active version at start)
