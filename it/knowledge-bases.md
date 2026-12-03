---
page_id: knowledge-bases
language: it
title: "Le knowledge base e la guida di Retriva"
applies_to: []
since: "1.10.0"
---
Una **knowledge base (KB)** è una raccolta di documenti in cui Retriva cerca le risposte.

- La KB *default* esiste sempre e non si può eliminare.
- Dal selettore *Active KBs* scegli le KB in cui cercare. Puoi sceglierne più di una. Se deselezioni l'ultima, torna selezionata *default*.
- Nella pagina *Knowledge Base* puoi creare una KB (*Crea KB*), vederne i documenti ed eliminarla (con conferma).
- Nella pagina *Documenti* puoi cercare e sfogliare i documenti caricati ed eliminarli.

**La guida di Retriva.** Oltre alle tue KB c'è una KB di sistema con la documentazione di Retriva. La gestisce l'operatore della piattaforma ed è uguale per tutte le organizzazioni.

- È in sola lettura: non si può modificare, eliminare o caricarvi documenti.
- È sempre inclusa nelle risposte e non si può deselezionare: nel selettore compare con un lucchetto.
- Le risposte che ne derivano sono contrassegnate come tratte dalla guida del prodotto, così si distinguono dai tuoi documenti.

## Fonti
- retriva-webui/src/app/providers/KnowledgeBaseProvider.tsx (selezione, KB "default" di ripiego)
- retriva-webui/src/features/knowledge-bases/components/KBList.tsx (crea, elimina, vedi documenti; "default" non eliminabile)
- retriva-webui/src/features/documents/components/DocumentList.tsx
- retriva-core/specs/051-system-product-guide-kb/spec.md §7, §8, §10
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §7.5, §9.4
