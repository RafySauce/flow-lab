---
id: ai-refinement-stage-03
title: "ai-refinement · Stage 03 — Scope & Dependencies"
type: stage-context
stage: 3
review-intensity: light
artifact-version: "1.11"
status: living
truth-level: verified
created: 2026-07-03
updated: 2026-12-12
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.1"
data-class: public
related:
  - "[[ai-refinement]]"
  - "[[scope-dependency-mapper]]"
  - "[[platform-stakeholder-register]]"
---

# ai-refinement · Stage 03 — Scope & Dependencies

## Inputs

| Input | Source | Required |
|---|---|---|
| Confirmed problem statement | Stage 02 | Yes |
| Confirmed customer/business value | Stage 02 | Yes |
| Stakeholder tag list | Stage 02 | Yes |
| Work item type + schema | Stage 01 | Yes |
| Active persona contract | Stage 01 | Yes |
| Selected maturity path + cadence (checkpoint / step-through) | Stage 01 | Yes |
| Selected creation mode (bulk / single-item) | Stage 01 | Yes |
| Stakeholder-register grounding status (grounded / ungrounded) | Stage 01 | Yes |
| Stakeholder register (coalitions, conflict axes, escalation rules), if loaded | `../reference/platform-stakeholder-register.md` or the user's own register | If grounded |
| Supporting-context document set (typed + screened) + research record | Stage 01 | No |
| Context snapshot, when Stage 01 ran `context-harvest` (its related work, dependencies, and stakeholder candidates seed the sweeps as cited candidates; this stage searches nothing new, and gaps are logged as snapshot gaps) | Stage 01 | No |
| Work-focus classification (engineering/enhancement, operations, or mixed) | Stage 01 | No |

## Process

`Layer-3: scope-dependency-mapper` (skill spec in
`produced-skills/scope-dependency-mapper/`, `verified`)

1. **Define the in-scope part** of the one `scope` field (`scope_single_field`) — based on the confirmed problem statement, enumerate what this work item explicitly covers.
2. **Define the out-of-scope part** of the same field — explicitly state what is excluded and why, to prevent scope creep.
3. **Identify dependencies** — classify each as:
   - **Blocking** — cannot proceed without resolution
   - **Informational** — awareness needed, no hard block
   Sweep the tagged stakeholders' *Adjacent* and *Constraint-setter* entries for
   dependencies the user hasn't named (integration seams and guardrails are
   where unstated dependencies live) — grounded mode only; in ungrounded mode,
   ask the user directly what this item depends on and what depends on it.
   When the supporting-context set holds architecture material (a SAD,
   HLD/LLD, or topology diagram), additionally sweep its integration seams —
   every system boundary the diagram draws through this item's scope is a
   candidate dependency, cited to the document, classified like any other,
   and user-confirmed; the document proposes, the user decides.
