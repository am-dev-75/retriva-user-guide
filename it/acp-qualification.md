---
page_id: acp-qualification
language: it
title: "Come funziona la qualificazione ACP"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
La qualificazione valuta un elenco di aziende rispetto all'ACP attivo.

1. **Allega l'elenco** alla chat (per esempio un file Excel).
2. **Chiedi di qualificarlo.** Prima Retriva controlla che si possa procedere: servono un ACP e un CCO, cioè il testo sull'offerta dell'azienda, in uso. Se manca qualcosa, te lo dice.
3. **Conferma nella pagina di revisione.** Per ogni lead vedi se è già nel DBH, quali dati mancano e quante chiamate a Creditsafe e quanti crediti Apollo può usare al massimo. Confermando approvi anche questa spesa: durante il lavoro non ti viene chiesto altro. Prima di confermare puoi chiedere di fare a meno dei servizi a pagamento o di usarli solo per alcuni lead.
4. **Il lavoro gira in background.** Puoi chiedere lo stato, elencare le qualificazioni della chat o annullarne una in corso. Se per lo stesso allegato ce n'è già una in corso, Retriva riporta quella invece di avviarne un'altra.
5. **Leggi i risultati.** Per ogni azienda ottieni i punteggi ACP, ICP e CCO, il merito di credito, il punteggio complessivo tra 0,0 e 1,0, un verdetto, le evidenze e le statistiche di estrazione.

