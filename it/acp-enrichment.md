---
page_id: acp-enrichment
language: it
title: "Arricchire i clienti: quelli scelti o una coorte ACP"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
L'arricchimento cerca, per ogni cliente, lo score finanziario Creditsafe, i dati Apollo e alcuni dati da accettare: settore, paese e numero di dipendenti o fatturato. Per i lead, gli stessi dati si cercano durante la qualificazione: vedi *Come funziona la qualificazione ACP*. Per generare un ACP servono questi dati accettati per ogni azienda della coorte; per il paese basta quello scritto nella scheda.

1. **Scegli i clienti da arricchire.** Hai due modi:
   - **clienti scelti, senza coorte.** Nomina i clienti, per esempio "fai l'enrichment di questi 5 clienti: …". Non serve nessuna coorte. Si possono arricchire solo aziende con il ruolo di cliente attivo, al massimo 500 per volta. Così puoi provare su pochi clienti, controllarli e poi proseguire con gli altri;
   - **i membri di una coorte.** La coorte è l'elenco dei clienti di riferimento da cui si genera l'ACP; non è l'ACP. Puoi chiedere una coorte con un numero preciso di clienti, per esempio "proponi un campione di 40 clienti": il campione è deterministico, con gli stessi dati contiene le stesse aziende, ma non sceglie aziende che nomini tu. Per quelle, nominale: la coorte conterrà solo loro. Non serve approvare la coorte prima di arricchirla: l'approvazione viene dopo, quando hai accettato le evidenze.
2. **Leggi la stima dei costi.** Prima di arricchire, Retriva mostra quante chiamate a pagamento potrebbe fare al massimo: ricerche e report Creditsafe, crediti Apollo. Mostra anche i limiti giornalieri, se l'amministratore li ha impostati. In questa fase non chiama nessun fornitore.
3. **Approva le chiamate a pagamento.** Retriva le usa solo se il tuo messaggio le approva esplicitamente, per esempio "approvo le chiamate a pagamento". Senza approvazione esegue solo le ricerche gratuite. Se nel frattempo l'elenco è cambiato, la stima non vale più e Retriva te ne mostra una nuova.
   Nella stessa richiesta puoi escludere Creditsafe, Apollo o entrambi per alcune aziende. Per esempio: "arricchisci questi 5 clienti, ma senza Creditsafe per Synth AG". Vedi *Scegliere Creditsafe e Apollo*.
4. **L'arricchimento gira in background.** Per ogni azienda Retriva interroga, in quest'ordine:
   - **l'identificazione**, senza chiamate a Creditsafe e Apollo, solo se l'azienda non ha né partita IVA né numero di registrazione: vedi *Identificare i clienti senza identificativo*;
   - **Creditsafe**, con la partita IVA o il numero di registrazione. Dallo stesso report ricava il sito ufficiale, i dipendenti, il fatturato e l'attività;
   - **Apollo**, con il dominio trovato. Se il dominio manca, Apollo cerca l'azienda per nome e paese e la usa solo se il risultato è unico;
   - **la ricerca web**, per i dati ancora mancanti. Da qui arrivano il settore e una breve descrizione di ciò che fa l'azienda: vedi *Trovare settore e descrizione*.
5. **Confronta i valori.** Ogni valore resta *non verificato* e porta con sé la fonte. Se le fonti danno valori diversi, li vedi tutti. Retriva propone quello di Creditsafe, poi quello di Apollo, poi quello del web. I dipendenti e il fatturato possono essere un numero o una fascia, e il fatturato può essere in un'altra valuta: vedi *Fasce e altre valute*.
6. **Accetta le evidenze.** È una decisione separata. Per ogni campo accetti un solo valore: quello proposto oppure un altro a tua scelta. Se accetti il sito ufficiale, il dominio viene aggiunto all'azienda. Allo stesso modo, se accetti il numero di registrazione, la partita IVA o la sede legale trovati dall'identificazione, vengono aggiunti all'azienda. Se appartiene già a un'altra azienda, Retriva non lo aggiunge e te lo segnala.

Le evidenze accettate e lo score appartengono all'azienda: una coorte proposta più tardi le trova già, senza un secondo arricchimento.

