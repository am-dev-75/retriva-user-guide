---
page_id: erp-import
language: it
title: "Importare un file ERP"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
L'importazione porta nel database aziendale le aziende di un file ERP. Prima di scrivere c'è sempre una revisione.

1. **Allega il file** ERP (Excel) alla chat e chiedi di importare le aziende.
2. **Analisi.** Retriva prepara un *batch* con le modifiche proposte, i conflitti e un link per la revisione. L'analisi non modifica mai i dati. Se il tipo di file è ambiguo, ti chiede quale profilo usare; se lo stesso file è già stato analizzato, ti dice lo stato del batch esistente.
3. **Revisione.** Controlla le righe nella pagina di revisione: scegli l'azienda giusta per le righe ambigue oppure scarta la riga.
4. **Approvazione.**
5. **Commit.** Solo se lo chiedi esplicitamente, Retriva scrive nel database e ti restituisce il rapporto di cosa è stato creato o aggiornato. Il commit è una transazione unica e ripetibile: se un conflitto lo blocca, nulla viene scritto e puoi riprovare.

**Esito di ogni riga:** *CREATE_ORGANIZATION* (nuova azienda), *UPDATE_EXISTING* (aggiorna un'azienda esistente), *NO_CHANGE* (nessuna modifica), *CONFLICT*, *AMBIGUOUS_MATCH*, *REJECTED_ROW* (riga scartata) e *INTERNAL_OR_TEST_ENTITY* (record interno o di prova, mai applicato).

- **CONFLICT:** per esempio la partita IVA appartiene già a un'altra azienda. Blocca l'aggiornamento automatico.
- **AMBIGUOUS_MATCH:** la riga somiglia a una o più aziende solo per il nome. Un nome da solo non autorizza mai una scrittura: devi scegliere la corrispondenza giusta oppure scartare la riga.

## Fonti
- retriva-gateway/src/retriva_gateway/agent/tools.py (analyze_company_import, commit_company_import)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/matcher.py (regole di corrispondenza; AMBIGUOUS_MATCH, CONFLICT)
- retriva-crm-assistant/docs/erp-customer-identity-delivery.md (elenco delle disposizioni di riga)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/review_page.py (commit atomico, riprovabile)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/reports.py (NO_CHANGE, REJECTED_ROW)
