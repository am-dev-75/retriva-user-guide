---
page_id: acp-activation
language: en
title: "How an ACP is created and put into use"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
An ACP comes from two decisions of yours: which customers it is made of, and whether the profile is good. Asking for an ACP prepares a proposal only: nothing is created or put into use until you confirm it on its review page.

The ACP has two steps, like the ICP and the CCO: first there is a **draft**, then you **put it into use**. Until then, the ACP in use does not change. See also [ACP, ICP and CCO](acp-and-icp.md).

## From customers you name
1. **Name the customers**, for example "create the ACP from these five customers: …". Retriva prepares one proposal.
2. **Check the proposal.** It shows each company with industry, country, employees and revenue. A company without industry, country, and employees or revenue lacks what the profile needs: the page names it, says what is missing and asks you what to do. When the country is not among the accepted data, the one in the company's record counts. You can name up to 500.
   - **Go on without them** is already selected: the company stays out, with the reason recorded.
   - **Include them anyway**: the company takes part with the data it has. Missing data is neither counted nor invented, and the ACP draft says which companies were included this way.

   Otherwise you can enrich it, look for its sector and description or enter the values on its page, then ask again. You cannot include a company that is not an active customer, or that is archived or merged into another.
3. **Confirm.** Retriva creates the cohort with exactly those companies, approves it and generates the ACP draft. The ACP in use does not change, unless you choose *Put the new ACP into use as soon as it is ready* (see below). If the data of a company changed after the proposal, nothing is applied: ask again.
   The generation usually takes less than a minute, and the page says it is running. At the end, the top of the page and the changes panel say whether the ACP was generated, with its name, version, time and the link to its review, or why it was not. If you moved to another page of Retriva meanwhile, the outcome appears there in a notice that stays until you close it. The next reply in the chat tells you too.
   Every generation is also in the system status page, tab *ACP generations*: those that wait for you to confirm, those running and those that ended, with start, end and duration. If one failed, there you read why and what to do.
4. **Decide on the draft** on its review page, which shows the profile, the companies it comes from, the ACP it replaces and what changes in the text:
   - **Put into use**: the qualification of candidates uses it from now on;
   - **Discard the draft**: the ACP in use does not change.

   You can also decide later: the ACP tab of the CRM Assistant lists every draft.

The ACP is a detailed summary of the companies it comes from, in Italian and English, written by a model from their accepted data, descriptions included. It describes your customers and nothing else: it ignores your offering (CCO) and holds no scores or weights. It should not name the companies: if a name is left in the text, the page of the draft tells you and you can correct it. At the end you find the data of the group; with ten companies or more, the sectors listed are those of two or more companies, and of the others there is only the number. If the model does not answer, no draft is created, the approved cohort stays and you can ask again.

On the draft's page you read the summary first. With *Correct the text* you can change it before putting it into use: correct both languages, because if they differ the Italian one prevails. With fewer than ten companies the profile rests on few examples, and the page says so.

## From a cohort that already exists
Ask, for example, "generate the ACP from the cohort Customers 2026". You can use its name or its identifier. If the name matches more than one cohort, Retriva asks which. There is one proposal, and it uses the latest version of the cohort:
- if it is a **draft**, confirming approves it and generates the ACP draft. If some companies are still to be decided, confirming decides them too: active customers with the data needed come in, the others stay out, or come in anyway if you choose so. The table shows which ones they are. Decisions already taken do not change. The approval is permanent;
- if it is **approved**, the ACP draft is generated and the cohort does not change;
- if it is approved but some companies lack data, you choose on the page as above. If you go on without them, Retriva approves a new version of the cohort, with the same companies and today's data. The earlier version stays in the history.

"Approve the cohort", without mentioning the ACP, only approves it. That page also offers the choice about the companies that lack data, and decides those still to be decided.

## Putting it into use as soon as it is ready
The review page of the request has the checkbox *Put the new ACP into use as soon as it is ready*. It is off, because at that moment nobody has read the text. If you turn it on, the new ACP replaces the one in use at once. It still stays a draft, and Retriva tells you why, if the check of the text gives a warning, if another ACP was put into use meanwhile, or if you do not have the permission to put it into use.

