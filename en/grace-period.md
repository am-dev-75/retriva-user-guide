---
page_id: grace-period
language: en
title: "Addressed companies and the grace period"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
**Addressed company.** A company is addressed when an outbound campaign action was actually carried out for it: an email sent, a call completed, material mailed, an event invitation, or another governed channel event. Being only selected or exported is not enough.

**Grace period.** It is a period, in calendar days, that applies to the whole organization. For each company it starts from the date of the latest valid addressing. Until it expires, the company cannot enter a new campaign; the rule holds across all campaigns. At or after expiry, the company is eligible again, subject to the other rules (for example exclusions).

**The grace policy.** It is a version that moves from draft to submission, review, approval and activation. A draft with no duration given uses 60 days.

- Without an active policy, building and committing a campaign audience are blocked. History import, exclusion management, the campaign registry and reports remain available.
- Read-only checks then use a default duration of 60 days and say so in the answer; the default never becomes an active policy.

**Correcting the history.** History is not rewritten: a wrongly recorded addressing is undone by a correction that is added to the history.

## Sources
- retriva-crm-assistant/specs/038-campaign-governance-grace-exclusions-history/spec.md §2, §3.3, §3.4, §4.2
- retriva-crm-assistant/specs/049-evidence-scoped-presence-and-organization-directory/spec.md §2 (OD-3: labeled 60-day default for read-only checks)
- retriva-gateway/src/retriva_gateway/agent/tools.py (create_grace_policy_draft, mark_company_addressed, revoke_addressed_event)
