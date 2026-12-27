---
page_id: acp-enrichment
language: en
title: "Enriching customers: chosen ones or an ACP cohort"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
Enrichment looks up, for each customer, the Creditsafe financial score, the Apollo data and some data to accept: industry, country, and employee count or revenue. For leads, the same data are looked for during the qualification: see *How ACP qualification works*. To generate an ACP, every company in the cohort needs this data accepted; for the country, the one in its record is enough.

1. **Choose the customers to enrich.** There are two ways:
   - **chosen customers, no cohort.** Name the customers, for example "enrich these 5 customers: …". No cohort is needed. Only companies with an active customer role can be enriched, at most 500 at a time. This way you can try a few customers, check them, then go on with the rest;
   - **the members of a cohort.** The cohort is the reference list of customers the ACP is generated from; it is not the ACP. You can ask for a cohort with a set number of customers, for example "propose a sample of 40 customers": the sample is deterministic, with the same data it holds the same companies, but it does not pick companies you name. For those, name them: the cohort then holds exactly them. The cohort need not be approved before enriching it: approval comes later, once you have accepted the evidence.
2. **Read the cost estimate.** Before enriching, Retriva shows the most paid calls it might make: Creditsafe searches and reports, Apollo credits. It also shows the daily limits, if your administrator has set them. No provider is called at this point.
3. **Approve the paid calls.** Retriva uses them only when your message explicitly approves them, for example "I approve the paid calls". Without approval it runs the free searches only. If the list has changed in the meantime, the estimate no longer holds and Retriva shows you a new one.
   You can leave out Creditsafe, Apollo or both for some companies, in the same request. For example: "enrich these 5 customers, but without Creditsafe for Synth AG". See *Choosing Creditsafe and Apollo*.
4. **Enrichment runs in the background.** For each company Retriva queries, in this order:
   - **identification**, with no Creditsafe or Apollo call, only when the company has neither a VAT nor a registration number: see *Identifying customers without an identifier*;
   - **Creditsafe**, with the VAT or registration number. The same report gives the official website, employees, revenue and activity;
   - **Apollo**, with the domain found. When there is no domain, Apollo looks the company up by name and country and uses the result only when it is unique;
   - **web research**, for whatever is still missing. The sector and a short description of what the company does come from here: see *Finding sector and description*.
5. **Compare the values.** Every value stays *unverified* and carries its source. When sources disagree, you see all the values. Retriva proposes the Creditsafe value, then Apollo's, then the web's. Employees and revenue can be a number or a range, and the revenue can be in another currency: see *Ranges and other currencies*.
6. **Accept the evidence.** This is a separate decision. For each field you accept one value: the proposed one or another of your choice. When you accept the official website, the domain is added to the company. Likewise, when you accept the registration number, VAT number or registered address found by identification, they are added to the company. If another company already holds it, Retriva does not add it and tells you.

Accepted evidence and the score belong to the company: a cohort proposed later already finds them, with no second enrichment.

Retriva accepts nothing on its own and does not invent values. The approved estimate is the most it spends on the job; the daily limits, when set, also apply. Both hold even if the service restarts.

## Choosing Creditsafe and Apollo
Each company can use Creditsafe, Apollo, both or neither. If you approve the paid calls and name no service, every company uses both.
- **Creditsafe only:** the financial score and the data in the report.
- **Apollo only:** employees, industry and other company data, but no financial score. When the company has no website in the DBH, the research agent looks for one first, and Apollo uses it. If it finds none, Apollo searches by name and country.
- **Neither:** free research only.

**How Creditsafe recognizes the company.** With the VAT or registration number, a similar name is enough. Without a number, the name must be the same and the postcode, the city or the street must agree. Capitals, dots, accents and a legal form written in another way do not count: "Alfa Meccanica SpA" and "ALFA MECCANICA S.P.A." are the same company.

The estimate counts only the services you chose. The proposal page shows, for each company, the services and the most calls each may make. Retriva cannot call a service you left out: the status page shows it as *not requested*. To change the choice, ask again in the chat: Retriva prepares a new estimate.

## Identifying customers without an identifier
A customer imported with neither a VAT nor a registration number cannot be looked up in Creditsafe. Before calling Creditsafe and Apollo, Retriva searches for it on the web. An agent decides which tools to use and in what order, among the configured search services, the GLEIF public register and reading pages. Search services with a key (Tavily, RouterGrowth) use their own credit: no approval is needed, and the use is recorded. The proposal shows the credit left and, for Tavily, how many searches the monthly plan still includes and how many are pay-as-you-go, with their price. Retriva proposes at most 5 companies and explains why in one or two sentences. The outcomes are:
- **identified**: the agent is confident which company it is. Retriva uses that identifier for Creditsafe and the website found for Apollo;
- **to choose**: several possible companies, or the agent has doubts. Retriva makes no paid call for that customer and lists the companies on the review page, with name, identifier, address, website and source. Choose the right one there, or *None of these*;
- **not found**: no company found;
- **not available**: the search tools did not work well enough to answer.

