---
page_id: acp-activation
language: en
title: "How an ACP is created and activated"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
An ACP comes from a process with human review. Every step starts only from an explicit request of yours: asking to create or derive the ACP starts the proposal only, it approves and activates nothing.

1. **Propose a reference cohort.** Retriva proposes, from the company database, the customer companies to use as examples (draft only).
2. **Review the cohort.** For each member you decide whether to include it, exclude it, weight it, or flag it as an outlier or as having insufficient data.
3. **Approve the cohort.** Approval freezes it as an immutable snapshot.
4. **Generate the ACP draft** from the approved cohort. If you want a richer descriptive text, ask for a detailed summary; the scoring dimensions stay deterministic.
5. **Submit the ACP for review**, then **approve it**.
6. **Activate it.** There is one active ACP per organization, and every activation is recorded.

If an ACP is already active, the chat activation request is refused: replacing it is a separate governed replacement step. An activation can be rolled back by restoring the previous version, which adds a new ledger entry without rewriting history.

## Sources
- retriva-crm-assistant/README.md ("How it works": cohort, generation, approval, activation)
- retriva-gateway/src/retriva_gateway/agent/tools.py (propose_acp_cohort, update_acp_cohort_member, approve_acp_cohort, generate_acp, submit_acp_for_review, approve_acp, activate_acp, rollback_acp_activation)
- retriva-crm-assistant/docs/acp-replacement-activation-slice-c2.md (replacing an active ACP is a separate governed operation)
