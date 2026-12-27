---
page_id: grace-period
language: it
title: "Aziende indirizzate e grace period"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
**Azienda indirizzata.** Un'azienda è indirizzata quando un'azione di campagna in uscita è stata davvero svolta per quell'azienda: un'email inviata, una chiamata completata, del materiale spedito, un invito a un evento o un altro evento di canale governato. Essere solo selezionata o esportata non basta.

**Grace period.** È un periodo, in giorni di calendario, valido per tutta l'organizzazione. Parte per ogni azienda dalla data dell'ultimo indirizzamento valido. Finché non scade, l'azienda non può essere inserita in una nuova campagna; la regola vale tra tutte le campagne. Alla scadenza o dopo, l'azienda è di nuovo idonea, fatte salve le altre regole (per esempio le esclusioni).

**La politica di grace.** È la regola che stabilisce la durata. La chiedi in chat, per esempio «imposta un grace period di 90 giorni»; quando la confermi nella pagina di revisione è attiva e prende il posto di quella precedente. Se non indichi la durata, vale 60 giorni. Se chi conferma non ha il permesso di approvarla, la pagina lo dice prima: la politica resta in attesa e a chi ha il permesso basta una conferma.

- Senza una politica attiva, la costruzione e la conferma del pubblico di una campagna sono bloccate. L'importazione dello storico, la gestione delle esclusioni, il registro delle campagne e i rapporti restano disponibili.
- I controlli in sola lettura usano in quel caso una durata predefinita di 60 giorni e lo dicono nella risposta; la durata predefinita non diventa mai una politica attiva.

**Correggere lo storico.** Uno storico non si riscrive: un indirizzamento errato si annulla con una correzione che si aggiunge allo storico.

## Fonti
- retriva-core/specs/102-one-approval/spec.md (una richiesta, una pagina di revisione, una conferma)
- retriva-crm-assistant/specs/038-campaign-governance-grace-exclusions-history/spec.md §2, §3.3, §3.4, §4.2
- retriva-crm-assistant/specs/049-evidence-scoped-presence-and-organization-directory/spec.md §2 (OD-3: durata predefinita 60 giorni per i controlli in sola lettura, etichettata)
- retriva-gateway/src/retriva_gateway/agent/tools.py (mark_company_addressed, revoke_addressed_event)
