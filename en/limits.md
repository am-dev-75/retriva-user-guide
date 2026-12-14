---
page_id: limits
language: en
title: "What Retriva does not do"
applies_to: []
since: "1.10.0"
---
Knowing the limits helps you phrase requests that work.

- **It answers from your organization's data**: the documents of the knowledge bases and the company database. In chat it has no general web search tool.
- **It does not change data without an explicit request.** Important operations (approving, activating, importing) need a separate step.
- **It does not invent or recompute** qualification scores and does not name the "ideal customer": the ACP describes observed recurring characteristics.
- **It does not rewrite history.** Corrections are added as new entries.
- **Files it can produce in chat**: the Excel list of a campaign's companies and the qualification reports (Markdown and Excel). It has no tool for creating presentations or other documents.
- **The guide cannot be edited from the chat.** It is read-only.
- **It sets no spending cap of its own by default.** The subscription plans of the paid services it uses (the AI model, Creditsafe, Apollo) cap the spend. A long request continues until the answer is ready; press Stop to end it. Your administrator can set caps, for example on tool calls per message or on paid credits; when one is reached, the answer says which limit, what was done and which files were created. In a saved conversation, writing «continua» or "continue" after an answer that stopped (a limit, Stop or an error) resumes the same work.

If a request falls outside these capabilities, rephrase it or ask your administrator.

## Sources
- retriva-gateway/src/retriva_gateway/agent/tools.py (the registry has no web search tool and no tool to create presentations or documents beyond export_campaign_companies and the qualification reports)
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md (what the ACP does not represent)
- retriva-crm-assistant/specs/038-campaign-governance-grace-exclusions-history/spec.md §3.3 (append-only corrections)
- retriva-core/specs/051-system-product-guide-kb/spec.md §8
- retriva-core/specs/058-spending-limits-opt-in/spec.md (no spending cap by default, Stop, the limit message)
- retriva-core/specs/059-resume-interrupted-turn/spec.md R-3, R-7 («continua» resumes an interrupted answer)
