---
page_id: grace-period
language: en
title: "Addressed companies and the grace period"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
**Addressed company.** A company is addressed when an outbound campaign action was actually carried out for it: an email sent, a call completed, material mailed, an event invitation, or another governed channel event. Being only selected or exported is not enough.

**Grace period.** It is a period, in calendar days, that applies to the whole organization. For each company it starts from the date of the latest valid addressing. Until it expires, the company cannot enter a new campaign; the rule holds across all campaigns. At or after expiry, the company is eligible again, subject to the other rules (for example exclusions).

**The grace policy.** It is the rule that sets the duration. You ask for it in the chat, for example "set a grace period of 90 days"; once you confirm it on the review page it is active and takes the place of the previous one. With no duration given, it is 60 days. If the person who confirms does not have the permission to approve it, the page says so first: the policy waits, and one confirmation by somebody who has the permission is enough.

- Without an active policy, building and committing a campaign audience are blocked. History import, exclusion management, the campaign registry and reports remain available.
- Read-only checks then use a default duration of 60 days and say so in the answer; the default never becomes an active policy.

**Correcting the history.** History is not rewritten: a wrongly recorded addressing is undone by a correction that is added to the history.

## Sources
- retriva-core/specs/102-one-approval/spec.md (one request, one review page, one confirmation)
- retriva-crm-assistant/specs/038-campaign-governance-grace-exclusions-history/spec.md §2, §3.3, §3.4, §4.2
- retriva-crm-assistant/specs/049-evidence-scoped-presence-and-organization-directory/spec.md §2 (OD-3: labeled 60-day default for read-only checks)
- retriva-gateway/src/retriva_gateway/agent/tools.py (mark_company_addressed, revoke_addressed_event)
