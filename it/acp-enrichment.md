---
page_id: acp-enrichment
language: it
title: "Arricchire i clienti: quelli scelti o una coorte ACP"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
L'arricchimento cerca, per ogni cliente, lo score finanziario Creditsafe, i dati Apollo e alcuni dati da accettare: settore, paese e numero di dipendenti o fatturato. È l'unico passo che chiama Creditsafe e Apollo. Per generare un ACP servono questi dati accettati per ogni azienda della coorte.

1. **Scegli i clienti da arricchire.** Hai due modi:
   - **clienti scelti, senza coorte.** Nomina i clienti, per esempio "fai l'enrichment di questi 5 clienti: …". Non serve nessuna coorte. Si possono arricchire solo aziende con il ruolo di cliente attivo, al massimo 500 per volta. Così puoi provare su pochi clienti, controllarli e poi proseguire con gli altri;
   - **i membri di una coorte.** La coorte è l'elenco dei clienti di riferimento da cui si genera l'ACP; non è l'ACP. Puoi chiedere una coorte con un numero preciso di clienti, per esempio "proponi un campione di 40 clienti": il campione è deterministico, con gli stessi dati contiene le stesse aziende, ma non sceglie aziende che nomini tu. Per quelle, nominale: la coorte conterrà solo loro. Non serve approvare la coorte prima di arricchirla: l'approvazione viene dopo, quando hai accettato le evidenze.
2. **Leggi la stima dei costi.** Prima di arricchire, Retriva mostra quante chiamate a pagamento potrebbe fare al massimo: ricerche e report Creditsafe, crediti Apollo. Mostra anche i limiti giornalieri, se l'amministratore li ha impostati. In questa fase non chiama nessun fornitore.
3. **Approva le chiamate a pagamento.** Retriva le usa solo se il tuo messaggio le approva esplicitamente, per esempio "approvo le chiamate a pagamento". Senza approvazione esegue solo le ricerche gratuite. Se nel frattempo l'elenco è cambiato, la stima non vale più e Retriva te ne mostra una nuova.
4. **L'arricchimento gira in background.** Per ogni azienda Retriva interroga, in quest'ordine:
   - **l'identificazione**, senza chiamate a Creditsafe e Apollo, solo se l'azienda non ha né partita IVA né numero di registrazione: vedi *Identificare i clienti senza identificativo*;
   - **Creditsafe**, con la partita IVA o il numero di registrazione. Dallo stesso report ricava il sito ufficiale, i dipendenti, il fatturato e l'attività;
   - **Apollo**, con il dominio trovato. Se il dominio manca, Apollo cerca l'azienda per nome e paese e la usa solo se il risultato è unico;
   - **la ricerca web**, per i dati ancora mancanti.
5. **Confronta i valori.** Ogni valore resta *non verificato* e porta con sé la fonte. Se le fonti danno valori diversi, li vedi tutti. Retriva propone quello di Creditsafe, poi quello di Apollo, poi quello del web. Una fascia di dipendenti (per esempio "10-19") o un fatturato in una valuta diversa dall'euro compaiono solo come nota.
6. **Accetta le evidenze.** È una decisione separata. Per ogni campo accetti un solo valore: quello proposto oppure un altro a tua scelta. Se accetti il sito ufficiale, il dominio viene aggiunto all'azienda. Allo stesso modo, se accetti il numero di registrazione, la partita IVA o la sede legale trovati dall'identificazione, vengono aggiunti all'azienda. Se appartiene già a un'altra azienda, Retriva non lo aggiunge e te lo segnala.

Le evidenze accettate e lo score appartengono all'azienda: una coorte proposta più tardi le trova già, senza un secondo arricchimento.

Retriva non accetta nulla da solo e non inventa valori. La stima approvata è il massimo che spende per il lavoro; i limiti giornalieri, se impostati, si applicano anch'essi. Entrambi valgono anche se il servizio si riavvia.

## Identificare i clienti senza identificativo
Un cliente importato senza partita IVA né numero di registrazione non si può cercare su Creditsafe. Prima di chiamare Creditsafe e Apollo, Retriva lo cerca sul web. Un agente decide quali strumenti usare e in che ordine, tra i servizi di ricerca configurati, il registro pubblico GLEIF e la lettura delle pagine. I servizi di ricerca con una chiave (Tavily, RouterGrowth) usano il loro credito: non serve un'approvazione, e l'uso viene registrato. Retriva propone al massimo 5 aziende e spiega in una o due frasi perché. Gli esiti sono:
- **identificata**: l'agente è sicuro di quale azienda sia. Retriva usa quell'identificativo per Creditsafe e il sito trovato per Apollo;
- **da scegliere**: più aziende possibili, oppure l'agente ha dubbi. Retriva non fa chiamate a pagamento per quel cliente e ti mostra le aziende numerate, con nome, città, identificativo, sito e il link alla pagina in cui le ha trovate. Rispondi in chat con il numero giusto, per esempio "per Synth AG è la 2", oppure "nessuna";
- **non trovata**: nessuna azienda trovata;
- **non disponibile**: gli strumenti di ricerca non hanno funzionato abbastanza per rispondere.