## Who would take part now
Before generating the ACP you can ask, for example, "how many customers would take part in the ACP now, and what do the others lack?". Retriva answers with the same check as the review page: how many take part, how many do not and for which missing data, and for how many it is enough to accept values already found. You can ask for the names of one group. It prepares and changes nothing.

## From all the customers
Ask, for example, "generate the ACP from all the active customers". Retriva takes them all by itself, up to 10,000, with the same check described above, and prepares one proposal. The review page says that it covers all the active customers and how many they are, shows the companies without accepted data first and lets you choose, as for the customers you name: if you change nothing they stay out. With many companies the table shows 200 at a time, but the confirmation is always about all of them.

Only accepted values count: values found by a search and still waiting for review are not enough. A customer added after the proposal was prepared is not included. If the data or the role of a customer already included change, nothing is applied: make the request again.

With thousands of customers the generation can take a quarter of an hour.

If you prefer to decide customer by customer, ask to prepare the cohort **as a draft**: for each member you decide whether to include it, exclude it, weight it, or flag it as an outlier or as having insufficient data. Then you ask to generate the ACP from that cohort.

If you only ask to create a cohort, confirming creates it already approved: you do not approve it again.

There is one ACP in use at a time, and each time one is put into use it is recorded. To go back to an earlier ACP, open it from the list of earlier versions in the ACP tab and put it into use again. The same tab tells the name of the ACP in use and how many customers it was made from.

## The prompt of the ACP

In the ACP tab, below the profile, you find the prompt: the instructions Retriva gives to the model that writes the ACP. You see which version is in use, since when and who put it into use.

With the permission `EDIT_ACP_PROMPT` you can modify it:
1. Change the text and choose *Save draft*. Nothing changes yet.
2. Choose *Put into use…*, check the differences and confirm. The next generations will use it; ACPs already written do not change.

Every text put into use stays in the list of versions. To go back to an earlier one, open it and put it into use: it becomes a new version. The page of each new ACP says which version it was written with and opens that text; for those written before this feature there is only the label.

If an update of Retriva brings a new text and you did not modify the prompt, the new one comes into use by itself. If you modified it, yours stays, and the tab offers to compare them.

The second text, *Instructions to read the companies in groups*, is used only with very many companies, about 1,300 or more.

## Delete a cohort

Ask in the chat, for example: "Delete the cohorts Customers 2025 and Trial". Retriva prepares one proposal for all of them, even with hundreds of members. The review page shows the creation date, the versions, the members and the ACPs that come from each.

- A cohort **never approved** is deleted with its versions and members. It cannot be restored, so the page asks for a second confirmation.
- A cohort that was **approved**, or that an ACP comes from, is archived: it stays in the history, but it generates no more ACPs and is not listed. Existing ACPs do not change.

Companies are never touched. If one of the cohorts changes in the meantime, nothing is applied and you need to ask again.

## Sources
- retriva-core/specs/102-one-approval/spec.md (one request, one review page, one confirmation)
- retriva-core/specs/101-acp-prompt/spec.md (prompt of the ACP: reading, changing, versions)
- retriva-core/specs/099-shorter-acp-text/spec.md (sectors listed and names of companies)
- retriva-core/specs/098-acp-of-all-active-customers/spec.md (all the active customers in one proposal)
- retriva-core/specs/096-cco-in-use-and-verdict/spec.md (two steps for ACP, ICP and CCO: draft, then put into use)
- retriva-core/specs/086-acp-generation-outcome/spec.md (outcome of the generation: page, panel, notice, chat)
- retriva-core/specs/084-acp-narrative-is-the-profile/spec.md (the ACP is the detailed summary, without CCO or scores; text correctable in the draft)
- retriva-core/specs/095-answers-checked-against-data/spec.md (who would take part now)
- retriva-core/specs/082-acp-from-existing-cohort/spec.md (one proposal from a cohort, choice about the companies that lack data, new version)
- retriva-crm-assistant/README.md ("How it works": cohort, generation, approval, activation)
- retriva-gateway/src/retriva_gateway/agent/tools.py (propose_acp_cohort, update_acp_cohort_member, approve_acp_cohort, generate_acp, activate_acp, rollback_acp_activation)
- retriva-crm-assistant/docs/acp-replacement-activation-slice-c2.md (replacing an active ACP is a separate governed operation)
- retriva-core/specs/080-acp-from-chosen-customers/spec.md (one proposal from named customers, one review page for the ACP)