Retriva non accetta nulla da solo e non inventa valori. La stima approvata è il massimo che spende per il lavoro; i limiti giornalieri, se impostati, si applicano anch'essi. Entrambi valgono anche se il servizio si riavvia.

## Scegliere Creditsafe e Apollo
Ogni azienda può usare Creditsafe, Apollo, entrambi o nessuno dei due. Se approvi le chiamate a pagamento e non nomini un servizio, ogni azienda li usa entrambi.
- **Solo Creditsafe:** lo score finanziario e i dati del report.
- **Solo Apollo:** dipendenti, settore e altri dati dell'azienda, ma nessuno score finanziario. Se l'azienda non ha un sito nel DBH, l'agente di ricerca lo cerca prima e Apollo usa quello. Se non lo trova, Apollo cerca per nome e paese.
- **Nessuno dei due:** solo ricerche gratuite.

**Come Creditsafe riconosce l'azienda.** Con la partita IVA o il numero di registrazione, basta che il nome sia simile. Senza numero, il nome deve essere lo stesso e deve coincidere il CAP, la città o la via. Maiuscole, punti, accenti e forma societaria scritta in un altro modo non contano: "Alfa Meccanica SpA" e "ALFA MECCANICA S.P.A." sono la stessa azienda.

La stima conta solo i servizi che hai scelto. La pagina della proposta mostra, per ogni azienda, i servizi e il numero massimo di chiamate. Retriva non può chiamare un servizio che hai escluso: la pagina di stato lo mostra come *non richiesta*. Per cambiare la scelta, chiedi di nuovo in chat: Retriva prepara una nuova stima.

## Identificare i clienti senza identificativo
Un cliente importato senza partita IVA né numero di registrazione non si può cercare su Creditsafe. Prima di chiamare Creditsafe e Apollo, Retriva lo cerca sul web. Un agente decide quali strumenti usare e in che ordine, tra i servizi di ricerca configurati, il registro pubblico GLEIF e la lettura delle pagine. I servizi di ricerca con una chiave (Tavily, RouterGrowth) usano il loro credito: non serve un'approvazione, e l'uso viene registrato. La proposta mostra quanto credito resta e, per Tavily, quante ricerche sono comprese nel piano mensile e quante a consumo, con il loro prezzo. Retriva propone al massimo 5 aziende e spiega in una o due frasi perché. Gli esiti sono:
- **identificata**: l'agente è sicuro di quale azienda sia. Retriva usa quell'identificativo per Creditsafe e il sito trovato per Apollo;
- **da scegliere**: più aziende possibili, oppure l'agente ha dubbi. Retriva non fa chiamate a pagamento per quel cliente ed elenca le aziende nella pagina di revisione, con nome, identificativo, indirizzo, sito e fonte. Scegli lì quella giusta, oppure *Nessuna di queste*;
- **non trovata**: nessuna azienda trovata;
- **non disponibile**: gli strumenti di ricerca non hanno funzionato abbastanza per rispondere.

Accanto a un identificativo può comparire un avviso: cifra di controllo errata, non trovato nelle pagine lette, già di un'altra azienda. Controllalo prima di accettare.

Puoi anche chiedere solo l'identificazione, senza arricchire: per esempio "identifica i clienti importati senza identificativo". Non chiama Creditsafe né Apollo e tratta al massimo 200 clienti per volta.

Quando scegli un'azienda, Retriva aggiunge al cliente l'identificativo, la sede legale e il sito trovati. Non aggiunge un identificativo che appartiene già a un'altra azienda, e la pagina lo dice prima che confermi. Se scegli *Nessuna di queste*, Retriva lo ricorda e non ti ripropone quel cliente. Poi puoi ripetere l'arricchimento: la stima conta per ogni cliente da identificare fino a 2 ricerche e 1 report Creditsafe.

## Trovare settore e descrizione
Retriva può cercare che cosa fa un'azienda: il settore, una descrizione di due o tre frasi in italiano e in inglese e, se una fonte li dichiara, i dipendenti e il fatturato. Un agente legge il sito dell'azienda e gli elenchi pubblici. Usa prima gli strumenti gratuiti: il sito, GLEIF e la ricerca web libera. Ricorre ai servizi di ricerca con una chiave solo se quelli gratuiti non bastano.

