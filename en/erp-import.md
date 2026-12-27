---
page_id: erp-import
language: en
title: "Importing an ERP file"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
Importing brings the companies of an ERP file into the company database. There is always a review before anything is written.

1. **Attach the ERP file** (Excel) to the chat and ask to import the companies.
2. **Analysis.** Retriva prepares a *batch* with the proposed changes, the conflicts and a review link. Analysis never changes data. If the file type is ambiguous it asks which profile to use; if the same file was already analyzed, it tells you the status of the existing batch.
3. **Review.** The link opens the import's review page; you also find it under *Imports* on the *Changes* page. See *The review page* below.
4. **Confirm.** *Confirm* on the review page approves the import and writes it to the database: nothing else is needed. It stays disabled, with the reason, while rows wait for your decision. You can also ask for it in the chat. The writing is a single, repeatable transaction: if a conflict blocks it, nothing is written and you can retry.

## The review page

The page shows the file in one table, one line per row: the company in the file, the company in the DBH, **what happens** in words (for example "Joins campaign 2026-SPRING as contacted on 2025-03-03") and, for each field that changes, the new value with the old one struck through. At the top, one chip per outcome counts the rows and filters the table: *to decide*, *new companies*, *updated companies*, *campaign only*, *no change*, *skipped*. A sentence sums up the import, for example "41 rows: 6 companies join campaign 2026-SPRING; 35 wait for your decision; no company data changes."

**A row to decide** opens its candidates. For each one the page shows the evidence (name, web domain and whether it is verified, VAT, tax id, ERP code: same, similar, different or missing) and what happens if you choose it; nothing is written until you choose. A short note says why the row waits. Then:
- **It's this company** records the match;
- **It's a new company** creates a new company; the page warns you first when a candidate has the same name or domain (not available for a campaign history, which never creates companies);
- **Skip this row** leaves the row out.

**Names that differ only by the legal form.** A company in the DBH with the same name except the legal form (S.r.l., S.p.A., GmbH, Ltd…) is proposed as a candidate, never matched on its own: for example "Omega" for the row "Omega S.r.l.". The name evidence reads *same except the legal form* and shows both forms. When both names have a form and the forms differ (Rossi S.r.l. and Rossi S.p.A.), it reads *same, different legal form*: they may be two companies, so check before choosing.

**Many rows at once.** *Select the rows with one clear candidate* checks the rows with exactly one candidate with the same name (also except the legal form) and no different evidence. *Confirm the selected matches (n)* tells you how many rows will be matched, how many have a domain that is not verified and how many differ only by the legal form, then records them together.

The name in *Company in the DBH*, and each candidate's name, opens the company's page (see *The organization page*).

The actions bar keeps the rules of the import: *Confirm*, which also accepts the pending proposals and says how many they are, and *Reject import*. *Technical details* shows the row codes; *Technical console* opens the detailed controls (campaign date, addressed date, single proposals).

**Outcome of each row:** *CREATE_ORGANIZATION* (new company), *UPDATE_EXISTING* (updates an existing company), *NO_CHANGE*, *CONFLICT*, *AMBIGUOUS_MATCH*, *REJECTED_ROW* and *INTERNAL_OR_TEST_ENTITY* (an internal or test record, never applied).

- **CONFLICT:** for example the VAT number already belongs to another company. It blocks the automatic update.
- **AMBIGUOUS_MATCH:** the row resembles one or more companies by name only. A name alone never authorizes a write: you must choose the right match or reject the row.

## Sources
- retriva-core/specs/102-one-approval/spec.md (one request, one review page, one confirmation)
- retriva-gateway/src/retriva_gateway/agent/tools.py (analyze_company_import, commit_company_import)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/matcher.py (matching rules; AMBIGUOUS_MATCH, CONFLICT)
- retriva-crm-assistant/docs/erp-customer-identity-delivery.md (list of row dispositions)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/review_page.py (atomic, retryable commit; the technical console)
- retriva-core/specs/067-import-review-before-after/spec.md (the review page, before and after)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/review_model.py (outcomes, evidence, what happens if chosen)
- retriva-core/specs/069-legal-form-name-candidates/spec.md (names that differ only by the legal form)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/legal_form.py (the legal forms recognized)
- retriva-webui/src/features/imports/ImportReviewPage.tsx (the page)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/reports.py (NO_CHANGE, REJECTED_ROW)
