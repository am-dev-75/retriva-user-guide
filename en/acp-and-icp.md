---
page_id: acp-and-icp
language: en
title: "ACP, ICP and CCO: what they are and how to put them into use"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
The **ACP** (Average Customer Profile) describes the customers you have. The **ICP** (Ideal Customer Profile) describes the customer you would like, and you write it. Until 2026-09 the ACP was called ICP: today they are two different texts, each with its own score.

The ACP is a structured, evidence-backed, versioned description of the **recurring characteristics** of the organizations used as positive reference examples: companies that were customers, leads or prospects.

The ACP does **not** say who the ideal customer is, the most profitable or the most desirable one, and it is not a commercial strategy. **ACP fit** answers one question only: *how strongly does this company resemble the recurring characteristics of the profile in use?*

- There is one ACP in use. Every operation uses it, whichever KB is selected in the chat.
- Past versions remain available; at most one is in use.
- A qualification binds to the version in use when it starts and does not change until it finishes.

## Draft, then put into use
ACP, ICP and **CCO** (what your company sells, in your words) work the same way, on the CRM Assistant page:

1. **Save the draft.** Write or correct the text in its tab and save it. The scores do not change.
2. **Put it into use.** *Put into use…* opens a page that shows what changes from the version in use. There you confirm, or discard the draft. The next qualifications and simulations use the new text; those already done keep their scores.

The tab says which version is in use and since when, and tells you if there is a draft. From the list of versions you can open an earlier one and put it into use again. If someone changed the text in the meantime, Retriva does not overwrite it and tells you.

You write the ICP and the CCO. Retriva generates the ACP from your customers: see [How an ACP is created](acp-activation.md).

## Download a profile as a PDF
The **Download PDF** button saves the text you are looking at on your computer, to print it or send it to someone. It is in the ACP, ICP and CCO tabs of the CRM Assistant page, and on the page of each version.

- The PDF holds the whole text; that of the ACP has both the Italian and the English part.
- At the top you find the name, the version, whether it is in use and the date. If the text is not in use, every page says so: for example *Draft, not in use*.
- The PDF of an ACP says how many companies it was made from, but does not list them.
- While you change the text the button is off: first save or cancel.

You can also ask in the chat, for example: "Make a PDF of the CCO in use". The answer holds the file to download, which also stays on the *Artifacts* page.

## The families of the CCO
Each family of the offering gets its own score, so it matters that Retriva recognizes them all. When you open the page to put a CCO into use, a model divides the text into families and general parts, without rewriting it. It usually takes less than a minute. Check the result:

- *Not a family* and *It is a family* change the kind of a part;
- *Join to the part above* removes a division that should not be there;
- for a family that was not found, choose its title from the list and press *Add as a family*;
- *Ask the model again* repeats the search. If the model does not answer, you can choose all the titles yourself.

The page points out families with very little text, and those that were in the version in use and are gone. Qualifications and simulations use the division you checked.

You can try a draft before putting it into use. Ask in the chat, for example: "Simulate the qualification of these companies with the draft of the CCO".

## Sources
- retriva-core/specs/096-cco-in-use-and-verdict/spec.md (draft and putting into use, families of the CCO)
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md (decision, definition, invariants, fit semantics)
- retriva-crm-assistant/README.md (one active ACP; a qualification binds to the active version at start)
