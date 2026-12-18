---
id: decision-2026-12-18-comms-builder-skills-build
title: "Decision Log — comms-builder Stage 2–5 Skills Build"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-18
updated: 2026-12-18
owner: operator
source: human+ai
data-class: public
related:
  - "[[comms-builder]]"
  - "[[comms-context-linker]]"
  - "[[audience-mapper]]"
  - "[[comms-plan-builder]]"
  - "[[comms-drafter]]"
  - "[[design-system-binding-template]]"
---

# Decision Log — 2026-12-18 — comms-builder Stage 2–5 Skills Build

**What was decided:** build `comms-context-linker`, `audience-mapper`,
`comms-plan-builder` and `comms-drafter` from their primer briefs, wire them
into `comms-builder` Stages 2–5, and add a template folder rule to the
design-system binding. All four staged in `review-skills/` at `to-review`.
**By whom:** agent, on the operator's go-ahead (option "Go, with the
template rule"), after a restated plan naming the starters, triage class
and outputs.
**Triage classification:** skill-primer-brief ×4, clean path.

## Build decisions

1. **Templates are matched by file name.** `<kind>.<channel>.<ext>`, then
   `<kind>.<ext>`, then the flow default. Kind ids live in
   `reference/default-message-templates.md`. Chosen over a manifest file
   because the operator maintains templates by hand in a document library;
   a name is the one thing that cannot drift from the file.
2. **Operator templates keep their layout; defaults stay plain.** The
   binding's old rule ("emails take voice rules only") assumed the flow
   would style messages. An operator template is the operator's own
   design, so the drafter copies it exactly and fills only `{{placeholders}}`.
   The flow still adds no styling of its own.
3. **Unsafe templates are refused, not cleaned.** A template with a script,
   form, or outside-fetched image or stylesheet falls back to the default
   and is reported. Cleaning would silently change the operator's design.
4. **Per-run override at Stage 1** (`template-override`), not saved to the
   binding, so a one-time template never changes later runs.
5. **Plan rows carry a touchpoint kind** (`comms-plan-builder` Step 2), so
   the drafter's match is mechanical rather than inferred from wording.
6. **The data rule runs on every comms type** in `comms-context-linker`,
   strictest for response plans, since configuration strings show up in
   ordinary change notes too.
7. **HUB handling roles corrected** from the leftover `internal` to
   `ceiling`, matching the stage contracts after the data-class neutrality
   sweep (PR 82). Mechanical; no behavior change.

## Open, for the operator

- Live tests on Copilot for each skill (gate §4.2), including whether the
  agent can write `work/05-drafts/<id>.html` and render Mermaid.
- Primer briefs stay in `backlog-skill-starters/` until promotion, per
  `foundry-spec.md` §3.
