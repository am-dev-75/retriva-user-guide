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
3. **Controlla l'anteprima.** Retriva ti dà il link *Apri la pagina di revisione*, che si apre in una nuova scheda; lo trovi anche nel pannello *Modifiche in attesa (n)* sopra la casella di testo e nella pagina *Modifiche*. La pagina mostra tutti i blocchi in una sola tabella, con una riga per azienda: per ogni campo che cambia c'è il valore nuovo, con quello vecchio barrato accanto. Le righe sono calcolate eseguendo davvero l'istruzione e annullandola subito.
4. **Conferma.** Alla conferma Retriva esegue di nuovo l'istruzione. Se nel frattempo una di quelle righe è cambiata, la modifica non viene applicata e devi prepararla di nuovo.

Una modifica **ordinaria** richiede una sola conferma. Una modifica **delicata** ti chiede di confermare una seconda volta, e il pannello dice perché: elimina righe, cambia nome legale, paese, stato o «unita a», cambia un identificativo, o cambia più di 50 righe. Retriva lo decide dalle righe che la modifica tocca, non da come l'hai chiesta. Una modifica che diventa delicata prima della conferma non viene applicata.

Per completare solo i valori mancanti, chiedilo: Retriva mette la condizione nell'istruzione (per esempio, solo dove la città è vuota), così i valori già presenti restano come sono.

Alcuni valori li imposta Retriva: gli identificativi delle righe nuove, i nomi e i domini normalizzati, l'impronta dell'indirizzo, la fonte (RETRIVA_CHAT) e chi ha confermato. Se aggiungi un dominio che appartiene già a un'altra azienda, la modifica viene rifiutata.

Senza i pieni diritti non si possono eliminare in questo modo gli identificativi, né modificare le altre tabelle. Le aziende non si uniscono mai con una correzione diretta: per i duplicati vedi la pagina *Gestire le aziende duplicate*.

Una correzione cambia al massimo 200 righe; le modifiche in attesa di una conversazione, al massimo 1000, in non più di 50 blocchi: li approvi insieme, con una sola richiesta. Quando chiedi delle proposte, Retriva ti dice solo quelle in attesa in quel momento: una proposta che hai confermato o scartato, o che è scaduta, non è più in attesa e Retriva può prepararla di nuovo.

Ogni correzione confermata resta registrata, con l'istruzione, chi l'ha proposta e chi l'ha confermata, e le righe prima e dopo.

## Con i pieni diritti: tutto il DBH

