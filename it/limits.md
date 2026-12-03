---
page_id: limits
language: it
title: "Cosa Retriva non fa"
applies_to: []
since: "1.10.0"
---
Conoscere i limiti ti aiuta a formulare richieste che funzionano.

- **Risponde dai dati della tua organizzazione**: i documenti delle knowledge base e il database aziendale. In chat non ha uno strumento di ricerca web generale.
- **Non modifica dati senza una richiesta esplicita.** Le operazioni importanti (approvare, attivare, importare) richiedono un passaggio separato.
- **Non inventa né ricalcola punteggi** di qualificazione e non indica il "cliente ideale": l'ACP descrive caratteristiche ricorrenti osservate.
- **Non riscrive lo storico.** Le correzioni si aggiungono come nuove voci.
- **File che può produrre in chat**: l'elenco Excel delle aziende di una campagna e i rapporti di qualificazione (Markdown ed Excel). Non ha uno strumento per creare presentazioni o altri documenti.
- **La guida non si modifica dalla chat.** È in sola lettura.

Se una richiesta non rientra in queste capacità, riformulala o chiedi all'amministratore.

## Fonti
- retriva-gateway/src/retriva_gateway/agent/tools.py (il registro non contiene strumenti di ricerca web, di creazione di presentazioni o di documenti oltre a export_campaign_companies e ai rapporti di qualificazione)
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md (cosa non rappresenta l'ACP)
- retriva-crm-assistant/specs/038-campaign-governance-grace-exclusions-history/spec.md §3.3 (correzioni in sola aggiunta)
- retriva-core/specs/051-system-product-guide-kb/spec.md §8
