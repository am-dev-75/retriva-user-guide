---
page_id: organization-edits
language: it
title: "Correggere un'azienda"
applies_to: [AGENT_TOOLS_ENABLED, CHANGE_SETS_ENABLED]
since: "1.10.0"
---
Puoi chiedere in chat di correggere un'azienda del database aziendale. Retriva prepara la modifica e la mostra nel pannello delle modifiche in attesa, con l'azienda com'è adesso e come sarà dopo. Non cambia nulla finché una persona con il permesso non conferma la modifica.

Si possono fare cinque correzioni:

- **Aggiungere un alias**: un altro nome con cui l'azienda è conosciuta, per esempio il nuovo nome dopo un cambio di ragione sociale. Il tipo predefinito è *nome commerciale*; puoi indicare anche nome precedente, insegna, marchio o nome ERP. Il nome legale non cambia.
- **Ritirare un alias**: un alias sbagliato o superato smette di valere. Resta nella storia dell'azienda e si può aggiungere di nuovo.
- **Aggiungere un ruolo**, per esempio CUSTOMER. Gli altri ruoli restano: un'azienda può essere insieme LEAD e CUSTOMER.
- **Chiudere un ruolo**, indicando il motivo. Il periodo del ruolo resta nella storia.
- **Correggere indirizzo, città, regione, CAP o paese** (codice di due lettere, per esempio IT).

Ritirare un alias, chiudere un ruolo e correggere un campo chiedono una seconda conferma che nomina l'azienda.

Con queste correzioni non si possono cambiare il nome legale, la partita IVA e gli altri identificativi, i domini e le esclusioni. Per due schede della stessa azienda, unirle, eliminarne o archiviarne una, vedi la pagina *Gestire le aziende duplicate*. Dove sono attive le correzioni dirette (pagina *Correggere i dati con un'istruzione SQL*), anche il nome legale e i domini si possono correggere in quel modo.

**Esempio.** Un'azienda ha cambiato nome ma ha mantenuto la partita IVA. Scrivi: «Aggiungi l'alias "Beta Telecom Srl a socio unico" all'azienda con partita IVA IT12345678903, aggiungi il ruolo CUSTOMER e imposta il paese IT». Retriva trova l'azienda e prepara tre modifiche: il nome legale resta quello registrato, il nuovo nome diventa un alias, CUSTOMER si aggiunge a LEAD e il paese diventa IT.

**Nella revisione di un import** la pagina mostra, per ogni riga, l'azienda com'è adesso e come sarà dopo il commit, campo per campo. Ogni modifica proposta per un'azienda esistente si può scartare singolarmente; un import non cambia mai il nome legale: un nome diverso diventa un alias.

## Fonti
- retriva-core/specs/054-clear-import-review-and-organization-edits/spec.md §4, §5
- retriva-crm-assistant/src/retriva_crm_assistant/change_set_operations.py (operazioni crm.add_organization_alias, crm.retire_organization_alias, crm.add_organization_role, crm.end_organization_role, crm.update_organization_fields)
- retriva-core/specs/057-complete-organization-merge/spec.md §5–§8 (unione, eliminazione, archiviazione)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/imports/review_view.py (adesso e dopo il commit)
