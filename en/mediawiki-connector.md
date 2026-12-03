---
page_id: mediawiki-connector
language: en
title: "Connecting a MediaWiki source"
applies_to: [DYNAMIC_INGESTION_ENABLED]
since: "1.10.0"
---
The MediaWiki connector is a background process that synchronizes the pages of a MediaWiki site into a knowledge base. Connected sources are managed under *Ingestion*, on the *Dynamic Ingestion* tab.

**Adding a source.** From the *Dynamic Ingestion* tab start the *Add New Source* wizard, in six steps:

1. **Source Type.**
2. **Connection & Auth:** display name, connector type, the site's API address and the authentication mode (*None*, *Bot Password* or *OAuth*), with the credentials if needed.
3. **Scope Filters:** included categories, excluded categories and the allowed namespace IDs (comma-separated).
4. **Target KB & Policies:** the KB to index into, the delete policy (*soft* or *hard*) and availability (*Hide until initial sync completes* or *Immediate*).
5. **Sync & Metadata:** the interval in minutes (leave blank for manual sync only) and the metadata as JSON.
6. **Review:** check the details, with the credentials redacted, and press *Create Source*.

**Sources created by the connector.** Sources can also appear on their own when the connector registers with the gateway. For each source you see the status, the last sync, the indexed and failed items, the target KB and the interval. If the list is empty, check that the connector is running and correctly configured.

For a single MediaWiki XML export, use static ingestion instead (see *Uploading documents to a knowledge base*).

## Sources
- retriva-webui/src/locales/en.json (ingestion.wizard.*: the six steps and options; ingestion.sources.*)
- retriva-mediawiki-connector/README.md (synchronizes MediaWiki pages into a knowledge base; gateway contract)
