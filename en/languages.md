---
page_id: languages
language: en
title: "Supported languages"
applies_to: []
since: "1.10.0"
---
**Interface.** Retriva is available in Italian and English. Change the language in *Settings*, *Language* section. On the same page you choose the appearance: light, dark or the system's, and the help on screen (see *Settings: help on screen and the end-of-answer sound*).

**Questions.** You can write requests in Italian or English: Retriva recognizes the vocabulary of both languages.

**Voice dictation.** It is turned off in this version.

## Sources
- retriva-webui/src/locales/it.json and en.json (settings.language, settings.appearance, settings.speech)
- retriva-gateway/src/retriva_gateway/core/routing/deterministic.py (Italian and English vocabulary)
- retriva-gateway/eval/hybrid_intent_routing/CHANGELOG.md §8 (Italian parity)
