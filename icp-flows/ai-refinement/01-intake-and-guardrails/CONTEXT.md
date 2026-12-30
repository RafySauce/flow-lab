---
id: ai-refinement-stage-01
title: "ai-refinement · Stage 01 — Intake & Guardrails"
type: stage-context
stage: 1
review-intensity: heavy
artifact-version: "1.24"
status: living
truth-level: to-review
created: 2026-07-03
updated: 2026-12-30
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.1"
data-class: public
related:
  - "[[ai-refinement]]"
  - "[[ai-refinement-rules]]"
  - "[[supporting-context-research]]"
  - "[[context-harvest]]"
  - "[[work-item-schemas]]"
  - "[[value-decomposition]]"
  - "[[process-decomposition]]"
  - "[[bulk-child-creation]]"
  - "[[platform-stakeholder-register]]"
---

# ai-refinement · Stage 01 — Intake & Guardrails

## Inputs

- Trigger phrase ("Run AI Refinement", "Start Refinement", "I want to refine"). Source: User. Required: Yes.
- Work item type (agent-proposed from source material when available, otherwise user-selected). Source: User + agent. Required: Yes.
- Guardrails, persona contract, field definitions, house amendments. Source: `../reference/ai-refinement-rules.md`. Required: Yes.
- Work-item schema registry (refinable set + out-of-scope types). Source: `../reference/work-item-schemas.md`. Required: Yes.
- Source material (see HUB "Common source inputs" — email request, vendor action notice, meeting minutes/notes, chat-stated requirement, structured requirements document, incident/problem record, architecture/design artifact, prior completed work record, enumerated item set, or unclassified). Source: User. Required: No.
- Enumerated item set, where the input is set-shaped (CSV/XLSX or Jira export, attached file, pasted table or list, vendor documentation listing required actions, conversational enumeration, or an accepted `value-decomposition` child set). Source: User. Required: No.
- User's stated expected item count, for a tabular or exported set. Source: User. Required: If bulk.
- User-supplied context material (Confluence pages/links, exported Miro content, PDF files, email content, meeting notes). Source: User, prompted at the supporting-context research step. Required: No.
- Confluence/Jira search results for the confirmed research scope (read-only, engine-native). Source: Confluence + Jira (via native lookup). Required: No.
- Resolved Confluence space key(s), when the operator names a space by team/project name rather than key. Source: Confluence space-title search (via native lookup). Required: If a space is named.
- Content-access probe result per document (verified / excerpt-only / inaccessible). Source: Confluence + Jira (via native lookup). Required: No.
- OneDrive/SharePoint search results for the confirmed research scope (Copilot + live Microsoft Graph/OneDrive connector only, read-only, engine-native). Source: OneDrive/SharePoint (via native Graph lookup). Required: No.
- User-supplied search-term filters (technology stack names, app/system codes, team names, team member names) — addition to or explicit override of agent-proposed terms. Source: User. Required: No.
- User-stated time-frame for supporting-context research (defaults to the past 6 months if unspecified). Source: User. Required: No.
- Stakeholder register, if one is loaded for this domain. Source: the bundled `platform-stakeholder-register.md`, the user's own register, or one built from `platform-stakeholder-register-template.md` (choice offered at step 11). Required: No.
- Existing Jira labels for the target project/space (live query, for team_code inference). Source: Jira (via native lookup). Required: Yes.

## Process

`Layer-3: inline` (one-off — the guardrail and persona content below is
from ../reference/ai-refinement-rules.md; the schema bullets
transcribe ../reference/work-item-schemas.md, the registry that completes the
refinable set. All of it is specific to this flowspace), plus three conditional
handoffs: at step 7 to `value-decomposition` (skill spec in
`produced-skills/value-decomposition/`, `verified` as of 1.1) when the user
asks to decompose (or "break down") a selected parent-level item whose work
is value-shaped; at step 7 to `process-decomposition` (skill spec in
`skill-foundry/review-skills/process-decomposition/`, `to-review` as of 1.1,
where the engine has it deployed) when the whole parent is a repetitive,
procedure-driven rollout; and at step
10b to `bulk-child-creation` (skill spec in
`produced-skills/bulk-child-creation/`, `verified` as of 1.0) when the input
is set-shaped and the user accepts bulk creation mode

