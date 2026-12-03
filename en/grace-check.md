---
page_id: grace-check
language: en
title: "Checking whether companies were already addressed"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_CRM_PRESENCE_TOOLS_ENABLED]
since: "1.10.0"
---
You can ask whether some companies were already addressed in a past campaign and whether addressing them now would violate the grace period. Attach a list or type the names in the chat.

For each company Retriva gives a **direct verdict**, computed by the system, followed by **one line of context** saying what was checked: which identifiers, which campaigns and date range, and which grace duration was used (active policy or default).

- Caveats appear only for the company they apply to: similar names found, a row without a usable identifier, or a data-quality issue (for example an import date used as the addressing date).
- If a company is not in the database or has no recorded history, the answer says so directly and states what was searched.
- The answer is based on the campaign history recorded in the company database.

You can also ask whether a company exists in the database, or which organizations match a name, a domain or a country.

## Sources
- retriva-crm-assistant/specs/049-evidence-scoped-presence-and-organization-directory/spec.md §2 (OD-2, OD-3), §3 (goal)
- retriva-gateway/src/retriva_gateway/agent/tools.py (check_addressed_history_presence, search_organization_directory)
