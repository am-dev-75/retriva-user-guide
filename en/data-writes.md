---
page_id: data-writes
language: en
title: "Correct data with an SQL statement"
applies_to: [AGENT_TOOLS_ENABLED, CHANGE_SETS_ENABLED, DATA_QUERY_ENABLED, DATA_WRITE_ENABLED]
since: "1.10.0"
---
When no guided correction fits, you can ask in chat for a direct correction of the company data. Retriva writes it as one SQL statement (INSERT, UPDATE or DELETE) on a writable table and prepares it in the pending-changes panel. Nothing changes until a person with the permission commits it.

The writable tables are:
- **organizations**, update only: legal name, country, address, city, region, postal code and status (active, archived or dissolved);
- the company's **names**, **domains**, **roles**, **addresses**, **contact points** and the **relationships** between companies, which can also be added and deleted.

To learn which columns you can change, ask Retriva to describe the table.

1. **Ask for the correction**, for example: "Set the city to Lucca for the companies with VAT numbers IT01111111111 and IT02222222222".
2. **Retriva finds the exact rows** with a query and writes the statement limited to those rows. An UPDATE or DELETE without a condition is refused.
3. **Check the preview.** The panel shows the purpose, the statement and every row that changes, column by column: as it is now and as it will be. The rows come from actually running the statement and rolling it back at once.
4. **Commit.** On commit Retriva runs the statement again. If one of those rows changed in the meantime, the change is not applied and you prepare it again.

Retriva sets some values itself: the ids of new rows, the normalized names and domains, the address fingerprint, the source (RETRIVA_CHAT) and who committed. Adding a domain that already belongs to another company is refused.

This way you cannot change VAT numbers and other identifiers, exclusions, observations, financial scores, imports, campaigns or ACPs, nor merge two companies: for duplicates see the page *Handling duplicate organizations*.

One correction changes at most 200 rows; the pending changes of one conversation, at most 1000. Every committed correction is recorded with the statement, who proposed and who committed it, and the rows before and after.

## Sources
- retriva-core/specs/056-generic-data-writes/spec.md (writable tables, checks, rolled-back preview, STALE on commit, limits)
- retriva-core/docs/adr/adr-053-generic-writes-declared-operation.md
- retriva-core/src/retriva/data_access/write_service.py (preview, commit, limits, audit)
- retriva-core/src/retriva/data_access/sqlcheck.py (check_write)
- retriva-crm-assistant/src/retriva_crm_assistant/data_writes.py (the seven tables, writable columns, derived values)
- retriva-core/specs/057-complete-organization-merge/spec.md §10 ("merged into" is no longer writable)
- retriva-gateway/src/retriva_gateway/agent/data_tools.py (data_write_prompt_rule)
- retriva-webui/src/features/change-sets/components/PreviewView.tsx (row-by-row preview)
