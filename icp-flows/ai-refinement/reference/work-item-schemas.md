---
id: work-item-schemas
title: "Work Item Schemas — Refinable Set (House Extension)"
type: specification
artifact-version: "1.12"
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
  - "[[ai-refinement-rules]]"
---

# Work Item Schemas — Refinable Set

The single schema registry Stage 01 loads from, and the only schema
authority for every type. The `story`, `task`, `spike`, `portfolio_epic` and
`bug` schemas are house extensions, still to be confirmed against the real
Jira project configuration at instantiation. Rules that apply to every type
(labels, bulk, maturity, hierarchy, the scope field) are defined in
`ai-refinement-rules.md` and `maturity-paths.md`. The notes below only say
how each one touches this registry. Version history is in
`ai-refinement-history.md` and the decision logs.

## Refinable set and out-of-scope types

The hierarchy is Portfolio Epic → Solution Epic → Feature → (Story | Task |
Spike | Bug) → Sub-Task. This pipeline refines seven of the eight:

| Type | Refinable here | Why / where instead |
|---|---|---|
| `portfolio_epic` | Yes | House extension below — an enterprise-wide strategic goal aligned to enterprise priorities, containing (and spanning) `solution_epic`s that can cross organizational boundaries, on a horizon of years rather than a single delivery cycle. Brought into scope 2026-07-07 (see decision log), superseding the original 2026-07-03 out-of-scope call. |
| `solution_epic` | Yes | Originally source-defined; this registry is authoritative. |
| `feature` | Yes | Originally source-defined; this registry is authoritative. |
| `story` | Yes | House extension below. |
| `task` | Yes | House extension below. |
| `spike` | Yes | House extension below. |
| `bug` | Yes | House extension below — peer of `story`/`task`/`spike` under `feature`; reported defect captured as summary + description + app_code + root_cause + acceptance criteria, same shape discipline as every other type. |
| `sub_task` | No | Execution breakdown created directly in Jira under an already-committed parent; carries no independent business value to elicit, so the pipeline adds nothing. If selected at Stage 01, redirect. |

## Cross-cutting rules that touch this registry

- **Mandatory labels** (`mandatory_labels`, WR-01 and WR-02 in `../HUB.md`).
  The provenance label and the planning label are Jira labels, not schema
  fields, so no `fields:` entry below carries them. Portfolio and Solution
  Epics are exempt from the planning label.
- **Bulk creation mode** (`bulk_creation_acknowledgment`). Bulk changes
  cadence, not standards: every schema applies per item unchanged, and a row
  whose context can't support a required field is reported underspecified,
  never padded. A mixed-type set loads each row's own schema.
- **Maturity paths** (`maturity-paths.md`, "Field completeness"). The
  required-field lists hold on every path that commits. The path changes the
  state a field may be in, not which fields are required. A committed
  scaffold also carries `refine-scaffolded-item` (WR-11).
- **Hierarchy and field capability** (`commit_boundary_hardening`). The
  `children:` lists encode design intent, not a live project's hierarchy.
  Stage 06 confirms the live hierarchy levels and each custom field's real
  capability before writing.

## Schemas

```yaml
work_item_types:
  # --- house extension (to-review; operator to ratify) ---
  # Enterprise-wide strategic goal aligned to enterprise priorities; contains
  # (and can span) solution epics across organizational boundaries, on a
  # multi-year horizon. Carries the same required fields as solution_epic —
  # operator-confirmed 2026-07-07, see decision log.
  portfolio_epic:
    children: [solution_epic]
    fields:
      summary: required
      problem_statement: required
      business_outcomes: required
      customer_business_value: required
      scope: required # one field, "In scope:" then "Out of scope:" (1.9)
      dependencies: required
      acceptance_criteria: required
      risks: optional
      due_date: required

  # --- originally source-defined; this registry is authoritative (1.10) ---
  solution_epic:
    children: [feature]
    fields:
      summary: required
      problem_statement: required
      business_outcomes: required
      customer_business_value: required
      scope: required # one field, "In scope:" then "Out of scope:" (1.9)
      dependencies: required
      acceptance_criteria: required
      risks: optional
      due_date: required

  feature:
    # children extended with `bug` 2026-07-07
    children: [story, task, spike, bug]
    fields:
      summary: required
      customer_business_value: required
      scope: required # one field, "In scope:" then "Out of scope:" (1.9)
      acceptance_criteria: required
      type_of_work: required
      work_category: required
      due_date: required

  # --- house extensions (to-review; operator to ratify) ---
  story:
    children: [sub_task]
    fields:
      summary: required
      customer_business_value: required
      scope: required # one field, "In scope:" then "Out of scope:" (1.9)
      acceptance_criteria: required
      type_of_work: required
      work_category: required
      due_date: required

  task:
    children: [sub_task]
    fields:
      summary: required
      customer_business_value: required
      scope: required # one field, "In scope:" then "Out of scope:" (1.9)
      acceptance_criteria: required
      type_of_work: required
      work_category: required
      due_date: required

  spike:
    children: [sub_task]
    fields:
      summary: required
      question_to_answer: required
      timebox: required
      customer_business_value: required
      acceptance_criteria: required
      type_of_work: required
      work_category: required
      due_date: required

  bug:
    children: [sub_task]
    fields:
      summary: required
      description: required # standard Jira field — steps to reproduce,
        # expected result, actual result, severity, and environment (where
        # known) are content within this one field, not separate fields
      app_code: required # custom field — the specific application/system
        # code the defect affects (1.8)
      root_cause: required # custom field — why the defect occurs, distinct
        # from description's symptom statement (1.8)
      customer_business_value: required
      acceptance_criteria: required
      type_of_work: required
      work_category: required
      due_date: required
```

