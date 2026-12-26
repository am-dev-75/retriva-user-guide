---
page_id: glossary
language: it
title: "Glossario: termini e stati"
applies_to: []
since: "1.10.0"
---
- **DBH** (Database Hemisphere): l'emisfero dei dati strutturati di Retriva (aziende, campagne, profili ACP, storico degli indirizzamenti). Il CRM Assistant è uno dei moduli che lo usano.
- **ACP** (Average Customer Profile): profilo del cliente medio; riassunto dettagliato, scritto da un modello, delle caratteristiche ricorrenti dei clienti di riferimento. Non tiene conto dell'offerta (CCO) e non contiene punteggi. Fino al 2026-09 era chiamato ICP.
- **Fit**: somiglianza di un'azienda con l'ACP attivo, non un giudizio su quanto sia ideale.
- **CCO** (Company Commercial Offering): il testo, scritto da te, che descrive ciò che l'azienda vende, diviso in famiglie. Come ACP e ICP, ha una bozza e una versione in uso.
- **Coorte di riferimento**: l'insieme di aziende clienti da cui si ricava un ACP; una volta approvata è un'istantanea non modificabile.
- **Azienda indirizzata**: azienda per cui un'azione di campagna in uscita è stata davvero svolta (evento ADDRESS_CONFIRMED).
- **Grace period**: periodo, in giorni di calendario, durante il quale un'azienda indirizzata non può essere inserita in una nuova campagna.
- **Codice campagna**: identificativo leggibile e unico di una campagna, per esempio 2026-CRA-IT.
- **Batch di importazione**: l'insieme delle righe analizzate di un file, in attesa di revisione, approvazione e commit.
- **AMBIGUOUS_MATCH**: riga di importazione che somiglia ad aziende esistenti solo per il nome; serve la tua scelta.
- **CONFLICT**: riga di importazione bloccata da un identificativo già assegnato a un'altra azienda.
- **Artefatto di sessione**: file generato in una chat (per esempio un Excel), scaricabile dalla pagina *Artefatti*.
- **KB di sistema**: knowledge base gestita dall'operatore, in sola lettura (la guida di Retriva).

## Fonti
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md
- retriva-crm-assistant/src/retriva_crm_assistant/global_cco.py
- retriva-crm-assistant/specs/038-campaign-governance-grace-exclusions-history/spec.md §2, §3.3, §3.4
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/matcher.py
- retriva-core/specs/051-system-product-guide-kb/spec.md §7
