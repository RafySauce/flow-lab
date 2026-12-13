---
name: field-refinement-cadence
description: >
  Drives the field-refinement cadence for a Jira work item: dependency-aware
  field ordering, per-field drafting with explicit user confirmation,
  cross-field conflict detection, acceptance-criteria starter reframing,
  elicited (never fabricated) due-date commitment, and 10-word summary
  enforcement. Cadence follows the maturity path: fields drafted from
  evidence with citations and confirmed at the path checkpoint by default,
  one field at a time for a user with the step-through preference, and
  Scaffold field states (drafted, provisional, open question). Invoke at Stage 04 of the ai-refinement
  flowspace. Do NOT use to elicit problem context (context-elicitation) or as
  the final validation gate (workitem-validation).
# --- provenance (house layer) ---
id: field-refinement-cadence
type: skill
artifact-version: "1.9"
status: living
truth-level: verified
created: 2026-07-03
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: skill-foundry
generated-by-version: "1.1"
data-class: public
related: ["[[sp-field-refinement-cadence]]", "[[ai-refinement]]", "[[work-item-schemas]]", "[[ai-refinement-maturity-paths]]"]
---

# Field Refinement Cadence

The disciplined middle of the `ai-refinement` pipeline: it takes the confirmed
framing and scope package from Stages 02–03 and refines the remaining schema
fields — each drafted, constrained, and individually confirmed — so the ticket
is built from accountable field-level decisions rather than reviewed as an
undifferentiated blob. **Cadence follows the maturity path selected at
Stage 01** (`../../icp-flows/ai-refinement/reference/maturity-paths.md`).
By default every field is drafted from the evidence with a citation and
presented at the path checkpoint (scaffold review or draft review), and
gaps the evidence can't fill are asked in one batch. A user with the
step-through preference walks the fields one at a time instead. The due
date is a named confirm either way. The accountability mechanism (an
explicit confirmation per field) never disappears; the cadence changes only
where that confirmation happens. It hands a complete field set to
`workitem-validation`, which gates; this skill drafts.

## Flow Diagram

