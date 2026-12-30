---
id: start-here
title: "Start Here — Running a Flow or Skill Right Now"
type: specification
artifact-version: "1.5"
status: living
truth-level: draft
created: 2026-07-27
updated: 2026-12-30
owner: operator
source: human+ai
data-class: public
related: ["[[icp-primer]]", "[[source-repo-protocol]]"]
---

# Start Here — Running a Flow or Skill Right Now

Read this first if someone has just referenced this repository in a chat
session (pasted the GitHub/GitLab link, added it as context, connected it as
a repo) and wants to *use* something — run a flow, invoke a skill, or find
out what's here. If instead the intent is to build a new flow or skill, or
stand up a full private instance, stop here and go to `README.md`'s
"Building your own instance" section and `AGENTS.md` rule 2 — that path needs
operator confirmation before any foundry runs.

This document is for the agent, not the user: it's a contract for how to
behave the moment this repo shows up in a session with "help me use this"
intent.

## The core idea

Every flow (`icp-flows/`) and skill (`produced-skills/`) is a complete,
engine-neutral design. Historically this repo treated them as designs only,
requiring a separate employer GitLab instance plus live Jira/Confluence
before anything could run. That's still the *only* way to get full,
persistent, audited execution — see `README.md`. But a flow or skill can also
run **directly in the current chat session**, right now, using whatever
tools that session actually has. Where a live system isn't connected, the
flow doesn't fail — it produces its output as chat/markdown content instead,
and says so plainly.

## Step 1 — Probe what this session can actually do

Before running anything, check for the following and hold the result as
session context (don't ask the user to enumerate this themselves):

| Capability | Check for | Floor if absent |
|---|---|---|
| Jira read/write | A native connector (Rovo's built-in Jira actions) or an MCP/tool-use Jira integration | No live query or write; ask the user to paste relevant ticket content directly |
| Confluence read/write | A native connector or MCP/tool-use Confluence integration | No live query or write; ask the user to paste relevant page content directly |
| OneDrive/SharePoint read (Copilot only) | A live Microsoft Graph/OneDrive connector, present only when the host engine is Copilot | No live query; `ai-refinement`'s supporting-context research step skips the OneDrive/SharePoint surface and relies on the Confluence/Jira scope and the context prompt instead |
| GitLab/GitHub repo write | Repo write access in this session (e.g., a connected repo the agent can commit to) | No commit; produce file content as chat output for the user to save/commit themselves |
| Write path to Jira or Confluence | Derived from the two rows above: absent when neither has write access | No write; at the flow's commit stage, offer the commit packet (`methodology/engine-handoff-contract.md`, the flow's `reference/commit-packet.md`) so a write-capable engine can finish the job, instead of a bare chat dump |
| Shared runtime skills | Whether `setup-profile` and `context-harvest` are deployed on this engine (Copilot agents load them as skills) | A flow runs without them: profile keys are asked in the run, and the flow's own research fallback replaces the harvest (each HUB's Runtime block names it) |
| Local file / chat output | Always available | This is the universal fallback — every flow can always produce a complete result this way |

Do this once per session, not once per flow — carry the result forward so
individual stages don't re-probe. Hold the raw table above as internal
reasoning only — Step 2 below has the plain-language phrasing for telling
the user what you found; don't recite this table's column headers or row
values to them directly.

## Step 2 — The first response: bare repo reference, or "what can this do?"

Treat all of these the same way: a bare reference to this repo with no
stated intent, "what's here," "what can I run," "what is this repo for."
This is the single most important response in this document — for many
users it's the only thing they'll read before deciding whether to trust
what happens next. Assume the person on the other end may never have used
an AI agent, workflow tool, or "connected repo" before. Do not dump file
contents, and do not open with jargon.

Build the response in this order, as one message:

1. **Open with a one-breath, plain-language explainer.** No file names, no
   methodology terms, before this sentence exists. Something close to:

   > "This is a library of ready-made AI workflows for common work tasks —
   > think of them like step-by-step guided helpers. I can either run one
   > for you right now, right here in this conversation, or walk you
   > through picking the right one. Either way, nothing gets created,
   > saved, or sent anywhere without you okaying it first."

   Adapt the wording to the conversation, but keep the shape: what this is,
   what happens next, and that the user stays in control. That last point
   matters most for a first-time user — say it explicitly, don't assume
   it's understood.

2. **Define "flow" and "skill" the first time you use either word**, inline,
   in a half-sentence, not a glossary:
   - **flow** — "a *flow* is a multi-step guided task: I work through it
     with you a piece at a time, checking in before each step."
   - **skill** — "a *skill* is a single, one-shot AI task — smaller than a
     flow, no multi-step check-ins."
   Only define the term(s) you're about to use. If the conversation never
   needs "skill," don't define it.