Accanto a un identificativo può comparire un avviso: cifra di controllo errata, non trovato nelle pagine lette, già di un'altra azienda. Controllalo prima di accettare.

Puoi anche chiedere solo l'identificazione, senza arricchire: per esempio "identifica i clienti importati senza identificativo". Non chiama Creditsafe né Apollo e tratta al massimo 200 clienti per volta.

Quando scegli un'azienda, Retriva aggiunge al cliente l'identificativo, la sede legale e il sito trovati. Non aggiunge un identificativo che appartiene già a un'altra azienda e te lo segnala. Se rispondi "nessuna", Retriva lo ricorda e non ti ripropone quel cliente. Poi puoi ripetere l'arricchimento: la stima conta per ogni cliente da identificare fino a 2 ricerche e 1 report Creditsafe.

## Vedere come lavora la ricerca
Nella pagina di stato apri un arricchimento e scegli *Apri la console della ricerca*. La console si aggiorna da sola mentre il lavoro è in corso e resta consultabile dopo. Per ogni azienda mostra:
- gli strumenti disponibili e quelli che non lo sono, con il motivo;
- ogni decisione dell'agente: lo strumento scelto e perché;
- ogni chiamata, con la richiesta, la durata, il costo e l'eventuale errore;
- i dati recuperati, da aprire con *Dati recuperati*;
- la conclusione con la sua motivazione.

Puoi vedere una sola azienda o solo gli errori.

## Seguire un arricchimento
Puoi seguirlo in tre modi:
- **nella pagina di stato**, sezione *Arricchimenti*. Per ogni lavoro vedi:
  - lo stato e quante aziende sono fatte, per esempio "3 di 5";
  - l'azienda e la fonte in lavorazione;
  - le chiamate a pagamento usate, accanto alla stima approvata;
  - l'inizio, la fine e la durata.

  Apri il lavoro per vedere, azienda per azienda, l'esito dell'identificazione, di Creditsafe e di Apollo, con le aziende da scegliere e quali dati sono stati trovati o mancano. Per esempio: Creditsafe "non trovata" o "mancano partita IVA o numero di registrazione". La pagina mostra i nomi dei dati, non i valori: i valori li confronti in chat. Il lavoro resta visibile per 90 giorni, anche dopo un riavvio. La pagina mostra gli ultimi 50 lavori;
- **nella pagina della proposta**: dopo il commit, la voce dell'arricchimento mostra l'identificativo del lavoro e il link alla pagina di stato;
- **in chat e con un avviso**: quando il lavoro finisce, al tuo messaggio successivo nella stessa conversazione Retriva ti dice com'è andato, una volta sola. La WebUI mostra anche un avviso su qualsiasi pagina, una volta per lavoro.

Se un lavoro smette di avanzare per 30 minuti, per esempio per un riavvio del servizio, risulta *interrotto*. Le chiamate già fatte restano contate. Puoi chiedere un nuovo arricchimento.

## Fonti
- retriva-core/specs/077-model-directed-research/spec.md (agente di ricerca, strumenti, avvisi, console)
- retriva-core/specs/076-identify-before-scoring/spec.md (al massimo 5 aziende, esiti, scelta in chat, "nessuna", solo identificazione fino a 200 clienti, stima)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/identity_stage.py (esiti, scelta, scrittura di identificativo, sede legale e sito)
- retriva-web-research/src/retriva_web_research/identity_research.py (ricerca sul web, formati degli identificativi)
- retriva-core/specs/075-enrichment-progress/spec.md (lavoro durevole, avanzamento, pagina di stato, avviso in chat e nella WebUI, 90 giorni, interrotto dopo 30 minuti)
- retriva-core/specs/074-enrich-chosen-companies/spec.md (clienti scelti senza coorte, solo clienti, al massimo 500)
- retriva-core/specs/055-provider-backed-acp-enrichment/spec.md (ordine delle fonti, precedenza, stima e approvazione, campione, dominio all'accettazione)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/service.py (compute_paid_estimate, _execute, accept_job_evidence)
- retriva-crm-assistant/src/retriva_crm_assistant/creditsafe/firmographics.py (dati letti dal report Creditsafe, fasce e valute come note)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/apollo_stage.py (ricerca Apollo per nome e paese, solo risultato unico)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/paid_ledger.py (limiti per lavoro e per giorno, durevoli)
- retriva-gateway/src/retriva_gateway/agent/tools.py (propose_acp_cohort sample_size, estimate_acp_enrichment_paid_calls, enrich_acp_cohort_evidence, accept_acp_enrichment_evidence)
