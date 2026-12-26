---
page_id: acp-and-icp
language: it
title: "ACP, ICP e CCO: che differenza c'è e come si mettono in uso"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
L'**ACP** (Average Customer Profile, profilo del cliente medio) descrive i clienti che hai. L'**ICP** (Ideal Customer Profile, profilo del cliente ideale) descrive il cliente che vorresti e lo scrivi tu. Fino al 2026-09 l'ACP si chiamava ICP: oggi sono due testi diversi, ognuno con il suo punteggio.

L'ACP è una descrizione strutturata, basata su evidenze e versionata, delle **caratteristiche ricorrenti** delle organizzazioni usate come esempi positivi di riferimento: aziende che sono state clienti, lead o prospect.

L'ACP **non** dice quale sia il cliente ideale, il più redditizio o il più desiderabile, e non è una strategia commerciale. La **corrispondenza all'ACP** (fit) risponde a una sola domanda: *quanto somiglia questa azienda alle caratteristiche ricorrenti del profilo in uso?*

- C'è un solo ACP in uso. Tutte le operazioni usano quello, qualunque sia la KB selezionata nella chat.
- Le versioni passate restano consultabili; al massimo una è in uso.
- Una qualificazione si lega alla versione in uso al momento dell'avvio e non cambia fino alla fine.

## Bozza e messa in uso
ACP, ICP e **CCO** (ciò che la tua azienda vende, descritto da te) funzionano allo stesso modo, nella pagina CRM Assistant:

1. **Salva la bozza.** Scrivi o correggi il testo nella sua scheda e salvalo. I punteggi non cambiano.
2. **Mettila in uso.** *Metti in uso…* apre una pagina che mostra che cosa cambia rispetto alla versione in uso. Lì confermi, oppure scarti la bozza. Le qualifiche e le simulazioni successive usano il nuovo testo; quelle già fatte tengono i loro punteggi.

La scheda dice quale versione è in uso e da quando, e avvisa se c'è una bozza. L'elenco delle versioni permette di aprirne una precedente e di rimetterla in uso. Se nel frattempo qualcuno ha cambiato il testo, Retriva non lo sovrascrive e te lo dice.

L'ICP e il CCO li scrivi tu. L'ACP lo genera Retriva dai tuoi clienti: vedi [Come si crea un ACP](acp-activation.md).

## Le famiglie del CCO
Ogni famiglia dell'offerta riceve un suo punteggio, quindi conta che Retriva le riconosca tutte. Quando apri la pagina per mettere in uso un CCO, un modello divide il testo in famiglie e parti generali, senza riscriverlo. Di solito serve meno di un minuto. Controlla il risultato:

- *Non è una famiglia* e *È una famiglia* cambiano il tipo di una parte;
- *Unisci alla parte sopra* toglie una divisione di troppo;
- per una famiglia non trovata, scegli il suo titolo dall'elenco e premi *Aggiungi come famiglia*;
- *Chiedi di nuovo al modello* ripete la ricerca. Se il modello non risponde, puoi scegliere tu tutti i titoli.

La pagina segnala le famiglie con pochissimo testo e quelle che c'erano nella versione in uso e non ci sono più. Le qualifiche reali usano ancora regole fisse per riconoscere le famiglie: se una non viene riconosciuta, la pagina lo dice. Le simulazioni con il modello usano la divisione che hai controllato.

Puoi provare una bozza prima di metterla in uso. Chiedi in chat, per esempio: «Simula la qualificazione di queste aziende con la bozza del CCO».

## Fonti
- retriva-core/specs/096-cco-in-use-and-verdict/spec.md (bozza e messa in uso, famiglie del CCO)
- retriva-crm-assistant/docs/adr/adr-017-icp-to-acp-migration.md (decisione, definizione, invarianti, semantica del fit)
- retriva-crm-assistant/README.md (un ACP attivo; la qualificazione si lega alla versione attiva all'avvio)