1. **Trigger detection** — recognize one of the defined trigger phrases.
2. **Flowspace purpose statement** — displayed immediately under the
   session-start header, before anything else (including the responsibility
   notice below): state plainly what this flow does — turns raw context into
   one fully refined, Jira-ready work item, with the user's confirmation
   required at every field boundary along the way. This orients the user to
   what they triggered before any guardrail or setup question follows.
3. **Responsibility acknowledgment** — present the responsibility notice and obtain explicit user confirmation:
   > "You, the user, are responsible for the output of this process and committing to the work it produces."
   > Policy reference: `<internal policy link — set at instantiation; redacted from this public design copy>`
4. **Data safety reminder** — state the PII / above-ceiling-data prohibition.
   If the user brings source material, identify which common input type it is
   (HUB "Common source inputs" — now ten types, including structured
   requirements documents, incident/problem records, architecture/design
   artifacts, prior completed work records, enumerated item sets, and a
   catch-all "unclassified document" row) and screen it
   before it enters the session: emails and meeting minutes routinely carry
   names and addresses — have the user strip them; vendor material and
   third-party SOWs are external — confirm safe to ingest at the run's ceiling; an unclassified document gets the strictest screen of the set
   (assume it may carry names, credentials, or confidential terms until
   checked) before it is typed further. **An enumerated item set (row 10) —
   spreadsheet, export, or attached file — is the higher-risk carrier of the
   set:** every column comes along, and description and comment columns
   routinely carry personal names, customer references, hostnames, and
   occasionally credentials pasted into a ticket by someone in a hurry. Screen
   it before any row is typed further, and halt rather than redact if content
   sits above the sanctioned ceiling — redaction at batch volume is not
   reliably verifiable.
5. **Provenance label notice** — grouped with the other session-start
   guardrails above: tell the user plainly that every item this run commits
   will carry `refine-ai-flow-v<version>` (state the concrete value that
   WR-01 states in `../HUB.md`, which is the HUB's own `artifact-version`;
   no query needed) as a Jira label, and why: it flags the item as AI-produced
   and pending team review, and the team removes it once their review of the
   item is complete — removal is the review-completion signal. This is the
   flowspace's `mandatory_labels` house amendment
   (`../reference/ai-refinement-rules.md`); step 9 below resolves this
   run's second mandatory label (the planning label), which does need a
   query.
6. **Persona activation** — load the `technical_product_service_owner`
   persona and its `communication_style` per
   `../reference/ai-refinement-rules.md`'s Persona Contract. State plainly
   that `communication_style` is binding, not descriptive, on every
   user-facing output this session produces at every stage (questions,
   pushback, drafts, previews, reports), per the House Amendment
   `communication_style_enforcement`.
7. **Work item type selection** — if source material is available, propose a
   work-item type with a stated rationale (which content in the document
   reads as a portfolio epic's enterprise-wide strategic goal — potentially
   spanning organizations and years, containing solution epics rather than
   features directly — a solution epic's narrower outcome-level framing, a
   feature's scoped capability, a story/task's execution-shaped ask, a
   spike's open question, or a bug's reported defect); the user confirms or
   overrides. Without source material, ask the user directly. Load the
   corresponding schema — parent/child linkage plus required and optional
   fields for the selected type — from the registry's Schemas section at
   `../reference/work-item-schemas.md`, the single schema authority.

   If the user asks for a `sub_task`, redirect per the registry's out-of-scope
   table (sub-tasks are created directly in Jira under an already-committed
   parent) — that type alone stays out of this pipeline.

   **Decomposition handoff.** If the selected type is a parent-level type
   (`portfolio_epic`, `solution_epic`, or `feature`) and the user states a
   desire to decompose it into children — worded as "decompose," "break
   down," "break this into," "split this up," or equivalent; treat these as
   the same intent, not distinct triggers — rather than refine it directly
   as a single item, first decide the parent's shape, then hand off.

   - **Process-shaped:** the whole parent is a repetitive, sequential,
     procedure-driven rollout (a patch wave, certificate or credential
     rotation, decommission, DR or failover drill, or migration), or its
     grounding content is or points at a runbook or step-by-step
     procedure. Hand off to `process-decomposition`
     (`skill-foundry/review-skills/process-decomposition/`, `to-review`)
     where the engine has it deployed. Where it isn't deployed, say so
     and hand off to `value-decomposition`, which carries the work as
     technical/project-driven children under its step-5 exception.
   - **Value-shaped:** the children are distinguished by stakeholder
     outcome, not execution order, including a set where only one child is
     technical. Hand off to `value-decomposition`
     (`produced-skills/value-decomposition/`, `verified`; see its own
     Triggering intent and Method).
   - **Unclear:** propose a shape with a one-line reason (operations
     wording or a named runbook leans process), and let the user
     confirm or override before the handoff. Record the choice.

   Either skill proposes a candidate child set
   one hierarchy level down, walks the user through review (accept all /
   edit / reject some / stop), and hands each accepted child into its own
   Stage 02 run pre-seeded with this item's context (`process-decomposition`
   may instead offer one `bulk-child-creation` pass for a large accepted
   set, and stops to point at `documentarian` when no runbook exists) — this pass ends here
   for the parent item itself; no fields are elicited for it directly, and a
   stop or reject-all verdict returns control here with nothing created.
   Ordinary single-item refinement — the user states no decomposition
   intent, including a run that merely has a parent link already set —
   proceeds to step 8 as before.