A warning may appear next to an identifier: wrong check digit, not found in the pages read, already on another company. Check it before accepting.

You can also ask for identification only, without enriching: for example "identify the imported customers without an identifier". It does not call Creditsafe or Apollo and covers at most 200 customers at a time.

When you choose a company, Retriva adds the identifier, registered address and website found to the customer. It does not add an identifier another company already holds, and the page says so before you confirm. If you choose *None of these*, Retriva remembers it and does not propose that customer again. You can then repeat the enrichment: the estimate counts up to 2 Creditsafe searches and 1 report for each customer to identify.

## Finding sector and description
Retriva can find out what a company does: its sector, a description of two or three sentences in Italian and in English and, when a source states them, employees and revenue. An agent reads the company's website and public directories. It uses the free tools first: the website, GLEIF and the free web search. It turns to the search services that need a key only when the free tools are not enough.

This happens during every enrichment. You can also ask for this alone, without Creditsafe or Apollo: for example "find sector and description of the customers that lack them". Retriva handles at most 200 customers at a time, among those that have an identifier or a website. The review page says how many customers are covered, how many are left out and how many are skipped, and why. For the ones left out, ask again when the search has ended.

Before you confirm, the review page lists the companies and under each name says why it is there:
- *To look for*: the data that are missing or too old. Retriva looks for those only;
- *Never searched before*, or *Already searched on* with the date. If it was only recognised (name, address, numbers), it says so;
- what was not kept last time, and why;
- what was already found and waits for someone to accept it.

Every value carries the words of the source it comes from. If those words are not on a page the agent read, Retriva does not record the value: the review page shows what it found, where, and why it was discarded, and marks *Data discarded* a company of which nothing was recorded. If the value is right you can enter it by hand. For employees and revenue the page also says when the sources give only the figure of the group, are not reliable or do not state the currency. You can also ask in the chat what the search found for one company. If no source says what the company does, the value stays missing and the status page shows the reason. If instead a company was not searched, for example because of a connection problem, the review page marks it *not searched*: it does not mean that the data do not exist, and the next search takes it again. You accept the values on the review page, like the others.

### Looking for employees and revenue only
One of the two is enough for the ACP. To complete only the customers that have neither, ask for example "find employees and revenue of the customers that lack both". Retriva chooses them itself, at most 200 at a time, and calls neither Creditsafe nor Apollo. The review page says how many are covered and how many are left out, and why. A value that waits to be accepted counts as found and is not searched again.

### Ranges and other currencies
- **Range.** When a source publishes only a range, Retriva records it as it is: "50–99" or "more than 1,000". It never turns it into one number. When a source gives the exact number, it uses that.
- **Other currency.** Retriva records the original amount and its value in euros, for example "EUR 11.7 million (converted from GBP 10 million, average rate of 2025)". It uses the rate of the European Central Bank: the average of the year of the revenue or, when the year is missing or not over, the last rate published. The converted value does not change afterwards.
- **Amount not converted.** The European Central Bank does not publish every currency: the dirham, for example, is missing. The original amount then stays, and the page says so. When instead the bank did not answer, Retriva tries again before it records your acceptance.
- **Range and number already accepted.** A range that contains the number already accepted is shown as the same information. It does not replace the number unless you choose so.

A range, or a revenue in another currency, is enough for the customer to take part in the ACP. To enter these values by hand see *Correct data with an SQL statement*.

## Seeing how the research works
On the status page, open an enrichment and choose *Open the research console*. The console updates by itself while the job runs and stays available afterwards. Every operation has its date and time. For each company it shows:
- the tools available and those that are not, with the reason;
- each decision of the agent: the tool chosen and why;
- each call, with the request, duration, cost and any error;
- the data retrieved, opened with *Data retrieved*;
- the conclusion with its reason.

You can show one company only, or errors only.

## Checking and accepting the data found
The Creditsafe financial score is saved during the enrichment. Every other value found changes the DBH only after you accept it on the review page. Open it in one of these ways:
- on the status page, in the *Enrichments* tab, choose the label *to review* next to *completed*;
- follow the link in the notice when the job ends, or in the chat.

For each company the page shows, for every value found:
- the value in the DBH now;
- the value found, and the page it comes from. A website opens with a click, in a new tab. Sector and description also show the words of the source. *Not recorded* means that the source of that value is not known;
- what approving does: the value is added, it is already there, it is different, or it cannot be written because another company has it. Sector, description, employees and revenue are used for the ACP and the scores, and appear on the company's page among the observations;
- any warning, for example a legal name that differs or the same number found for two customers. Choose the warning, or *It cannot be written*, to see what caused it: the names or the number compared, the explanation of the research, the pages read and the link to the research steps.

For each value choose *Accept*, *Replace*, *Reject* or *Decide later*. When the page opens, only values that fill an empty field and have no warning are set to *Accept*. *Replace* closes the old value, which stays in the history. You can accept a rejected value later.