I verdetti possibili sono: *strong fit*, *possible fit*, *weak fit*, *not a fit*, *insufficient evidence* (evidenze insufficienti), *identity unresolved* (azienda non identificata) ed *extraction review required* (serve rivedere l'estrazione dei dati).

## Come nascono punteggi e verdetto

Un modello legge le informazioni raccolte sull'azienda e dà tre punteggi da 0 a 1, ciascuno con il motivo e i passi su cui si basa:

- **ACP:** quanto somiglia ai tuoi clienti. Non dice quanto sia ideale.
- **ICP:** quanto corrisponde al cliente che hai descritto.
- **CCO:** quanto le serve la tua offerta. Il modello guarda ogni famiglia di prodotti e servizi; conta la più utile, e il rapporto dice per che cosa.

Il punteggio complessivo combina i tre punteggi, con i pesi delle impostazioni, e il merito di credito. **Il verdetto dipende solo dal punteggio complessivo:**

| Punteggio complessivo | Verdetto |
|---|---|
| da 0,75 | *strong fit* |
| da 0,50 | *possible fit* |
| da 0,25 | *weak fit* |
| sotto 0,25 | *not a fit* |
| non disponibile | *insufficient evidence* |

Un solo punteggio basso, quindi, non basta a escludere un'azienda. Il merito di credito passa se è maggiore o uguale alla soglia: con soglia 0,60 uno score di 0,60 passa. Se è sotto la soglia, il punteggio complessivo è 0. Se manca il merito di credito o uno dei tre punteggi, per esempio perché le informazioni non bastano o il modello non risponde, il punteggio complessivo non c'è: non è uno zero, e il rapporto dice che cosa manca.

Una qualificazione già conclusa tiene i suoi punteggi e il suo verdetto. Fino al 2026-12-26 il verdetto dipendeva solo dall'ACP: il rapporto lo segnala. Per avere il nuovo, qualifica di nuovo l'azienda.

Al termine trovi un rapporto in Markdown e uno in Excel nella pagina *Artefatti* (vedi *Esportare in Excel*).

## I dati mancanti

Prima di dare i punteggi, Retriva cerca per ogni lead i dati che servono e che mancano: identificativi, merito di credito, dipendenti, fatturato, settore e attività. Guarda prima nel DBH, poi sul web, poi usa Creditsafe e Apollo. Ciò che è già noto e ancora valido non viene cercato né pagato di nuovo.

- **Il merito di credito si cerca solo su Creditsafe.** Un rating letto sul web non lo sostituisce. Se un utente che ne ha i permessi ha inserito lo score a mano, vale quello e Creditsafe non viene chiamato (vedi *Correggere i dati con un'istruzione SQL*). Gli altri dati possono venire da ogni strumento di Retriva.
- **Ogni dato ha la sua fonte.** Il rapporto indica il servizio, la pagina o la scheda da cui viene, e la data. Un valore senza fonte non viene usato.
- **Se un dato non si trova**, il rapporto dice dove è stato cercato e perché manca.
- **Se più aziende corrispondono al lead**, Retriva non paga nulla per quel lead e ti mostra i candidati. Dopo la tua scelta puoi far completare solo quel lead.
- **Dove vanno i dati trovati.** Se l'azienda è nel DBH, il merito di credito viene registrato e gli altri valori aspettano che tu li accetti. Se non c'è, restano con la qualificazione.

## Simulare una qualificazione

Puoi chiedere a Retriva di trattare un'azienda come se fosse un lead, per vedere come nasce ogni punteggio. Per esempio: «Fai finta che Alfa Meccanica sia un lead e simulane la qualificazione». Non serve un file.

- **Quali aziende:** clienti, altre aziende del DBH, aziende che non ci sono, oppure un'azienda che descrivi tu, anche inventata. In quest'ultimo caso Retriva usa solo la tua descrizione e non cerca nulla.
- **Lo stesso processo:** la simulazione esegue la qualificazione vera, con la ricerca dei dati mancanti. Se può spendere, ti chiede di confermare il massimo nella pagina di revisione; altrimenti parte subito.
- **Cosa vedi:** tutti i punteggi con i motivi e la formula, i dati trovati con la fonte e ogni passo con il tempo, il modello e le chiamate a pagamento. Dove il processo vero si fermerebbe, la simulazione lo dice e prosegue.
- **Gli stessi punteggi:** punteggi e verdetto nascono come in una qualificazione vera.
- **Prove:** puoi cambiare, solo per quella simulazione, la versione dell'ACP, il testo dell'ICP o del CCO (anche la loro bozza), i pesi, la soglia, il merito di credito e il modello che dà i punteggi (quello delle attività o quello della chat) con il suo livello di ragionamento. Puoi anche chiedere di ignorare ciò che il DBH sa già. Il risultato elenca che cosa è cambiato.
- **Che cosa resta:** la simulazione viene salvata con il suo rapporto, così puoi rileggerla o confrontarne due. Non compare tra le qualificazioni vere e non cambia lo stato dell'azienda. I dati veri trovati per un'azienda del DBH si conservano come in una qualificazione.

Se l'ACP è stato generato anche da quell'azienda, Retriva ti avvisa che il confronto è favorevole in partenza.

Per simulare serve lo stesso permesso che serve per qualificare.

## Fonti
- retriva-core/specs/088-simulated-qualification/spec.md (dati mancanti, merito di credito, simulazione)
- retriva-core/specs/090-scores-given-by-a-model/spec.md (punteggi ACP, ICP e CCO dati da un modello)
- retriva-gateway/src/retriva_gateway/agent/simulation_tools.py (simulate_qualification, get_simulation, list_simulations)
- retriva-core/specs/096-cco-in-use-and-verdict/spec.md (un solo verdetto, sul punteggio complessivo)
- retriva-crm-assistant/src/retriva_crm_assistant/lead_enrichment.py (ricerca dei dati mancanti di un lead)
- retriva-core/specs/084-acp-narrative-is-the-profile/spec.md (punteggio ACP dato dal modello, con motivo e passi)
- retriva-gateway/src/retriva_gateway/agent/tools.py (qualify_candidates, get_qualification_readiness, get_qualification_job, get_qualification_results, list_qualification_jobs, cancel_qualification_job)
- retriva-crm-assistant/src/retriva_crm_assistant/models.py (QualificationTier)
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md (semantica del fit)
- retriva-crm-assistant/src/retriva_crm_assistant/global_cco.py (il CCO è il documento globale sull'offerta, definito a mano)
