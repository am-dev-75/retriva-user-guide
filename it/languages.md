---
page_id: languages
language: it
title: "Lingue supportate"
applies_to: []
since: "1.10.0"
---
**Interfaccia.** Retriva è disponibile in italiano e in inglese. Cambi lingua in *Impostazioni*, sezione *Lingua*. Nella stessa pagina scegli l'aspetto: chiaro, scuro o quello del sistema, e l'aiuto sullo schermo (vedi *Impostazioni: aiuto sullo schermo e suono a fine risposta*).

**Domande.** Puoi scrivere le richieste in italiano o in inglese: Retriva riconosce il vocabolario di entrambe le lingue.

**Date.** In qualunque lingua le date sono scritte come `2026-03-31`, e con l'ora come `2026-03-31 14:05`: nelle pagine, nelle risposte in chat e nei file prodotti da Retriva.

**Dettatura vocale.** Fai clic sul microfono accanto alla casella della chat, parla e fai di nuovo clic per fermarti. Il pulsante *IT* / *EN* lì accanto dice in quale lingua detti: un clic la cambia. Quando cambi la lingua dell'interfaccia, la dettatura passa alla stessa lingua. Se il microfono non c'è, la dettatura è disattivata nella tua installazione.

## Fonti
- retriva-core/specs/087-iso-dates/spec.md (formato delle date)
- retriva-webui/src/locales/it.json e en.json (settings.language, settings.appearance, settings.speech)
- retriva-gateway/src/retriva_gateway/core/routing/deterministic.py (vocabolario italiano e inglese)
- retriva-gateway/eval/hybrid_intent_routing/CHANGELOG.md §8 (parità italiana)
