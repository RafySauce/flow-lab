---
id: decision-2026-12-30-copilot-skill-set-refresh
title: "Decision Log — Copilot Skill-Set Refresh (T5)"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-30
updated: 2026-12-30
owner: operator
source: human+ai
data-class: public
related:
  - "[[db-copilot-engine-runtime-design]]"
  - "[[commit-packet-check]]"
  - "[[skill-intake-prompt]]"
  - "[[jira-commit]]"
  - "[[comms-builder]]"
  - "[[executive-slide-digest]]"
---

# Decision Log — 2026-12-30 — Copilot Skill-Set Refresh (T5)

**What was decided:** build `commit-packet-check`, add the skill intake
prompt, give `comms-builder` and `executive-slide-digest` the
Workflow-wide requirements list and Runtime block, and trim `jira-commit`.
**By whom:** operator chose "Go, all of it" on the restated plan; built by
the agent. The agent's own instructions and orchestrator text stay private
(runtime design brief, Decision 5).
**Triage classification:** `sp-commit-packet-check` is a primer brief, clean
path. The rest are revisions.

## Slot check across all eight flows

- **Every flow:** orchestrator, skill manifest, `setup-profile`.
- **Flows with a commit packet:** `commit-packet-check` (`ai-refinement`,
  `documentarian`, `comms-builder`).
- **Harvest adopters:** `context-harvest` (`ai-refinement` today).
- **Three slots stay free.** Stage skills are read from the library, so
  they don't need a slot.

## Calls

1. **Routing lives in the orchestrator,** not in a skill of its own.
2. **The packet check never edits approved content.** It fixes only values
   already on record, and halts otherwise.
3. **Live stage files don't name the check yet.** Adding it to
   `ai-refinement` and `documentarian` Stage 05 would send two verified
   contracts back for review. The orchestrator calls it for every flow, and
   `comms-builder` Stage 8, still in review, names it directly.
4. **The intake prompt is a template, not a skill,** so it costs no slot
   and doesn't revive the dropped `sp-intake-triage-assistant`.
5. **`jira-commit` goes back to `to-review`** for the scaffold rule
   (WR-11), which until now lived only in Stage 06 step 4a. The
   `ai-refinement` HUB changes its citation only and stays at 1.30, so the
   provenance label doesn't move.
6. **`executive-slide-digest` stage table** said `internal`; it now says
   `ceiling`, matching its stage files and provenance rule 7.

## Open, for the operator

- Live Copilot test of `commit-packet-check` and re-gate of `jira-commit`.
- Whether to name the check in the two live Stage 05 files at their next
  re-gate.
