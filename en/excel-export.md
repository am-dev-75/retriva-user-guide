---
page_id: excel-export
language: en
title: "Exporting to Excel"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
**Companies of a campaign.** In the chat, ask to export the companies of a campaign to Excel, giving its code (for example 2026-CRA-IT). Retriva exports **one campaign at a time**.

- The export is read-only: it does not change data and adds nothing to a knowledge base.
- The Excel (XLSX) file is saved as an artifact of the chat session.

**Where to download it.** Press the name of the file in the answer. Or open the *Artifacts* page and press *Download* next to the file.

The reports of an ACP qualification (one in Markdown and one in Excel) also appear among the chat's artifacts.

## Sources
- retriva-gateway/src/retriva_gateway/agent/tools.py (export_campaign_companies; get_qualification_artifacts)
- retriva-webui/src/features/artifacts/components/ArtifactList.tsx (session artifact download)
- retriva-webui/src/locales/en.json (artifacts.*)
