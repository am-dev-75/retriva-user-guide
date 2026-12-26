---
page_id: chat-answer-sources
language: en
title: "Where the answer comes from: documents or the company database"
applies_to: []
since: "1.10.0"
---
A question can be answered in two ways: by searching the **documents** of the selected knowledge bases, or by reading the **company database** (DBH).

**Default.** Retriva decides by itself which source to use, based on the question. Answers taken from documents show their citations.

**The top row of the chat.** On the left is the name of the open conversation (*New chat* if it has not started), in the middle the source selector and on the right *Active KBs*.

**The Auto, KB, DBH selector.** In the middle of the top row, choose where the answer comes from:
- *Auto*: Retriva decides, based on the question;
- *KB*: it searches only the documents of the knowledge bases;
- *DBH*: it answers from the company database.

If your installation has no selector, the *Company database* switch is there instead, and it works like *DBH*.

- Choose *DBH* when you want DBH data (counts, lists, statuses) and the answer seems to come from documents.
- A data change is only ever a proposal: the usual confirmation rules apply, and the selector does not bypass them.
- An ambiguous request still gets a clarifying question.

**Which documents.** The *Active KBs* selector, at the top right of the chat, chooses the knowledge bases to search; with *DBH* it is dimmed, because the knowledge bases are not used. See *Knowledge bases and the Retriva guide*.

**Bringing back a question.** In the chat field, the *Up arrow* brings back the questions already asked in this conversation, from the latest; the *Down arrow* goes forward again, to what you were writing. You can change the question before you send it. In a text of more lines the arrows move the cursor first.

## How the answer is checked
When the answer comes from the DBH, a second model compares it with the data read before you see it. Meanwhile the chat says *Checking the answer against the data…*. If something does not match, Retriva reads the data again and decides whether to correct it. You can stop it as always.

- **Not verified**, under the answer, lists the statements still in doubt. They may be right: check them before you use them.
- **This answer was not checked against the data** appears if the check failed or took more than 20 seconds.

The check finds many errors, not all of them. For data that matters, rely on the line *Data written by the system* and on the review page, which are not written by a model.

**The line Data written by the system** appears under the answer when Retriva prepared a request or read a count. The answer is written by artificial intelligence, which can be wrong; this line is written by the system. If the numbers differ, ask Retriva to check again.

- For a request it tells where it is **at this moment**, even under an old message: for example "waits for a confirmation" or "confirmed and done on 2026-01-10 09:49". For a search it says "confirmed, work started": the search ends later.
- *Open and check* opens the page where you see what would change. Nothing changes until you confirm.
- *Details* shows the numbers: how many companies are covered, how many are left out and how many are skipped, with the reason, and the counts read from the DBH with date and time.
- Rest on the question mark to read a short explanation.

The administrator can turn the check off or change the model that does it.

## Sources
- retriva-core/specs/095-answers-checked-against-data/spec.md (check of the answer, line *Data written by the system*)
- retriva-webui/src/features/chat/useQuestionHistory.ts (up and down arrows)
- retriva-webui/src/features/chat/components/ChatContainer.tsx (forced-routing switch)
- retriva-webui/src/locales/en.json (chat.plane_auto, chat.plane_kb, chat.plane_data, chat.routing_override_label, chat.routing_override_tooltip)
- retriva-gateway/src/retriva_gateway/api/v2/chat.py (`_forced_agent_route`: read-only, guards and confirmations unchanged)
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §1.1
