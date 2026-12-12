---
id: decision-2026-12-12-accomplishments-digest-sharepoint-ready-pass
title: "Decision Log — SharePoint-Ready Pass (accomplishments-digest)"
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
  - "[[accomplishments-digest]]"
  - "[[db-copilot-engine-runtime-design]]"
  - "[[decision-2026-12-12-ai-refinement-sharepoint-ready-restructure]]"
---

# Decision Log — 2026-12-12 — SharePoint-Ready Pass

**What was decided:** apply the SharePoint-ready pattern from
`ai-refinement` (see
`icp-flows/ai-refinement/decision-log/2026-12-12-sharepoint-ready-restructure.md`).
**By whom:** agent, on the operator's instruction to continue the cleanup
flow by flow.

**What it affects:** `HUB.md` 2.0 → 2.1, with new Workflow-wide
requirements (WR-01 to WR-08) and a Runtime block. The contract tables are now lists.
The stage files have no tables and are unchanged. The deprecated accomplishments-docx-finisher is left as is. The reference-material index stays a table because it is
navigation.

**Why:** every file was already under the ~36k limit. The gain is a single
place that states the rules running across stages, so a retrieval-based
engine carries them even when it misses a stage file.

**Status:** this is an editorial pass with no behavior change. Touched
files that were `verified` drop to `to-review` and can be re-promoted on
a lightweight structural confirmation (`methodology/governance-and-audit.md`
§7). Not run on-engine.
