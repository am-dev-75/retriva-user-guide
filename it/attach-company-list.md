---
page_id: attach-company-list
language: it
title: "Allegare un elenco di aziende alla chat"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
Puoi allegare a una chat un elenco di aziende con l'icona della graffetta nella casella di testo. Compare un pannello con il nome del file, che puoi chiudere con la X.

I formati accettati dal pulsante sono .txt, .md, .csv, .xlsx e .pdf. Il file resta legato a quella chat.

Con un elenco allegato puoi chiedere, per esempio, di:

- **riconoscere le aziende** nel database (CSV, XLSX o testo semplice, una azienda per riga): Retriva elimina i duplicati e distingue le aziende trovate, quelle ambigue e quelle non trovate;
- **verificare se sono già state indirizzate** da una campagna (vedi *Verificare se le aziende sono già state indirizzate*);
- **qualificare** le aziende rispetto all'ACP (vedi *Come funziona la qualificazione ACP*);
- **importare** un file ERP o uno storico di campagna (vedi *Importare un file ERP*).

Limiti per il riconoscimento delle aziende: file fino a 10 MiB e, per impostazione predefinita, fino a 5000 righe; se il file è più lungo, la risposta lo segnala.

**I file della chat.** Sopra la casella di testo, una barra ha un pulsante per ogni tipo di file:
- *File della conversazione (n)*: i file che hai allegato a questa conversazione;
- *File creati (n)*: i file che Retriva ha preparato per te, per esempio un elenco ripulito o il risultato di una ricerca.

Un pulsante apre il suo elenco in un pannello a destra; il tasto Esc lo chiude. Per allargare o restringere il pannello, trascina il suo bordo sinistro: la chat si adatta. Con la tastiera, seleziona il bordo e usa le frecce sinistra e destra; il tasto Home, o un doppio clic sul bordo, riporta la larghezza iniziale. Il browser ricorda la larghezza. Un punto su un pulsante segnala una novità. Fai clic sul nome di un file per leggerlo senza scaricarlo:
- i file CSV ed Excel mostrano le prime 100 righe;
- i file di testo mostrano i primi 64 KiB.

Quando Retriva nomina un file in una risposta, il nome appare in un riquadro: fai clic per vederne l'anteprima e scaricarlo. Se il file è scaduto o non è di questa conversazione, il nome appare come testo con l'indicazione *file scaduto* o *file non disponibile*.

**Riusare un file nei messaggi successivi.** Un file che hai allegato resta usabile in tutta la conversazione: per riprovare, rispondere a una domanda di Retriva o chiedere altro sullo stesso file («riprova», «usa il file di prima») non serve allegarlo di nuovo. Se alleghi un file nuovo, la richiesta riguarda quello; se nella conversazione ci sono più file e non è chiaro quale intendi, Retriva te lo chiede. Un file scaduto o rimosso va allegato di nuovo.

**Quanto durano i file.** I file di una conversazione, sia quelli che alleghi sia quelli creati da Retriva, scadono dopo un periodo stabilito dall'amministratore e poi vengono cancellati. Ogni pannello mostra la scadenza di ciascun file; quando manca meno di un giorno lo dice in evidenza, per esempio *scade tra 3 ore*. Scarica prima della scadenza i file che vuoi tenere.

**Rimuovere un file.** Ogni file dei due pannelli ha il pulsante *Rimuovi* (il cestino). Retriva chiede conferma indicando il nome del file: il file viene eliminato e Retriva non potrà più usarlo, mentre i dati già scritti nel database aziendale non cambiano. Dal messaggio successivo Retriva sa che il file è stato rimosso. I file creati da Retriva a partire da un file rimosso restano, e puoi rimuoverli uno per uno allo stesso modo. Per lavorare su un file nuovo senza confusione puoi anche aprire una nuova conversazione.

I file che Retriva ha usato solo per lavorare (per esempio i blocchi di un'istruzione SQL) sono in *File di lavoro*, chiuso all'inizio: non ti servono per consultare il risultato.

**Attenzione.** Finché un elenco è allegato, tutti i messaggi della chat usano gli strumenti del database aziendale, comprese le domande sui documenti. Per fare una domanda sui documenti, rimuovi prima l'elenco con la X del pannello.

## Fonti

- retriva-core/specs/065-reliable-chat-references/spec.md (file nelle risposte, scadenza)
- retriva-webui/src/features/chat/components/ChatContainer.tsx (accept=".txt,.md,.csv,.xlsx,.pdf"; pannello dell'allegato; modalità agente con sessione e allegato)
- retriva-core/specs/062-chat-space-and-readable-files/spec.md (barra e pannello laterale, file di lavoro, limiti dell'anteprima)
- retriva-webui/src/features/chat/components/ChatPanels.tsx, DerivedFilesPanel.tsx, FilePreview.tsx, RemoveFileControl.tsx (Spec 062 revisione 1: rimozione di un file, pannello ridimensionabile)
- retriva-crm-assistant/specs/044-company-list-attachment-resolution/spec.md §2, §3.1 (formati, deduplicazione, risultati, limiti 10 MiB e 5000 righe)
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §10.3 (ogni turno di una chat con allegato usa gli strumenti completi)