4. **Annotate coalition and conflict axes.** If grounded: from the register,
   name the coalition this item satisfies (batch those stakeholders' input;
   expect fast consensus) and the conflict axis it triggers. If ungrounded
   (Stage 01's grounding check): ask the user directly whether any known
   parties or priorities are in tension over this item, and record what they
   say in the same shape (a named tension + a decision-owner) without
   pretending a coalition/axis taxonomy exists to draw from. **This step is never
   skipped.** Infer what the register and evidence allow. For Feature,
   Solution Epic, and Portfolio Epic the annotation is a **named confirm** at
   the checkpoint: a triggered axis needs a named decision-owner and a
   recorded rationale before Stage 06 commits, and that call is not one to
   take from a document alone. For Story, Task, Spike, and Bug the inferred
   annotation is shown as an ordinary line.
5. **Route unresolved conflicts** — per the register's escalation rules
   (grounded) or a direct question to the user about who should decide
   (ungrounded): producer ⟷ constraint-setter conflicts that can't settle
   peer-to-peer escalate to IT Leadership; "worth doing at all" conflicts
   escalate to Portfolio & Sourcing. Record the routing as an advisory, not a
   decision.
6. **Detect scope splitting** — if the in-scope list suggests multiple deliverables, recommend splitting into child items per the hierarchy.
7. **Identify risks** (optional for solution_epic and portfolio_epic) — flag technical, operational, or timeline risks, including any hard physical constraints surfaced by the register, where grounded (e.g., Growth vs. Physical Limits).
   When the supporting-context set holds a prior completed process of the
   same type in the same area (taxonomy row 9 — most common for
   operations-focused items like OS upgrades and hardware refreshes), mine
   it for risks actually encountered and duration/effort reference, cited to
   the record — after confirming with the user that the precedent's
   conditions still hold; never copy its scope or risk list forward
   unexamined.
8. **Confirm scope package** — present in-scope, out-of-scope, dependencies, annotations, and risks to the user for approval.
   For a `spike`, the confirmed scope package bounds the investigation: it
   informs `question_to_answer` and the exit criteria in Stage 04 rather than
   landing in schema fields (the spike schema carries none — see
   `../reference/work-item-schemas.md`).

   **Drafting and review (every path):** steps 1, 2, 3, 6, and 7 (scope
   boundaries, dependencies, split detection, risks) are drafted from the
   evidence with citation, and only what the evidence can't support is
   asked, in one batch. The scope package is not approved here: it is
   reviewed at the path checkpoint at Stage 05 (scaffold review or draft
   review, `../reference/maturity-paths.md`). With the step-through
   preference, it is confirmed here instead.

   **On the Scaffold path** this stage runs light: either part of `scope`
   and the dependency list may hold open questions, written as questions,
   where the answer isn't known yet. Record known dependencies only, and
   propose a candidate child breakdown where step 6 finds one. Step 7 is
   skipped. Steps 4 and 5 still run for Feature and above.

**In bulk creation mode**, this stage folds into `bulk-child-creation`'s
batch-draft pass (Band ③). The coalition/conflict-axis annotation runs **once
for the batch** rather than per item — the set shares a parent and a context,
so per-item annotation produces N identical tag sets — and applies to every
item, with a genuinely differing item surfaced individually rather than
absorbed. Each item's own `scope` (both parts) is drafted from its
row content under the mode's stop-at-the-evidence rule: a row that carries no
basis for a scope boundary is reported as underspecified with that field named,
never filled with a plausible-sounding boundary. Dependency classification runs
across the set, since a bulk set's items frequently depend on each other, and
the resulting links are created at Stage 06 exactly as in a single-item run.

**Context-budget marker.** Per the `session_budget_checkpoint` house amendment
(`../reference/ai-refinement-rules.md`), self-query and state context-window
usage at this stage's exit: "Stage 03 — context remaining: ~<percent>%."
Informational only at 50%; an escalating quality-degradation advisory at 60%
and 70%; past 80%, stop proposing further stages and produce the handoff
defined in `../reference/session-continuation-handoff.md` instead of
proceeding.

## Outputs

| Output | Consumed by | Format |
|---|---|---|
| Confirmed `scope` (In scope and Out of scope parts) | Stage 04 | Plain text, two labeled parts |
| Classified dependency list | Stages 04, 06 | List with type tags |
| Coalition / conflict-axis annotations (+ decision-owner per triggered axis) | Stages 04, 06 | Tagged list |
| Risk list (if applicable) | Stage 04 | Plain text |
| Split recommendation (if triggered) | User decision | Advisory |
| Escalation routing (if a conflict is unresolved) | User decision | Advisory |

## Verify

Cross-stage trace: the in-scope part must be derivable from Stage 02's
confirmed problem statement (no scope item without a corresponding problem
element), and every conflict-axis annotation must involve at least one
stakeholder from Stage 02's tag list — the failures these catch are scope creep
past the framed problem and conflict annotations invented without a tagged
party. Running these checks leaves a one-line result in the run's decision log.

- [ ] `scope` has both labeled parts; the in-scope part is specific and bounded
- [ ] The out-of-scope part explicitly names at least one exclusion
- [ ] Every dependency is classified (blocking / informational)
- [ ] Coalition and conflict-axis annotations reference register entries
      (grounded) or the user's direct answer (ungrounded)
- [ ] Every triggered conflict axis has a named decision-owner or an escalation advisory
- [ ] Coalition/conflict-axis annotation (step 4) ran and was never skipped:
      a named confirm for Feature and above, an inferred line otherwise
- [ ] Scope-split detection was evaluated
- [ ] Any dependency or risk seeded from a supporting-context document (SAD
      integration seam, prior-process record) is cited to that document and
      was user-confirmed — never silently accepted from a document
- [ ] Every source-drafted field carries its citation in the transcript
- [ ] The scope package was confirmed at the path checkpoint (or here,
      with step-through); on Scaffold, open questions are written as
      questions, never left blank
- [ ] No PII or confidential data introduced
- [ ] Context-remaining marker was stated at stage exit, with the correct
      threshold advisory (or handoff, past 80%) attached if usage warranted it

## Review

- **Reviewer:** operator (or delegate)
- **Intensity:** light — scope and dependencies are confirmable with a quick
  pass if the problem framing in Stage 02 was solid. Reviewed at the path
  checkpoint run at Stage 05, not separately, unless the user prefers
  step-through.
- **Evidence:** user confirmation of the scope package in-session and a one-line
  entry in the run's decision log.

## Data boundary

- **Max data-class this stage handles:** internal
- **Sanctioned engines for this stage:** Rovo, Copilot
- Dependency references may include internal system names or team names —
  `internal` classification.
- No external system credentials or connection strings in dependency
  descriptions.
- A handoff into this stage from an engine outside this boundary is invalid —
  stop and re-route.
