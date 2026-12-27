---
page_id: excel-export
language: it
title: "Esportare in Excel"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
**Aziende di una campagna.** Chiedi in chat di esportare in Excel le aziende di una campagna, indicandone il codice (per esempio 2026-CRA-IT). Retriva esporta **una campagna per volta**.

- L'esportazione è in sola lettura: non modifica i dati e non aggiunge nulla a una knowledge base.
- Il file Excel (XLSX) viene salvato come artefatto della sessione di chat.

**Dove scaricarlo.** Premi il nome del file nella risposta. In alternativa apri la pagina *Artefatti* e premi *Scarica* accanto al file.

Anche i rapporti di una qualificazione ACP (uno in Markdown e uno in Excel) compaiono tra gli artefatti della chat.

## Fonti
- retriva-gateway/src/retriva_gateway/agent/tools.py (export_campaign_companies; get_qualification_artifacts)
- retriva-webui/src/features/artifacts/components/ArtifactList.tsx (download degli artefatti di sessione)
- retriva-webui/src/locales/it.json (artifacts.*)