Succede durante ogni arricchimento. Puoi anche chiedere solo questo, senza Creditsafe né Apollo: per esempio "trova settore e descrizione dei clienti che non li hanno". Retriva tratta al massimo 200 clienti per volta, tra quelli che hanno un identificativo o un sito. La pagina di revisione dice quanti clienti sono compresi, quanti restano fuori e quanti sono saltati, e perché. Per quelli rimasti fuori ripeti la richiesta quando la ricerca è finita.

Prima di confermare, la pagina di revisione elenca le aziende e sotto ogni nome scrive perché c'è:
- *Da cercare*: i dati che mancano o sono troppo vecchi. Retriva cerca solo quelli;
- *Mai cercata prima*, oppure *Già cercata il* con la data. Se era stata solo riconosciuta (nome, indirizzo, numeri), lo dice;
- che cosa l'altra volta non è stato tenuto, e perché;
- che cosa è già stato trovato e aspetta che qualcuno lo accetti.

Ogni valore porta la frase della fonte da cui viene. Se la frase non è in una pagina letta, Retriva non registra il valore: la pagina di revisione mostra che cosa ha trovato, dove e perché l'ha scartato, e segna *Dati scartati* un'azienda di cui non ha registrato nulla. Se il valore è giusto puoi inserirlo a mano. Per i dipendenti e il fatturato la pagina dice anche se le fonti danno solo il dato del gruppo, se sono poco affidabili o se non dicono la valuta. Puoi anche chiedere in chat che cosa ha trovato la ricerca per una sola azienda. Se nessuna fonte dice che cosa fa l'azienda, il dato resta mancante e la pagina di stato mostra il motivo. Se invece la ricerca di un'azienda non è stata fatta, per esempio per un problema di connessione, la pagina di revisione la segna *non cercata*: non vuol dire che i dati non esistano, e la prossima ricerca la riprende. I valori li accetti nella pagina di revisione, come gli altri.

### Cercare solo dipendenti e fatturato
Per l'ACP basta uno dei due. Se vuoi completare solo i clienti che non hanno né l'uno né l'altro, chiedi per esempio "cerca dipendenti e fatturato dei clienti che non li hanno". Retriva li sceglie da sola, al massimo 200 per volta, e non chiama Creditsafe né Apollo. La pagina di revisione dice quanti sono compresi e quanti restano fuori, e perché. Un valore che aspetta di essere accettato conta come trovato e non viene cercato di nuovo.

### Fasce e altre valute
- **Fascia.** Se una fonte pubblica solo una fascia, Retriva la registra com'è: «50–99» oppure «più di 1.000». Non la trasforma mai in un numero. Se una fonte dà il numero esatto, usa quello.
- **Altra valuta.** Retriva registra l'importo originale e il suo valore in euro, per esempio «11,7 milioni di euro (da 10 milioni di GBP, cambio medio del 2025)». Usa il cambio della Banca centrale europea: la media dell'anno del fatturato oppure, se l'anno manca o non è finito, l'ultimo cambio pubblicato. Il valore convertito non cambia più.
- **Importo non convertito.** La Banca centrale europea non pubblica tutte le valute, per esempio non il dirham. In quel caso resta l'importo originale e la pagina lo dice. Se invece la banca non ha risposto, Retriva riprova prima di registrare la tua accettazione.
- **Fascia e numero già accettato.** Una fascia che contiene il numero già accettato è mostrata come la stessa informazione. Non lo sostituisce, a meno che tu non lo scelga.

Una fascia o un fatturato in un'altra valuta bastano perché il cliente partecipi all'ACP. Per inserire questi valori a mano vedi *Correggere i dati con un'istruzione SQL*.

## Vedere come lavora la ricerca
Nella pagina di stato apri un arricchimento e scegli *Apri la console della ricerca*. La console si aggiorna da sola mentre il lavoro è in corso e resta consultabile dopo. Ogni operazione porta data e ora. Per ogni azienda mostra:
- gli strumenti disponibili e quelli che non lo sono, con il motivo;
- ogni decisione dell'agente: lo strumento scelto e perché;
- ogni chiamata, con la richiesta, la durata, il costo e l'eventuale errore;
- i dati recuperati, da aprire con *Dati recuperati*;
- la conclusione con la sua motivazione.

