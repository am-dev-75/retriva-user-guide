---
page_id: grace-check
language: it
title: "Verificare se le aziende sono già state indirizzate"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_CRM_PRESENCE_TOOLS_ENABLED]
since: "1.10.0"
---
Puoi chiedere se alcune aziende sono già state indirizzate in una campagna passata e se indirizzarle ora violerebbe il grace period. Allega un elenco oppure scrivi i nomi in chat.

Per ogni azienda Retriva dà un **verdetto diretto**, calcolato dal sistema, e poi **una sola riga di contesto** che dice cosa è stato controllato: quali identificativi, quali campagne e quale intervallo di date, e quale durata di grace è stata usata (politica attiva o predefinita).

- Le avvertenze compaiono solo per l'azienda a cui si applicano: nomi simili trovati, riga senza un identificativo utilizzabile, oppure un problema di qualità dei dati (per esempio una data di importazione usata come data di indirizzamento).
- Se un'azienda non è nel database o non ha storico registrato, la risposta lo dice direttamente e indica cosa è stato cercato.
- La risposta si basa sullo storico di campagne registrato nel database aziendale.

Puoi anche chiedere se un'azienda esiste nel database o quali organizzazioni corrispondono a un nome, a un dominio o a un paese.

## Fonti
- retriva-crm-assistant/specs/049-evidence-scoped-presence-and-organization-directory/spec.md §2 (OD-2, OD-3), §3 (obiettivo)
- retriva-gateway/src/retriva_gateway/agent/tools.py (check_addressed_history_presence, search_organization_directory)