8. **Supporting-context research.** This is the pipeline's active look for grounding
   documents (`supporting_context_research`, `../reference/ai-refinement-rules.md`).
   **Where the engine has the `context-harvest` skill deployed,** run it
   with this HUB's harvest profile (runtime block) instead of the full
   text. Its context snapshot is this step's document set and research
   record: sources map to the document set, Unknowns to the not-found
   entries, and access levels to `research_confidence` (`live` is
   `verified`). Stages 02 and 03 then work from the snapshot. Otherwise,
   run it in full from `../reference/supporting-context-research.md`.
   In brief: prompt for held material, infer the work focus, propose a
   recency-defaulted, read-only research scope that the user confirms before
   any search runs, resolve space keys and probe content access (each
   document gets a `research_confidence` tag), hunt with confirmed widening
   only, then record what was sought, found, selected and not found. A
   missing expected document is a recorded gap, never a blocker and never
   invented content. The anchor comes first: the item open when the run
   starts (the Outlook thread being viewed, or the Teams meeting summary
   for the current chat) is read and cited before anything is asked
   (`../reference/maturity-paths.md`, "Starting from what is on screen").
9. **Planning-label resolution** — the provenance label
   (`refine-ai-flow-v<version>`) was already stated at step 5 and needs no
   further resolution — it carries no query, no candidates, nothing to
   confirm beyond what step 5 already told the user. This step resolves only
   the second mandatory label: items at feature level and below (`feature`,
   `story`, `task`, `spike`, `bug`) carry a `<team_code>-<yyyy>-q<n>` planning
   label (`portfolio_epic`/`solution_epic` are exempt from this label's gate
   — multi-year/multi-quarter outcome horizon — though one may still be
   attached if the user volunteers a quarter for them). Resolve both pieces
   of the planning label here, once per session:
   - **team_code** — query the target Jira project/space live for existing
     labels matching (or closely resembling — different separator, casing)
     the `<code>-<yyyy>-q<n>` shape. One distinct code found: propose it,
     citing the matching labels as rationale. Multiple distinct codes found:
     present all as candidates. None found: ask the user directly. **No live
     Jira query path available at all** (distinct from "none found" — that
     presumes a query ran): skip the query and ask the user directly for the
     team_code, same as the none-found case. In every case the user confirms
     the proposed code or supplies a different one explicitly — never
     silently accepted from the query.
   - **planning quarter** — ask directly: "What quarter do you plan to do
     this work?" Normalize free-text answers ("Q4 2026", "next quarter") to
     the canonical `<yyyy>-q<n>` form. Applies to every gated item in the
     session by default; Stage 06 offers a per-item override at its dry-run
     preview for an item that targets a different quarter.

   This is the flowspace's `mandatory_labels` house amendment
   (`../reference/ai-refinement-rules.md`), same as the provenance label in
   step 5.