Puoi vedere una sola azienda o solo gli errori.

## Controllare e accettare i dati trovati
Lo score finanziario Creditsafe viene salvato durante l'arricchimento. Ogni altro valore trovato modifica il DBH solo dopo che lo accetti nella pagina di revisione. Aprila in uno di questi modi:
- nella pagina di stato, scheda *Arricchimenti*, scegli l'etichetta *da rivedere* accanto a *concluso*;
- segui il link nell'avviso di fine lavoro, oppure in chat.

Per ogni azienda la pagina mostra, per ogni valore trovato:
- il valore che c'è ora nel DBH;
- il valore trovato e la pagina da cui viene. Il sito web si apre con un clic, in una nuova scheda. Per settore e descrizione mostra anche la frase della fonte;
- che cosa comporta l'approvazione: il valore viene aggiunto, c'è già, è diverso, oppure non si può scrivere perché è di un'altra azienda. Settore, descrizione, dipendenti e fatturato valgono per l'ACP e i punteggi e compaiono nella scheda dell'azienda tra le osservazioni;
- gli eventuali avvisi, per esempio una ragione sociale diversa o lo stesso numero trovato per due clienti. Scegli l'avviso, oppure *Non si può scrivere*, per vedere che cosa lo ha generato: i nomi o il numero confrontati, la spiegazione della ricerca, le pagine lette e il link ai passi della ricerca.

Per ogni valore scegli se accettarlo, sostituire quello attuale, rifiutarlo o decidere dopo. All'apertura sono già impostati su *accetta* solo i valori che riempiono un campo vuoto e non hanno avvisi. Se sostituisci un valore, quello vecchio resta nello storico. Un valore rifiutato si può accettare in seguito.

Un sito web o un numero ufficiale identifica una sola azienda. Se è già di un'altra, la pagina mostra *Non si può scrivere* e ti dice che cosa puoi fare:
- **sito web:** se le due aziende fanno parte dello stesso gruppo, scegli *Salva come sito del gruppo*. Il sito resta all'altra azienda e compare anche nella scheda di questa come *sito del gruppo*. Puoi sceglierlo anche quando la capogruppo non è nel DBH. Retriva non usa il sito del gruppo per riconoscere un'azienda e non lo passa ad Apollo, che risponderebbe con i dati della capogruppo;
- **partita IVA o numero di registrazione:** di solito la stessa azienda è registrata due volte. Controlla le due schede e, se è così, chiedi in chat di unirle. Altrimenti rifiuta il numero.

Applica le scelte a una sola azienda o a tutte quelle selezionate sullo schermo. Un riepilogo ti chiede conferma. Se i dati di un'azienda sono cambiati dopo che hai aperto la pagina, per quell'azienda non viene scritto nulla e la pagina te la mostra di nuovo.

In chat non puoi accettare dati: l'assistente ti dà il link alla pagina.

## Seguire un arricchimento
Puoi seguirlo in tre modi:
- **nella pagina di stato**, scheda *Arricchimenti*. Le schede in alto mostrano tutti i lavori o un solo tipo: documenti, artefatti, arricchimenti. Per ogni arricchimento vedi:
  - lo stato e quante aziende sono fatte, per esempio "3 di 5";
  - l'azienda e la fonte in lavorazione;
  - le chiamate a pagamento usate, accanto alla stima approvata;
  - l'inizio, la fine e la durata.

  Tre etichette dicono che cosa aspetta te:
  - *da confermare*: l'arricchimento è solo proposto e non è partita nessuna ricerca. La riga mostra il numero di aziende, i servizi a pagamento e la scadenza. L'etichetta apre la pagina dove lo confermi o lo scarti;
  - *da rivedere*, accanto a *concluso*: la ricerca è finita e ci sono dati da accettare. L'etichetta apre la pagina di revisione e sparisce quando non resta niente da decidere. Non conta le aziende che non sono più clienti: nella pagina di revisione le trovi sotto *Non più clienti*, e puoi ancora decidere i loro dati;
  - *simulazione*: l'arricchimento viene da una qualificazione simulata.

  Il riquadro *In attesa di te* conta quelli da confermare e da rivedere. Se lo scegli, vedi solo quelli.

  Apri il lavoro per vedere, azienda per azienda, l'esito dell'identificazione, di Creditsafe e di Apollo, con le aziende da scegliere e quali dati sono stati trovati o mancano. Per esempio: Creditsafe "non trovata" o "mancano partita IVA o numero di registrazione". Se leggi che *il nostro account Creditsafe non può leggere i report di questo paese*, l'azienda è stata trovata ma lo score non si può scaricare: chiedi a Creditsafe di attivare i report di quel paese per le API. Intanto puoi inserire lo score a mano. Questa pagina mostra i nomi dei dati, non i valori: i valori li confronti nella pagina di revisione. Il lavoro resta visibile per 90 giorni, anche dopo un riavvio. La pagina mostra gli ultimi 50 lavori;
