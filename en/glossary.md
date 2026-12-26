---
page_id: glossary
language: en
title: "Glossary: terms and statuses"
applies_to: []
since: "1.10.0"
---
- **DBH** (Database Hemisphere): Retriva's hemisphere of structured data (companies, campaigns, ACP profiles, address history). The CRM Assistant is one of the modules that use it.
- **ACP** (Average Customer Profile): a detailed summary, written by a model, of the recurring characteristics of the reference customers. It ignores the offering (CCO) and holds no scores. Until 2026-09 it was called ICP.
- **Fit**: how much a company resembles the active ACP, not a judgment of how ideal it is.
- **CCO** (Company Commercial Offering): the text, written by you, that describes what the company sells, divided into families. Like the ACP and the ICP, it has a draft and a version in use.
- **Reference cohort**: the set of customer companies an ACP is derived from; once approved it is an immutable snapshot.
- **Addressed company**: a company for which an outbound campaign action was actually carried out (the ADDRESS_CONFIRMED event).
- **Grace period**: the period, in calendar days, during which an addressed company cannot enter a new campaign.
- **Campaign code**: the unique, human-readable identifier of a campaign, for example 2026-CRA-IT.
- **Import batch**: the analyzed rows of a file, waiting for review, approval and commit.
- **AMBIGUOUS_MATCH**: an import row that resembles existing companies by name only; it needs your choice.
- **CONFLICT**: an import row blocked by an identifier already assigned to another company.
- **Session artifact**: a file generated in a chat (for example an Excel file), downloadable from the *Artifacts* page.
- **System KB**: the knowledge base managed by the operator, read-only (the Retriva guide).

## Sources
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md
- retriva-crm-assistant/src/retriva_crm_assistant/global_cco.py
- retriva-crm-assistant/specs/038-campaign-governance-grace-exclusions-history/spec.md §2, §3.3, §3.4
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/matcher.py
- retriva-core/specs/051-system-product-guide-kb/spec.md §7
