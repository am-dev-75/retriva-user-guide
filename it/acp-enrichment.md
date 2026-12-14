---
page_id: acp-enrichment
language: it
title: "Arricchire le aziende di una coorte ACP"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
Per generare un ACP servono, per ogni azienda della coorte, alcuni dati accettati: settore, paese e numero di dipendenti o fatturato. Se mancano, puoi chiedere a Retriva di cercarli.

1. **Proponi la coorte, anche come campione.** Puoi chiedere una coorte con un numero preciso di clienti, per esempio "proponi un campione di 40 clienti". Il campione è deterministico: con gli stessi dati, contiene le stesse aziende.
2. **Leggi la stima dei costi.** Prima di arricchire, Retriva mostra quante chiamate a pagamento potrebbe fare al massimo: ricerche e report Creditsafe, crediti Apollo. Mostra anche i limiti giornalieri, se l'amministratore li ha impostati. In questa fase non chiama nessun fornitore.
3. **Approva le chiamate a pagamento.** Retriva le usa solo se il tuo messaggio le approva esplicitamente, per esempio "approvo le chiamate a pagamento". Senza approvazione esegue solo le ricerche gratuite. Se nel frattempo la coorte è cambiata, la stima non vale più e Retriva te ne mostra una nuova.
4. **L'arricchimento gira in background.** Per ogni azienda Retriva interroga, in quest'ordine:
   - **Creditsafe**, con la partita IVA o il numero di registrazione. Dallo stesso report ricava il sito ufficiale, i dipendenti, il fatturato e l'attività;
   - **Apollo**, con il dominio trovato. Se il dominio manca, Apollo cerca l'azienda per nome e paese e la usa solo se il risultato è unico;
   - **la ricerca web**, per i dati ancora mancanti.
5. **Confronta i valori.** Ogni valore resta *non verificato* e porta con sé la fonte. Se le fonti danno valori diversi, li vedi tutti. Retriva propone quello di Creditsafe, poi quello di Apollo, poi quello del web. Una fascia di dipendenti (per esempio "10-19") o un fatturato in una valuta diversa dall'euro compaiono solo come nota.
6. **Accetta le evidenze.** È una decisione separata. Per ogni campo accetti un solo valore: quello proposto oppure un altro a tua scelta. Se accetti il sito ufficiale, il dominio viene aggiunto all'azienda. Se appartiene già a un'altra azienda, Retriva non lo aggiunge e te lo segnala.

Retriva non accetta nulla da solo e non inventa valori. La stima approvata è il massimo che spende per il lavoro; i limiti giornalieri, se impostati, si applicano anch'essi. Entrambi valgono anche se il servizio si riavvia.

## Fonti
- retriva-core/specs/055-provider-backed-acp-enrichment/spec.md (ordine delle fonti, precedenza, stima e approvazione, campione, dominio all'accettazione)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/service.py (compute_paid_estimate, _execute, accept_job_evidence)
- retriva-crm-assistant/src/retriva_crm_assistant/creditsafe/firmographics.py (dati letti dal report Creditsafe, fasce e valute come note)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/apollo_stage.py (ricerca Apollo per nome e paese, solo risultato unico)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/enrichment/paid_ledger.py (limiti per lavoro e per giorno, durevoli)
- retriva-gateway/src/retriva_gateway/agent/tools.py (propose_acp_cohort sample_size, estimate_acp_enrichment_paid_calls, enrich_acp_cohort_evidence, accept_acp_enrichment_evidence)