- **nella pagina della proposta**: dopo il commit, la voce dell'arricchimento mostra l'identificativo del lavoro e il link alla pagina di stato;
- **in chat e con un avviso**: quando il lavoro finisce, al tuo messaggio successivo nella stessa conversazione Retriva ti dice com'è andato, una volta sola. Ti invita a controllare i valori solo se resta qualcosa da decidere. La WebUI mostra anche un avviso su qualsiasi pagina, una volta per lavoro.

Se durante una ricerca manca la connessione, Retriva aspetta che torni, fino a 6 ore, e poi prosegue dalla stessa azienda. I passi della ricerca mostrano l'attesa.

Se un lavoro smette di avanzare per 30 minuti, per esempio per un riavvio del servizio, risulta *interrotto*. Le chiamate già fatte restano contate. Puoi chiedere un nuovo arricchimento.

## Fonti
- retriva-core/specs/092-value-of-another-company/spec.md (valore di un'altra azienda, sito del gruppo)
- retriva-core/specs/091-enrichments-waiting-for-the-person/spec.md (etichette da confermare, da rivedere, simulazione; riquadro In attesa di te)
- retriva-core/specs/083-company-sector-and-description/spec.md (settore, descrizione, strumenti gratuiti per primi, frase della fonte, fino a 200 clienti)
- retriva-core/specs/079-choose-paid-services/spec.md (Creditsafe e Apollo scelti per azienda, sito prima di Apollo, stima per azienda)
- retriva-core/specs/078-enrichment-review-page/spec.md (pagina di revisione, effetti, sostituzione, rifiuto, scelta tra più aziende)
- retriva-core/specs/077-model-directed-research/spec.md (agente di ricerca, strumenti, avvisi, console)
- retriva-core/specs/076-identify-before-scoring/spec.md (al massimo 5 aziende, esiti, "nessuna", solo identificazione fino a 200 clienti, stima)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/identity_stage.py (esiti, scelta, scrittura di identificativo, sede legale e sito)
- retriva-web-research/src/retriva_web_research/identity_research.py (ricerca sul web, formati degli identificativi)
- retriva-core/specs/075-enrichment-progress/spec.md (lavoro durevole, avanzamento, pagina di stato, avviso in chat e nella WebUI, 90 giorni, interrotto dopo 30 minuti)
- retriva-core/specs/074-enrich-chosen-companies/spec.md (clienti scelti senza coorte, solo clienti, al massimo 500)
- retriva-core/specs/055-provider-backed-acp-enrichment/spec.md (ordine delle fonti, precedenza, stima e approvazione, campione, dominio all'accettazione)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/service.py (compute_paid_estimate, _execute, accept_job_evidence)
- retriva-crm-assistant/src/retriva_crm_assistant/creditsafe/resolver.py (come Creditsafe riconosce l'azienda)
- retriva-crm-assistant/src/retriva_crm_assistant/creditsafe/firmographics.py (dati letti dal report Creditsafe, fasce e valute come note)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/apollo_stage.py (ricerca Apollo per nome e paese, solo risultato unico)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/paid_ledger.py (limiti per lavoro e per giorno, durevoli)
- retriva-gateway/src/retriva_gateway/agent/tools.py (propose_acp_cohort sample_size, estimate_acp_enrichment_paid_calls, enrich_acp_cohort_evidence, accept_acp_enrichment_evidence)
- retriva-core/specs/097-ranges-and-other-currencies/spec.md (fasce, altre valute, ricerca di dipendenti e fatturato)
