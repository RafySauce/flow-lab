---
id: decision-2026-12-12-audit-high-fixes
title: "Decision Log — 2026-12-12 Audit, High Findings H1 to H4"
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
  - "[[flow-foundry-spec]]"
  - "[[contract-reviewer]]"
  - "[[jira-commit]]"
  - "[[start-here]]"
  - "[[ai-refinement]]"
---

# Decision Log — 2026-12-12 — Audit High Findings

**What was decided:** fix the four High findings of the 2026-12-12 repo
audit (main at `80134eb`) in one narrow PR, leaving every Medium and Low
finding untouched. **By whom:** agent, on the operator's request to fix the
High items.

**What it affects:**
- H1: `jira-commit` 1.14 → 1.15 and `START-HERE.md` 1.2 → 1.3. A run with
  no write path ends in the commit packet for Rovo, not a preview.
- H2: ai-refinement `HUB.md` stage list and reference table synced to each
  file's own version and truth-level; documentarian `HUB.md` cites
  `commit-packet.md` 1.1.
- H3: Stage 01 1.21 → 1.22 and `work-item-schemas.md` 1.11 → 1.12 drop the
  stale `v1.18` example and point at WR-01.
- H4: `foundry-spec.md` 1.5 → 1.6, the scaffold template, `contract-reviewer`
  1.0 → 1.1 and `START-HERE.md` carry the WR list and Runtime block.

**Non-obvious calls (one line each):**
- ai-refinement `HUB.md` stays at 1.30: the sync changes citations only,
  and a bump would change the WR-01 provenance label mid tenant testing.
- `jira-commit` step 3's dry-run preview still precedes approval; only the
  no-write-path terminal output changed, and the edit is size-neutral (under
  36,000 characters) so the pending trim stays a separate decision.
- The WR and Runtime check is a HUB-level step (3a) in `contract-reviewer`,
  not a seventh stage-contract field, so the six-field contract is unchanged.
- `contract-reviewer` moves `verified` → `to-review`: a content change to a
  gated skill, and only the operator re-promotes.