## Extension field definitions

The `question_to_answer`/`timebox` pair exists only in the `spike` schema;
their constraints extend the `field_definitions` block in
`ai-refinement-rules.md` (Stage 04
refines against them, Stage 05 validates them). `bug`'s `description` is a
standard Jira field, not a custom one, but carries its own content
constraint below for the same reason — Stage 04 drafts against it and Stage
05 checks it — even though the field itself isn't a registry-specific custom
field:

```yaml
field_definitions_extension:
  question_to_answer:
    rule: exactly one answerable question — if it needs "and", split the spike
  timebox:
    rule: states an explicit bound (a duration or an end date); the timebox
      must close on or before due_date
  description: # bug-specific content rule — no other current type schemas
    # this field, so this rule applies only when the selected type is `bug`
    rule: must state, as identifiable parts of the text, numbered steps to
      reproduce (no "sometimes" or "occasionally" steps), the expected
      result, and the actual result — the two results must contradict each
      other on at least one concrete point, since that contradiction is the
      bug; should also state severity (blocker | critical | major | minor)
      and environment where known, folded into the same field rather than
      tracked separately
  scope: # every type that schemas it (1.9, scope_single_field)
    rule: one field with two labeled parts in this order, "In scope:" then
      "Out of scope:". The in-scope part is specific, bounded and traceable
      to the problem statement. The out-of-scope part names at least one
      real exclusion with a reason ("everything else" fails). Both parts are
      present; an empty part is never acceptable
  app_code: # bug-specific (1.8) — no other current type schemas this field
    rule: must name the specific application or system code the reported
      defect affects, using the same app/system-code convention Stage 01
      already uses as a supporting-context search-term filter — not a vague
      product family name, and never "unknown" or "TBD"; where the defect
      genuinely spans more than one application, name all of them rather
      than picking one arbitrarily
  root_cause: # bug-specific (1.8) — no other current type schemas this field
    rule: must state the underlying mechanism the defect traces to (a code
      path, a configuration value, a race condition, an upstream dependency
      failure, a data condition) — distinct from the symptom already
      captured in description's actual-result statement; restating the
      observed failure with no causal explanation does not satisfy this
      rule. Where the cause is not yet confirmed, the field must say so
      explicitly and name what is suspected pending investigation — a
      confident-sounding guess presented as a confirmed cause is
      fabrication, and an empty field is never acceptable
```

## Derivation rules (how the extension fields were chosen)

Recorded so the operator can ratify the *reasoning*, not just the field lists:

1. **Pipeline invariants stay required everywhere.** Every refinable type
   requires `summary`, `customer_business_value`, `acceptance_criteria`, and
   `due_date` — Stage 02 drafts a value statement for every item, Stage 04
   enforces the summary limit and AC starters on every item, Stage 05 checks
   the due date on every item. A type missing any of these would make a stage
   contract conditionally meaningless.
2. **The feature schema is the template for its children.** `story`, `task`,
   and `spike` all carry `type_of_work` and `work_category` — every refinable
   type traverses the Jira board workflow after commit, and the board's
   column-transition rules key off these two fields regardless of issue type
   (see rule 5). `story` differs from `feature`/`task` only in scope framing
   (`scope`), not in board-interaction fields.
3. **`dependencies` is a schema field only where the source made it one**
   (`solution_epic`). For all other types, Stage 03 still classifies
   dependencies and Stage 06 still creates the Jira issue links — the source's
   own `feature` schema establishes that dependency *links* don't require a
   dependency *text field*.
