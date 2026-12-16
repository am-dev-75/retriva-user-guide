---
page_id: organization-page
language: en
title: "The organization page"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
The organization page shows everything the DBH holds about one company. It only reads: nothing changes from it.

**How to open it.** On the review page of an import, click the company name in the *Company in the DBH* column, or a candidate's name in the panel of a row to decide. The page opens in a new tab, so the review keeps your selection.

**What it shows.**
- **Header:** the legal name, the country, the current roles (customer, prospect, supplier…) and a mark when the company is excluded from contact. A merged company names the company it was merged into, with a link.
- **One chip per section**, with its count: a click scrolls to the section.
- **One table per section:** names, web domains (with their verification), identifiers (VAT, tax id, ERP codes), addresses, contact points, roles, qualification (ACP state, financial scores, ACP reference cohorts), campaigns, exclusions, observations, related organizations, change history and the imports that name the company.
- **Campaigns:** each campaign shows the status, the dates and the response; the arrow opens the company's events in that campaign.
- **Imports:** each import says whether the company is matched or only a candidate there, and opens its review page.

**Past records** (an old address, a closed role, a revoked exclusion) are hidden: turn on *Show past records* to see them, marked as past. *Technical details* adds ids, sources and codes. An empty section says that the DBH holds nothing there. A very long list shows the first 200 records and says how many there are.

## Sources
- retriva-core/specs/068-organization-page/spec.md (the page)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/organizations/profile.py (sections, past records, bounds)
- retriva-webui/src/features/organizations/OrganizationPage.tsx (the page)
