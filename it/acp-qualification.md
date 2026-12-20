---
page_id: acp-qualification
language: it
title: "Come funziona la qualificazione ACP"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
La qualificazione valuta un elenco di aziende rispetto all'ACP attivo.

1. **Allega l'elenco** alla chat (per esempio un file Excel).
2. **Chiedi di qualificarlo.** Prima Retriva controlla che si possa procedere: serve un ACP attivo e il documento sull'offerta dell'azienda (CCO). Se manca qualcosa, te lo dice.
3. **Il lavoro gira in background.** Puoi chiedere lo stato, elencare le qualificazioni della chat o annullarne una in corso. Se per lo stesso allegato ce n'è già una in corso, Retriva riporta quella invece di avviarne un'altra.
4. **Leggi i risultati.** Per ogni azienda ottieni un punteggio ufficiale tra 0,0 e 1,0, un verdetto, le evidenze e le statistiche di estrazione. Retriva non inventa né ricalcola i punteggi.

I verdetti possibili sono: *strong fit*, *possible fit*, *weak fit*, *not a fit*, *insufficient evidence* (evidenze insufficienti), *identity unresolved* (azienda non identificata) ed *extraction review required* (serve rivedere l'estrazione dei dati).

Il fit indica la somiglianza con l'ACP, non quanto l'azienda sia ideale. Il confronto con la tua offerta (CCO) è un passo separato, con un suo punteggio.

Se l'amministratore ha attivato la valutazione con il modello, il punteggio ACP di ogni azienda è il giudizio di un modello che confronta le sue evidenze con l'intero riassunto dell'ACP. Il rapporto ne riporta il motivo e i passi delle evidenze su cui si basa. Se mancano le evidenze o il modello non risponde, l'azienda non riceve un punteggio ACP (non uno zero) e il rapporto lo dice.

Al termine trovi un rapporto in Markdown e uno in Excel nella pagina *Artefatti* (vedi *Esportare in Excel*).

## Fonti
- retriva-core/specs/084-acp-narrative-is-the-profile/spec.md (punteggio ACP dato dal modello, con motivo e passi)
- retriva-gateway/src/retriva_gateway/agent/tools.py (qualify_candidates, get_qualification_readiness, get_qualification_job, get_qualification_results, list_qualification_jobs, cancel_qualification_job)
- retriva-crm-assistant/src/retriva_crm_assistant/models.py (QualificationTier)
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md (semantica del fit)
- retriva-crm-assistant/src/retriva_crm_assistant/global_cco.py (il CCO è il documento globale sull'offerta, definito a mano)
