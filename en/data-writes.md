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
- the company's **names**, **domains**, **roles**, **addresses**, **contact points** and the **relationships** between companies, which can also be added and deleted;
- the **identifiers** (VAT number, tax code and the like), which can be added, verified or closed with an end date, never deleted.

To learn which columns you can change, ask Retriva to describe the table.

With full rights on the data (the read-everything and write permissions) Retriva reads every column of the company and campaign tables under the table's own name, for example the city and region of each company. So it can check the current values before proposing a change, and it can propose even when your request contains a negation, such as "add the domains that are not already registered": it does not propose what you exclude.

1. **Ask for the correction**, for example: "Set the city to Lucca for the companies with VAT numbers IT01111111111 and IT02222222222".
2. **Retriva finds the exact rows** with a query and writes the statement limited to those rows. An UPDATE or DELETE without a condition is refused.
3. **Check the preview.** Retriva gives you the link *Open the review page*, which opens in a new tab; you also find it in the *Pending changes (n)* panel above the text box and on the *Changes* page. The page shows every block in one table, one line per company: for each field that changes, the new value with the old one struck through next to it. The rows come from actually running the statement and rolling it back at once.
4. **Commit.** On commit Retriva runs the statement again. If one of those rows changed in the meantime, the change is not applied and you prepare it again.

A **routine** change needs a single confirmation. A **delicate** change asks you to confirm a second time, and the panel says why: it deletes rows, changes a legal name, country, status or "merged into", changes an identifier, or changes more than 50 rows. Retriva decides this from the rows the change touches, not from how you asked. A change that becomes delicate before the commit is not applied.

To fill only the missing values, ask so: Retriva adds the condition to the statement (for example, only where the city is empty), so values already set stay as they are.

Retriva sets some values itself: the ids of new rows, the normalized names and domains, the address fingerprint, the source (RETRIVA_CHAT) and who committed. Adding a domain that already belongs to another company is refused.

This way you cannot delete identifiers, nor change exclusions, observations, financial scores, imports, campaigns or ACPs, nor merge two companies: for duplicates see the page *Handling duplicate organizations*.

One correction changes at most 200 rows; the pending changes of one conversation, at most 1000. When you ask about proposals, Retriva tells you only those pending at that moment: a proposal you committed or discarded, or that expired, is no longer pending, and Retriva can prepare it again.

Every committed correction is recorded with the statement, who proposed and who committed it, and the rows before and after.

## Reviewing a large change

On the review page:

- **Summary:** at the top you see how many blocks, rows, companies and fields change. *Sensitive rows* shows only the rows that ask for a second confirmation.
- **Blocks:** the list of blocks is on the left. Choose *All blocks* or a single block; the box next to each block includes it in the commit.
- **Search and sort:** the search box (key `/`) finds a company or a value; a click on a column header sorts the table.
- **Fields:** *Only fields that change* hides fields that change on no visible row. *Show technical fields* shows the values Retriva sets (ids, source, fingerprint). *Before and after side by side* shows two columns per field.
- **New and removed rows:** a new row has the *New* label; a removed row is struck through.
- **CSV:** *Download CSV* saves the rows you see.
- **Deciding:** the bar at the bottom commits the selected blocks, removes the chosen block or discards everything. After the commit the page stays and shows each block's result.

## Sources
- retriva-core/specs/056-generic-data-writes/spec.md (writable tables, checks, rolled-back preview, STALE on commit, limits)
- retriva-core/docs/adr/adr-053-generic-writes-declared-operation.md
- retriva-core/src/retriva/data_access/write_service.py (preview, commit, limits, audit)
- retriva-core/src/retriva/data_access/sqlcheck.py (check_write)
- retriva-crm-assistant/src/retriva_crm_assistant/data_writes.py (the eight tables, writable columns, derived values)
- retriva-core/specs/057-complete-organization-merge/spec.md §10 ("merged into" is no longer writable)
- retriva-gateway/src/retriva_gateway/agent/data_tools.py (data_write_prompt_rule)
- retriva-webui/src/features/change-sets/components/PreviewView.tsx (row-by-row preview, routine and delicate labels)
- retriva-core/specs/061-full-rights-data-control/spec.md (full read, identifiers, routine and delicate changes, full-rights admission)
- retriva-crm-assistant/src/retriva_crm_assistant/data_views_full.py (full-read views)
- retriva-core/specs/063-before-after-table/spec.md (the before-and-after table, row labels, CSV)
- retriva-core/specs/064-change-review-page/spec.md (the review page)
- retriva-core/specs/065-reliable-chat-references/spec.md (what is pending now)
