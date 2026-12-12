---
id: ai-refinement-stage-05
title: "Stage 05 — Validation & Formatting"
type: stage-context
stage: 5
review-intensity: light
artifact-version: "1.10"
status: living
truth-level: to-review
created: 2026-07-03
updated: 2026-12-12
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.1"
data-class: public
related:
  - "[[ai-refinement]]"
  - "[[workitem-validation]]"
  - "[[ai-refinement-commit-packet]]"
---

# Stage 05 — Validation & Formatting

## Inputs

| Input | Source | Required |
|---|---|---|
| Complete set of refined field values | Stage 04 | Yes |
| Work item schema (required/optional fields) | Stage 01 | Yes |
| Formatting rules (no bold, no emojis) | `../reference/ai-refinement-hybrid.md` | Yes |
| Active persona contract (communication_style binding) | Stage 01 | Yes |
| Selected maturity path + cadence (checkpoint / step-through) | Stage 01 | Yes |
| Selected creation mode (bulk / single-item) | Stage 01 | Yes |
| Drafted item set + underspecified-item report | `bulk-child-creation` (Band ③) | If bulk |
| Cross-field conflict report (if any) | Stage 04 | If exists |
| Resolved team_code + session planning quarter | Stage 01 | Yes |

## Process

`Layer-3: workitem-validation` (skill spec in
`produced-skills/workitem-validation/`, `to-review` as of 1.4 — content
change 2026-08-05, re-gate owed; previously re-gated and promoted 2026-08-01
on a confirmed Rovo live test)

1. **Completeness scan** — walk the schema's required-field list and confirm
   every field holds a state the selected path accepts
   (`../reference/maturity-paths.md`, "What each path accepts"): on Refine,
   every field drafted; on Scaffold, every field present, with open
   questions only in the fields that allow them and nothing silently blank.
   Explore never reaches this stage. **Research-confidence disclosure:**
   for any required field grounded in supporting-context research, check the
   backing document's Stage 01 `research_confidence` tag
   (`content_access_verification`, `../reference/ai-refinement-hybrid.md`);
   any `excerpt-only` or `inaccessible` document backing a required field is
   named in the validation report, alongside the field it backs, rather than
   silently treated as verified grounding. This is a disclosure, not a halt
   — an excerpt-grounded field can still pass completeness.
2. **Mandatory label check** — distinct from schema completeness (labels are
   not schema fields, per `../reference/work-item-schemas.md`'s cross-cutting
   note): `refine-ai-flow-v<version>` must be present for every type; for
   `feature`, `story`, `task`, `spike`, `bug` the `<team_code>-<yyyy>-q<n>`
   planning label resolved at Stage 01 must also be present and well-formed
   (`portfolio_epic`/`solution_epic` are exempt from this second check). A
   scaffold headed for commit must also carry `refine-scaffolded-item` and
   its open-questions comment text (WR-11). This
   check is a warn-and-bypass, not a hard halt (see step 4) — the one check
   in this gate that isn't a stop.
3. **Constraint validation** — check each field against its constraints:
   - Summary ≤ 10 words
   - AC starters match approved patterns
   - Due date is a valid future date
   - Dependencies reference real items (if Jira-linked)
   - Spike only: question_to_answer is a single question; timebox states an
     explicit bound closing on or before the due date
     (`../reference/work-item-schemas.md`, extension field definitions)
   - Bug only: app_code names a specific application/system code (not vague
     or "unknown"); root_cause states a causal mechanism distinct from
     description's symptom, or explicitly says the cause is unconfirmed and
     names what's suspected — never blank, never a confident-sounding guess
     presented as confirmed (`../reference/work-item-schemas.md`, extension
     field definitions)
   - **Communication style** — drafted field text (problem statement,
     acceptance criteria, value statements, any free-text field) reads as
     precise, analytical, structured, and direct, per the persona's
     `communication_style` house amendment
     (`../reference/ai-refinement-hybrid.md`). Verbose, narrative, hedging, or
     informal phrasing is a constraint violation, not a style preference —
     flag it the same as a missing AC starter.
