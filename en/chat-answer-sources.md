---
page_id: chat-answer-sources
language: en
title: "Where the answer comes from: documents or the company database"
applies_to: []
since: "1.10.0"
---
A question can be answered in two ways: by searching the **documents** of the selected knowledge bases, or by reading the **company database** (CRM).

**Default.** Retriva decides by itself which source to use, based on the question. Answers taken from documents show their citations.

**The "Company database" switch.** On the Chat page, at the top right, the *Company database* switch makes Retriva answer from the company database instead of the documents.

- Use it when you want CRM data (counts, lists, statuses) and the answer seems to come from documents.
- It stays read-only. If you ask for an operation that changes data, the usual confirmation rules still apply: the switch does not bypass them.
- An ambiguous request still gets a clarifying question.

**Which documents.** The *Active KBs* selector at the top chooses the knowledge bases to search. See *Knowledge bases and the Retriva guide*.

In this version the only switch in the chat is *Company database*: there is no separate *Documents* switch.

## Sources
- retriva-webui/src/features/chat/components/ChatContainer.tsx (forced-routing switch)
- retriva-webui/src/locales/en.json (chat.routing_override_label, chat.routing_override_tooltip)
- retriva-gateway/src/retriva_gateway/api/v2/chat.py (`_forced_agent_route`: read-only, guards and confirmations unchanged)
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §1.1
