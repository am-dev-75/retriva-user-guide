---
page_id: languages
language: en
title: "Supported languages"
applies_to: []
since: "1.10.0"
---
**Interface.** Retriva is available in Italian and English. Change the language in *Settings*, *Language* section. On the same page you choose the appearance: light, dark or the system's, and the help on screen (see *Settings: help on screen and the end-of-answer sound*).

**Questions.** You can write requests in Italian or English: Retriva recognizes the vocabulary of both languages.

**Dates.** In every language dates are written as `2026-03-31`, and with a time as `2026-03-31 14:05`: on the pages, in the chat answers and in the files Retriva produces.

**Voice dictation.** Click the microphone next to the chat box, speak, and click again to stop. The *IT* / *EN* button beside it tells the language you dictate in: one click changes it. When you change the language of the interface, dictation switches to the same language. If there is no microphone, dictation is turned off in your installation.

## Sources
- retriva-core/specs/087-iso-dates/spec.md (date format)
- retriva-webui/src/locales/it.json and en.json (settings.language, settings.appearance, settings.speech)
- retriva-gateway/src/retriva_gateway/core/routing/deterministic.py (Italian and English vocabulary)
- retriva-gateway/eval/hybrid_intent_routing/CHANGELOG.md §8 (Italian parity)
