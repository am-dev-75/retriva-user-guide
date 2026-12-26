---
page_id: acp-qualification
language: en
title: "How ACP qualification works"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
Qualification evaluates a list of companies against the active ACP.

1. **Attach the list** to the chat (for example an Excel file).
2. **Ask to qualify it.** First Retriva checks that it can proceed: it needs an ACP and a CCO, the text on the company's offering, in use. If something is missing, it tells you.
3. **Confirm on the review page.** For each lead you see whether it is already in the DBH, which data are missing, and the most Creditsafe calls and Apollo credits it may use. Confirming approves this spending too: nothing else is asked while it runs. Before confirming you can ask to go without the paid services, or to use them for some leads only.
4. **The work runs in the background.** You can ask for its status, list the qualifications of the chat, or cancel one in progress. If one is already running for the same attachment, Retriva reports that one instead of starting another.
5. **Read the results.** For each company you get the ACP, ICP and CCO scores, the credit score, the overall score between 0.0 and 1.0, a verdict, the evidence and extraction statistics. Retriva never invents or recomputes scores.

The possible verdicts are: *strong fit*, *possible fit*, *weak fit*, *not a fit*, *insufficient evidence*, *identity unresolved* and *extraction review required*.

Fit shows resemblance to the ACP, not how ideal a company is. The comparison with your offering (CCO) is a separate step, with its own score.

If the administrator has turned on assessment by the model, the ACP score of each company is the judgement of a model that compares its evidence with the whole ACP summary. The report gives the reason and the passages of evidence it rests on. If there is no evidence or the model does not answer, the company gets no ACP score (not a zero) and the report says so.

When the job finishes you find a Markdown report and an Excel report on the *Artifacts* page (see *Exporting to Excel*).

## Missing data

Before giving the scores, Retriva looks for the data each lead needs and lacks: identifiers, credit score, employees, revenue, sector and activity. It looks first in the DBH, then on the web, then uses Creditsafe and Apollo. What is already known and still valid is neither searched nor paid for again.

- **The credit score is looked for in Creditsafe only.** A rating read on the web does not replace it. If a user with the permission has entered the score by hand, that one counts and Creditsafe is not called (see *Correct data with an SQL statement*). The other data can come from any tool Retriva has.
- **Every datum has its source.** The report names the service, the page or the record it comes from, and the date. A value without a source is not used.
- **When a datum is not found**, the report says where it was looked for and why it is missing.
- **When several companies match the lead**, Retriva pays nothing for that lead and shows you the candidates. Once you have chosen, you can have only that lead completed.
- **Where the data go.** If the company is in the DBH, the credit score is recorded and the other values wait for you to accept them. If it is not, they stay with the qualification.

The overall score combines ACP, ICP and CCO, with the weights in the settings, and the credit score. If the credit score is missing, there is no overall score and the verdict is *insufficient evidence*. If it is below the threshold, the overall score is 0 and the verdict is *not a fit*.

## Simulating a qualification

You can ask Retriva to treat a company as if it were a lead, to see where each score comes from. For example: "Pretend that Alfa Meccanica is a lead and simulate its qualification". No file is needed.

- **Which companies:** customers, other companies of the DBH, companies that are not in it, or a company you describe, even an invented one. In the last case Retriva uses only your description and searches for nothing.
- **The same process:** the simulation runs the real qualification, with the search for the missing data. If it may spend, it asks you to confirm the maximum on the review page; otherwise it starts at once.
- **What you see:** every score with its reasons and the formula, the data found with their source, and each step with its time, model and paid calls. Where the real process would stop, the simulation says so and goes on.
- **Two sets of scores:** next to the scores computed as in real qualifications, the simulation shows ACP, ICP and CCO scores given by a model that reads the information collected. Each score of the model has its reason and the passages it rests on. The verdict of this set depends only on the overall score. Real qualifications still use the computed scores.
- **Trying things out:** for that simulation only, you can change the ACP version, the text of the ICP or of the CCO (their drafts too), the weights, the threshold, the credit score, and the model that gives the scores (the one of the tasks or the one of the chat) with its reasoning effort. You can also ask to ignore what the DBH already knows. The result lists what was changed.
- **What stays:** the simulation is saved with its report, so you can read it again or compare two. It is not listed among the real qualifications and does not change the state of the company. Real data found for a company of the DBH are kept, as in a qualification.

If the ACP was generated from that company too, Retriva warns you that the comparison is favourable from the start.

Simulating needs the same permission as qualifying.

## Sources
- retriva-core/specs/088-simulated-qualification/spec.md (missing data, credit score, simulation)
- retriva-core/specs/090-scores-given-by-a-model/spec.md (ACP, ICP and CCO scores given by a model, in simulations)
- retriva-gateway/src/retriva_gateway/agent/simulation_tools.py (simulate_qualification, get_simulation, list_simulations)
- retriva-crm-assistant/src/retriva_crm_assistant/lead_enrichment.py (search for the missing data of a lead)
- retriva-core/specs/084-acp-narrative-is-the-profile/spec.md (ACP score given by the model, with reason and passages)
- retriva-gateway/src/retriva_gateway/agent/tools.py (qualify_candidates, get_qualification_readiness, get_qualification_job, get_qualification_results, list_qualification_jobs, cancel_qualification_job)
- retriva-crm-assistant/src/retriva_crm_assistant/models.py (QualificationTier)
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md (fit semantics)
- retriva-crm-assistant/src/retriva_crm_assistant/global_cco.py (the CCO is the global, manually authored offering document)
