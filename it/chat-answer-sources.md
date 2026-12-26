---
page_id: chat-answer-sources
language: it
title: "Da dove arriva la risposta: documenti o database aziendale"
applies_to: []
since: "1.10.0"
---
Una domanda può essere risolta in due modi: cercando nei **documenti** delle knowledge base selezionate, oppure leggendo il **database aziendale** (DBH).

**Scelta predefinita.** Retriva decide da solo quale fonte usare, in base alla domanda. Le risposte tratte dai documenti riportano le citazioni.

**La riga in alto della chat.** A sinistra trovi il nome della conversazione aperta (*Nuova chat* se non è ancora iniziata), al centro il selettore della fonte e a destra *Active KBs*.

**Il selettore Auto, KB, DBH.** Al centro della riga in alto scegli da dove arriva la risposta:
- *Auto*: decide Retriva, in base alla domanda;
- *KB*: cerca solo nei documenti delle knowledge base;
- *DBH*: risponde dal database aziendale.

Se nella tua installazione il selettore non c'è, al suo posto c'è l'interruttore *Database aziendale*, che equivale a *DBH*.

- Scegli *DBH* quando vuoi dati del DBH (conteggi, elenchi, stati) e la risposta sembra arrivare dai documenti.
- Una modifica ai dati è sempre e solo una proposta: valgono le consuete regole di conferma, e il selettore non le aggira.
- Una richiesta ambigua riceve comunque la richiesta di chiarimento.

**Quali documenti.** Il selettore *Active KBs*, in alto a destra nella chat, sceglie le knowledge base in cui cercare; con *DBH* appare attenuato, perché le knowledge base non vengono usate. Vedi *Le knowledge base e la guida di Retriva*.

**Richiamare una domanda.** Nel campo della chat, *Freccia su* riporta le domande già fatte in questa conversazione, dalla più recente; *Freccia giù* torna avanti, fino a quello che stavi scrivendo. Puoi modificare la domanda prima di inviarla. In un testo di più righe le frecce spostano prima il cursore.

## Come viene controllata la risposta
Quando la risposta viene dal DBH, un secondo modello la confronta con i dati letti prima che tu la veda. In quel momento la chat scrive *Controllo la risposta con i dati…*. Se qualcosa non torna, Retriva rilegge i dati e decide se correggere. Puoi interrompere come sempre.

- **Non verificato**, sotto la risposta, elenca le frasi che restano in dubbio. Possono essere giuste: controllale prima di usarle.
- **Questa risposta non è stata controllata con i dati** compare se il controllo non è riuscito o ha superato 20 secondi.

Il controllo trova molti errori, non tutti. Per i dati che contano fai riferimento alla riga *Dati scritti dal sistema* e alla pagina di revisione, che non sono scritti da un modello.

**La riga Dati scritti dal sistema** compare sotto la risposta quando Retriva ha preparato una richiesta o letto un conteggio. La risposta la scrive l'intelligenza artificiale, che può sbagliare; questa riga invece la scrive il sistema. Se i numeri sono diversi, chiedi a Retriva di ricontrollare.

- Per una richiesta dice a che punto è **in questo momento**, anche sotto un messaggio vecchio: per esempio «aspetta una conferma» o «confermata e fatta il 2026-01-10 09:49». Per una ricerca trovi «confermata, lavoro avviato»: la ricerca finisce più tardi.
- *Apri e controlla* apre la pagina in cui vedi che cosa cambierebbe. Finché non confermi, non cambia nulla.
- *Dettagli* mostra i numeri: quante aziende sono comprese, quante restano fuori e quante sono saltate, con il motivo, e i conteggi letti dal DBH con data e ora.
- Fermati sul punto interrogativo per leggere una breve spiegazione.

L'amministratore può spegnere il controllo o cambiare il modello che lo esegue.

## Fonti
- retriva-core/specs/095-answers-checked-against-data/spec.md (controllo della risposta, riga *Dati scritti dal sistema*)
- retriva-webui/src/features/chat/useQuestionHistory.ts (frecce su e giù)
- retriva-webui/src/features/chat/components/ChatContainer.tsx (interruttore di instradamento forzato)
- retriva-webui/src/locales/it.json (chat.plane_auto, chat.plane_kb, chat.plane_data, chat.routing_override_label, chat.routing_override_tooltip)
- retriva-gateway/src/retriva_gateway/api/v2/chat.py (`_forced_agent_route`: sola lettura, guardie e conferme invariate)
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §1.1
