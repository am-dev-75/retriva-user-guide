---
page_id: acp-activation
language: it
title: "Come si crea e si attiva un ACP"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
Un ACP nasce da due tue decisioni: da quali clienti ricavarlo e se il profilo va bene. Chiedere un ACP prepara soltanto una proposta: nulla viene approvato o attivato finché non lo confermi nella pagina di revisione.

## Da clienti che nomini tu
1. **Nomina i clienti**, per esempio "crea l'ACP da questi cinque clienti: …". Retriva prepara una sola proposta.
2. **Controlla la proposta.** Mostra ogni azienda con settore, paese, dipendenti e fatturato. Un'azienda senza settore, paese e almeno uno tra dipendenti e fatturato viene *lasciata fuori*, con i dati che mancano. Puoi arricchirla o inserire i valori nella sua scheda, poi rifare la richiesta.
3. **Conferma.** Retriva crea la coorte con quelle aziende e nessun'altra, la approva e genera la bozza dell'ACP. L'ACP in uso non cambia. Se i dati di un'azienda sono cambiati dopo la proposta, non viene applicato nulla: rifai la richiesta.
4. **Decidi sulla bozza** nella sua pagina di revisione, che mostra il profilo, le aziende da cui deriva e l'ACP che sostituisce:
   - **Approva e attiva**: la qualifica dei candidati lo usa da subito;
   - **Solo approva**: puoi attivarlo più tardi dalla stessa pagina;
   - **Rifiuta**: l'ACP in uso non cambia.

Con meno di dieci aziende il profilo si basa su pochi esempi, e la pagina lo segnala. Chiedi un riassunto dettagliato se vuoi un testo più ricco; le dimensioni di punteggio restano deterministiche.

## Da tutti i clienti
Se non nomini aziende, Retriva propone tutti i clienti ammissibili come coorte in bozza. Per ogni membro decidi se includerlo, escluderlo, pesarlo o segnalarlo come anomalo o con dati insufficienti. Poi chiedi di approvare la coorte e di generare la bozza. L'ultimo passo è la stessa pagina di revisione.

Per ogni organizzazione c'è un solo ACP attivo; ogni attivazione è registrata. Un'attivazione può essere annullata con il ripristino della versione precedente, che aggiunge una nuova voce al registro senza riscrivere la storia.

## Eliminare una coorte

Chiedi in chat, per esempio: «Elimina le coorti Clienti 2025 e Prova». Retriva prepara una sola proposta per tutte, anche se hanno centinaia di membri. La pagina di revisione mostra per ciascuna la data di creazione, le versioni, i membri e gli ACP che ne derivano.

- Una coorte **mai approvata** viene eliminata con le sue versioni e i suoi membri. Non si può recuperare, quindi la pagina chiede una seconda conferma.
- Una coorte **approvata**, o da cui deriva un ACP, viene archiviata: resta nella storia, ma non genera più ACP e non compare negli elenchi. Gli ACP esistenti non cambiano.

Le aziende non vengono mai toccate. Se nel frattempo una delle coorti cambia, non viene applicato nulla e devi ripetere la richiesta.

## Fonti
- retriva-crm-assistant/README.md ("How it works": coorte, generazione, approvazione, attivazione)
- retriva-gateway/src/retriva_gateway/agent/tools.py (propose_acp_cohort, update_acp_cohort_member, approve_acp_cohort, generate_acp, submit_acp_for_review, approve_acp, activate_acp, rollback_acp_activation)
- retriva-crm-assistant/docs/acp-replacement-activation-slice-c2.md (la sostituzione di un ACP attivo è un'operazione governata separata)
- retriva-core/specs/080-acp-from-chosen-customers/spec.md (una proposta dai clienti nominati, una pagina di revisione per l'ACP)
