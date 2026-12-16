---
page_id: settings
language: it
title: "Impostazioni: aiuto sullo schermo e suono a fine risposta"
applies_to: []
since: "1.10.0"
---
**Ogni elemento si spiega da solo.** Appoggia il puntatore su un pulsante, un'icona, un'etichetta o un interruttore, oppure raggiungilo con il tasto Tab: dopo un attimo un piccolo fumetto dice in parole semplici a cosa serve. Su uno schermo touch, tieni il dito sull'elemento per mezzo secondo. Premi Esc per chiudere il fumetto. Quando un pulsante è grigio, il suo fumetto dice perché.

**Aiuto sullo schermo.** In *Impostazioni*, sezione *Aiuto sullo schermo*, ci sono due interruttori:
- *Mostra i fumetti di spiegazione*: attivo di partenza. Spegnilo se i fumetti non ti servono più.
- *Fai un suono quando Retriva finisce una risposta*: spento di partenza. Se attivo, Retriva fa un breve suono leggero alla fine di ogni risposta, anche quando la risposta termina con un errore e quando stai lavorando in un'altra scheda. Premere *Stop* non fa suonare nulla. *Prova il suono* te lo fa sentire.

Entrambe le scelte restano salvate in questo browser, come l'aspetto e la lingua.

**Se non senti nulla.** Una pagina web non può usare il beep del computer, quindi il suono è di Retriva. Alcuni browser restano muti finché non hai fatto clic una volta sulla pagina: la prima risposta potrebbe allora non suonare. Controlla anche che la scheda del browser non sia silenziata.

## Fonti
- retriva-webui/src/components/ui/Hint.tsx (fumetto al puntatore, al focus, con pressione lunga; Esc)
- retriva-webui/src/lib/preferences.ts (valori di partenza: fumetti attivi, suono spento; salvati nel browser)
- retriva-webui/src/lib/answerSound.ts (il suono; Stop resta muto)
- retriva-webui/src/locales/it.json e en.json (settings.help, hints)
