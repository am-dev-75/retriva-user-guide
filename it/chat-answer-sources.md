---
page_id: chat-answer-sources
language: it
title: "Da dove arriva la risposta: documenti o database aziendale"
applies_to: []
since: "1.10.0"
---
Una domanda può essere risolta in due modi: cercando nei **documenti** delle knowledge base selezionate, oppure leggendo il **database aziendale** (DBH).

**Scelta predefinita.** Retriva decide da solo quale fonte usare, in base alla domanda. Le risposte tratte dai documenti riportano le citazioni.

**Il selettore Auto, KB, DBH.** Nella pagina Chat, nella riga in alto accanto ad *Active KBs*, scegli da dove arriva la risposta:
- *Auto*: decide Retriva, in base alla domanda;
- *KB*: cerca solo nei documenti delle knowledge base;
- *DBH*: risponde dal database aziendale.

Se nella tua installazione il selettore non c'è, al suo posto c'è l'interruttore *Database aziendale*, che equivale a *DBH*.

- Scegli *DBH* quando vuoi dati del DBH (conteggi, elenchi, stati) e la risposta sembra arrivare dai documenti.
- Una modifica ai dati è sempre e solo una proposta: valgono le consuete regole di conferma, e il selettore non le aggira.
- Una richiesta ambigua riceve comunque la richiesta di chiarimento.

**Quali documenti.** Il selettore *Active KBs*, in alto, sceglie le knowledge base in cui cercare; con *DBH* appare attenuato, perché le knowledge base non vengono usate. Vedi *Le knowledge base e la guida di Retriva*.

## Fonti
- retriva-webui/src/features/chat/components/ChatContainer.tsx (interruttore di instradamento forzato)
- retriva-webui/src/locales/it.json (chat.plane_auto, chat.plane_kb, chat.plane_data, chat.routing_override_label, chat.routing_override_tooltip)
- retriva-gateway/src/retriva_gateway/api/v2/chat.py (`_forced_agent_route`: sola lettura, guardie e conferme invariate)
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §1.1
