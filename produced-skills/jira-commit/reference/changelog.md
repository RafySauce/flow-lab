---
id: jira-commit-changelog
title: "jira-commit — Earlier Changelog"
type: specification
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-30
updated: 2026-12-30
owner: operator
source: human+ai
data-class: public
related:
  - "[[jira-commit]]"
---

# jira-commit — Earlier Changelog

**Not a runtime contract.** Entries 1.0 to 1.13, moved out of `SKILL.md` on
2026-12-30 as written, so the live contract reads whole. Relative paths are
as they were in `SKILL.md`.

- **1.13** (2026-12-12) — One `scope` field replaces in/out scope (ai-refinement `scope_single_field`).
- **1.12** (2026-08-21) — `bug` gains two required custom fields, `app_code`
  and `root_cause` (work-item-schemas registry 1.7 → 1.8, operator
  instruction: every generated bug must state which application it affects
  and why the defect occurs). Method step 1's field-mapping list and Review
  criterion 1 updated so both fields are discovered and format-tested exactly
  like every other bug custom field — no `description`-fallback shortcut, no
  silent drop. `truth-level` stays `to-review` — content change, gate re-run
  still owed. Both adapters regenerated. See
  `../../icp-flows/ai-refinement/decision-log/2026-08-21-bug-root-cause-and-app-code-fields.md`.
- **1.11** (2026-08-05) — Four commit-boundary hardening additions, all
  citing the new `commit_boundary_hardening` house amendment
  (the retired hybrid clipping, removed 2026-12-12), drawn
  from a Rovo session retrospective: new Method step 0, API preflight —
  read write-API stubs before the first call of the session, since parameter
  naming for the same Jira REST operation varies by platform; Method step 1
  gains field-capability testing (ADF → plain text →
  description-with-gap-named, tested per custom field) in place of the
  implicit "map or halt" framing, replacing the practice of defaulting
  straight to the description fallback on ambiguous field metadata; Method
  step 2 gains hierarchy-level validation against the target project's
  live-queried configuration before any parent-link write, halting with
  structurally valid alternatives on a mismatch instead of reaching the API
  as a failed call; and new Method step 4a, a post-commit field audit that
  re-fetches every created item (single or batch) and reports any
  schema-required field, label, or date that didn't actually land. Flow
  Diagram gains nodes for the preflight step, the hierarchy-validation
  branch, and the audit step. Four new Review criteria (12–15) added,
  appended rather than inserted, to keep prior changelog entries' criterion
  citations stable. `truth-level` stays `to-review` — content change, gate
  re-run still owed. Both adapters regenerated. See
  `../../icp-flows/ai-refinement/decision-log/2026-08-05-rovo-session-friction-fixes.md`.
- **1.10** (2026-07-31) — Bulk creation support. The "not a bulk-import or
  migration tool" boundary is **split rather than dropped**: importing,
  migrating, or editing issues that *already exist* stays refused at any
  volume, while the per-item commits of a *newly drafted* set that passed
  Stage 05 per-item validation and one batch approval are now delegated to
  this skill by `bulk-child-creation`. The test is whether the items exist
  yet. New Method step 7 defines batch execution: one batch preview with the
  caution restated at the concrete final count and the fallout list shown;
  the parent confirmed once for the batch and validated against the created
  set at the end of the pass (a narrowing of `parent_mapping_confirmation`
  that applies in this mode only, and holds because parent links are editable
  after creation); sequential creation with a running result table, halting on
  first failure with a resume-or-abort offer and no rollback; one transition
  offer for the batch; and a Markdown handoff document as the no-write-path
  terminal output in place of the single-item preview-only path. Triggering
  intent gains a "also fires on" clause and a sharpened near-miss. Review
  criteria 10 and 11 added. `truth-level` stays `to-review` — content change,
  gate re-run still owed. Both adapters regenerated (also required
  independently: `HUB.md` 1.17 → 1.18 changes the provenance label value to
  `refine-ai-flow-v1.18`, per the maintenance coupling flagged in 1.9). See
  `../../icp-flows/ai-refinement/decision-log/2026-07-31-bulk-creation-mode.md`.

- **1.9** (2026-07-28) — The `mandatory_labels` provenance label renamed:
  Method step 2's labeling now applies `refine-ai-flow-v<version>` (the
  `ai-refinement` flowspace's own `artifact-version`, stated by Stage 01 at
  session start — no query, no per-run resolution) in place of the static
  `refine-ai-built`, replacing it outright. Method step 3's dry-run preview
  now surfaces the label's purpose alongside its value — a pending-review
  flag the team removes once their review is complete — not just the value.
  Review criterion 4 updated to match. `truth-level` stays `to-review`,
  content change, gate re-run still owed. Both adapters regenerated. **New
  maintenance coupling, flagged here rather than left implicit:** because the
  label now carries the *flowspace's* version rather than a fixed string, a
  future `HUB.md`-only version bump (one that doesn't touch this skill's own
  spec) still requires regenerating this skill's adapters for the label to
  stay accurate — previously adapters only needed regeneration when this
  skill's own spec changed. See
  `../../icp-flows/ai-refinement/decision-log/2026-07-28-provenance-label-versioning.md`.
- **1.8** (2026-07-27) — Method step 4 gains an explicit third branch for
  running in a chat session referencing this repo directly, per
  `START-HERE.md`: if no Jira write path (native engine action or sanctioned
  connector) is available at all, the run terminates at the step 3 dry-run
  preview as its labeled, valid terminal output — no ticket created, reason
  stated plainly — instead of stalling or assuming a write will succeed.
  Review criterion 7 updated to accept this as a valid outcome alongside a
  fetched-back committed issue. `truth-level` moves from `verified` to
  `to-review` pending a gate re-run — a content change to a previously-gated
  skill, logged rather than assumed clean.
