---
page_id: organization-edits
language: en
title: "Correcting an organization"
applies_to: [AGENT_TOOLS_ENABLED, CHANGE_SETS_ENABLED]
since: "1.10.0"
---
You can ask in chat to correct an organization in the company database. Retriva prepares the change and shows it in the pending-changes panel, with the organization as it is now and as it will be after. Nothing changes until a person with the permission commits it.

Five corrections are available:

- **Add an alias**: another name the company is known by, for example its new name after a change of company name. The default type is *commercial name*; you can also ask for a former, trading, brand or ERP name. The legal name does not change.
- **Retire an alias**: a wrong or outdated alias stops counting. It stays in the organization's history and can be added again.
- **Add a role**, for example CUSTOMER. Other roles stay: an organization can be both LEAD and CUSTOMER.
- **End a role**, with a reason. The role's period stays in the history.
- **Correct the address, city, region, postal code or country** (two-letter code, for example IT).

Retiring an alias, ending a role and correcting a field ask for a second confirmation that names the organization.

These corrections cannot change the legal name, the VAT number and other identifiers, domains or exclusions. To merge two records of one company, or to delete or archive one, see the page *Handling duplicate organizations*. Where direct corrections are enabled (page *Correct data with an SQL statement*), the legal name and domains can be corrected that way too.

**Example.** A company changed its name but kept its VAT number. Write: "Add the alias 'Beta Telecom Srl a socio unico' to the company with VAT number IT12345678903, add the role CUSTOMER and set the country to IT". Retriva finds the organization and prepares three changes: the legal name stays as registered, the new name becomes an alias, CUSTOMER is added next to LEAD and the country becomes IT.

**When reviewing an import**, the page shows for each row the organization as it is now and as it will be after the commit, field by field. Each proposed change to an existing organization can be rejected on its own; an import never changes the legal name: a different name becomes an alias.

## Sources
- retriva-core/specs/054-clear-import-review-and-organization-edits/spec.md §4, §5
- retriva-crm-assistant/src/retriva_crm_assistant/change_set_operations.py (operations crm.add_organization_alias, crm.retire_organization_alias, crm.add_organization_role, crm.end_organization_role, crm.update_organization_fields)
- retriva-core/specs/057-complete-organization-merge/spec.md §5–§8 (merge, delete, archive)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/review_view.py (now and after commit)
