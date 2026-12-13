---
id: decision-2026-12-13-data-class-sweep
title: "Decision Log — Data-Classification Neutrality Sweep (Flows, HUBs, Skills)"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: verified
created: 2026-12-13
updated: 2026-12-13
owner: operator
source: human+ai
data-class: public
related:
  - "[[decision-2026-12-13-data-class-neutrality]]"
  - "[[provenance-spec]]"
---

# Decision Log — 2026-12-13 — Data-Classification Neutrality Sweep

**Follows:** `2026-12-13-data-class-neutrality.md` (method layer, PR 81).
The operator chose option 2, roles plus an operator-supplied binding, which
covers this sweep.

**What changed:** every stage contract, HUB stage row, WR data-class entry,
skill data boundary, live brief, and packet or handoff template now names a
data-handling role instead of a class. "Max data-class: internal" became
"Handling role: ceiling". "Confidential or restricted" halts became
"above-ceiling" halts. Packet frontmatter `data-class: internal` became a
placeholder for the run's ceiling in the operator's scheme. The
engine-handoff header can carry `scheme: not bound`. comms-builder's split
boundary now reads "read engine's ceiling / output ceiling".

**Calls:**
- Decision logs and completed starters were left as written. They are
  append-only records.
- Plain English that is not a class name was left alone, such as Confluence
  "restricted" pages and "internal systems".
- Each edited file got a patch version bump and, where it has a changelog,
  a one-line pointer here. HUB citations of the bumped skills were synced.
- The ai-refinement HUB was edited without a version bump, to keep the
  provenance label stable (same call as PR 78).
- Truth-levels were kept. The intent of each boundary is unchanged once a
  binding exists. The operator may demote instead if they read this as a
  guardrail change under governance §7.