- **1.7** (2026-07-15) — Method step 2's labeling now applies the flowspace's
  `mandatory_labels` house amendment: `refine-ai-built` on every item, and
  the session's `<team_code>-<yyyy>-q<n>` planning label (from Stage 01) on
  `feature`/`story`/`task`/`spike`/`bug`, carrying forward any explicit
  Stage 05 label bypass rather than fabricating a value. Method step 3's
  dry-run preview surfaces the resolved planning label and a per-item
  quarter override for gated types. Review criterion 4 updated to match.
  `truth-level` stays `to-review` — content change, gate re-run still owed.
  Both adapters regenerated. See
  `../../icp-flows/ai-refinement/decision-log/2026-07-15-provenance-and-planning-labels.md`.
- **1.6** (2026-07-07) — Operator feedback simplified `bug`'s field mapping:
  Method step 1 and Review criterion 1 no longer enumerate
  steps_to_reproduce/expected_result/actual_result/severity/environment as
  custom fields to discover — `bug` maps `description` directly, same as
  every other type's standard-field mapping, since 1.5's four bug-specific
  custom fields were folded into that one standard field per the
  work-item-schemas registry's 1.3 revision. No change to Method step 2
  (parent-mapping exception list, already `portfolio_epic` only as of 1.5).
  Both adapters regenerated. See
  `../../icp-flows/ai-refinement/decision-log/2026-07-07-bug-field-simplification-and-portfolio-epic-confirmation.md`.
- **1.5** (2026-07-07) — Type-coverage extension: `portfolio_epic` moves from
  "excluded, no parent within scope" to "top of the refinable set, still no
  parent within scope" in Method step 2's linkage exception list (`solution_epic`
  now resolves a parent — portfolio epics — like every other non-top type);
  Method step 1's custom-field enumeration gains the `bug` fields
  (steps_to_reproduce, expected_result, actual_result, severity, environment);
  Review criteria 1 and 3 updated to match. `truth-level` moves from `verified`
  to `to-review` pending a gate re-run — this is a content change without a
  simulated pre-gate pass, logged honestly rather than assumed clean. Both
  adapters regenerated. See
  `../../icp-flows/ai-refinement/decision-log/2026-07-07-portfolio-epic-and-bug-type-extension.md`.
- **1.4** (2026-07-03) — Method steps 3 (dry-run preview) and 5 (post-commit
  transition offer) tie presentation phrasing explicitly to the persona's
  `communication_style` (precise, analytical, structured, direct), citing the
  house amendment in `ai-refinement-hybrid.md`. New review criterion
  (communication_style compliance on both steps). No behavior change to
  parent-mapping or format translation — mode (fast-track/full-interactive)
  has no bearing on this skill, since parent mapping is already always
  interactive by design. Both adapters regenerated. Content change: pre-gate
  evidence re-run required — see
  `../../skill-foundry/decision-log/2026-07-03-communication-style-and-fast-track-skill-revision-pass.md`.
- **1.3** (2026-07-03) — Operator-observed defect fixes from the first
  on-engine run (Stage 06 feedback):
  - **Format-translation gate** added to Method step 1 (and reflected in
    step 3's dry-run rendering): the payload's Markdown structure is now
    translated into the target platform's native markup (ADF for Jira Cloud)
    at the commit boundary instead of passed through verbatim — 1.2's
    field-mapping step never translated formatting, only content.
  - **Parent mapping made an explicit, confirmed default** in Method step 2
    for every committed type except `portfolio_epic`/`solution_epic`:
    candidate parents are queried and presented, and the user confirms,
    skips, or requests a new parent be created — 1.2 validated an
    already-assigned parent existed but never prompted the user to choose
    one, so a Stage 01 epic link could reach commit unconfirmed.
  - **Post-commit transition offer** added as new Method step 5 (session loop
    renumbered to step 6): after a successful commit, the user is asked
    whether to move the item to In Progress — 1.2 went straight from commit
    confirmation to the loop/close decision with no transition offered.
  Both adapters regenerated; Flow Diagram and review criteria updated to
  match. See `decision-log/2026-07-03-stage06-feedback-revision-pass.md`.
- **1.2** (2026-07-03) — Field mapping grounded in the work-item-schemas
  registry: the required-field set is read per selected type (adding the spike
  fields `question_to_answer` and `timebox` the 1.1 list omitted), with
  per-instance ID discovery retained as the mechanism, seeded by registry
  names. Commit path made engine-native-first: Rovo's built-in Jira actions
  are the primary path, sanctioned connector the fallback (operator
  instruction, 2026-07-03 — supersedes the "after ratification" deferral in
  the flowspace's work-item-schema-extension log; the schemas themselves
  remain `to-review`). Both adapters regenerated. Content change: pre-gate
  evidence re-run required — see
  `decision-log/2026-07-03-ai-refinement-skill-revision-pass.md`.
- **1.1** (2026-07-03) — Flow Diagram brought to one-for-one with the Method
  prose: the session-loop decision (Method step 5) added as its own node instead
  of being folded into the terminal output (pre-gate spec-review finding; no
  behavior change). Adapters re-stamped — content unchanged by a diagram-only
  revision.
- **1.0** (2026-07-03) — Initial build from `sp-jira-commit`.
