---
id: decision-2026-12-18-html-page-builder-open-questions
title: "Decision Log — HTML Page Builder open questions answered"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-18
updated: 2026-12-18
owner: operator
source: human+ai
data-class: public
related: ["[[fp-html-page-builder]]", "[[decision-2026-12-13-html-page-builder-brief]]"]
---

# Decision Log — 2026-12-18 — HTML Page Builder open questions answered

**What was decided:** the three `[NEEDS INPUT]` questions in
`backlog-flow-starters/fp-html-page-builder.md` are answered and the brief
moves to 1.1. **By whom:** operator; recorded by the agent.

- **Hosting.** SharePoint's viewer previews `.html` and allows basic text
  edits, which lifts the blocker named in the 2026-12-13 entry. The flow is
  now worth a scaffold; the scaffold itself still needs its own go-ahead.
- **File writing.** The Copilot agent can create files, so Stage 3 writes
  the page rather than returning text.
- **Templates.** The operator designs content-free `.html` templates and
  places them in the template folder; the flow only fills them. One new
  open question follows: how a template marks its fill points.
