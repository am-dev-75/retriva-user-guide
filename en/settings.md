---
page_id: settings
language: en
title: "Settings: help on screen and the end-of-answer sound"
applies_to: []
since: "1.10.0"
---
**Every element explains itself.** Rest the pointer on a button, an icon, a badge or a switch, or reach it with the Tab key: after a moment a small bubble says in plain words what it does. On a touch screen, keep your finger on the element for half a second. Press Esc to close the bubble. When a button is greyed out, its bubble says why.

**Help on screen.** In *Settings*, *Help on screen* section, there are two switches:
- *Show explanation bubbles*: on by default. Turn it off if you no longer need the bubbles.
- *Play a sound when Retriva finishes an answer*: off by default. When on, Retriva plays a short soft tone at the end of each answer, also when the answer ends with an error and when you are working in another tab. Pressing *Stop* makes no sound. *Try the sound* lets you hear it.

Both choices are kept in this browser, like the appearance and the language.

**If you hear nothing.** A web page cannot use the computer's own beep, so the tone is Retriva's. Some browsers stay silent until you have clicked the page once: the first answer may then make no sound. Check also that the browser tab is not muted.

## Sources
- retriva-webui/src/components/ui/Hint.tsx (bubble on pointer, focus, long press; Esc)
- retriva-webui/src/lib/preferences.ts (defaults: bubbles on, sound off; kept in the browser)
- retriva-webui/src/lib/answerSound.ts (the tone; Stop stays silent)
- retriva-webui/src/locales/it.json and en.json (settings.help, hints)
