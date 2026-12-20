---
page_id: acp-activation
language: en
title: "How an ACP is created and activated"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
An ACP comes from two decisions of yours: which customers it is made of, and whether the profile is good. Asking for an ACP prepares a proposal only: nothing is approved or activated until you confirm it on its review page.

## From customers you name
1. **Name the customers**, for example "create the ACP from these five customers: …". Retriva prepares one proposal.
2. **Check the proposal.** It shows each company with industry, country, employees and revenue. A company without industry, country, and employees or revenue is *left out*, with what is missing. You can enrich it or enter the values on its page, then ask again.
3. **Confirm.** Retriva creates the cohort with exactly those companies, approves it and generates the ACP draft. The ACP in use does not change. If the data of a company changed after the proposal, nothing is applied: ask again.
4. **Decide on the draft** on its review page, which shows the profile, the companies it comes from and the ACP it replaces:
   - **Approve and activate**: the qualification of candidates uses it from now on;
   - **Approve only**: you can activate it later from the same page;
   - **Reject**: the ACP in use does not change.

With fewer than ten companies the profile rests on few examples, and the page says so. Ask for a detailed summary if you want a richer text; the scoring dimensions stay deterministic.

## From all the customers
If you name no company, Retriva proposes every eligible customer as a draft cohort. For each member you decide whether to include it, exclude it, weight it, or flag it as an outlier or as having insufficient data. Then you ask to approve the cohort and to generate the draft. The last step is the same review page.

There is one active ACP per organization, and every activation is recorded. An activation can be rolled back by restoring the previous version, which adds a new ledger entry without rewriting history.

## Delete a cohort

Ask in the chat, for example: "Delete the cohorts Customers 2025 and Trial". Retriva prepares one proposal for all of them, even with hundreds of members. The review page shows the creation date, the versions, the members and the ACPs that come from each.

- A cohort **never approved** is deleted with its versions and members. It cannot be restored, so the page asks for a second confirmation.
- A cohort that was **approved**, or that an ACP comes from, is archived: it stays in the history, but it generates no more ACPs and is not listed. Existing ACPs do not change.

Companies are never touched. If one of the cohorts changes in the meantime, nothing is applied and you need to ask again.

## Sources
- retriva-crm-assistant/README.md ("How it works": cohort, generation, approval, activation)
- retriva-gateway/src/retriva_gateway/agent/tools.py (propose_acp_cohort, update_acp_cohort_member, approve_acp_cohort, generate_acp, submit_acp_for_review, approve_acp, activate_acp, rollback_acp_activation)
- retriva-crm-assistant/docs/acp-replacement-activation-slice-c2.md (replacing an active ACP is a separate governed operation)
- retriva-core/specs/080-acp-from-chosen-customers/spec.md (one proposal from named customers, one review page for the ACP)
