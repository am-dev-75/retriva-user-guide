# Page validation (Spec 051 §5.3, OP-3)

Every page below is a **proposal**: drafted from accepted specs and the code
of the release it describes, and **not yet validated by the owner**. A page
enters a tagged release only after the owner validates it. This file is not
ingested; only `it/` and `en/` pages are.

Status values: `PROPOSED_AWAITING_OWNER_VALIDATION`, `OWNER_VALIDATED`,
`CHANGES_REQUESTED`.

Draft release: `1.10.0` (the first guide edition). The release tag is the
owner's decision at release time.

The "Questions" column lists the Spec 050 seed cases (owner-reviewed
"About Retriva itself" questions, in `retriva-gateway`
`specs/050-capability-grounded-multi-plane-routing/eval-corpus-seed.jsonl`)
that the page is meant to answer.

| Page (`it/` and `en/`) | `applies_to` flags | Status | Questions |
|---|---|---|---|
| `what-is-retriva` | none | PROPOSED_AWAITING_OWNER_VALIDATION | kb_032, kb_033 |
| `chat-answer-sources` | none | PROPOSED_AWAITING_OWNER_VALIDATION | kb_034, kb_037 |
| `knowledge-bases` | none | PROPOSED_AWAITING_OWNER_VALIDATION | kb_024 |
| `upload-documents` | none | PROPOSED_AWAITING_OWNER_VALIDATION | kb_024 |
| `mediawiki-connector` | `DYNAMIC_INGESTION_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | kb_020 |
| `email-connector` | none | PROPOSED_AWAITING_OWNER_VALIDATION | kb_009 |
| `attach-company-list` | `AGENT_TOOLS_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | kb_035 |
| `acp-and-icp` | `AGENT_TOOLS_ENABLED`, `AGENT_ACP_TOOLS_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | kb_007, kb_022 |
| `acp-qualification` | `AGENT_TOOLS_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | kb_001, kb_016 |
| `acp-activation` | `AGENT_TOOLS_ENABLED`, `AGENT_ACP_TOOLS_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | kb_030 |
| `grace-period` | `AGENT_TOOLS_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | kb_002, kb_017, kb_028, kb_031, cx_018 |
| `grace-check` | `AGENT_TOOLS_ENABLED`, `AGENT_CRM_PRESENCE_TOOLS_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | cx_019 |
| `erp-import` | `AGENT_TOOLS_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | kb_003, kb_014 |
| `excel-export` | `AGENT_TOOLS_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | kb_013 |
| `languages` | none | PROPOSED_AWAITING_OWNER_VALIDATION | kb_036 |
| `limits` | none | PROPOSED_AWAITING_OWNER_VALIDATION | none (scope page) |
| `glossary` | none | PROPOSED_AWAITING_OWNER_VALIDATION | kb_014, kb_028, cx_018 |
| `organization-edits` | `AGENT_TOOLS_ENABLED`, `CHANGE_SETS_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | none (Spec 054) |
| `data-writes` | `AGENT_TOOLS_ENABLED`, `CHANGE_SETS_ENABLED`, `DATA_QUERY_ENABLED`, `DATA_WRITE_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | none (Spec 056) |
| `acp-enrichment` | `AGENT_TOOLS_ENABLED`, `AGENT_ACP_TOOLS_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | none (Spec 055) |
| `duplicate-organizations` | `AGENT_TOOLS_ENABLED`, `CHANGE_SETS_ENABLED` | PROPOSED_AWAITING_OWNER_VALIDATION | none (Spec 057) |
| `settings` | none | PROPOSED_AWAITING_OWNER_VALIDATION | none (Spec 070) |

## Statements that depend on work not yet released

These sentences describe a Spec 050 / Spec 051 behavior and are true only
once it is deployed. Review them with that in mind.

- `knowledge-bases`, `upload-documents`: the guide is "always included in
  answers" and answers drawn from it are "marked as coming from the product
  guide". Both need Spec 050 task 2.R5.2 and the `PRODUCT_GUIDE` citation
  class (retriva-gateway), which are not built yet.
- `attach-company-list`: "while a list is attached, every message uses the
  company database tools". This is today's behavior
  (Spec 050 §10.3). It changes when Spec 050 Phase 2 routes
  non-referencing attachment turns; update the page with that release.
- `chat-answer-sources`: the only switch is *Database aziendale*. Spec 050
  Phase 3 replaces it with a three-way control (Auto, Documenti, Database
  aziendale); update the page with that release.
