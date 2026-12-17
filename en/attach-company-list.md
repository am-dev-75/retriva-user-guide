---
page_id: attach-company-list
language: en
title: "Attaching a company list to the chat"
applies_to: [AGENT_TOOLS_ENABLED]
since: "1.10.0"
---
You can attach a company list to a chat with the paperclip icon in the text box. A panel with the file name appears, which you can close with the X.

The button accepts .txt, .md, .csv, .xlsx and .pdf. The file stays tied to that chat.

With a list attached you can ask, for example, to:

- **recognize the companies** in the database (CSV, XLSX or plain text, one company per line): Retriva removes duplicates and tells apart the companies found, the ambiguous ones and the ones not found;
- **check whether they were already addressed** by a campaign (see *Checking whether companies were already addressed*);
- **qualify** the companies against the ACP (see *How ACP qualification works*);
- **import** an ERP file or a campaign history (see *Importing an ERP file*).

Limits for recognizing companies: files up to 10 MiB and, by default, up to 5000 rows; if the file is longer, the answer says so.

**The chat's files.** Above the text box, a bar has a button for each kind of file:
- *Conversation files (n)*: the files you attached to this conversation;
- *Files created (n)*: the files Retriva made for you, for example a cleaned list or a query result.

A button opens its list in a panel on the right; the Escape key closes it. To make the panel wider or narrower, drag its left edge; the chat adapts. With the keyboard, select the edge and use the left and right arrows; the Home key, or a double click on the edge, brings back the starting width. The browser remembers the width. A dot on a button marks something new. Click a file's name to read it without downloading it:
- CSV and Excel files show their first 100 rows;
- text files show their first 64 KiB.

When Retriva names a file in an answer, the name appears in a chip: click it to preview and download the file. If the file has expired or is not from this conversation, the name appears as text marked *file expired* or *file not available*.

**Reusing a file in later messages.** A file you attached stays usable for the whole conversation: to retry, answer a question from Retriva or ask something else about the same file ("try again", "use the file from before") you do not need to attach it again. If you attach a new file, the request is about that one; if the conversation has several files and it is not clear which one you mean, Retriva asks. An expired or removed file has to be attached again.

**How long files last.** The files of a conversation, both the ones you attach and the ones Retriva creates, expire after a period set by the administrator and are then deleted. Each panel shows when each file expires; when less than a day is left it says so in a highlighted colour, for example *expires in 3 hours*. Download before then the files you want to keep.

**Removing a file.** Each file in the two panels has a *Remove* button (the bin). Retriva asks for confirmation, naming the file: the file is deleted and Retriva can no longer use it, while the data already written to the company database does not change. From the next message Retriva knows the file was removed. The files Retriva created from a removed file stay, and you can remove each of them in the same way. To work on a new file without confusion, you can also start a new conversation.

Files Retriva used only while working (for example batches of an SQL statement) are under *Working files*, closed by default: you do not need them to read the result.

**Note.** While a list is attached, every message in the chat uses the company database tools, including questions about documents. To ask a question about documents, first remove the list with the X on the panel.

## Sources

- retriva-core/specs/065-reliable-chat-references/spec.md (files in answers, expiry)
- retriva-webui/src/features/chat/components/ChatContainer.tsx (accept=".txt,.md,.csv,.xlsx,.pdf"; attachment panel; agent mode with session and attachment)
- retriva-core/specs/062-chat-space-and-readable-files/spec.md (bar and drawer, working files, preview limits)
- retriva-webui/src/features/chat/components/ChatPanels.tsx, DerivedFilesPanel.tsx, FilePreview.tsx, RemoveFileControl.tsx (Spec 062 revision 1: removing a file, resizable panel)
- retriva-crm-assistant/specs/044-company-list-attachment-resolution/spec.md §2, §3.1 (formats, deduplication, results, 10 MiB and 5000-row limits)
- retriva-gateway/specs/050-capability-grounded-multi-plane-routing/spec.md §10.3 (every turn of a chat with an attachment uses the full tools)
