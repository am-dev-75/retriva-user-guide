---
page_id: organization-page
language: it
title: "La pagina dell'organizzazione"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
La pagina dell'organizzazione mostra tutto quello che il DBH contiene su un'azienda. È solo in lettura: da qui non cambia nulla.

**Come aprirla.** Nella pagina di revisione di un import, fai clic sul nome dell'azienda nella colonna *Azienda nel DBH*, oppure sul nome di una candidata nel riquadro di una riga da decidere. La pagina si apre in una nuova scheda, così la revisione conserva la tua selezione.

**Cosa mostra.**
- **Intestazione:** la ragione sociale, il paese, i ruoli attuali (cliente, prospect, fornitore…) e un segnale se l'azienda è esclusa dai contatti. Un'azienda unita a un'altra indica quale, con un link.
- **Un chip per sezione**, con il conteggio: un clic porta alla sezione.
- **Una tabella per sezione:** nomi, domini web (con la verifica), identificativi (partita IVA, codice fiscale, codici ERP), indirizzi, contatti, ruoli, qualifica (stato ACP, punteggi finanziari, coorti di riferimento ACP), campagne, esclusioni, osservazioni, organizzazioni collegate, storico delle modifiche e gli import che citano l'azienda.
- **Campagne:** ogni campagna mostra lo stato, le date e la risposta; la freccia apre gli eventi dell'azienda in quella campagna.
- **Import:** ogni import dice se lì l'azienda è abbinata o solo candidata, e apre la sua pagina di revisione.

**I record passati** (un vecchio indirizzo, un ruolo chiuso, un'esclusione revocata) sono nascosti: attiva *Mostra i record passati* per vederli, segnati come passati. *Dettagli tecnici* aggiunge id, fonti e codici. Una sezione vuota dice che il DBH lì non contiene nulla. Un elenco molto lungo mostra i primi 200 record e dice quanti sono in tutto.

## Fonti
- retriva-core/specs/068-organization-page/spec.md (la pagina)
- retriva-crm-assistant/src/retriva_crm_assistant/postgres/organizations/profile.py (sezioni, record passati, limiti)
- retriva-webui/src/features/organizations/OrganizationPage.tsx (la pagina)