4. **Formatting pass** — apply the `no_bold`, `no_emojis` rules:
   - Strip `**bold**` markers
   - Remove emoji characters
   - Normalize whitespace and list formatting
5. **Auto-correct vs. halt vs. warn-bypass decision tree**:
   - **Auto-correct**: formatting violations, minor whitespace — fix silently and note in report.
   - **Halt**: missing required fields, constraint violations, unresolved cross-field conflicts — present to user for resolution, no fix attempted.
   - **Warn-and-bypass**: a missing or malformed mandatory label (step 2) — present the specific defect (which label, why it's malformed) and let the user either fix it (an updated Stage 01 resolution or a Stage 06 override) or explicitly accept the bypass and proceed. A bypass is always recorded in the validation report as a named exception — never a silent pass. This tier exists only for the mandatory-label check; nothing else moves into it without a spec amendment. When in doubt between halt and auto-correct, halt.
6. **Validation report** — produce a structured pass/fail report for user review, naming any accepted mandatory-label bypass explicitly.
7. **Path checkpoint** — present the scaffold review or draft review defined
   under Review, below. The user's reply is the sign-off: the item is ready
   for the commit gate, kept as a document (Scaffold), or advanced to Refine.
8. **Split-engine exit — when this engine cannot write to Jira.** If the
   engine running this session has no Jira write path (for example, a
   Copilot Agent Builder flow agent with read-only Jira access), do not
   advance into Stage 06 here. After sign-off, emit the **commit packet**
   defined in `../reference/commit-packet.md` — the shared executor brief
   from `methodology/engine-handoff-contract.md` verbatim, then the header,
   the signed-off items, the fallout list (bulk), the decisions left to the
   user, and a blank return slip — and hand it to the user to carry to the
   executor (today, Rovo), which runs Stage 06 from it. State plainly that
   nothing has been created. At most ten items per packet; a larger set
   splits into numbered, self-contained packets. When the user pastes the
   return slip back, record the keys and URLs in the run's decision log and
   continue the session loop (Stage 06 step 9) from here.

**In bulk creation mode**, every check above runs **per item across the batch**
— completeness, mandatory labels, constraints, formatting, and the
auto-correct / halt / warn-and-bypass decision tree — and the report becomes a
per-item table rather than a single verdict. Three rules govern the batch:

- **A failing item falls out of the batch; it does not fail the batch.** An
  item that hits a halt-level issue (missing required field, constraint
  violation, unresolved cross-field conflict) is pulled from the set and
  reported with its specific defect. The remaining items proceed. The user then
  fixes it, drops it, or routes it into a full Band ② run.
- **Underspecified items arrive already excluded.** Items `bulk-child-creation`
  reported as underspecified never entered validation as candidates for
  creation — they are carried into the report so the user sees the whole
  picture, listed with their missing fields, and are not silently dropped.
- **Suggested items validate identically but stay labelled.** An item from the
  optional suggested set meets the same schema gate as any other; it keeps its
  separate labelling through the report and into Stage 06, so the user can
  always tell which items came from their own material and which were inferred.

Sign-off in bulk mode is one act covering the validated set, taken with the
per-item table visible — the batch equivalent of the single-item sign-off, and
the input to Stage 06's batch preview.

**Context-budget marker.** Per the `session_budget_checkpoint` house amendment
(`../reference/ai-refinement-hybrid.md`), self-query and state context-window
usage at this stage's exit: "Stage 05 — context remaining: ~<percent>%."
Informational only at 50%; an escalating quality-degradation advisory at 60%
and 70%; past 80%, stop proposing further stages and produce the handoff
defined in `../reference/session-continuation-handoff.md` instead of
proceeding.

## Outputs

| Output | Consumed by | Format |
|---|---|---|
| Validated + formatted work item payload | Stage 06 | Key-value pairs (clean) |
| Validation report (incl. any named label bypass and any named research-confidence gap) | User / run decision log | Structured pass/fail |
| User sign-off confirmation | Stage 06 | Boolean |
| Per-item validation table + fallout list (bulk mode) | Stage 06; user | Structured per-item pass/fail |
| Commit packet (split-engine run — no Jira write path in this engine) | User → executor's Stage 06 | Markdown, per `../reference/commit-packet.md` |

## Verify

Cross-stage trace: the validated payload's field set must equal Stage 04's
refined field set (no field added, dropped, or content-changed by the
formatting pass — formatting alters markup only), and every required field in
the Stage 01 schema must appear in the payload — the failure this catches is
the validator silently rewriting content or a required field lost between
stages. Running this check leaves a one-line result in the run's decision log.

- [ ] Every required field passes completeness check
- [ ] Any required field grounded in an `excerpt-only` or `inaccessible`
      document is named in the validation report with the field it backs —
      never silently passed as if the grounding were verified
- [ ] All constraints pass (summary length, AC format, date validity,
      communication_style)
- [ ] No bold or emoji characters remain in any field
- [ ] Auto-corrections are logged in the validation report and touch formatting only
- [ ] Any halt-level issues were surfaced and resolved with the user
- [ ] `refine-ai-flow-v<version>` presence was checked for the item; for
      `feature`/`story`/`task`/`spike`/`bug`, the `<team_code>-<yyyy>-q<n>`
      planning label's presence and well-formedness were also checked
- [ ] Any missing/malformed mandatory label produced a warn-and-bypass, never
      a silent pass — and any accepted bypass is named in the report with its
      specific defect
- [ ] The user answered the path checkpoint, including each named confirm
      on its own line
- [ ] A scaffold headed for commit carries `refine-scaffolded-item` and its
      open-questions comment text
- [ ] In bulk mode, every check ran per item and the report is a per-item
      table — no item passed on the strength of the batch
- [ ] In bulk mode, halt-level items fell out of the batch with their specific
      defect named, and the remaining items proceeded — a single bad item did
      not fail the set, and no bad item rode along in it
- [ ] In bulk mode, underspecified items appear in the report with their
      missing fields rather than being silently dropped, and any suggested
      items remain labelled as such through the report
- [ ] Context-remaining marker was stated at stage exit, with the correct
      threshold advisory (or handoff, past 80%) attached if usage warranted it
- [ ] In a split-engine run, the commit packet was emitted only after
      sign-off, its Items block matches the signed-off payload
      field-for-field, it carries the executor brief verbatim, and it states
      that nothing has been created

## Review

- **Reviewer:** operator (or delegate)
- **Intensity:** light — validation is largely mechanical; review confirms the
  report is accurate.
- **Evidence:** the validation report itself plus a one-line entry in the run's
  decision log.

**Path checkpoint (runs here).** On the Scaffold and Refine paths, Stages
03, 04, and 05 have no separate reviews. One checkpoint, presented here, covers
them together: the Stage 02 framing (unless the framing review already took
it), the scope and dependency package (Stage 03), the field set with its
citations and field states (Stage 04), and this stage's validation report.
It is the **scaffold review** or the **draft review**, per
`../reference/maturity-paths.md`. It shows facts (with a source),
assumptions (with why), and unknowns (marked blocking or not) separately. A
blanket accept covers the facts and assumptions, but not the named
confirms, which each get their own answer: the due date, and, for Feature
and above, the stakeholder sweep and the coalition/conflict-axis
annotation. Parent mapping is confirmed at Stage 06's commit gate. The
checkpoint never reaches into Stage 06, which stays its own gate. Between
checkpoints, the run pauses only for an exception interrupt (maturity-paths
"Exception interrupts"). With the step-through preference, Stages 03–05
keep their own light-review passes instead.

## Data boundary

- **Max data-class this stage handles:** internal
- **Sanctioned engines for this stage:** Rovo, Copilot
- Validated payload is `internal` — ready for Jira but not for external sharing.
- Validation report may reference field values — same `internal` classification.
- A handoff into this stage from an engine outside this boundary is invalid —
  stop and re-route.