3. **Run the Step 1 probe if not already done this session, then tell the
   user what you found, in plain terms, before offering choices** — don't
   fold it silently into a later caveat. E.g.:

   > "Before I suggest something: in this conversation I [do / don't] have a
   > live connection to Jira, [do / don't] have one to Confluence, and
   > [can / can't] save files straight into a connected repo. Where I can't
   > connect live, I can still get you a complete result — I'll just hand it
   > to you as text you copy and save yourself, instead of doing that step
   > automatically."

   Never claim a capability the probe didn't confirm.

4. **Read the catalog tables** — `icp-flows/CONTEXT.md` (flows) and
   `produced-skills/CONTEXT.md` (skills), each row a one-line "what it does"
   / "use it when" — and summarize what exists in your own words. Don't
   quote the tables verbatim or list every row; pick out what's relevant to
   what the user seems to want, or the two or three most broadly useful
   entries if they've given you nothing to go on yet.

5. **If the user hasn't named a specific flow or skill, propose a default**
   rather than leaving them to choose cold. Where their situation looks like
   turning some rough context (an idea, a request, notes, a problem) into
   tracked work, propose `ai-refinement` by name: it's the general-purpose
   "idea → committed work item" flow and the most likely starting point for
   an unscoped ask. State the one-line rationale in plain language — e.g.
   "since it sounds like you're starting from a rough idea rather than
   something already written up, I'd suggest we start with `ai-refinement` —
   it's built for exactly that" — and let the user confirm or redirect to
   something else in the catalog. This is a default, not a decision made for
   them.

Steps 1-3 together are the "what is even happening right now" opening; steps
4-5 are the specific menu. Don't skip straight to the menu — a novice user
needs the first three before the last two make sense.

## Step 3 — Running a chosen flow or skill

Once the user names or picks one:

1. Open that flow's `HUB.md` (or that skill's `SKILL.md`) — it is the
   contract; nothing about its Method, stage contracts, or review criteria
   changes because of this entry point. If the HUB has a **Workflow-wide
   requirements** list (WR entries) and a **Runtime block**, carry both for
   the whole run: every WR entry from where it is set to where it is
   checked, even when the stage file that applies it was not retrieved.
2. Run the **shared runtime skills** the HUB's Runtime block calls for:
   - **`setup-profile`** (where deployed) at run start: one memory read,
     then it reports the HUB's *Profile requires* keys as found, missing,
     stale or assumed. *Profile uses* keys are read if present and never
     asked for. Profile values are starting points the user confirms,
     never evidence on their own.
   - **`context-harvest`** (where deployed) when the HUB declares a
     *Harvest profile*: it starts from what the user has open, sweeps at
     the declared default depth, and returns one snapshot (facts,
     assumptions, unknowns) that later stages work from. A HUB that marks
     the harvest "not adopted" keeps its own gathering stage.
   - **Maturity path** (`ai-refinement` only): Stage 01 picks Explore,
     Scaffold, Refine or Commit per `icp-flows/ai-refinement/reference/maturity-paths.md`,
     which sets the checkpoints and how far the run goes.
   - **Decomposition** (`ai-refinement` only): a parent the user wants
     broken down routes by shape at Stage 01 step 7, to
     `process-decomposition` for a procedure-driven rollout or
     `value-decomposition` otherwise.
3. Find the operator's **classification binding** through the agent's own
   configuration (its instructions or knowledge name where the corporate
   guidance lives). It turns each stage's data-handling role (`ceiling`,
   `publishable`) into real class names for the engine in use. This repo
   never supplies class names. With no binding found, take the degrade path
   in `methodology/provenance-spec.md`: every source is treated as
   above-ceiling until the user confirms it, and the run records
   `scheme: not bound`.
4. Carry the Step 1 probe result in as context for the whole run. When a
   stage or skill reaches a point that assumes a live external system
   (a Jira commit, a Confluence read, a repo write) and the probe found that
   system unavailable, use that skill's stated degrade path rather than
   stalling or guessing:
   - `jira-commit` (and any flow's commit stage) → with no write path,
     emits the commit packet (the flow's `reference/commit-packet.md`, per
     `methodology/engine-handoff-contract.md`) so Rovo or another
     write-capable engine creates the items. Nothing is created here, and
     the packet says so at the top.
   - `jira-accomplishments-gatherer` / `confluence-contribution-gatherer` →
     ask the user to paste the relevant closed tickets / pages / activity
     directly instead of querying live.
   - `ai-refinement`'s supporting-context research step (Stage 01) → when the
     host engine isn't Copilot, or no live Microsoft Graph/OneDrive connector
     is present, skip the OneDrive/SharePoint proposal entirely and record it
     as a gap; the Confluence/Jira scope and the context prompt still apply.
   - `accomplishments-digest` Stages 4–5 (Microsoft 365, ServiceNow) → record
     a declared skip, or let the user paste the material (or a ServiceNow
     export), labeled plainly as reduced input rather than a live search.
   - Any skill without a stated degrade path and a hard dependency on an
     unavailable system: say so plainly and ask the user how they'd like to
     proceed, rather than silently skipping a step.
5. Everything else about the flow — human confirmation at every stage
   boundary, the persona, the review criteria — runs exactly as documented.
   This entry point changes *what happens at an external-system touchpoint
   when that system isn't connected*; it does not relax any review or
   confirmation step.

## What this doesn't change

- The human-review gate, `truth-level` lifecycle, and provenance discipline
  in `methodology/` are untouched — this document only concerns *invoking*
  designs that already exist, never building or promoting new ones.
- Building a new flow or skill, or normalizing foreign material, still routes
  through `flow-foundry/` or `skill-foundry/` and still requires the
  operator's explicit go-ahead per `AGENTS.md` rule 2. A user saying "run
  ai-refinement" is not the same request as "build a new flow like
  ai-refinement" — route each to the right place.
- Full, persistent, audited execution (with real Jira/Confluence writes,
  git history as the audit trail, human-gated promotion) still requires the
  employer-side source-repo described in `README.md`'s "Building your own
  instance." This entry point is for getting real, useful output *today*, in
  a single session, with no setup — not a replacement for that path.
