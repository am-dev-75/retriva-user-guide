---
page_id: what-is-retriva
language: it
title: "Che cos'è Retriva e cosa può fare"
applies_to: []
since: "1.10.0"
---
Retriva è l'assistente con cui dialoghi in chat sui dati della tua organizzazione. Risponde da due fonti:

- **Documenti**: il contenuto delle knowledge base (KB) che hai caricato o collegato. Le risposte riportano le citazioni dei passaggi usati.
- **Database aziendale**: i dati strutturati del DBH, il Database Hemisphere (aziende, campagne, profili ACP, storico degli indirizzamenti), letti in sola lettura.

Dove il CRM Assistant è attivo, Retriva può anche:

- cercare aziende nel database e controllare se sono già state indirizzate da una campagna;
- qualificare un elenco di aziende rispetto al profilo cliente medio (ACP);
- importare file ERP e storici di campagna, con revisione prima di scrivere nel database;
- gestire il grace period e le esclusioni dalle campagne;
- esportare in Excel le aziende di una campagna.

Le operazioni che modificano i dati partono solo da una tua richiesta esplicita. Quelle con effetti importanti (approvare, attivare, importare nel database) richiedono un passaggio separato e la conferma prevista.

Questa guida è la fonte per le domande su Retriva stesso.

## Fonti
- retriva-webui/src/locales/it.json (chat.subtitle: "Interagisci con il tuo company brain")
- retriva-gateway/src/retriva_gateway/agent/tools.py (elenco degli strumenti dell'assistente e delle loro descrizioni)
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §10.3 (le scritture restano dietro i contratti di conferma degli strumenti)
- retriva-core/specs/051-system-product-guide-kb/spec.md §1
