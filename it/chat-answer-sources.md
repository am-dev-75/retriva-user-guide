---
page_id: chat-answer-sources
language: it
title: "Da dove arriva la risposta: documenti o database aziendale"
applies_to: []
since: "1.10.0"
---
Una domanda può essere risolta in due modi: cercando nei **documenti** delle knowledge base selezionate, oppure leggendo il **database aziendale** (CRM).

**Scelta predefinita.** Retriva decide da solo quale fonte usare, in base alla domanda. Le risposte tratte dai documenti riportano le citazioni.

**L'interruttore "Database aziendale".** Nella pagina Chat, in alto a destra, l'interruttore *Database aziendale* fa rispondere Retriva dal database aziendale invece che dai documenti.

- Usalo quando vuoi dati del CRM (conteggi, elenchi, stati) e la risposta sembra arrivare dai documenti.
- Resta in sola lettura. Se chiedi un'operazione che modifica dati, valgono le consuete regole di conferma: l'interruttore non le aggira.
- Una richiesta ambigua riceve comunque la richiesta di chiarimento.

**Quali documenti.** Il selettore *Active KBs*, in alto, sceglie le knowledge base in cui cercare. Vedi *Le knowledge base e la guida di Retriva*.

In questa versione l'unico interruttore nella chat è *Database aziendale*: non esiste un interruttore separato *Documenti*.

## Fonti
- retriva-webui/src/features/chat/components/ChatContainer.tsx (interruttore di instradamento forzato)
- retriva-webui/src/locales/it.json (chat.routing_override_label, chat.routing_override_tooltip)
- retriva-gateway/src/retriva_gateway/api/v2/chat.py (`_forced_agent_route`: sola lettura, guardie e conferme invariate)
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §1.1