A website or an official number identifies one company only. If another company already has it, the page shows *It cannot be written* and tells you what you can do:
- **website:** if the two companies belong to the same group, choose *Save as the group's website*. The other company keeps the website, and it also appears on this company's page as the *group's website*. You can choose it even when the parent is not in the DBH. Retriva does not use the group's website to recognize a company and does not pass it to Apollo, which would answer with the data of the parent;
- **VAT or registration number:** the same company is usually recorded twice. Check the two pages and, if so, ask in the chat to merge them. Otherwise reject the number.

Choose *Apply* for one company, or *Apply the choices* for all the selected companies on the screen. A summary asks you to confirm. If the data of a company changed after you opened the page, nothing is written for that company and the page shows it again.

You cannot accept data from the chat: the assistant gives you the link to the page.

## Following an enrichment
You can follow it in three ways:
- **on the status page**, in the *Enrichments* tab. The tabs at the top show all jobs or one kind: documents, artifacts, enrichments. For each enrichment you see:
  - its state and how many companies are done, for example "3 of 5";
  - the company and the source being worked on;
  - the paid calls used, next to the approved estimate;
  - its start, end and duration.

  Three labels tell what waits for you:
  - *to confirm*: the enrichment is only proposed and no search has started. The row shows the number of companies, the paid services and when it expires. The label opens the page where you confirm or discard it;
  - *to review*, next to *completed*: the research has ended and there are data to accept. The label opens the review page and disappears when nothing is left to decide. It does not count companies that are no longer customers: on the review page they are under *No longer customers*, and you can still decide their data;
  - *simulation*: the enrichment comes from a simulated qualification.

  The box *Waiting for you* counts those to confirm and to review. Choose it to see only those.

  Open the job to see, company by company, the identification, Creditsafe and Apollo outcome, the companies to choose, and which data were found or are missing. For example: Creditsafe "not found" or "no VAT or registration number". If you read that *our Creditsafe account cannot read reports of this country*, the company was found but its score cannot be downloaded: ask Creditsafe to enable the reports of that country for the API. Meanwhile you can enter the score by hand. This page shows the names of the data, not the values: you compare the values on the review page. The job stays visible for 90 days, even after a restart. The page shows the latest 50 jobs;
- **on the proposal page**: after the commit, the enrichment item shows the job id and a link to the status page;
- **in the chat and with a notice**: when the job ends, Retriva tells you how it went at your next message in the same conversation, once. It asks you to check the values only if something is still to be decided. The WebUI also shows a notice on any page, once per job.

If the connection is lost during a search, Retriva waits for it to come back, for up to 6 hours, and then goes on from the same company. The steps of the search show the wait.

If a job stops making progress for 30 minutes, for example because the service restarted, it shows as *interrupted*. The calls already made stay counted. You can ask for a new enrichment.

## Sources
- retriva-core/specs/092-value-of-another-company/spec.md (value of another company, group's website)
- retriva-core/specs/091-enrichments-waiting-for-the-person/spec.md (labels to confirm, to review, simulation; box Waiting for you)
- retriva-core/specs/083-company-sector-and-description/spec.md (sector, description, free tools first, words of the source, up to 200 customers)
- retriva-core/specs/079-choose-paid-services/spec.md (Creditsafe and Apollo chosen per company, website before Apollo, estimate by company)
- retriva-core/specs/078-enrichment-review-page/spec.md (review page, effects, replace, reject, choice among companies)
- retriva-core/specs/077-model-directed-research/spec.md (research agent, tools, warnings, console)
- retriva-core/specs/076-identify-before-scoring/spec.md (at most 5 companies, outcomes, "none", identification only up to 200 customers, estimate)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/identity_stage.py (outcomes, choice, writing the identifier, registered address and website)
- retriva-web-research/src/retriva_web_research/identity_research.py (web research, identifier formats)
- retriva-core/specs/075-enrichment-progress/spec.md (durable job, progress, status page, chat and WebUI notice, 90 days, interrupted after 30 minutes)
- retriva-core/specs/074-enrich-chosen-companies/spec.md (chosen customers without a cohort, customers only, at most 500)
- retriva-core/specs/055-provider-backed-acp-enrichment/spec.md (source order, precedence, estimate and approval, sample, domain on acceptance)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/service.py (compute_paid_estimate, _execute, accept_job_evidence)
- retriva-crm-assistant/src/retriva_crm_assistant/creditsafe/resolver.py (how Creditsafe recognizes the company)
- retriva-crm-assistant/src/retriva_crm_assistant/creditsafe/firmographics.py (data read from the Creditsafe report, ranges and currencies as notes)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/apollo_stage.py (Apollo name and country search, unique result only)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/paid_ledger.py (per-job and per-day limits, durable)
- retriva-gateway/src/retriva_gateway/agent/tools.py (propose_acp_cohort sample_size, estimate_acp_enrichment_paid_calls, enrich_acp_cohort_evidence, accept_acp_enrichment_evidence)
- retriva-core/specs/097-ranges-and-other-currencies/spec.md (ranges, other currencies, search for employees and revenue)
