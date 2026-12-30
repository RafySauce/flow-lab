---
id: html-page-builder-stage-04
title: "html-page-builder · Stage 04 — Review & Hand Off"
type: stage-context
stage: 4
review-intensity: heavy
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-30
updated: 2026-12-30
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.7"
data-class: public
related:
  - "[[html-page-builder]]"
  - "[[html-page-renderer]]"
---

# html-page-builder · Stage 4 — Review & Hand Off (`CONTEXT.md`)

## Inputs

`work/03-page.html`, `work/03-render-report.md`, `work/01-source.md`,
`work/01-page-brief.md` (readers and destination) and `work/02-template.md`
(template and fallback note).

## Process

1. Show the user the report first: open markers, source parts with no
   place, replaced images, and the trace result.
2. Resolve each item with the user. A missing value goes back to the source
   flow or is supplied by the user and recorded as theirs. A source part
   with no place is either accepted as left out, by name, or the run
   returns to Stage 2 for another template. Re-run Stage 3 after any change;
   never patch the page by hand here.
3. Ask the user to open the file and look at it, on a phone width too if
   people will read it there, and once with the network off or in a
   preview that blocks outside content.
4. Confirm the destination is still the one checked at Stage 1. If it
   changed, repeat Stage 1 step 4.
5. On the user's approval, give them the file and a hand-off note. The user
   places it. The agent does not upload, share or link it.

`Layer-3: inline (one-off, described above)` — human judgment.

## Outputs

`work/04-final-page.html` (the approved page) and
`work/04-hand-off-note.md`: source and version, template used, fallback yes
or no, anything left out by the user's decision, the destination, and two
reminders: the page is now the user's copy and later edits aren't traced
back; if the source changes, run the flow again.

## Verify

Stage 4 → Stage 3 trace: `work/04-final-page.html` is identical to the last
`work/03-page.html`, and every open item in `work/03-render-report.md` has
a recorded resolution. One-line result in the run's decision log.

## Review

- **Reviewer:** the user who asked for the page; add the source's owner if
  that is someone else.
- **Intensity:** `heavy` — the last look before other people read it.
- **Evidence:** the user's explicit approval, with the date, in
  `work/04-hand-off-note.md`.

## Data boundary

- **Handling role:** `ceiling` for input; output `inherits`. Must be
  `publishable` if the destination is outside the tenancy.
- **Source risk:** same as Stage 1's source; the risk here is the
  destination's audience.
- **Sanctioned engines for this stage:** Copilot.
- Anything `above-ceiling` halts the run: say so and ask the operator.
- A handoff into this stage from an engine outside this boundary is invalid
  — stop and re-route.
