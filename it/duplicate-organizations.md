---
page_id: duplicate-organizations
language: it
title: "Gestire le aziende duplicate"
applies_to: [AGENT_TOOLS_ENABLED, CHANGE_SETS_ENABLED]
since: "1.10.0"
---
Quando nel database aziendale ci sono due schede della stessa azienda, o di aziende simili, puoi chiedere in chat di trovarle e decidere tu come gestire ciascuna coppia. Retriva mostra i fatti che contano (partita IVA, codici ERP, paese, storia di campagne e ACP) e le scelte possibili, senza mai scegliere al posto tuo. Ogni scelta viene preparata nel pannello delle modifiche in attesa e non cambia nulla finché una persona con il permesso non conferma.

Le scelte sono:
- **Unire** le due schede, indicando quale resta. Identificativi, nomi, domini, ruoli, indirizzi, recapiti, esclusioni e informazioni della scheda duplicata passano a quella che resta. Il nome legale del duplicato resta come nome precedente (puoi chiedere che diventi un nome commerciale o di fantasia, o che non resti). Puoi anche chiedere che alcuni campi, per esempio la città o il nome legale, vengano presi dal duplicato. Le righe uguali a quelle già presenti vengono chiuse e restano come storico. La storia di importazioni, campagne e ACP resta sulla scheda duplicata e porta all'azienda che resta. Un'esclusione del duplicato, per esempio "non contattare", protegge anche l'azienda che resta.
- **Eliminare** una scheda, per esempio un record di prova o un duplicato vuoto. Se la scheda ha una partita IVA o un'esclusione attiva, Retriva chiede una conferma esplicita. L'eliminazione è rifiutata se la scheda ha storia di campagne, di ACP o di punteggi finanziari, o se altre schede sono state unite in lei: in quel caso conviene unirla o archiviarla.
- **Archiviare** una scheda: resta com'è, con tutta la sua storia, ma le operazioni future la ignorano. Un nuovo calcolo dell'ACP non la conta, una nuova coorte non la propone, la selezione delle campagne la esclude e l'arricchimento non la cerca. Un ACP calcolato prima la mantiene. Un'importazione che la riconosce dalla partita IVA la segnala ("corrisponde a un'azienda archiviata") senza modificarla. Puoi indicare anche che l'azienda ha cessato l'attività. Un'azienda archiviata si può ripristinare.
- **Segnare come distinte** due aziende simili ma diverse, per esempio una società e la sua filiale estera. Le ricerche dei duplicati non le propongono più. La decisione si può ritirare.
- **Collegarle** con una relazione (per esempio filiale di), oppure **lasciarle come sono**.

Se le due schede hanno partite IVA diverse dello stesso tipo, l'unione viene rifiutata come probabili entità legali distinte: puoi segnarle come distinte, collegarle o, se sono davvero la stessa azienda, confermarlo e unirle.

**Unire o eliminare?** Unisci quando le due schede sono la stessa azienda e vuoi conservarne tutti i dati. Elimina solo una scheda senza storia che non serve. Archivia quando la scheda ha una storia da conservare ma non deve più entrare nel lavoro futuro.

**Esempio.** Scrivi: «Ci sono aziende duplicate?». Retriva elenca le coppie. Rispondi: «Unisci la seconda Selva Componenti nella prima e archivia il record di prova». Retriva prepara le due modifiche; nel pannello vedi le due schede affiancate, le righe che passano e quelle che si chiudono.

L'unione e l'eliminazione non si possono annullare da chat. Retriva registra però ogni riga spostata o eliminata con i valori precedenti.

## Fonti
- retriva-core/specs/057-complete-organization-merge/spec.md §5–§11
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/organization_resolution.py (piano di unione ed eliminazione, archiviazione, coppie distinte)
- retriva-crm-assistant/src/retriva_crm_assistant/change_set_operations.py (crm.merge_organizations, crm.delete_organization, crm.archive_organization, crm.restore_organization, crm.mark_organizations_distinct)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/sql/V020__organization_resolution.up.sql (manifesti, coppie distinte, eliminazione con storia)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/qualification/generation.py (membri archiviati esclusi dal ricalcolo)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/matcher.py (MATCHES_ARCHIVED)
- retriva-gateway/src/retriva_gateway/agent/change_set_tools.py (duplicate_resolution_prompt_rule)
- retriva-webui/src/features/change-sets/components/PreviewView.tsx (anteprime di unione, eliminazione, archiviazione)
