---
page_id: custom-fields
language: en
title: "Custom fields of companies and campaigns"
applies_to: [AGENT_TOOLS_ENABLED, CHANGE_SETS_ENABLED]
since: "1.10.0"
---
If you write a company or campaign datum in the chat that no existing field can hold, Retriva says so and proposes a **custom field**: a new field, with an Italian and an English name and a type that fits the datum. For example, to "the sector of Example Ltd is Food", Retriva may propose a *Sector* field of the choice type.

Retriva never creates a field you did not ask for or approve, and never says a datum cannot be stored. Phone, fax, email, PEC, website, VAT number, tax code, address and role already have their own fields, and Retriva always uses them for these data.

**Field types.** A field can hold:
- text;
- a number;
- a date;
- yes or no;
- a choice among set values (for example *Food*, *Engineering*);
- a web address;
- an email address.

A field takes either one value per company or several values (for example several certifications).

**Creating and filling a field.** Like every change, the proposal goes through the review page: nothing changes until you confirm it. If the field does not exist yet, the same proposal first holds the field's definition, then the value. You can also give a value while creating a company or a campaign.

**Changing a field.** You can ask Retriva to:
- rename a field;
- change its description;
- add choices.

A choice can be removed only when no company or campaign uses it. A field's technical key and type never change.

**Retiring a field.** A retired field takes no new values; the values already written stay readable and are marked *retired*.

**Who can do it.** Creating, changing and retiring a field needs full data rights (writing and reading the whole DBH). Writing or clearing values needs the data write right. The values of a completed campaign change only in correction mode (see *Correct data with an SQL statement*).

**Where you see them.**
- On the company page, the *Custom fields* section lists every active field, with its value, or "—" when it is empty.
- In the chat you can search companies or list campaigns by field and value, for example "which companies have sector Food?".
- In DBH queries, the views `crm.custom_field_definitions`, `crm.organization_custom_values` and `crm.campaign_custom_values`.

The WebUI has no campaign page yet: a campaign's values show in the chat and on the review page. Custom fields of contacts (people) will come with a later spec.

## Sources

- retriva-core/specs/073-custom-company-fields/spec.md (R-1…R-8)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/sql/V027__custom_fields.up.sql (types, checks, completed campaigns)
- retriva-crm-assistant/src/retriva_crm_assistant/custom_field_operations.py (operations and rights)
- retriva-gateway/src/retriva_gateway/agent/change_set_tools.py (custom_fields_prompt_rule)
- retriva-webui/src/features/organizations/OrganizationPage.tsx (Custom fields section)
