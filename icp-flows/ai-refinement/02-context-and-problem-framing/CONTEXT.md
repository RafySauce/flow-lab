---
id: ai-refinement-stage-02
title: "ai-refinement · Stage 02 — Context & Problem Framing"
type: stage-context
stage: 2
review-intensity: heavy
artifact-version: "1.13"
status: living
truth-level: verified
created: 2026-07-03
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.1"
data-class: public
related:
  - "[[ai-refinement]]"
  - "[[context-elicitation]]"
  - "[[platform-stakeholder-register]]"
---

# ai-refinement · Stage 02 — Context & Problem Framing

## Inputs

| Input | Source | Required |
|---|---|---|
| Acknowledged responsibility flag | Stage 01 | Yes |
| Selected work item type + schema | Stage 01 | Yes |
| Active persona contract (communication_style binding) | Stage 01 | Yes |
| Selected maturity path + cadence (checkpoint / step-through) | Stage 01 | Yes |
| User's raw problem description / context | User | Yes |
| Screened source material + input-type tag (any of the ten HUB "Common source inputs" types) | Stage 01 | No |
| Selected creation mode (bulk / single-item) | Stage 01 | Yes |
| Supporting-context document set (typed + screened) + research record (sought/found/not found) | Stage 01 | No |
| Context snapshot, when Stage 01 ran `context-harvest` (replaces the two rows above it as the source; this stage searches nothing new, and any need beyond the snapshot is logged under its Unknowns as a snapshot gap) | Stage 01 | No |
| Work-focus classification (engineering/enhancement, operations, or mixed) + rationale | Stage 01 | No |
| Stakeholder register (role-types, "what they value most"), if loaded | `../reference/platform-stakeholder-register.md` or the user's own register | If grounded |
| Stakeholder-register grounding status (grounded / ungrounded) | Stage 01 | Yes |

## Process

`Layer-3: context-elicitation` (skill spec in
`produced-skills/context-elicitation/`, `verified`)

1. **Elicit context** — use the skill's structured question sequence to draw out:
   - What problem is being solved?
   - Who is affected and how?
   - What is the business / operational value?
   - What has been tried before (if anything)?

   When screened source material accompanies the description, let its type
   (per the HUB "Common source inputs" taxonomy — email request, vendor action
   notice, meeting minutes/notes, chat-stated requirement, structured
   requirements document, incident/problem record, architecture/design
   artifact, prior completed work record, or unclassified) steer the
   sequence: an email request or chat-stated requirement names a requester or
   beneficiary — start the stakeholder sweep there; vendor action notices,
   stated task lists, and structured requirements documents are
   solution-shaped — elicit the underlying problem before accepting the
   actions as scope; meeting minutes may hold several candidate items — split
   them and frame one per run; an incident/problem record is already
   problem-shaped — verify it names an affected party and a business impact
   rather than only a technical symptom; an architecture/design artifact
   (SAD, HLD/LLD, ADR, data model, topology diagram) is solution-shaped at a
   systems level — recover the problem it was drawn to solve; a prior
   completed work record is precedent-shaped — it answers "what has been
   tried before" and offers scope/effort reference, after verifying it
   matches this item's process type and area; an unclassified document gets
   the full question sequence with no shortcuts assumed. Documents in the
   Stage 01 supporting-context set steer the same way, by their type tags —
   and the research record's *not-found* entries are worth naming to the user
   where they matter (an engineering item with no SAD found means integration
   context rests entirely on elicitation).

   **Drafting from sources (every path):** draft the problem statement,
   business outcomes / question-to-answer, and customer/business value from
   the anchor, the source material, and the document set, citing where each
   draft came from. Ask only what the evidence can't support, in one batch.
   Never leave a field blank or guess. With the step-through preference, ask
   the four questions one at a time instead.
2. **Stakeholder sweep** — if a stakeholder register is loaded (Stage 01's
   grounding check), walk it and tag the entries whose needs or limits define
   this item (producers, consumers, constraint-setters, operators, adjacents,
   sponsors), using each tagged entry's "what they value most" column to
   prompt for requirements the user hasn't volunteered. When the
   supporting-context set holds architecture material (a SAD, HLD/LLD, or
   topology diagram), use its integration points and named
   systems/components as candidate prompts for the sweep — cited to the
   document; candidates propose, the register walk and the user's
   confirmation decide. If Stage 01 flagged
   **ungrounded mode** (no register loaded for this domain), ask the user
   directly who is affected and what they need instead of walking a register —
   degraded but functional. **The sweep is never skipped.** Infer as much as
   the register and the evidence allow. For Feature, Solution Epic, and
   Portfolio Epic the result is a **named confirm**: the user answers it on
   its own line at the checkpoint, because misidentifying who a large item
   affects costs more downstream than a wording tweak would. For Story,
   Task, Spike, and Bug the inferred result is shown as an ordinary line,
   covered by the checkpoint's blanket accept. **Save it:** when the user supplied the stakeholders themselves (their own
   register, one built from the template, or direct answers in ungrounded
   mode), save them to the engine's memory if the session has one, so the next
   run can load them — then tell the user plainly that it was saved and what
   was kept. If no memory is available, hand the register back as text for them
   to keep. Team/role level only — no named individuals or personal data. The
   bundled register is never re-saved.
3. **Challenge vague inputs** — apply the skill's pushback patterns when answers
   are too abstract. The persona's `challenge_incomplete_requirements` behavior
   drives this. Applies on every path: a source-drafted field that reads as
   vague or generic gets pushed back on, not accepted because it was
   drafted rather than elicited.
4. **Draft problem statement** — synthesize user responses and source-material
   drafts into a clear problem statement.
