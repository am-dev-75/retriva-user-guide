---
page_id: attach-company-list
language: it
title: "Allegare un elenco di aziende alla chat"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
Puoi allegare a una chat un elenco di aziende con l'icona della graffetta nella casella di testo. Compare un pannello con il nome del file, che puoi chiudere con la X.

I formati accettati dal pulsante sono .txt, .md, .csv, .xlsx e .pdf. Il file resta legato a quella chat.

Con un elenco allegato puoi chiedere, per esempio, di:

- **riconoscere le aziende** nel database (CSV, XLSX o testo semplice, una azienda per riga): Retriva elimina i duplicati e distingue le aziende trovate, quelle ambigue e quelle non trovate;
- **verificare se sono già state indirizzate** da una campagna (vedi *Verificare se le aziende sono già state indirizzate*);
- **qualificare** le aziende rispetto all'ACP (vedi *Come funziona la qualificazione ACP*);
- **importare** un file ERP o uno storico di campagna (vedi *Importare un file ERP*).

Limiti per il riconoscimento delle aziende: file fino a 10 MiB e, per impostazione predefinita, fino a 5000 righe; se il file è più lungo, la risposta lo segnala.

**Attenzione.** Finché un elenco è allegato, tutti i messaggi della chat usano gli strumenti del database aziendale, comprese le domande sui documenti. Per fare una domanda sui documenti, rimuovi prima l'elenco con la X del pannello.

## Fonti
- retriva-webui/src/features/chat/components/ChatContainer.tsx (accept=".txt,.md,.csv,.xlsx,.pdf"; pannello dell'allegato; modalità agente con sessione e allegato)
- retriva-crm-assistant/specs/044-company-list-attachment-resolution/spec.md §2, §3.1 (formati, deduplicazione, risultati, limiti 10 MiB e 5000 righe)
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §10.3 (ogni turno di una chat con allegato usa gli strumenti completi)
