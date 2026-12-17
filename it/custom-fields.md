---
page_id: custom-fields
language: it
title: "Campi personalizzati di aziende e campagne"
applies_to: [AGENT_TOOLS_ENABLED, CHANGE_SETS_ENABLED]
since: "1.10.0"
---
Se scrivi in chat un dato di un'azienda o di una campagna che nessun campo esistente può contenere, Retriva te lo dice e propone un **campo personalizzato**: un campo nuovo, con un nome in italiano e in inglese e un tipo adatto al dato. Per esempio, a «il settore di Esempio Srl è Alimentare» Retriva può rispondere proponendo un campo *Settore* di tipo scelta.

Retriva non crea mai un campo che non hai chiesto o approvato, e non dice mai che un dato non si può registrare. Telefono, fax, email, PEC, sito web, partita IVA, codice fiscale, indirizzo e ruolo hanno già i loro campi: per questi dati Retriva usa sempre quelli.

**Tipi di campo.** Un campo può contenere:
- testo;
- un numero;
- una data;
- sì o no;
- una scelta tra valori fissati (per esempio *Alimentare*, *Metalmeccanico*);
- un indirizzo web;
- un indirizzo email.

Un campo può accettare un solo valore per azienda o più valori (per esempio più certificazioni).

**Creare e compilare un campo.** Come ogni modifica, la proposta passa per la pagina di revisione: niente cambia finché non la confermi. Se il campo non esiste ancora, la stessa proposta contiene prima la definizione del campo e poi il valore. Puoi dare un valore anche mentre crei un'azienda o una campagna.

**Cambiare un campo.** Puoi chiedere a Retriva di:
- rinominare un campo;
- cambiarne la descrizione;
- aggiungere scelte.

Una scelta si può togliere solo se nessuna azienda o campagna la usa. La chiave tecnica e il tipo di un campo non cambiano mai.

**Ritirare un campo.** Un campo ritirato non accetta valori nuovi; i valori già scritti restano leggibili e sono segnati come *ritirato*.

**Chi può farlo.** Creare, cambiare e ritirare un campo richiede i pieni diritti sui dati (scrittura e lettura di tutto il DBH). Scrivere o cancellare valori richiede il diritto di scrittura sui dati. I valori di una campagna conclusa si possono cambiare solo in modalità correzione (vedi *Correggere i dati con un'istruzione SQL*).

**Dove li vedi.**
- Nella pagina dell'azienda, la sezione *Campi personalizzati* elenca ogni campo attivo, con il suo valore o con «—» se è vuoto.
- In chat puoi cercare le aziende o elencare le campagne per campo e valore, per esempio «quali aziende hanno settore Alimentare?».
- Nelle interrogazioni del DBH, le viste `crm.custom_field_definitions`, `crm.organization_custom_values` e `crm.campaign_custom_values`.

La WebUI non ha ancora una pagina della campagna: i valori di una campagna si vedono in chat e nella pagina di revisione. I campi personalizzati dei contatti (le persone) arriveranno con una specifica successiva.

## Fonti

- retriva-core/specs/073-custom-company-fields/spec.md (R-1…R-8)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/sql/V027__custom_fields.up.sql (tipi, controlli, campagne concluse)
- retriva-crm-assistant/src/retriva_crm_assistant/custom_field_operations.py (operazioni e diritti)
- retriva-gateway/src/retriva_gateway/agent/change_set_tools.py (custom_fields_prompt_rule)
- retriva-webui/src/features/organizations/OrganizationPage.tsx (sezione Campi personalizzati)