4. **A spike's scope contract is its question and timebox.** The spike schema
   deliberately carries no `scope` field: Stage 03's scope
   package still runs and bounds the investigation, but its output informs
   `question_to_answer` and `acceptance_criteria` (exit criteria) rather than
   landing in a scope field. Alternative (add the scope field for
   uniformity) is logged for the operator.
5. **Board-interaction fields are required wherever the board demands them,
   not wherever the source schema happened to define them.** `type_of_work`
   and `work_category` are Jira board configuration requirements for moving an
   item across workflow columns — every refinable type (`story`, `task`,
   `spike`, `bug`, in addition to `feature`) traverses that workflow once
   committed, so every refinable type requires both fields. (Operator-observed
   defect, first on-engine run: a spike committed without them could not be
   transitioned off Backlog. See
   `../decision-log/2026-07-03-stage06-feedback-revision.md`.)
6. **`portfolio_epic` mirrors `solution_epic`'s field set exactly — operator-
   confirmed, not just house-derived.** Both sit at outcome-level framing
   above the delivery hierarchy's execution types — `solution_epic` was
   already the template the original source chose for that framing (problem
   statement, measurable business outcomes, dependencies, optional risks), so
   `portfolio_epic` reuses it rather than inventing a parallel set. This holds
   even though a portfolio epic operates at a larger scale than a solution
   epic — it can span multiple organizations and a multi-year horizon, versus
   a solution epic's narrower, typically single-organization scope — because
   the *field discipline* (a stated problem, measurable outcomes, a value
   statement, explicit dependencies, an exit condition) doesn't change with
   scale; only the content behind each field gets larger. `due_date` on a
   multi-year item reads as a target/horizon date, not a sprint-scale
   commitment, but the field stays required — the `due_date_elicitation` house
   amendment's discipline (elicited from the user, never inferred) applies
   regardless of how far out that date is. The only new thing `portfolio_epic`
   contributes structurally is its position at the top of `children` chains,
   not new field shape.
7. **`bug` carries the same three-field shape as every other type —
   summary, one content field, acceptance criteria — not a bespoke set of
   defect-specific custom fields.** The original 1.2 draft gave `bug` four
   dedicated custom fields (`steps_to_reproduce`, `expected_result`,
   `actual_result`, `severity`) plus optional `environment`, reasoning by
   analogy to `spike`'s `question_to_answer`/`timebox` custom fields (rule 4).
   Operator feedback (2026-07-07) simplified this: `bug` uses the standard
   Jira `description` field to hold the reproduction detail, expected/actual
   result, severity, and environment as prose, rather than tracking each as
   its own custom field — trading structured, individually-mappable fields
   for a smaller, more consistent schema shape (summary + description +
   acceptance criteria, same skeleton `story`/`task` already use via
   `scope` in place of `description`). The content
   constraint that used to live on four separate fields now lives on
   `description` alone (see Extension field definitions, above) so Stage 04/05
   still check for it — the requirement to state reproduction steps and a
   result contradiction didn't go away, only the field boundary around it did.
8. **`bug` gains `app_code` and `root_cause` as required custom fields —
   operator instruction, not a house-derived addition.** The 1.3
   simplification (rule 7, above) correctly folded reproduction detail,
   expected/actual result, severity, and environment into `description`, but
   left the item silent on two things a defect report needs for triage and
   follow-through: which application it affects, and why it happens. Neither
   belongs inside `description` — that field's content rule (Extension field
   definitions) is already fully occupied by the reproduction/expected/actual
   contradiction, and folding two more concerns into one field would recreate
   the ambiguity 1.3 was written to remove. `app_code` and `root_cause` are
   therefore separate required fields, not additional prose inside
   `description`, the same reasoning that keeps `type_of_work`/`work_category`
   (rule 5) as their own fields rather than folded into narrative text. Every
   bug this flowspace generates must carry both, with no exception — a bug
   item that reaches Stage 06 without them is a defect in the run, not an
   acceptable gap. See
   `../decision-log/2026-08-21-bug-root-cause-and-app-code-fields.md`.
9. **Scope is one field (1.9).** The original `in_scope` and `out_of_scope`
   are held in one `scope` field with "In scope:" and "Out of scope:" parts,
   to match a Jira configuration that has one scope field. The discipline is
   unchanged: both parts are required wherever both fields were, and the
   out-of-scope part still names a real exclusion. Operator decision
   (2026-12-12), recorded as the `scope_single_field` house amendment in
   `ai-refinement-rules.md`. See
   `../decision-log/2026-12-12-sharepoint-ready-restructure.md`.
