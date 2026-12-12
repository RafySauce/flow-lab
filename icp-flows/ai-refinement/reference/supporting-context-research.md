---
id: supporting-context-research
title: "Supporting-Context Research — Stage 01 Step 8"
type: specification
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-12
updated: 2026-12-12
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.1"
data-class: public
related:
  - "[[ai-refinement]]"
  - "[[ai-refinement-stage-01]]"
  - "[[ai-refinement-hybrid]]"
---

# Supporting-Context Research — Stage 01 Step 8

This is the full text of Stage 01 step 8, moved out of
`01-intake-and-guardrails/CONTEXT.md` on 2026-12-12 so that each file stays
under SharePoint's retrieval size limit. The text is unchanged. Stage 01
runs this step between type selection (step 7) and planning-label resolution
(step 9). References to "step 4" mean Stage 01's data-safety screen.

8. **Supporting-context research** — the pipeline's active look for grounding
   documents (`supporting_context_research` house amendment,
   `../reference/ai-refinement-hybrid.md`):
   - **Context prompt** — ask the user for material they already hold:
     Confluence documents or links, exported Miro content, PDF files, email
     content, meeting notes. Each supplied item is typed against the HUB
     taxonomy and screened per step 4 before it enters the session.
   - **Work-focus inference** — classify the work's focus from the user's
     initial prompt and supplied material, stating the rationale, and select
     the document-target profile: **engineering/enhancement** → architecture,
     data, and topology documentation — SAD (systems architecture diagram)
     first, then HLD/LLD, ADRs, data models, network/topology diagrams;
     **operations** (OS upgrades, hardware refreshes, maintenance) →
     runbooks, MOPs/SOPs, upgrade/refresh guides, and especially prior
     completed processes of the same type in the same areas (closed Jira
     items, closure notes, past change records); **mixed/unclear** → propose
     both sets and let the user trim.
   - **Propose research scope** — name the Confluence spaces, Jira projects,
     search terms, and document types to be searched (read-only, via the
     engine's native Confluence/Jira capabilities — the same access class as
     the team_code query below and Stage 06's parent-candidate query).
     **Space-key resolution first:** where the operator names a Confluence
     space by team or project name rather than its space key, resolve the
     key before any content query runs — search spaces by title match, and
     if more than one space matches, present the options for the operator to
     pick. Cache the resolved key for every subsequent query this session;
     never assume a name matches its key outright. This is the flowspace's
     `content_access_verification` house amendment
     (`../reference/ai-refinement-hybrid.md`). The proposed spaces and
     projects default to recency, never a blanket sweep:
     start from the top 3 most recently created and most recently touched
     Confluence spaces and Jira projects for the requesting user, determined
     via the engine's native lookup. Where a person or team is named — by
     the user directly, or surfaced from supplied material such as a
     transcript or meeting summary — also propose spaces/projects associated
     with that person or team, expanding the top-3 default rather than
     replacing it. Search terms combine two sources in one proposal: the
     agent's work-focus-inferred terms, and any terms the user supplies
     directly — offer technology stack names, app/system codes, team names,
     and team member names as explicit examples of what the user can
     provide. A user-supplied term is additive by default; if the user
     states it replaces an agent-proposed term, name that replacement
     explicitly rather than dropping the term silently. Bound documents to a
     default 6-month window (creation or last-updated date) unless the user
     states a different window, which overrides the default; name the
     confirmed window in the proposal. The user confirms, trims, or
     redirects the whole scope — spaces/projects,
     terms, document types, and time window — before any search runs. **No
     live Confluence/Jira query path available** (running in a chat session
     with no native connector or sanctioned integration, per
     `START-HERE.md`'s capability probe): skip the hunt-and-present step below
     and rely on the context prompt above instead — ask the user to paste any
     additional material they hold rather than proposing a search that can't
     run; record the missing search as a gap, same as a document not found.
   - **OneDrive/SharePoint surface (Copilot-conditioned)** — where the
     session's host engine is Copilot and a live Microsoft Graph/OneDrive
     connector is present (per `START-HERE.md`'s capability probe), fold an
     OneDrive/SharePoint proposal — the same top-3 recency default and
     6-month window — into the one scope confirmation above; it is never a
     separate approval step. **Engine is not Copilot, or no live Graph/
     OneDrive connector is present:** skip this surface entirely — do not
     propose it — and record the skipped surface as a gap, same as a
     document not found.
   - **Hunt and present** — run the confirmed searches (Confluence, Jira, and
     OneDrive/SharePoint when in scope); present findings as a
     candidate list (title, location, why it looks relevant); the user
     selects what enters the session. Every selected document passes the
     step 4 data-safety screen and gets a taxonomy type tag. Where a parent
     Confluence page or OneDrive folder enters the session — whether
     user-supplied at the context prompt or surfaced by the hunt — give its
     immediate children a quick relevance pass and fold relevant ones into
     the same candidate list, one level deep by default; treat a deeper
     crawl as an explicit widening, not automatic. If the user
     asks to widen the hunt (more Confluence spaces, more Jira projects,
     more OneDrive folders, a deeper child-page/child-folder crawl),
     repeat with the widened scope — every widening explicitly
     user-confirmed, never silently expanded.
   - **Content-access probe** — before broad content queries run against a
     resolved Confluence space, attempt to read one known page's full body
     in that space (`content_access_verification`,
     `../reference/ai-refinement-hybrid.md`). Metadata-level search (CQL,
     title match) and full-body read access are different permission gates
     — a title/excerpt hit is not evidence the body is readable. Tag every
     document entering the session — user-supplied or search-selected —
     with `research_confidence`: `verified` (full body read), `excerpt-only`
     (only a CQL/metadata-level excerpt or title was accessible), or
     `inaccessible` (found but unreadable, or the space's probe failed
     outright). Anything short of `verified` is stated to the operator
     plainly, with three options: proceed with excerpt-level research
     (confidence gaps flagged as research progresses), paste the key content
     inline, or pause for access remediation and retry. The operator's
     choice, never assumed.
   - **Record** — note what was sought, found, selected, and *not found*,
     along with the surfaces actually searched, the confirmed time window,
     any child-page/child-folder sweep results, and each selected
     document's `research_confidence` tag. A
     missing expected document (e.g., no SAD for an engineering-focused item)
     is a recorded gap for Stages 02–03 to work around, never a blocker and
     never silently substituted with invented content.
