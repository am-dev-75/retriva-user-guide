---
page_id: knowledge-bases
language: en
title: "Knowledge bases and the Retriva guide"
applies_to: []
since: "1.10.0"
---
A **knowledge base (KB)** is a collection of documents that Retriva searches for answers.

- The *default* KB always exists and cannot be deleted.
- Use the *Active KBs* selector to choose the KBs to search. You can choose more than one. If you deselect the last one, *default* is selected again.
- On the *Knowledge Base* page you can create a KB (*Create KB*), see its documents and delete it (with confirmation).
- On the *Documents* page you can search and browse the uploaded documents, and delete them.

**The Retriva guide.** Besides your own KBs there is a system KB holding Retriva's documentation. The platform operator manages it, and it is the same for every organization.

- It is read-only: it cannot be edited or deleted, and you cannot upload documents to it.
- It is always included in answers and cannot be deselected: it appears in the selector with a lock.
- Answers drawn from it are marked as coming from the product guide, so they can be told apart from your own documents.

## Sources
- retriva-webui/src/app/providers/KnowledgeBaseProvider.tsx (selection, "default" fallback)
- retriva-webui/src/features/knowledge-bases/components/KBList.tsx (create, delete, view documents; "default" not deletable)
- retriva-webui/src/features/documents/components/DocumentList.tsx
- retriva-core/specs/051-system-product-guide-kb/spec.md §7, §8, §10
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §7.5, §9.4
