---
id: decision-2026-12-30-html-page-builder-scaffold
title: "Decision Log — HTML Page Builder scaffold"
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
  - "[[html-page-builder]]"
  - "[[fp-html-page-builder]]"
  - "[[html-page-renderer]]"
  - "[[design-system-binding-template]]"
---

# Decision Log — 2026-12-30 — HTML Page Builder scaffold

**What was decided:** scaffold `html-page-builder` from
`fp-html-page-builder` 1.1 and build its renderer skill in the same change.
**By whom:** operator chose "Go, flow and renderer skill" after the starter,
triage class and outputs were restated; built by the agent.
**Triage classification:** flow-primer-brief, clean path.

## Setup answers

Name, purpose, stages, review intensity and source-repo come from the
brief. External systems: none written. Stakeholder register: not needed; no
stage maps stakeholders.

## Structural calls

1. **Fill points are `{{name}}`**, the convention `comms-builder` adopted
   on 2026-12-18, so one template folder has one rule.
2. **Block placeholders, `{{block:name}}`, for pages only.** Pages carry
   lists and tables of any length, which plain text fill can't. The flow may
   insert a short list of simple tags there and nothing else.
3. **`{{block:body}}` catches the rest.** Without a catch-all, a template
   that lacks a slot would drop source content.
4. **The file name is the manifest.** The brief asked for a mapping table
   in the template folder. The type list lives in `reference/page-types.md`
   and the file name does the mapping, following the 2026-12-18 reasoning
   that a name can't drift from its file.
5. **`default.page.html` must be able to say it is a fallback.** Without
   `{{fallback-note}}` it is skipped, because adding a note would mean
   editing the operator's layout.
6. **After hand-off, the page is the user's copy.** Edits in the document
   library aren't traced back; a changed source means a new run.
7. **No images in v1.** Embedding them makes the file heavy and hard to
   edit in a document library. Tables and named pointers stand in.
8. **A snapshot of the approved source** is kept at Stage 1, so an edit to
   the source during the run can't change what the page is traced against.

## Open, for the operator

- Dry-run and Mermaid rendering on GitLab (validation gates 1 and 3).
- Which page type gets the first tailored template.
