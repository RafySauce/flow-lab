---
id: decision-2026-12-30-html-page-renderer-skill-build
title: "Decision Log — html-page-renderer Skill Build"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-30
updated: 2026-12-30
owner: operator
source: human+ai
data-class: public
related: ["[[html-page-renderer]]", "[[sp-html-page-renderer]]", "[[html-page-builder]]", "[[design-system-binding-template]]"]
---

# Decision Log — 2026-12-30 — html-page-renderer Skill Build

**What was decided:** build `html-page-renderer` from its primer brief and
stage it in `review-skills/` at `to-review`; extend the template folder rule
for pages. **By whom:** operator chose "Go, flow and renderer skill"; built
by the agent. **Triage classification:** skill-primer-brief, clean path.

## Build decisions

1. **A separate skill from `comms-drafter`.** Both fill templates, but the
   drafter writes the words and this one may not change any. Their review
   criteria conflict, so merging would weaken both.
2. **A short tag list, and no classes.** The operator's CSS styles plain
   tags, so the page stays simple to edit by hand after hand-off.
3. **Binding tokens are opt-in per template.** Writing them into every
   template would override the operator's own design.
4. **One fill pass.** Filled text is never scanned again, so source text
   that looks like a placeholder can't be replaced.
5. **`comms-drafter` 1.1** skips page templates when both flows share one
   folder, so its unused-template list stays useful.

## Pre-check evidence

A throwaway script followed the method on one synthetic source (table,
list, link, escaped tags, a literal `{{title}}`) through the generic
template and one small second template. Layout outside the placeholders was
unchanged, every source line was on both pages, the source's script tag
showed as text, an unknown placeholder was flagged, and a removed table
cell was caught. In a browser with the network off, the generic page made
no outside request and didn't scroll sideways at 390 or 1100 pixels wide.
Not tested: Copilot itself, the token block, and a planted extra sentence.

## Open, for the operator

- Live test on Copilot (gate §4.2), including whether the agent writes the
  file with the template's layout unchanged.