Con i pieni diritti sui dati puoi modificare a mano ogni tabella del DBH: aziende, campagne, ACP, coorti, import e impostazioni. Puoi aggiungere, cambiare ed eliminare righe. Retriva usa la proposta dedicata quando esiste, altrimenti una correzione diretta; non ti risponde che manca un'operazione. Puoi anche creare un'azienda a mano («Crea l'azienda Alfa Meccanica Srl, Pisa, partita IVA …»): Retriva la prepara con nome legale, sede e identificativi in una sola proposta, rifiuta un identificativo che appartiene già a un'altra azienda e ti avvisa se esiste già un'azienda con lo stesso nome. Sulle tabelle elencate sopra puoi inoltre eliminare un identificativo o cambiarne tipo e valore, spostare un nome, un dominio, un ruolo, un indirizzo o un recapito su un'altra azienda e modificare ogni colonna. Le aziende si eliminano e si uniscono solo con le proposte dedicate. Gli altri utenti continuano a vedere solo le tabelle e le colonne elencate sopra.

Restano comunque valide le regole di integrità: chiavi, collegamenti tra tabelle, valori ammessi e separazione tra clienti. Una modifica che le viola viene rifiutata e Retriva te ne dice il motivo. Le sole tabelle che si leggono ma non si modificano sono il registro di audit e il registro delle chiamate a pagamento ai fornitori.

## Score finanziari manuali

Puoi inserire a mano lo score finanziario di una o più aziende, per esempio: «Inserisci questi score finanziari: Alfa Meccanica 0.5, Beta Robotica 0.72». Retriva cerca ogni nome nel DBH e prepara una sola proposta con una riga per azienda, con lo score attuale e quello nuovo. Se un nome corrisponde a più aziende, o a nessuna, te lo chiede invece di indovinare.

- **Scala:** lo score va da 0 a 1. Retriva non converte mai una scala: per un valore come 72 ti chiede se intendi 0.72. Lo score che leggi sul sito di Creditsafe va da 1 a 100: dividilo per 100, come fa Retriva con quello che riceve da Creditsafe. Per esempio 47 diventa 0.47.
- **Quale score conta:** lo score manuale vale più di quello di Creditsafe e non scade, finché non lo sostituisci o lo chiudi. Gli aggiornamenti di Creditsafe restano registrati, ma non lo sostituiscono.
- **Chiudere uno score manuale:** chiedi di toglierlo («togli lo score manuale di Alfa Meccanica»). L'azienda torna allo score di Creditsafe, se c'è.
- **Storico:** ogni score inserito resta nello storico, anche quando lo sostituisci.
- **Fonte:** ogni qualificazione indica se ha usato uno score manuale o di Creditsafe.

Fino a 50 aziende basta una conferma; oltre, la modifica è delicata. Una proposta contiene al massimo 200 aziende.

## Dipendenti e fatturato a mano

Puoi inserire a mano i dipendenti e il fatturato di una o più aziende, per esempio: «Alfa Meccanica ha 50-99 dipendenti e un fatturato 2025 di 10 milioni di sterline». Retriva prepara una sola proposta con il valore attuale e quello nuovo, e i valori confermati prendono il posto di quelli accettati.

- **Fascia:** scrivi la fascia come la conosci, anche aperta («più di 1.000»). Retriva non la trasforma in un numero.
- **Valuta:** indica quella originale. Retriva converte in euro con il cambio della Banca centrale europea; vedi *Fasce e altre valute* nella pagina sull'arricchimento.

Fino a 50 aziende basta una conferma; oltre, la modifica è delicata. Una proposta contiene al massimo 200 aziende.

## Correzioni dei record protetti

Alcuni record sono protetti: gli storici che si possono solo allungare (eventi delle campagne, transizioni, approvazioni e attivazioni degli ACP, osservazioni degli score), i record approvati o congelati (versioni degli ACP inviate, coorti approvate, policy di grazia dopo la bozza, esecuzioni avviate) e l'identità di una campagna. Le procedure normali non li cambiano.

Con i pieni diritti puoi comunque correggerli. Retriva prepara la stessa modifica come **correzione**, con un motivo:

1. La pagina di revisione mostra un avviso con la protezione che viene superata e il motivo.
2. Una correzione è sempre delicata: ti chiede una seconda conferma.
3. Ogni riga corretta resta registrata nel registro di audit, con chi ha confermato, il motivo e i valori prima e dopo.

Senza correzione, i record protetti si comportano come sempre.

## Rivedere una modifica grande

Nella pagina di revisione:

- **Riepilogo:** in alto vedi quanti blocchi, righe, aziende e campi cambiano. *Righe delicate* mostra solo le righe che chiedono una seconda conferma.
- **Blocchi:** a sinistra c'è l'elenco dei blocchi. Scegli *Tutti i blocchi* o un blocco solo; la casella accanto a ogni blocco lo include nella conferma.
- **Cerca e ordina:** la casella di ricerca (tasto `/`) trova un'azienda o un valore; un clic sull'intestazione di una colonna ordina la tabella.
- **Campi:** *Solo i campi che cambiano* nasconde i campi che non cambiano in nessuna riga visibile. *Mostra i campi tecnici* mostra i valori impostati da Retriva (identificativi, fonte, impronta). *Prima e dopo affiancati* mostra due colonne per campo.
- **Righe nuove e rimosse:** una riga nuova ha l'etichetta *Nuovo*; una riga rimossa è barrata.
- **CSV:** *Scarica CSV* salva le righe che vedi.
- **Decidere:** la barra in basso conferma i blocchi selezionati, rimuove un blocco o scarta tutto. Per rimuovere un blocco aprilo prima nell'elenco; se ne resta uno solo da decidere, non serve. Quando non c'è più nulla da decidere la richiesta si chiude. Se scarti dopo aver già confermato una parte, ciò che è stato applicato resta. Dopo la conferma la pagina resta e mostra l'esito di ogni blocco. Accanto al pulsante di conferma leggi che cosa sarà in vigore dopo; con l'esito, che cosa lo è adesso. Una richiesta si conferma una volta sola. Se ti manca un permesso per farla entrare in vigore, la pagina lo dice prima: puoi confermare lo stesso, e a chi ha quel permesso basterà una conferma.

## Fonti
- retriva-core/specs/102-one-approval/spec.md (una richiesta, una pagina di revisione, una conferma)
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
- retriva-core/specs/064-change-review-page/spec.md (pagina di revisione)
- retriva-core/specs/065-reliable-chat-references/spec.md (cosa è in attesa ora)
- retriva-core/specs/071-manual-financial-scores-and-write-paths/spec.md (tutto il DBH modificabile, score manuali, correzioni)
- retriva-crm-assistant/src/retriva_crm_assistant/data_writes_full.py (le tabelle con i pieni diritti, le protezioni)
- retriva-crm-assistant/src/retriva_crm_assistant/data_registry.py (come si modifica ogni tabella del DBH)
- retriva-crm-assistant/src/retriva_crm_assistant/change_set_operations.py (crm.record_financial_scores, crm.record_company_figures)
- retriva-crm-assistant/src/retriva_crm_assistant/financial_gate.py (lo score manuale vale più di Creditsafe e non scade)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/sql/V025__full_manual_control.up.sql (modalità correzione, audit)