10. **Path and mode assessment** — two independent questions, assessed in
    order. They sit on different axes and compose: maturity governs *how far
    one item is taken*, bulk governs *how many items one pass produces*.

    **10a. Maturity path** — propose Explore, Scaffold, Refine, or Commit
    with a one-line rationale, using the signals in
    `../reference/maturity-paths.md` ("Choosing a path") and how much of the
    selected type's required fields the anchor and the step 8 document set
    can support. The user confirms or changes the path, and nothing below
    infers it on the user's behalf. A `default-maturity` setup-profile value,
    if present, is the starting proposal. Record the cadence too: checkpoint
    (the default) or the user's step-through preference. The path never
    changes what gets checked for a committed item, only how far the run
    goes and when the user reviews. Due-date and parent-mapping confirmation
    are named confirms on every path, subject only to the batch-scope
    narrowing 10b defines for bulk. This replaces the fast-track assessment,
    retired in HUB 1.28.

    **10b. Bulk creation assessment** — assess whether the input is a *set* of
    already-decided items rather than one item needing refinement. This is the
    flowspace's `bulk_creation_acknowledgment` house amendment
    (`../reference/ai-refinement-rules.md`).

    - **Set-versus-item test, applied before anything is proposed.** Would
      each row stand alone as a work item with its own acceptance criteria? If
      the rows are facets of one outcome, this is **one** item with a
      populated `scope`, and the run proceeds through Band ② as normal.
      Three switch upgrades with their own site lists and maintenance windows
      are three items; "update firmware / validate routing tables / confirm
      monitoring coverage / roll back if BGP fails" under one switch upgrade
      is one item. When the reading is genuinely ambiguous, state which
      reading was taken and why, and let the user correct it before anything
      is drafted. This is the mode's most likely misfire — a document with
      twelve scope bullets is not twelve work items.
    - **Propose, never assume.** Where the input is set-shaped — an enumerated
      item set (taxonomy row 10), or an accepted `value-decomposition` child
      set large enough that N sequential Band ② runs would be
      disproportionate — propose **bulk creation mode** with the item count,
      the per-row type reading, and the reasoning stated. The two shapes this
      serves most often: a solution epic with its child features, and many
      tasks or stories under one feature. The user confirms, corrects the
      count or types, or declines to single-item refinement. Mode is inferred
      from the input's shape and *proposed*; it is never selected on the
      user's behalf.
    - **Bulk acknowledgment — a separate act, taken here, before any ingest or
      drafting.** Distinct from step 3's general responsibility notice and
      distinct from the mode question itself: the user answers the mode
      question, then acknowledges, as two acts. One "yes" never satisfies
      both. State plainly: how many items will be created; that a **single
      approval creates all of them**; that the items are **AI-drafted and may
      be incorrect, incomplete, or mis-scoped** — drafting is proportionally
      shallower per item than single-item refinement, so the likelihood is
      higher, not lower; that **every created item must be reviewed by the
      team before work starts**, with `refine-ai-flow-v<version>` as the
      pending-review flag whose removal signals review is complete; and that
      **creation is not reversible by this flow** — cleanup of an unwanted
      batch is manual. The acknowledgment is per bulk pass, never carried
      forward across passes, never inferred. Stage 06 restates the caution
      with the concrete final count at the batch preview.
    - **Handoff.** On an acknowledged acceptance, control passes to
      `bulk-child-creation`
      (`produced-skills/bulk-child-creation/`, `verified`), which runs Band
      ③ in place of Stages 02–04 for
      that set: ingest and normalize the set (quote-honoring parse for tabular
      sources, header row captured before bodies, repeated identical-header
      columns collapsed, parsed count confirmed against the user's stated
      expectation — a mismatch halts), draft each item's required fields from
      the provided context, **stop at the edge of the evidence** and name
      underspecified items with their missing fields rather than padding them,
      optionally offer a separately-labelled set of suggested next items with
      an explicit accuracy warning, and present everything for one review.
      Stage 05 validates every drafted item; Stage 06 commits the approved set.
      A declined proposal proceeds to step 11 as normal.
    - **Batch-scope answers.** In bulk mode the session-level answers resolved
      in this stage — team_code, planning quarter, provenance label — apply to
      every item in the set. Due date anchors on the **parent's** due date
      where the set sits beneath one carrying it; a user-supplied sheet's
      per-row due-date column is user-committed and used as given; otherwise
      one date is elicited explicitly for the batch. A date the agent derives
      from prose stays a reference point only, never a commitment.
