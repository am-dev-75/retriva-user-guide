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

Without full rights you cannot delete identifiers this way, nor change the other tables. Companies are never merged by a direct correction: for duplicates see the page *Handling duplicate organizations*.

One correction changes at most 200 rows; the pending changes of one conversation, at most 1000, in no more than 50 blocks: you approve them together, in one request. When you ask about proposals, Retriva tells you only those pending at that moment: a proposal you committed or discarded, or that expired, is no longer pending, and Retriva can prepare it again.

Every committed correction is recorded with the statement, who proposed and who committed it, and the rows before and after.

## With full rights: the whole DBH

With full rights on the data you can change every DBH table by hand: companies, campaigns, ACPs, cohorts, imports and settings. You can add, change and delete rows. Retriva uses the dedicated proposal when there is one, otherwise a direct correction; it never tells you that an operation is missing. You can also create a company by hand ("Create the company Alfa Meccanica Srl, Pisa, VAT …"): Retriva prepares it with legal name, registered address and identifiers in one proposal, refuses an identifier another company already holds, and warns you if a company with the same name exists. On the tables listed above you can also delete an identifier or change its type and value, move a name, domain, role, address or contact point to another company, and change every column. Companies are deleted and merged only through their dedicated proposals. Other users still see only the tables and columns listed above.

The integrity rules still hold: keys, links between tables, allowed values and the separation between customers. A change that breaks them is refused, and Retriva tells you why. The only tables you can read but not change are the audit log and the log of paid calls to providers.

## Manual financial scores

You can enter the financial score of one or more companies by hand, for example: "Enter these financial scores: Alfa Meccanica 0.5, Beta Robotica 0.72". Retriva looks up each name in the DBH and prepares one proposal with a row per company, showing the current score and the new one. If a name matches several companies, or none, it asks you instead of guessing.

- **Scale:** a score goes from 0 to 1. Retriva never converts a scale: for a value like 72 it asks whether you mean 0.72. The score you read on the Creditsafe site goes from 1 to 100: divide it by 100, as Retriva does with the one it receives from Creditsafe. For example, 47 becomes 0.47.
- **Which score counts:** a manual score counts over the Creditsafe one and never goes stale, until you replace it or end it. Creditsafe updates are still recorded, but they do not replace it.
- **Ending a manual score:** ask to remove it ("remove the manual score of Alfa Meccanica"). The company goes back to its Creditsafe score, if it has one.
- **History:** every score you enter stays in the history, even when you replace it.
- **Source:** every qualification shows whether it used a manual or a Creditsafe score.

Up to 50 companies need one confirmation; above that the change is delicate. A proposal holds at most 200 companies.

## Employees and revenue by hand

You can enter the employees and the revenue of one or more companies by hand, for example: "Alfa Meccanica has 50-99 employees and a 2025 revenue of 10 million pounds". Retriva prepares one proposal with the current value and the new one, and the confirmed values take the place of the accepted ones.

- **Range:** write the range as you know it, open ones too ("more than 1,000"). Retriva does not turn it into one number.
- **Currency:** give the original one. Retriva converts to euros at the rate of the European Central Bank; see *Ranges and other currencies* on the enrichment page.

Up to 50 companies one confirmation is enough; beyond that the change is sensitive. A proposal holds at most 200 companies.

## Correcting protected records

Some records are protected: histories that can only grow (campaign events, transitions, ACP approvals and activations, score observations), approved or frozen records (submitted ACP versions, approved cohorts, grace policies after the draft, started runs) and the identity of a campaign. The normal workflows do not change them.

With full rights you can still correct them. Retriva prepares the same change as a **correction**, with a reason:

1. The review page shows a warning naming the protection being overridden and the reason.
2. A correction is always delicate: it asks you to confirm a second time.
3. Every corrected row is recorded in the audit log, with who confirmed it, the reason, and the values before and after.

Without a correction, protected records behave as always.

## Reviewing a large change

On the review page:

- **Summary:** at the top you see how many blocks, rows, companies and fields change. *Sensitive rows* shows only the rows that ask for a second confirmation.
- **Blocks:** the list of blocks is on the left. Choose *All blocks* or a single block; the box next to each block includes it in the commit.
- **Search and sort:** the search box (key `/`) finds a company or a value; a click on a column header sorts the table.
- **Fields:** *Only fields that change* hides fields that change on no visible row. *Show technical fields* shows the values Retriva sets (ids, source, fingerprint). *Before and after side by side* shows two columns per field.
- **New and removed rows:** a new row has the *New* label; a removed row is struck through.
- **CSV:** *Download CSV* saves the rows you see.
- **Deciding:** the bar at the bottom commits the selected blocks, removes a block or discards everything. To remove a block, open it first in the list; when only one is left to decide, you do not need to. When nothing is left to decide, the request closes. If you discard after committing a part, what was applied stays. After the commit the page stays and shows each block's result. Next to the confirm button you read what will be in force afterwards; with the result, what is in force now. A request is confirmed only once. If you lack a permission to put it into force, the page says so first: you can still confirm, and one confirmation by somebody who has that permission will be enough.

## Sources
- retriva-core/specs/102-one-approval/spec.md (one request, one review page, one confirmation)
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
- retriva-core/specs/071-manual-financial-scores-and-write-paths/spec.md (the whole DBH writable, manual scores, corrections)
- retriva-crm-assistant/src/retriva_crm_assistant/data_writes_full.py (the full-rights tables, their protections)
- retriva-crm-assistant/src/retriva_crm_assistant/data_registry.py (how each DBH table is changed)
- retriva-crm-assistant/src/retriva_crm_assistant/change_set_operations.py (crm.record_financial_scores, crm.record_company_figures)
- retriva-crm-assistant/src/retriva_crm_assistant/financial_gate.py (a manual score counts over Creditsafe and never goes stale)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/sql/V025__full_manual_control.up.sql (correction mode, audit)
