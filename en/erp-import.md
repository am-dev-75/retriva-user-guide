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
3. **Review.** Check the rows on the review page: pick the right company for ambiguous rows, or reject the row.
4. **Approval.**
5. **Commit.** Only when you explicitly ask for it, Retriva writes to the database and returns the report of what was created or updated. The commit is a single, repeatable transaction: if a conflict blocks it, nothing is written and you can retry.

**Outcome of each row:** *CREATE_ORGANIZATION* (new company), *UPDATE_EXISTING* (updates an existing company), *NO_CHANGE*, *CONFLICT*, *AMBIGUOUS_MATCH*, *REJECTED_ROW* and *INTERNAL_OR_TEST_ENTITY* (an internal or test record, never applied).

- **CONFLICT:** for example the VAT number already belongs to another company. It blocks the automatic update.
- **AMBIGUOUS_MATCH:** the row resembles one or more companies by name only. A name alone never authorizes a write: you must choose the right match or reject the row.

## Sources
- retriva-gateway/src/retriva_gateway/agent/tools.py (analyze_company_import, commit_company_import)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/matcher.py (matching rules; AMBIGUOUS_MATCH, CONFLICT)
- retriva-crm-assistant/docs/erp-customer-identity-delivery.md (list of row dispositions)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/review_page.py (atomic, retryable commit)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/reports.py (NO_CHANGE, REJECTED_ROW)