11. **Stakeholder-register grounding check and choice** — confirm whether a
    stakeholder register is already loaded for this domain. If not, ask the
    user which to use (never pick for them):
    - **The bundled register** — `../reference/platform-stakeholder-register.md`,
      the network-engineering instance. Grounded mode.
    - **Their own register** — pasted, pointed to (e.g. a file in their
      source-repo), or recalled from engine memory saved on an earlier run.
      Grounded mode.
    - **Neither provided** — flag **ungrounded mode**: Stage 02's stakeholder
      sweep and Stage 03's coalition/conflict-axis annotation ask the user
      directly who is affected and what tensions apply, instead of walking a
      register — a degraded but functional path, not a blocked one.
    If the user says they aren't sure how to define their stakeholders, offer
    to help: walk the six role-types (Producer, Consumer, Constraint-setter,
    Operator, Adjacent, Sponsor) using
    `../reference/platform-stakeholder-register-template.md`, asking who
    plays each one for this domain. The result is their own register.
12. **Confirm setup** — echo back: persona active (communication_style
    binding), item type selected (+ rationale, if agent-proposed), work-focus
    classification and supporting-context research result (documents in the
    session + recorded gaps), maturity path and cadence (checkpoint or
    step-through; and bulk or single-item, + rationale), the item count and acknowledgment
    record if bulk was accepted, stakeholder-register grounding status,
    guardrails in effect, the resolved provenance label
    (`refine-ai-flow-v<version>`),
    resolved team_code and planning quarter (or the exemption, if the
    selected type is `portfolio_epic` or `solution_epic`). This echo is the
    **intake confirm**: one user reply confirms or corrects all of it, and
    no other Stage 01 step asks for a separate approval except the
    responsibility acknowledgment (step 3), which may be presented with it
    but stays its own explicit line. Obtain that reply before advancing.
13. **Context-budget marker** — per the `session_budget_checkpoint` house
    amendment (`../reference/ai-refinement-rules.md`), self-query and state
    context-window usage at this stage boundary: "Stage 01 — context
    remaining: ~<percent>%." Informational only at 50%; an escalating
    quality-degradation advisory at 60% and 70%; past 80%, stop proposing
    further stages and produce the handoff defined in
    `../reference/session-continuation-handoff.md` instead of proceeding.

## Outputs

- Acknowledged responsibility flag. Consumed by: Stage 02. Format: boolean.
- Selected work item type + loaded schema (+ agent rationale, if proposed). Consumed by: Stages 02–06. Format: YAML schema reference + text.
- Decomposition handoff (if triggered): accepted children, each pre-seeded with parent context + drafted value statement. Consumed by: `value-decomposition` or `process-decomposition` output (shape choice recorded), consumed by a Stage 02 run per accepted child, or by `bulk-child-creation` for a large accepted process set. Format: list of pre-seeded run contexts.
- Active persona contract (communication_style binding). Consumed by: Stages 02–06. Format: persona object.
- Screened source material + input-type tag (when provided). Consumed by: Stage 02. Format: text + type tag.
- Work-focus classification (engineering/enhancement, operations, or mixed) + rationale. Consumed by: Stages 02, 03. Format: text.
- Supporting-context document set (each item typed + screened). Consumed by: Stages 02, 03. Format: tagged document list.
- research_confidence per document (verified / excerpt-only / inaccessible). Consumed by: Stages 02, 03, 05. Format: tag per document.
- Research record (sought / found / selected / not found, surfaces searched, confirmed time window, any child-page/child-folder sweep results, and per-document research_confidence). Consumed by: Stages 02, 03; run decision log. Format: text.
- Selected maturity path (Explore / Scaffold / Refine / Commit) + rationale, and cadence (checkpoint / step-through). Consumed by: Stages 02–06. Format: text.
- Selected creation mode (bulk / single-item) + rationale, item count, and per-row type reading. Consumed by: `bulk-child-creation` (Band ③), Stages 05–06. Format: text + typed row list.
- Bulk acknowledgment record (taken as its own act, with the five stated points). Consumed by: `bulk-child-creation`, Stage 06; run decision log. Format: boolean + transcript reference.
- Normalized item set (screened, typed per row, count confirmed). Consumed by: `bulk-child-creation`. Format: tabular row list.
- Batch-scope answers (team_code, quarter, due-date anchor, intended parent). Consumed by: `bulk-child-creation`, Stage 06. Format: text.
- Stakeholder-register grounding status (grounded / ungrounded). Consumed by: Stages 02, 03. Format: boolean + register reference.
- Provenance label (`refine-ai-flow-v<version>`). Consumed by: Stage 06. Format: text.
- Resolved team_code (+ query rationale). Consumed by: Stage 06. Format: text.
- Resolved planning quarter (session default). Consumed by: Stage 06. Format: text (`<yyyy>-q<n>`).

