---
page_id: mediawiki-connector
language: it
title: "Collegare una sorgente MediaWiki"
applies_to: [DYNAMIC_INGESTION_ENABLED]
since: "1.10.0"
---
Il connettore MediaWiki è un processo in background che sincronizza le pagine di un sito MediaWiki in una knowledge base. Le sorgenti collegate si gestiscono in *Ingestione*, nella scheda *Ingestione dinamica*.

**Aggiungere una sorgente.** Dalla scheda *Ingestione dinamica* avvia la procedura guidata *Aggiungi nuova sorgente*, in sei passi:

1. **Tipo sorgente.**
2. **Connessione e autenticazione:** nome da mostrare, tipo di connettore, indirizzo dell'API del sito e modalità di autenticazione (*Nessuna*, *Password bot* oppure *OAuth*), con le credenziali se servono.
3. **Filtri ambito:** categorie incluse, categorie escluse e ID dei namespace consentiti (separati da virgola).
4. **KB di destinazione e policy:** la KB in cui indicizzare, la policy di eliminazione (*soft* o *hard*) e la disponibilità (*Nascondi fino al completamento della sincronizzazione iniziale* oppure *Immediata*).
5. **Sincronizzazione e metadati:** l'intervallo in minuti (lascia vuoto per la sola sincronizzazione manuale) e i metadati in JSON.
6. **Riepilogo:** controlla i dati, con le credenziali nascoste, e premi *Crea sorgente*.

**Sorgenti create dal connettore.** Le sorgenti possono anche comparire da sole quando il connettore si registra presso il gateway. Per ogni sorgente vedi lo stato, l'ultima sincronizzazione, gli elementi indicizzati e quelli falliti, la KB di destinazione e l'intervallo. Se l'elenco è vuoto, verifica che il connettore sia in esecuzione e configurato correttamente.

Per un singolo export XML di MediaWiki usa invece l'ingestione statica (vedi *Caricare documenti in una knowledge base*).

## Fonti
- retriva-webui/src/locales/it.json (ingestion.wizard.*: i sei passi e le opzioni; ingestion.sources.*)
- retriva-mediawiki-connector/README.md (sincronizza le pagine MediaWiki in una knowledge base; contratto con il gateway)
