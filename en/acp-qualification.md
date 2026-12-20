---
page_id: acp-qualification
language: en
title: "How ACP qualification works"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
Qualification evaluates a list of companies against the active ACP.

1. **Attach the list** to the chat (for example an Excel file).
2. **Ask to qualify it.** First Retriva checks that it can proceed: it needs an active ACP and the company's offering document (CCO). If something is missing, it tells you.
3. **The work runs in the background.** You can ask for its status, list the qualifications of the chat, or cancel one in progress. If one is already running for the same attachment, Retriva reports that one instead of starting another.
4. **Read the results.** For each company you get an official score between 0.0 and 1.0, a verdict, the evidence and extraction statistics. Retriva never invents or recomputes scores.

The possible verdicts are: *strong fit*, *possible fit*, *weak fit*, *not a fit*, *insufficient evidence*, *identity unresolved* and *extraction review required*.

Fit shows resemblance to the ACP, not how ideal a company is. The comparison with your offering (CCO) is a separate step, with its own score.

If the administrator has turned on assessment by the model, the ACP score of each company is the judgement of a model that compares its evidence with the whole ACP summary. The report gives the reason and the passages of evidence it rests on. If there is no evidence or the model does not answer, the company gets no ACP score (not a zero) and the report says so.

When the job finishes you find a Markdown report and an Excel report on the *Artifacts* page (see *Exporting to Excel*).

## Sources
- retriva-core/specs/084-acp-narrative-is-the-profile/spec.md (ACP score given by the model, with reason and passages)
- retriva-gateway/src/retriva_gateway/agent/tools.py (qualify_candidates, get_qualification_readiness, get_qualification_job, get_qualification_results, list_qualification_jobs, cancel_qualification_job)
- retriva-crm-assistant/src/retriva_crm_assistant/models.py (QualificationTier)
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md (fit semantics)
- retriva-crm-assistant/src/retriva_crm_assistant/global_cco.py (the CCO is the global, manually authored offering document)
