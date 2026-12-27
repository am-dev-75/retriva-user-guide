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
3. **Revisione.** Il link apre la pagina di revisione dell'import; la trovi anche sotto *Import* nella pagina *Modifiche*. Vedi *La pagina di revisione* qui sotto.
4. **Conferma.** *Conferma* nella pagina di revisione approva l'import e lo scrive nel database: non serve altro. Resta disattivato, con il motivo, finché ci sono righe che attendono la tua decisione. Puoi anche chiederlo in chat. La scrittura è unica e ripetibile: se un conflitto la blocca, nulla viene scritto e puoi riprovare.

## La pagina di revisione

La pagina mostra il file in un'unica tabella, una riga per ogni riga del file: l'azienda nel file, l'azienda nel DBH, **cosa succede** a parole (per esempio "Entra nella campagna 2026-SPRING come contattata il 2025-03-03") e, per ogni campo che cambia, il valore nuovo con quello vecchio barrato. In alto, un chip per ogni esito conta le righe e filtra la tabella: *da decidere*, *aziende nuove*, *aziende aggiornate*, *solo campagna*, *nessuna modifica*, *saltate*. Una frase riassume l'import, per esempio "41 righe: 6 aziende entrano nella campagna 2026-SPRING; 35 attendono la tua decisione; nessun dato aziendale cambia."

**Una riga da decidere** apre le sue candidate. Per ognuna la pagina mostra gli indizi (nome, dominio web e se è verificato, partita IVA, codice fiscale, codice ERP: uguale, simile, diverso o assente) e cosa succede se la scegli; nulla viene scritto finché non scegli. Una breve nota spiega perché la riga attende. Poi:
- **È questa azienda** registra la corrispondenza;
- **È un'azienda nuova** crea una nuova azienda; prima la pagina ti avvisa se una candidata ha lo stesso nome o dominio (non disponibile per uno storico campagne, che non crea mai aziende);
- **Salta questa riga** esclude la riga.

**Nomi che differiscono solo per la forma societaria.** Un'azienda del DBH con lo stesso nome tranne la forma societaria (S.r.l., S.p.A., GmbH, Ltd…) è proposta come candidata, mai abbinata da sola: per esempio "Omega" per la riga "Omega S.r.l.". L'indizio del nome dice *uguale tranne la forma societaria* e mostra le due forme. Se entrambi i nomi hanno una forma e le forme sono diverse (Rossi S.r.l. e Rossi S.p.A.), l'indizio dice *uguale, forma societaria diversa*: possono essere due aziende distinte, quindi controlla prima di scegliere.

**Molte righe insieme.** *Seleziona le righe con una sola candidata chiara* spunta le righe con una sola candidata, con lo stesso nome (anche tranne la forma societaria) e nessun indizio diverso. *Conferma le corrispondenze selezionate (n)* ti dice quante righe saranno abbinate, quante hanno un dominio non verificato e quante differiscono solo per la forma societaria, poi le registra insieme.

Il nome in *Azienda nel DBH*, e quello di ogni candidata, apre la pagina dell'azienda (vedi *La pagina dell'organizzazione*).

La barra delle azioni mantiene le regole dell'import: *Conferma*, che accetta anche le proposte in attesa e dice quante sono, e *Rifiuta l'import*. *Dettagli tecnici* mostra i codici delle righe; *Console tecnica* apre i controlli di dettaglio (data della campagna, data di contatto, singole proposte).

**Esito di ogni riga:** *CREATE_ORGANIZATION* (nuova azienda), *UPDATE_EXISTING* (aggiorna un'azienda esistente), *NO_CHANGE* (nessuna modifica), *CONFLICT*, *AMBIGUOUS_MATCH*, *REJECTED_ROW* (riga scartata) e *INTERNAL_OR_TEST_ENTITY* (record interno o di prova, mai applicato).

- **CONFLICT:** per esempio la partita IVA appartiene già a un'altra azienda. Blocca l'aggiornamento automatico.
- **AMBIGUOUS_MATCH:** la riga somiglia a una o più aziende solo per il nome. Un nome da solo non autorizza mai una scrittura: devi scegliere la corrispondenza giusta oppure scartare la riga.

## Fonti
- retriva-core/specs/102-one-approval/spec.md (una richiesta, una pagina di revisione, una conferma)
- retriva-gateway/src/retriva_gateway/agent/tools.py (analyze_company_import, commit_company_import)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/matcher.py (regole di corrispondenza; AMBIGUOUS_MATCH, CONFLICT)
- retriva-crm-assistant/docs/erp-customer-identity-delivery.md (elenco delle disposizioni di riga)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/review_page.py (commit atomico, riprovabile; la console tecnica)
- retriva-core/specs/067-import-review-before-after/spec.md (la pagina di revisione, prima e dopo)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/review_model.py (esiti, indizi, cosa succede se la scegli)
- retriva-core/specs/069-legal-form-name-candidates/spec.md (nomi che differiscono solo per la forma societaria)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/legal_form.py (le forme societarie riconosciute)
- retriva-webui/src/features/imports/ImportReviewPage.tsx (la pagina)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/reports.py (NO_CHANGE, REJECTED_ROW)
