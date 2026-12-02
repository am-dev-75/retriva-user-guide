# Retriva user guide

The official guide to Retriva and the CRM Assistant. Its pages are
ingested into every tenant as the read-only **system product-guide
knowledge base** (`retriva-product-guide`), so users can ask Retriva about
itself ("Come funziona il processo di qualificazione ACP?", "A cosa serve
l'interruttore Database aziendale?").

Governing documents: Spec 051 and ADR-050 in `retriva-core`
(`specs/051-system-product-guide-kb/`,
`docs/adr/adr-050-operator-managed-product-guide-kb.md`), and Spec 050
revision 5 in `retriva-gateway` (§7.5, D-37).

## Layout

```text
it/<page-id>.md      Italian pages
en/<page-id>.md      English pages (every page has a twin in both languages)
templates/page.md    page template (not ingested)
features.example     the feature-settings file format
```

## Page format

Each page starts with closed front matter; unknown or missing keys are
rejected.

```yaml
---
page_id: chat-plane-preference   # [a-z0-9-], equals the file name
language: it                     # it | en, equals the folder
title: "Scegliere da dove arriva la risposta"
applies_to: [AGENT_PLANE_HINT_ENABLED]   # feature flags; [] = always
since: "1.10.0"                  # first release that documents it
---
```

- When a page's `applies_to` flag is disabled on a deployment, the page
  is replaced there by a one-paragraph note saying the feature is not
  enabled in that installation.
- A closing `## Sources` (`## Fonti`) section lists the accepted spec or
  code behind each statement. It is required and is stripped from what
  users see.

## Authoring rules (Spec 051 §5.3)

- Every statement is traceable to an accepted spec or to the code of the
  release the page describes.
- Pages are drafted as proposals and enter a release only after owner
  validation.
- No customer data, credentials, email addresses, IP addresses or
  internal host names. The validator rejects the common forms; the owner
  review checks the rest.

## Releases

The repository is tagged with the platform release it describes (for
example `1.10.0`). The tag is the guide version recorded in every
tenant. The operator installs a tagged checkout with
`python -m retriva.product_guide` inside the Core container; see the
runbook in `retriva-local-containerized-deployment/docs/product-guide-runbook.md`.

Check a checkout locally (from a `retriva-core` environment):

```bash
python -m retriva.product_guide validate \
  --edition /path/to/retriva-user-guide --version 1.10.0 \
  --features /path/to/guide-flags.env
```
