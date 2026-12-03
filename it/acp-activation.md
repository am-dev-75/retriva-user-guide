---
page_id: acp-activation
language: it
title: "Come si crea e si attiva un ACP"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
Un ACP nasce da un percorso con revisione umana. Ogni passo parte solo da una tua richiesta esplicita: chiedere di creare o ricavare l'ACP avvia soltanto la proposta, non approva e non attiva nulla.

1. **Proponi una coorte di riferimento.** Retriva propone dal database aziendale le aziende clienti da usare come esempi (solo bozza).
2. **Rivedi la coorte.** Per ogni membro decidi se includerlo, escluderlo, pesarlo o segnalarlo come anomalo o con dati insufficienti.
3. **Approva la coorte.** L'approvazione la congela in un'istantanea non modificabile.
4. **Genera la bozza ACP** dalla coorte approvata. Se vuoi un testo descrittivo più ricco, chiedi un riassunto dettagliato; le dimensioni di punteggio restano deterministiche.
5. **Invia l'ACP in revisione**, poi **approvalo**.
6. **Attivalo.** Per ogni organizzazione c'è un solo ACP attivo; ogni attivazione è registrata.

Se un ACP è già attivo, la richiesta di attivazione in chat viene rifiutata: sostituirlo è un passaggio di sostituzione governato a parte. Un'attivazione può essere annullata con il ripristino della versione precedente, che aggiunge una nuova voce al registro senza riscrivere la storia.

## Fonti
- retriva-crm-assistant/README.md ("How it works": coorte, generazione, approvazione, attivazione)
- retriva-gateway/src/retriva_gateway/agent/tools.py (propose_acp_cohort, update_acp_cohort_member, approve_acp_cohort, generate_acp, submit_acp_for_review, approve_acp, activate_acp, rollback_acp_activation)
- retriva-crm-assistant/docs/acp-replacement-activation-slice-c2.md (la sostituzione di un ACP attivo è un'operazione governata separata)
