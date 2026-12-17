---
page_id: chat-answer-sources
language: en
title: "Where the answer comes from: documents or the company database"
applies_to: []
since: "1.10.0"
---
A question can be answered in two ways: by searching the **documents** of the selected knowledge bases, or by reading the **company database** (DBH).

**Default.** Retriva decides by itself which source to use, based on the question. Answers taken from documents show their citations.

**The Auto, KB, DBH selector.** On the Chat page, in the top row next to *Active KBs*, choose where the answer comes from:
- *Auto*: Retriva decides, based on the question;
- *KB*: it searches only the documents of the knowledge bases;
- *DBH*: it answers from the company database.

If your installation has no selector, the *Company database* switch is there instead, and it works like *DBH*.

- Choose *DBH* when you want DBH data (counts, lists, statuses) and the answer seems to come from documents.
- A data change is only ever a proposal: the usual confirmation rules apply, and the selector does not bypass them.
- An ambiguous request still gets a clarifying question.

**Which documents.** The *Active KBs* selector at the top chooses the knowledge bases to search; with *DBH* it is dimmed, because the knowledge bases are not used. See *Knowledge bases and the Retriva guide*.

## Sources
- retriva-webui/src/features/chat/components/ChatContainer.tsx (forced-routing switch)
- retriva-webui/src/locales/en.json (chat.plane_auto, chat.plane_kb, chat.plane_data, chat.routing_override_label, chat.routing_override_tooltip)
- retriva-gateway/src/retriva_gateway/api/v2/chat.py (`_forced_agent_route`: read-only, guards and confirmations unchanged)
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §1.1
