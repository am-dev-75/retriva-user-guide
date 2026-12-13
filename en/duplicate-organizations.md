---
page_id: duplicate-organizations
language: en
title: "Handling duplicate organizations"
applies_to: [AGENT_TOOLS_ENABLED, CHANGE_SETS_ENABLED]
since: "1.10.0"
---
When the company database holds two records of the same company, or of similar companies, you can ask in chat to find them and decide yourself how to handle each pair. Retriva shows the facts that matter (VAT number, ERP codes, country, campaign and ACP history) and the possible choices, and never chooses for you. Each choice is prepared in the pending-changes panel, and nothing changes until a person with the permission commits it.

The choices are:
- **Merge** the two records, naming the one that stays. The duplicate's identifiers, names, domains, roles, addresses, contacts, exclusions and evidence move to the one that stays. The duplicate's legal name is kept as a former name (you can ask for a commercial or trading name instead, or for no alias). You can also ask for some fields, for example the city or the legal name, to be taken from the duplicate. Rows equal to ones already there are ended and kept as history. Import, campaign and ACP history stays on the duplicate record and leads to the company that stays. An exclusion on the duplicate, for example "do not contact", also protects the company that stays.
- **Delete** a record, for example a test record or an empty duplicate. If the record has a VAT number or an active exclusion, Retriva asks for an explicit confirmation. A delete is refused when the record has campaign, ACP or financial-score history, or when other records were merged into it: merge or archive it instead.
- **Archive** a record: it stays as it is, with all its history, but future work ignores it. A new ACP computation does not count it, a new cohort does not propose it, campaign selection excludes it and enrichment does not look it up. An ACP computed earlier keeps it. An import that recognizes it by VAT number flags it ("matches an archived organization") without changing it. You can also record that the company ceased trading. An archived company can be restored.
- **Mark as distinct** two similar but different companies, for example a company and its foreign branch. Duplicate searches no longer propose them. The decision can be withdrawn.
- **Link them** with a relationship (for example subsidiary of), or **leave them as they are**.

When the two records hold different VAT numbers of the same type, the merge is refused as probably distinct legal entities: you can mark them distinct, link them or, if they really are one company, confirm it and merge them.

**Merge or delete?** Merge when the two records are the same company and you want to keep all their data. Delete only a record without history that is not needed. Archive when the record has history worth keeping but should no longer take part in future work.

**Example.** Write: "Are there duplicate companies?". Retriva lists the pairs. Reply: "Merge the second Selva Componenti into the first and archive the test record". Retriva prepares both changes; the panel shows the two records side by side, the rows that move and those that end.

A merge and a delete cannot be undone from chat. Retriva does record every moved or deleted row with its previous values.

## Sources
- retriva-core/specs/057-complete-organization-merge/spec.md §5–§11
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/organization_resolution.py (merge and delete plans, archive, distinct pairs)
- retriva-crm-assistant/src/retriva_crm_assistant/change_set_operations.py (crm.merge_organizations, crm.delete_organization, crm.archive_organization, crm.restore_organization, crm.mark_organizations_distinct)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/sql/V020__organization_resolution.up.sql (manifests, distinct pairs, delete with history)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/generation.py (archived members left out of a recompute)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/matcher.py (MATCHES_ARCHIVED)
- retriva-gateway/src/retriva_gateway/agent/change_set_tools.py (duplicate_resolution_prompt_rule)
- retriva-webui/src/features/change-sets/components/PreviewView.tsx (merge, delete and archive previews)
