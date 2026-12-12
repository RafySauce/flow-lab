---
id: decision-2026-12-12-portfolio-rationalization-sharepoint-ready-pass
title: "Decision Log — SharePoint-Ready Pass (portfolio-rationalization)"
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
  - "[[portfolio-rationalization]]"
  - "[[db-copilot-engine-runtime-design]]"
  - "[[decision-2026-12-12-ai-refinement-sharepoint-ready-restructure]]"
---

# Decision Log — 2026-12-12 — SharePoint-Ready Pass

**What was decided:** apply the SharePoint-ready pattern from
`ai-refinement` (see
`icp-flows/ai-refinement/decision-log/2026-12-12-sharepoint-ready-restructure.md`).
**By whom:** agent, on the operator's instruction to continue the cleanup
flow by flow.

**What it affects:** `HUB.md` 1.5 → 1.6, with new Workflow-wide
requirements (WR-01 to WR-10) and a Runtime block. The contract tables are now lists.
Inputs and outputs in all seven stage files, 3P included, are lists too, and each stage gets a minor version bump. The reference-material index stays a table because it is
navigation.

**Why:** every file was already under the ~36k limit. The gain is a single
place that states the rules running across stages, so a retrieval-based
engine carries them even when it misses a stage file.

**Status:** this is an editorial pass with no behavior change. Touched
files that were `verified` drop to `to-review` and can be re-promoted on
a lightweight structural confirmation (`methodology/governance-and-audit.md`
§7). Not run on-engine.
