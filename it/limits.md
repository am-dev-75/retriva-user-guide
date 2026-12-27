---
page_id: limits
language: it
title: "Cosa Retriva non fa"
applies_to: []
since: "1.10.0"
---
Conoscere i limiti ti aiuta a formulare richieste che funzionano.

- **Risponde dai dati della tua organizzazione**: i documenti delle knowledge base e il database aziendale. In chat non ha uno strumento di ricerca web generale.
- **Non modifica dati senza una richiesta esplicita.** Le operazioni importanti (approvare, attivare, importare) passano da una pagina di revisione: una sola conferma basta, e ciò che confermi è subito in vigore.
- **Capisce cosa chiedi dal contesto, non da parole chiave.** Retriva legge ogni messaggio con la conversazione, i file e le modifiche in attesa, e risponde sempre. Le modifiche ai dati diventano proposte, che confermi tu nella pagina di revisione. Alcune azioni sulle campagne, sulle esclusioni, sui periodi di tolleranza, sull'ACP e le esecuzioni a pagamento modificano ancora i dati direttamente: se le chiedi insieme ad altro, Retriva fa il resto e ti dice di chiederle in un messaggio a parte.
- **Non inventa né ricalcola punteggi** di qualificazione e non indica il "cliente ideale": l'ACP descrive caratteristiche ricorrenti osservate.
- **Non riscrive lo storico.** Le correzioni si aggiungono come nuove voci.
- **File che può produrre in chat**: l'elenco Excel delle aziende di una campagna e i rapporti di qualificazione (Markdown ed Excel). Non ha uno strumento per creare presentazioni o altri documenti.
- **La guida non si modifica dalla chat.** È in sola lettura.
- **Di default non imposta tetti di spesa propri.** La spesa è limitata dai piani di abbonamento dei servizi a pagamento che usa (il modello di IA, Creditsafe, Apollo). Una richiesta lunga prosegue finché la risposta è pronta; premi Stop per interromperla. L'amministratore può impostare dei tetti, per esempio sulle chiamate agli strumenti per messaggio o sui crediti a pagamento; quando se ne raggiunge uno, la risposta dice quale limite, cosa è stato fatto e quali file sono stati creati. In una conversazione salvata, scrivere «continua» dopo una risposta interrotta (da un limite, da Stop o da un errore) riprende lo stesso lavoro.

Se una richiesta non rientra in queste capacità, Retriva te lo dice; in quel caso chiedi all'amministratore.

## Fonti
- retriva-gateway/src/retriva_gateway/agent/tools.py (il registro non contiene strumenti di ricerca web, di creazione di presentazioni o di documenti oltre a export_campaign_companies e ai rapporti di qualificazione)
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md (cosa non rappresenta l'ACP)
- retriva-crm-assistant/specs/038-campaign-governance-grace-exclusions-history/spec.md §3.3 (correzioni in sola aggiunta)
- retriva-core/specs/051-system-product-guide-kb/spec.md §8
- retriva-core/specs/058-spending-limits-opt-in/spec.md (nessun tetto di spesa di default, Stop, il messaggio di limite)
- retriva-core/specs/059-resume-interrupted-turn/spec.md R-3, R-7 («continua» riprende una risposta interrotta)
- retriva-gateway/specs/066-model-decided-intent/spec.md R-1, R-2 (nessuna risposta fissa; le azioni dirette da chiedere a parte)
