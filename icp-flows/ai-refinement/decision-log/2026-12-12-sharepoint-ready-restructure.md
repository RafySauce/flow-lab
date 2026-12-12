---
id: decision-2026-12-12-ai-refinement-sharepoint-ready-restructure
title: "Decision Log — SharePoint-Ready Restructure and Single Scope Field (ai-refinement)"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-12
updated: 2026-12-12
owner: operator
source: human+ai
data-class: public
related:
  - "[[ai-refinement]]"
  - "[[ai-refinement-history]]"
  - "[[supporting-context-research]]"
  - "[[db-copilot-engine-runtime-design]]"
  - "[[sp-setup-profile]]"
  - "[[sp-context-harvest]]"
---

# Decision Log — 2026-12-12 — SharePoint-Ready Restructure

**What was decided:** the repo itself is shaped for SharePoint retrieval,
because the operator updates the Copilot agent's SharePoint copy by
replacing it with the whole repo zip at each version. The alternative was a
generated runtime pack. That was rejected as an extra build step whose
transforms could mangle content. Topic T1 of
`flow-foundry/backlog-flow-starters/db-copilot-engine-runtime-design.md`.
**By whom:** agent, on operator approval of the consolidated commit plan.

**What it affects:**
- `HUB.md` 1.26 → 1.27. Known-gaps history and the promotion blockquote
  moved to the new `reference/ai-refinement-history.md`, and Known gaps
  keeps only the open items. The stage table and source-input taxonomy are
  lists now. The supporting-context section is a summary. New
  **Workflow-wide requirements** block (WR-01 to WR-10) and **Runtime
  block** (profile keys from `sp-setup-profile`, harvest profile from
  `sp-context-harvest`).
- `reference/ai-refinement-hybrid.md` 1.8 → 1.9. Ingest version notes and
  the changelog moved to the history file (text unchanged). New twelfth
  amendment, `scope_single_field`.
- Stage 01 1.17 → 1.18. Step 8 moved whole to
  `reference/supporting-context-research.md`, with a short pointer left in
  the step. Inputs and outputs are lists.
- Single scope field: `reference/work-item-schemas.md` 1.8 → 1.9, Stages 03
  (1.8), 04 (1.8) and 06 (1.14), plus `scope-dependency-mapper` 1.4,
  `jira-commit` 1.13 and `bulk-child-creation` 1.3. All of them drop to
  `to-review`.

**Why:** Microsoft's guidance for SharePoint knowledge says to keep files
near 36k characters and avoid tables, and only the 20 most relevant files
are searched. HUB (46k), Stage 01 (39k) and the hybrid (44k) were over that
limit. The missed provenance label on a Copilot run traced to a rule that
lived only in the hybrid and Stage 01, so WR-01 now names it in the HUB.
The scope merge matches a Jira configuration with one scope field, and the
discipline is unchanged.

**Non-obvious calls:**
- The `provenance-label` setup-profile key does not apply here, because
  WR-01 derives the label from the HUB version.
- The hybrid's source schemas keep `in_scope`/`out_of_scope` as clipping
  text. The amendment states that the merged registry field matches them.
- Navigation tables (reference-material index) stay tables. Only contract
  tables were converted.
- The HUB bump to 1.27 changes the provenance label value to
  `refine-ai-flow-v1.27`, per the existing coupling.

**Open, not in this change:** a runtime-only zip built by a GitHub Action;
copying the small contracts (WR block, routing, packet specs) into Copilot
skill bundles; tables in Stages 02 to 06 and in other flows. None of this
has run on-engine.
