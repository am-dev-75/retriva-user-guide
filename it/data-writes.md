---
page_id: data-writes
language: it
title: "Correggere i dati con un'istruzione SQL"
applies_to: [AGENT_TOOLS_ENABLED, CHANGE_SETS_ENABLED, DATA_QUERY_ENABLED, DATA_WRITE_ENABLED]
since: "1.10.0"
---
Quando nessuna correzione guidata fa al caso tuo, puoi chiedere in chat una correzione diretta dei dati aziendali. Retriva la scrive come una sola istruzione SQL (INSERT, UPDATE o DELETE) su una tabella modificabile e la prepara nel pannello delle modifiche in attesa. Non cambia nulla finché una persona con il permesso non conferma.

Le tabelle modificabili sono:
- **aziende**, solo in modifica: nome legale, paese, indirizzo, città, regione, CAP e stato (attiva, archiviata o cessata);
- **nomi**, **domini**, **ruoli**, **indirizzi**, **recapiti** dell'azienda e **relazioni** tra aziende, che si possono anche aggiungere ed eliminare;
- gli **identificativi** (partita IVA, codice fiscale e simili), che si possono aggiungere, verificare o chiudere con una data di fine, mai eliminare.

Per sapere quali colonne puoi cambiare, chiedi a Retriva di descrivere la tabella.

Con i pieni diritti sui dati (i permessi di lettura completa e di scrittura) Retriva legge ogni colonna delle tabelle delle aziende e delle campagne con il nome stesso della tabella, per esempio la città e la regione di ogni azienda. Così può controllare i valori attuali prima di proporre una modifica, e può proporla anche quando la richiesta contiene una negazione, come «aggiungi i domini che non sono già registrati»: non propone ciò che escludi.

1. **Chiedi la correzione**, per esempio: «Imposta la città a Lucca per le aziende con partita IVA IT01111111111 e IT02222222222».
2. **Retriva trova le righe esatte** con una ricerca e scrive l'istruzione limitata a quelle righe. Un UPDATE o un DELETE senza condizione viene rifiutato.
3. **Controlla l'anteprima.** Aprila con il pulsante *Modifiche in attesa (n)* sopra la casella di testo: un punto sul pulsante segnala una nuova proposta. Il pannello mostra lo scopo, quante righe cambiano e una tabella con una riga per azienda. Per ogni colonna che cambia ci sono una colonna *prima* e una *dopo*: un valore cambiato è evidenziato, un valore che resta uguale è attenuato e un valore vuoto appare come «—». L'istruzione SQL è sotto *Mostra l'istruzione SQL*. *Scarica la tabella (CSV)* salva la tabella. Le righe sono calcolate eseguendo davvero l'istruzione e annullandola subito.
4. **Conferma.** Alla conferma Retriva esegue di nuovo l'istruzione. Se nel frattempo una di quelle righe è cambiata, la modifica non viene applicata e devi prepararla di nuovo.

Una modifica **ordinaria** richiede solo la conferma del pannello. Una modifica **delicata** ti chiede di confermare una seconda volta, e il pannello dice perché: elimina righe, cambia nome legale, paese, stato o «unita a», cambia un identificativo, o cambia più di 50 righe. Retriva lo decide dalle righe che la modifica tocca, non da come l'hai chiesta. Una modifica che diventa delicata prima della conferma non viene applicata.

Per completare solo i valori mancanti, chiedilo: Retriva mette la condizione nell'istruzione (per esempio, solo dove la città è vuota), così i valori già presenti restano come sono.

Alcuni valori li imposta Retriva: gli identificativi delle righe nuove, i nomi e i domini normalizzati, l'impronta dell'indirizzo, la fonte (RETRIVA_CHAT) e chi ha confermato. Se aggiungi un dominio che appartiene già a un'altra azienda, la modifica viene rifiutata.

Non si possono eliminare in questo modo gli identificativi, né modificare le esclusioni, le osservazioni, i punteggi finanziari, gli import, le campagne e gli ACP, né unire due aziende: per i duplicati vedi la pagina *Gestire le aziende duplicate*.

Una correzione cambia al massimo 200 righe; le modifiche in attesa di una conversazione, al massimo 1000. Ogni correzione confermata resta registrata, con l'istruzione, chi l'ha proposta e chi l'ha confermata, e le righe prima e dopo.

## Fonti
- retriva-core/specs/056-generic-data-writes/spec.md (tabelle modificabili, controlli, anteprima annullata, STALE alla conferma, limiti)
- retriva-core/docs/adr/adr-053-generic-writes-declared-operation.md
- retriva-core/src/retriva/data_access/write_service.py (preview, commit, limiti, audit)
- retriva-core/src/retriva/data_access/sqlcheck.py (check_write)
- retriva-crm-assistant/src/retriva_crm_assistant/data_writes.py (le otto tabelle, colonne modificabili, valori derivati)
- retriva-core/specs/057-complete-organization-merge/spec.md §10 ("unita a" non è più modificabile)
- retriva-gateway/src/retriva_gateway/agent/data_tools.py (data_write_prompt_rule)
- retriva-webui/src/features/change-sets/components/PreviewView.tsx (anteprima riga per riga, etichette ordinaria e delicata)
- retriva-core/specs/061-full-rights-data-control/spec.md (lettura completa, identificativi, modifiche ordinarie e delicate, ammissione con pieni diritti)
- retriva-crm-assistant/src/retriva_crm_assistant/data_views_full.py (viste di lettura completa)
- retriva-core/specs/063-before-after-table/spec.md (tabella prima e dopo, nomi delle righe, CSV)