```mermaid
flowchart LR
    Start(["Trigger: confirmed framing +<br/>scope package, schema loaded"]):::start --> O["Step 1 — Order fields<br/>Summary first, AC next-to-last,<br/>due date always last"]:::process
    O --> F["Step 2 — Per field:<br/>present constraints, draft,<br/>confirm before advancing"]:::process
    F --> X{"Step 3 — Cross-field<br/>conflict?"}:::decision
    X -->|Yes| R["Surface contradiction;<br/>resolve with user"]:::halt
    R --> F
    X -->|No| A1["Step 4 — AC reframing<br/>Approved starters only"]:::process
    A1 --> DD["Step 5 — Due-date elicitation<br/>Present AC; ask user to commit;<br/>never fabricate"]:::process
    DD --> A2["Step 6 — Summary ≤ 10 words<br/>Meaning-preserving rewrite"]:::process
    A2 --> Output(["Output: complete refined<br/>field set + conflict report"]):::output

    classDef start fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef process fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef decision fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef output fill:#14532d,stroke:#4ade80,color:#dcfce7
    classDef halt fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

## Triggering intent

- **Fires on:** Stage 04 of `ai-refinement` (framing and scope confirmed);
  "walk me through the remaining fields," "let's finish the ticket fields."
- **Does not fire on (near-misses):** "what is this item actually about?"
  (`context-elicitation`); "what's in scope / what does it depend on?"
  (`scope-dependency-mapper`); "is this Jira-ready?" (`workitem-validation`);
  bulk-editing fields across many existing issues.

## Method

1. **Order the fields.** Summary first — it anchors everything. Acceptance
   criteria next-to-last — they depend on scope, value, and dependencies. Due
   date always last: it is elicited only after acceptance criteria exist, so
   the user has something concrete to size a commitment against (spike:
   timebox is elicited alongside due date, at the same point, and validated
   against it). Remaining required fields, between summary and acceptance
   criteria, in schema dependency order — for a bug: description immediately
   after summary, then app_code, then root_cause, since root_cause is drafted
   against the reproduction/expected/actual content description just
   confirmed and cannot precede it. Never ask the user to choose an
   order; the ordering is the skill's job. With the default checkpoint
   cadence, this ordering governs presentation at the path checkpoint, not
   elicitation sequence.
2. **Draft to the path's field states.** Draft every required field from
   the evidence with a citation, and leave each one in a state the path
   accepts: on Refine, drafted; on Scaffold, drafted, provisional, or an
   open question, per the maturity-paths rules (open questions are written
   as questions, and nothing is left silently blank). Ask what the evidence
   can't support in one batch. Completeness is judged by the required
   fields, not by word count: keep small items small, but never drop a key
   detail. With the **step-through preference**, walk the fields one at a
   time instead: present each field's name, constraints (e.g., summary ≤ 10
   words), and any pre-filled content; draft or refine; confirm before
   advancing. `confirm_each_step: true` holds in either cadence: every field
   is confirmed, inline or at the checkpoint, and the checkpoint lists each
   field so its confirmation is still per field. Content confirmed upstream is placed, not rewritten;
   propose changes to it only as a flagged deviation.
3. **Cross-field conflict detection.** After each draft, check for
   contradictions: due date earlier than a blocking dependency's resolution;
   in-scope claims with no corresponding acceptance criterion; type-of-work /
   work-category inconsistency (every type that carries both fields per the
   work-item-schemas registry — feature, task, story, spike, and bug); a
   conflict axis triggered in Stage 03 with no decision-owner recorded. For
   `bug`, two additional checks apply: a within-field check that
   `description` must state an actual result that contradicts its own stated
   expected result — a description that only restates the expected behavior,
   with no observed failure, means no bug — and a cross-field check that
   `root_cause` names a mechanism consistent with `description`'s stated
   actual result (a root cause that explains a different symptom than the one
   reported is a conflict, not a valid draft) and that `app_code` and
   `root_cause` are both non-empty and non-placeholder, since these two are
   required for every bug the flow generates with no exception. Surface
   conflicts immediately — don't defer them to validation.
4. **Acceptance-criteria reframing.** Every criterion begins "Must be able to"
   or "We will know this is done when." *Worked example:* "the dashboard
   should be faster" → "We will know this is done when the capacity dashboard
   loads in under 3 seconds for the 95th percentile request." Preserve the
   user's meaning; change the form. Present reframed criteria in the persona's
   `communication_style` (precise, analytical, structured, direct) regardless
   of mode.
5. **Due-date confirmation — a named confirm on every path, no exception.**
   Never silently assign a due date — it is always a user commitment,
   confirmed on its own line, not derived. Present the acceptance criteria
   (candidates, on Scaffold) as an effort reference, propose a date where
   the evidence offers one, and have the user confirm or supply one: "When
   can you commit to completing this work?" If the source
   material states a deadline (e.g., a vendor advisory's expiration, or a
   date in a structured requirements document), surface it as a reference
   point, not an answer — the user still confirms the date explicitly; a date
   being present in the source is extraction of a reference, never a
   substitute for the user's commitment. For spikes, obtain the timebox at the
   same time and validate it closes on or before the confirmed due date; a
   timebox that doesn't close in time is a conflict, surfaced and resolved
   before advancing (step 3). A date the user never explicitly confirmed does
   not leave this step, on any path. On Scaffold the user may confirm it as
   provisional. This is the flowspace's
   `due_date_elicitation` house amendment
   (`../../icp-flows/ai-refinement/reference/ai-refinement-rules.md`).
6. **Summary enforcement.** Validate ≤ 10 words; if exceeded, propose a
   meaning-preserving rewrite and confirm it.

## Inputs and grounding

Reads: confirmed outputs of Stages 02–03, the work-item schema from Stage 01,
the selected maturity path and cadence (checkpoint / step-through) from Stage 01, and the field
definitions (summary limit, AC starters) and house amendments in the
flowspace's `reference/ai-refinement-rules.md`. Grounding rules: never invent
field content the user hasn't supplied, confirmed upstream, or cited from
source material — draft from what exists and ask for what's missing; never
silently alter a confirmed upstream value; a due date is elicited from the
user, never derived or defaulted, even when source material states a
candidate deadline; every source-drafted
field carries a citation to where it came from — extraction without a
citation is treated the same as fabrication.

## Data boundary

- Handling role: ceiling (field values may reference internal systems; no
  credentials, tokens, or PII in any field value).
- Sanctioned engines: Rovo and Copilot, per the employer matrix.

## What this skill is not

- **Not an elicitor** — missing problem context routes back to
  `context-elicitation`.
- **Not a scope mapper** — scope disputes reopen Stage 03 via
  `scope-dependency-mapper`.
- **Not the validation gate** — `workitem-validation` owns the final
  completeness/formatting verdict; this skill aims to arrive there clean, but
  it does not issue the pass/fail report.
- **Not a Jira writer** — nothing here touches the Jira API; that's
  `jira-commit`.

## Review criteria

A single output of this skill is acceptable when:

1. Every required field for the selected type has a value; no placeholder text.
2. Fields were presented in the stated order (summary first, AC next-to-last,
   due date always last) — check the transcript.
3. Each field carries an explicit confirmation — at the path checkpoint, or
   inline with step-through; no field lacks its own confirmation, and the
   due date was a named confirm.
4. All acceptance criteria use an approved starter; the summary is ≤ 10 words.
5. All four conflict categories were checked, with any hits surfaced and
   resolved (or carried into the conflict report), not deferred silently.
6. No upstream-confirmed value was altered without a flagged, confirmed
   deviation.
7. The due date in the transcript traces to an explicit user commitment made
   after acceptance criteria were presented — never a value the skill
   generated or defaulted, in any mode; for spikes, the timebox closes on or
   before it.
8. Every source-drafted field carries a citation in the transcript, and
   every required field is in a state the selected path accepts.
9. All user-facing presentation (field constraints, AC reframing, due-date
   ask) reads as precise, analytical, structured, and direct.
10. For `bug`, `app_code` and `root_cause` both carry non-placeholder values,
    and `root_cause` names a mechanism consistent with `description`'s stated
    actual result — a mismatch or an empty value on either field is a hit
    surfaced and resolved, never carried forward silently.

## Changelog

- **1.9** (2026-12-13) — Data boundary in scheme-neutral roles. Log: `2026-12-13-data-class-sweep`.
- **1.8** (2026-12-12) — Rule citations point to `ai-refinement-rules.md`; the hybrid clipping is retired.
- **1.7** (2026-12-12) — Maturity paths supersede fast-track mode
  (ai-refinement HUB 1.28). Cadence now follows the path: drafted with
  citations and confirmed at the path checkpoint by default, one field at a
  time for the step-through preference. Step 2 adds Scaffold field states
  (drafted, provisional, open question) and judges completeness by required
  fields, not word count. Due-date elicitation becomes a named confirm that
  may be provisional at Scaffold, and the agent may propose a date from
  evidence for confirmation. `truth-level` moves from `verified` to
  `to-review`. See
  `../../icp-flows/ai-refinement/decision-log/2026-12-12-maturity-paths-supersede-fast-track.md`.

- **1.6** (2026-08-21) — `bug` gains two required custom fields, `app_code`
  and `root_cause` (work-item-schemas registry 1.7 → 1.8, operator
  instruction). Method step 1's field ordering places `description`
  immediately after `summary` for a bug, then `app_code`, then `root_cause`
  (root_cause depends on description's confirmed content). Method step 3's
  conflict detection gains a bug-specific cross-field check (root_cause must
  name a mechanism consistent with description's stated actual result) on
  top of the existing within-field description check, plus a non-empty
  requirement on both new fields. New Review criterion 10, appended rather
  than inserted to keep prior changelog entries' citations stable.
  `truth-level` moves from `verified` to `to-review` — content change, gate
  re-run owed. Both adapters regenerated. See
  `../../icp-flows/ai-refinement/decision-log/2026-08-21-bug-root-cause-and-app-code-fields.md`.
- **1.5** (2026-07-07) — Method step 3's bug-specific conflict check rewritten
  from a cross-field comparison (expected_result vs. actual_result) to a
  within-field check on `description` — tracks the work-item-schemas
  registry's 1.3 simplification, which folded those two fields into
  `description`'s content. Both adapters regenerated to match. See
  `../../icp-flows/ai-refinement/decision-log/2026-07-07-bug-field-simplification-and-portfolio-epic-confirmation.md`.
- **1.4** (2026-07-07) — Method step 3's type-of-work/work-category
  consistency check list extended from feature/task/story/spike to include
  `bug` (tracks the work-item-schemas registry's 1.2 addition), plus a new
  bug-specific conflict check (expected_result must contradict actual_result,
  superseded by 1.5 above). `truth-level` moves from `verified` to `to-review`
  pending a gate re-run. Both adapters regenerated to match (they enumerate
  the type list explicitly). See
  `../../icp-flows/ai-refinement/decision-log/2026-07-07-portfolio-epic-and-bug-type-extension.md`.
- **1.3** (2026-07-03) — Two changes bundled from the drift-analysis revision
  pass. (a) Cadence made conditionally scoped instead of a single fixed mode:
  Method steps 1–2 now describe fast-track mode's extraction-with-citation
  path (grouped for the Stage 03–05 consolidated checkpoint) alongside the
  existing full-interactive one-at-a-time path — the accountability mechanism
  (an explicit per-field confirmation) is unchanged, only where it happens
  moves. Due-date elicitation (step 5) is explicitly marked a hard carve-out
  that fast-track cannot relax. (b) Method steps 4 and 5 (AC reframing,
  due-date ask) tie presentation phrasing to the persona's
  `communication_style`, citing the house amendment in
  `ai-refinement-hybrid.md`. Three new review criteria (citation tracking,
  mode-aware confirmation, communication_style compliance). Both adapters
  regenerated. Content change: pre-gate evidence re-run required — see
  `../../skill-foundry/decision-log/2026-07-03-communication-style-and-fast-track-skill-revision-pass.md`.
- **1.2** (2026-07-03) — Operator-observed defect fix (Stage 06 feedback): due date is now an explicit, elicited Method step (new step 5)
  instead of an unspecified part of "one field at a time" — the skill never
  auto-generates or infers it, presents the confirmed acceptance criteria as
  an effort reference first, and validates a spike's timebox against the
  confirmed date. Field ordering rule revised: acceptance criteria moved from
  "last" to "next-to-last" so due date can always be elicited after them.
  Cross-field conflict check 3 broadened from "feature only" to every type
  that carries `type_of_work`/`work_category` (feature, task, story, spike —
  tracks the 1.1 work-item-schemas revision). Both adapters regenerated. See
  `decision-log/2026-07-03-stage06-feedback-revision.md`.
- **1.1** (2026-07-03) — Flow Diagram brought to one-for-one with the Method
  prose: AC reframing and summary enforcement split into their own numbered
  nodes; conflict-detection diamond numbered (pre-gate spec-review finding; no
  behavior change). Adapters re-stamped — content unchanged by a diagram-only
  revision.
- **1.0** (2026-07-03) — Initial build from `sp-field-refinement-cadence`.
