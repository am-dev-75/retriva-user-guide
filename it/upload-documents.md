---
page_id: upload-documents
language: it
title: "Caricare documenti in una knowledge base"
applies_to: []
since: "1.10.0"
---
1. Dal selettore *Active KBs*, in alto, seleziona la KB di destinazione. I file vanno nelle KB selezionate.
2. Apri *Ingestione* e la scheda *Ingestione statica*.
3. Aggiungi i contenuti: *Seleziona file*, *Seleziona cartella* oppure *Seleziona URL* per una pagina web.
4. Se vuoi, aggiungi metadati ai file.
5. Premi *Carica tutti*.
6. Controlla il risultato nella pagina *Documenti*.

Se un'ingestione precedente si è interrotta, attiva *Forza re-ingestione*: rielabora i file anche se erano già stati caricati (ignora la deduplicazione).

Non puoi caricare documenti nella guida di Retriva: è in sola lettura. Se è l'unica KB selezionata, Retriva ti chiede di sceglierne un'altra.

Per l'export XML di una wiki MediaWiki scegli il tipo di sorgente *Snapshot esportazione MediaWiki* e premi *Elabora batch*.

## Fonti
- retriva-webui/src/features/ingestion/components/UploadPanel.tsx (KB selezionate come destinazione, metadati, ricaricamento forzato)
- retriva-webui/src/locales/it.json (ingestion.*)
- retriva-webui/src/features/knowledge-bases/systemKb.ts (la guida non è una destinazione di caricamento)
- retriva-core/specs/051-system-product-guide-kb/spec.md §8, §10
