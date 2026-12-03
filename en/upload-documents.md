---
page_id: upload-documents
language: en
title: "Uploading documents to a knowledge base"
applies_to: []
since: "1.10.0"
---
1. In the *Active KBs* selector at the top, select the destination KB. Files go to the selected KBs.
2. Open *Ingestion* and the *Static Ingestion* tab.
3. Add content: *Select Files*, *Select Folder*, or *Select URL* for a web page.
4. If you want, add metadata to the files.
5. Press *Upload All*.
6. Check the result on the *Documents* page.

If an earlier ingestion was interrupted, turn on *Force re-ingest*: it reprocesses files even if they were uploaded before (it ignores deduplication).

You cannot upload documents to the Retriva guide: it is read-only. If it is the only KB selected, Retriva asks you to pick another one.

For the XML export of a MediaWiki wiki, choose the source type *MediaWiki Export Snapshot* and press *Process Batch*.

## Sources
- retriva-webui/src/features/ingestion/components/UploadPanel.tsx (selected KBs as destination, metadata, forced re-ingest)
- retriva-webui/src/locales/en.json (ingestion.*)
- retriva-webui/src/features/knowledge-bases/systemKb.ts (the guide is not an upload target)
- retriva-core/specs/051-system-product-guide-kb/spec.md §8, §10