## Verify

Cross-stage trace: the schema Stage 01 hands forward is the schema Stages 02–06
consume. Check that the loaded schema's required-field list matches the selected
work-item type's entry in `../reference/work-item-schemas.md` field-for-field.
The failure this
catches is a downstream stage refining against a stale or wrong-type schema.
Running this check leaves a one-line result in the run's decision log.

- [ ] Trigger phrase was matched
- [ ] Flowspace purpose statement was shown immediately under the
      session-start header, before the responsibility notice
- [ ] Responsibility notice was displayed and explicitly acknowledged
- [ ] Data safety prohibition was stated
- [ ] Provenance label notice was shown — the concrete `refine-ai-flow-v
      <version>` value and its purpose (pending-review flag, removed by the
      team once reviewed) — grouped with the other session-start guardrails
- [ ] Persona contract is active (all four behaviors loaded) and
      communication_style was stated as binding, not descriptive
- [ ] Work item type is selected and its schema matches the registry;
      out-of-scope types were
      redirected, not refined; if agent-proposed, the rationale is in the
      transcript and the user's confirm/override is recorded
- [ ] If the selected type was parent-level (`portfolio_epic`, `solution_epic`,
      `feature`) and the user stated a decomposition intent (however
      phrased — "decompose," "break down," "break this into," "split this
      up," etc.), the parent's shape was decided (process or value, with
      the user's confirm or override recorded when it was unclear) and the
      matching skill was invoked (`process-decomposition` for a
      process-shaped parent where deployed, otherwise
      `value-decomposition`) rather than
      proceeding to elicit fields for the parent item directly; the run's
      own pass ended cleanly on that skill's stop/reject-all verdict or on
      handing off accepted children to their own Stage 02 runs
- [ ] Any source material was typed against the HUB input taxonomy (all ten
      types, including the prior-completed-work row, the enumerated-item-set
      row, and the unclassified catch-all) and screened (names/addresses
      stripped; third-party material vetted) before advancing — for an
      enumerated item set, the screen ran before any row was typed further,
      and above-ceiling content halted the run rather than being redacted
- [ ] The user was prompted for held context material (Confluence, Miro
      exports, PDFs, email content) and the work-focus classification + its
      rationale are in the transcript
- [ ] The research scope (spaces, projects, terms, document types) was
      user-confirmed *before* any search ran, and every subsequent widening
      was explicitly user-confirmed — no silent scope expansion
- [ ] The default research scope proposal cited recency (top 3 most
      recently created/touched Confluence spaces and Jira projects), not a
      blanket sweep, with the proposal expanded to any named person's or
      team's spaces/projects where applicable
- [ ] If the host engine was Copilot and a live Microsoft Graph/OneDrive
      connector was present, the OneDrive/SharePoint surface was proposed
      with the same top-3/6-month defaults, folded into the single scope
      confirmation; if Copilot or the connector was absent, the surface was
      skipped and recorded as a gap, not silently omitted
- [ ] User-supplied search terms (tech stack, app/system codes, team names,
      team members) appeared in the proposal alongside agent-proposed
      terms, and any stated override was named explicitly rather than
      silently dropped
- [ ] The confirmed time-frame (default: past 6 months, or a user-stated
      window) was named in the scope proposal and recorded in the research
      record
- [ ] A parent Confluence page or OneDrive folder entering the session got a
      one-level child sweep, with relevant children surfaced as candidates
      rather than the parent/folder treated as self-contained
- [ ] A Confluence space named by team/project name was resolved to its
      space key (with options presented if the title match was ambiguous)
      before any content query ran against it, and the resolved key was
      reused for the rest of the session
- [ ] Every document entering the session (user-supplied or search-selected)
      carries a taxonomy type tag and passed the data-safety screen
- [ ] Every document entering the session carries a `research_confidence`
      tag (verified / excerpt-only / inaccessible); anything short of
      `verified` was stated to the operator with the three-option choice
      (proceed excerpt-only, paste content inline, or pause for access
      remediation) rather than silently treated as equivalent to a full read
- [ ] The research record notes what was sought, found, selected, and not
      found — expected-but-missing documents (e.g., no SAD for an
      engineering-focused item) recorded as gaps, not blockers
- [ ] The maturity path was proposed with a rationale, and the user's path
      choice is explicit in the intake confirm, never assumed
- [ ] The set-versus-item test was applied to any multi-row or multi-bullet
      material, and its reading stated — a single item with many scope bullets
      was not read as many items
- [ ] If bulk creation was proposed, the item count, per-row type reading, and
      reasoning are in the transcript, and the user's creation-mode choice is
      explicit — never assumed from the input's shape alone
- [ ] If bulk creation was accepted, the acknowledgment was taken as its **own
      act**, separate from both the step-3 responsibility notice and the mode
      question, before any ingest or drafting — and stated all five points
      (count, one approval creates all, AI-drafted items may be wrong, team
      review required before work starts, creation not reversible)
- [ ] For a tabular or exported set, the parsed item count was confirmed
      against the user's stated expectation, and a mismatch halted rather than
      proceeding
- [ ] Batch-scope answers were resolved once and recorded: team_code, planning
      quarter, intended parent, and the due-date anchor (parent's date, a
      user-supplied sheet column, or an explicit batch elicitation — never a
      date derived from prose)
- [ ] If bulk was accepted, control passed to `bulk-child-creation` rather
      than proceeding into Band ② field elicitation for the set
- [ ] Stakeholder-register availability was checked and the grounding status
      (grounded / ungrounded) recorded for Stages 02–03
- [ ] The resolved provenance label was echoed at step 12's setup confirmation
- [ ] team_code was resolved via live query with explicit user confirmation
      (or a direct ask, if the query found no candidates) — never silently
      assumed from the query or carried forward from a prior session
- [ ] Planning quarter was elicited once, normalized to `<yyyy>-q<n>`, and
      recorded for Stage 06 (or the type's exemption was recorded, for
      `portfolio_epic`/`solution_epic`)
- [ ] User confirmed "proceed"
- [ ] Context-remaining marker was stated at stage exit, with the correct
      threshold advisory (or handoff, past 80%) attached if usage warranted it

## Review

- **Reviewer:** operator (or delegate)
- **Intensity:** heavy — this is the session's trust boundary; a missed
  guardrail propagates to every downstream stage.
- **Evidence:** setup confirmation echoed in the session and a one-line entry in
  the run's decision log.

## Data boundary

- **Handling role this stage works at:** `ceiling`
- **Sanctioned engines for this stage:** Rovo, Copilot
- No PII or above-ceiling data enters the session at this stage; if it appears,
  halt per the data-safety guardrail.
- Team-code inference queries the target Jira project/space live (read-only
  label search) via the engine's native Jira capabilities — the same access
  class Stage 06 already uses for parent-candidate queries; no write action
  occurs at this stage.
- Supporting-context research adds a read-only Confluence/Jira search surface
  in the same engine-native access class — search scope is user-confirmed
  before any query runs, results are capped at the run's ceiling, and
  every retrieved document passes the data-safety screen before entering the
  session; no write action occurs. The default proposed scope is
  recency-drawn (the requesting user's most recently created/touched spaces
  and projects, expanded to named people/teams), never a blanket sweep,
  though it stays fully user-confirmable like any other proposal. Where
  Copilot is the host engine and a live Microsoft Graph/OneDrive connector
  is confirmed present (per `START-HERE.md`'s capability probe), the same
  read-only/user-confirmed/ceiling-bound access class extends to
  OneDrive/SharePoint — this extension is strictly gated on that probe and
  never assumed. Space-key resolution (a space-title search) and the
  content-access probe (one page's full-body read per resolved space) are
  the same read-only access class as the rest of this surface — neither is
  a write action, and a probe failure is a research-confidence signal, not
  a run-blocking error.
- An enumerated item set (taxonomy row 10) is the highest-risk carrier this
  stage handles: a spreadsheet or export brings every column, including
  description and comment columns that routinely carry personal names,
  customer references, hostnames, and occasionally credentials. It is screened
  before any row is typed further, and content above the ceiling
  halts the run rather than being redacted and carried forward — redaction at
  batch volume is not reliably verifiable. Still no write action at this
  stage: bulk mode's writes happen at Stage 06.
- A handoff into this stage from an engine outside this boundary is invalid —
  stop and re-route.