5. **Draft business outcomes** — if the work item type is `solution_epic` or
   `portfolio_epic`, produce measurable outcomes.
   If the type is `spike`, crystallize the elicited problem into the single
   question the spike must answer (drafts `question_to_answer` — one
   answerable question; if it needs "and", recommend splitting the spike).
6. **Draft customer/business value** — produce a value statement that connects
   the problem to what the tagged stakeholders value.
7. **Confirm framing** — where the framing is reviewed depends on the path
   (`../reference/maturity-paths.md`):
   - **Refine, Solution or Portfolio Epic:** this is the **framing review**,
     its own checkpoint, before any drafting in Stages 03–04.
   - **Explore:** go to step 8. The framing is part of the placement review.
   - **Every other case:** the framing is carried forward and reviewed as its
     own section of the path checkpoint at Stage 05, with the stakeholder
     confirms named there.
8. **Explore exit** — on the Explore path, write the placement note (the
   need, the recommendation, suggested type and parent, related and
   possible duplicate work, facts, assumptions, and unknowns, and the next
   path) and run the **placement review**. The run then stops, advances to
   Scaffold or Refine with the same context, or hands off to another flow
   such as `documentarian`. Nothing is written to Jira.

**In bulk creation mode**, this stage folds into `bulk-child-creation`'s
batch-draft pass (Band ③) rather than running per item. Two consequences, both
deliberate:

- **The stakeholder sweep runs once, for the batch, not per item.** The set
  shares a parent and a context; sweeping the same register entries N times
  produces N identical tag lists. The batch's tag list applies to every item,
  and an item whose stakeholders genuinely differ is surfaced individually
  rather than absorbed.
- **Problem recovery does not run at all.** A set-shaped input's items are
  already decided (HUB taxonomy row 10) — there is no request-shaped material
  to recover a problem from, and inventing one per row is exactly the
  fabrication the mode's anti-fabrication rule forbids. What this stage
  contributes instead is the batch's shared grounding: the parent item's
  problem statement and value, restated from its source and never invented, as
  the context each drafted child inherits.

An item the pass reports as **underspecified** may be routed into an ordinary
Band ② run, where this stage applies in full and unchanged.

**Context-budget marker.** Per the `session_budget_checkpoint` house amendment
(`../reference/ai-refinement-rules.md`), self-query and state context-window
usage at this stage's exit: "Stage 02 — context remaining: ~<percent>%."
Informational only at 50%; an escalating quality-degradation advisory at 60%
and 70%; past 80%, stop proposing further stages and produce the handoff
defined in `../reference/session-continuation-handoff.md` instead of
proceeding.

## Outputs

| Output | Consumed by | Format |
|---|---|---|
| Confirmed problem statement | Stages 03, 04 | Plain text |
| Confirmed business outcomes (solution_epic, portfolio_epic) | Stage 04 | Plain text |
| Confirmed question-to-answer (spike only) | Stage 04 | Plain text |
| Confirmed customer/business value | Stage 04 | Plain text |
| Stakeholder tag list (register entry # + role-type each) | Stages 03, 06 | Tagged list |
| Elicitation transcript (for audit) | Run decision log | Conversation record |

## Verify

Cross-stage trace: every field this stage confirms must be one the Stage 01
schema requires for the selected work-item type — the failure this catches is
drafting `business_outcomes` for a `feature` (which has no such field) or
skipping a required field the type demands. Second trace: in grounded mode,
every stakeholder tag resolves to a numbered entry in the loaded register
(the bundled `../reference/platform-stakeholder-register.md` or the user's own); in ungrounded mode, every tag traces to the user's direct answer
instead. Running these checks leaves a one-line result in the run's decision log.

- [ ] Problem statement is specific, not generic
- [ ] Business outcomes are measurable (solution_epic, portfolio_epic)
- [ ] Question-to-answer is a single answerable question (spike)
- [ ] Customer/business value links to the stated problem and tagged stakeholders
- [ ] Every stakeholder tag resolves to a register entry (grounded) or an
      explicit user answer (ungrounded)
- [ ] The user confirmed the drafted fields at the checkpoint the path
      defines (framing review, placement review, or path checkpoint)
- [ ] If source material was provided, the problem was elicited — the drafted
      problem statement is not a transcription of the request or action list
      (nor an unreviewed copy of the source text)
- [ ] Any stakeholder candidates seeded from supporting-context documents
      (SAD integration points, prior-record parties) are cited to their
      source document and were confirmed via the sweep — never silently
      accepted from a document
- [ ] Every source-drafted field carries its citation in the transcript
- [ ] The stakeholder sweep (step 2) ran and was never skipped: a named
      confirm for Feature and above, an inferred line shown to the user
      for smaller types
- [ ] No PII or above-ceiling data was introduced
- [ ] Context-remaining marker was stated at stage exit, with the correct
      threshold advisory (or handoff, past 80%) attached if usage warranted it

## Review

- **Reviewer:** operator (or delegate)
- **Intensity:** heavy, unconditionally — problem framing errors cascade into
  every downstream field. The framing is always reviewed in full and as its
  own section: at the framing review (Solution and Portfolio Epics on
  Refine), the placement review (Explore), or the path checkpoint otherwise.
- **Evidence:** user confirmation of the framing at that checkpoint and a
  one-line entry in the run's decision log.

## Data boundary

- **Handling role this stage works at:** `ceiling`
- **Sanctioned engines for this stage:** Rovo, Copilot
- User-provided context may contain operational details — treat as at the ceiling.
- The AI must not store or log conversation content beyond session scope.
- If the user introduces PII, halt and invoke the data-safety guardrail from
  Stage 01.
- A handoff into this stage from an engine outside this boundary is invalid —
  stop and re-route.
