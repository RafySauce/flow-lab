# flow-lab — Agent Briefing

> Read this first, every session, before opening any other file. This is the routing table for the repository.

## What this is

flow-lab is a public method repository: an engine-agnostic implementation of Interpretable Context Methodology (ICM) packaged as two foundries — production lines for AI-assisted work — targeted at workplace toolchains (GitHub Copilot, Copilot agents, Atlassian Rovo).

It holds **method, templates, and sanitized exemplars only**. No employer content, no personal data, no credentials — ever. Instantiated flowspaces live in the operator's employer tenancy (an internal GitLab repository — the *source-repo*, the sole source of truth for an instance), not here.

## Start here: using vs. building

- **"Run this flow/skill for me" / "what can this repo do?"** → `START-HERE.md`, first, before anything else. It has the capability-probe contract (what to check for — Jira, Confluence, repo access — before running anything) and the response contract for "what can I run" questions. Read it before reciting `README.md` or opening a flow's `HUB.md` directly.
- **A session that opens with only a repo reference and nothing else** (a pasted link, a connected repo, no other stated ask) → treat this the same as "what can this repo do for me?" above: default to `START-HERE.md` first, not a neutral "explain this repo" survey. An unstated intent is not a build instruction — it defaults to use, per the rule above — and a general survey is what leads an agent into `README.md`'s methodology/foundry sections before ever reaching the "use it now" path. This default yields immediately to explicit build language, which still routes to rule 2 below.
- **"What can I use right now?"** → `icp-flows/CONTEXT.md` and `produced-skills/CONTEXT.md` — catalog tables of every promoted flow and skill, one line each on what it does and when to reach for it. Each is a complete, engine-neutral design: runnable directly in a chat session via `START-HERE.md` (adapting to whatever tools that session has), and capable of full, persistent, audited execution once instantiated into a private, employer-side source-repo (the GitLab instance that is the sole source of truth for an instance).
- **"I want to build a new flow or skill, or stand up my own instance of this methodology"** → keep reading below (directory map, then rule 2 — confirm before invoking a foundry).

## Directory map

| Path | What it is |
|---|---|
| `START-HERE.md` | Read first for any "run/use a flow or skill" or "what can this repo do" intent. Capability-probe contract + response contract for a chat session referencing this repo directly. |
| `README.md` | The full orientation: methodology, house practice, foundry model, governance. Read it once per session. |
| `methodology/icp-primer.md` | The methodology explainer with citations. The "why" behind every structure here. |
| `methodology/provenance-spec.md` | The canonical frontmatter schema. Every artifact produced in this system is stamped against it. When a template and this spec disagree, the spec wins. |
| `methodology/source-repo-protocol.md` | The source-repo protocol: GitLab as the sole source of truth, external-system integrations (Confluence/Jira/ServiceNow), engine handoffs, and published copies (the interim mode while engines cannot reach GitLab). |
| `methodology/engine-handoff-contract.md` | The commit packet: how a flow hands signed-off work to an engine that cannot read this method (e.g. Agent Builder → Rovo), with a verbatim executor brief. |
| `methodology/governance-and-audit.md` | The gates: data classification at intake, human-only verified promotion, decision logging, review evidence. |
| `methodology/classification-binding-template.md` | What the operator's own classification binding must answer. The repo names no classes; stages declare roles (`ceiling`, `publishable`) that the binding maps at run time. |
| `methodology/design-system-binding-template.md` | What the operator's own design-system binding sets: brand kit, fonts, colors, voice rules. The repo names no brand; it ships a neutral default. Decks style through `deck-stylizer`. |
| `flow-foundry/` | Builds flowspaces. `foundry-spec.md` is the method; `templates/` are the molds; `backlog-flow-starters/` is the WIP queue; finished builds stage in `review-flowspaces/` for the human gate, and a promoted flowspace's brief moves to `completed-flow-starters/` — promoted designs land in `icp-flows/`. |
| `skill-foundry/` | Builds skills. `foundry-spec.md` is the method; `templates/` include the engine-neutral skill spec; `backlog-skill-starters/` is the WIP queue; finished builds stage in `review-skills/` for the human gate — promoted skills land in `produced-skills/`, and their primer brief moves to `completed-skill-starters/` at the same time. |
| `icp-flows/` | DONE queue for flowspaces: designs that passed the three gates and were promoted `verified` by the operator. Human-placed only. An item here can sit at `to-review` after a later content change, pending the operator's re-gate; its own frontmatter is authoritative, not its folder. |
| `produced-skills/` | DONE queue for skills: specs that passed the five-point gate and were promoted `verified` by the operator. Human-placed only. An item here can sit at `to-review` after a later content change, pending the operator's re-gate; its own frontmatter is authoritative, not its folder. |

## Find it fast

| You need to… | Go to |
|---|---|
| See what flows/skills are available and what they do | `icp-flows/CONTEXT.md` and `produced-skills/CONTEXT.md` (capability tables) |
| Use a **completed** flowspace | `icp-flows/` |
| Use a **completed** skill | `produced-skills/` |
| Build or normalize a flowspace | `flow-foundry/foundry-spec.md` (confirm invocation first — rule 2) |
| Build or revise a skill | `skill-foundry/foundry-spec.md` (confirm invocation first — rule 2) |
| See a foundry's own build logic as a diagram | `flow-foundry/flow-foundry-architecture.md` · `skill-foundry/skill-foundry-architecture.md` |
| See flowspaces in progress | `flow-foundry/backlog-flow-starters/` |
| See skills in progress | `skill-foundry/backlog-skill-starters/` |
| Review a **finished** flowspace awaiting promotion | `flow-foundry/review-flowspaces/` |
| Review a **finished** skill awaiting promotion | `skill-foundry/review-skills/` |
| See a completed skill's intake record | `skill-foundry/completed-skill-starters/` |
| See a completed flowspace's intake record | `flow-foundry/completed-flow-starters/` |
| Stamp or check frontmatter | `methodology/provenance-spec.md` |
| Understand the source-repo model / published copies | `methodology/source-repo-protocol.md` |
| Hand finished work to another engine to commit (e.g. Rovo) | `methodology/engine-handoff-contract.md` + the flow's `reference/commit-packet.md` |
| Know which gate applies | `methodology/governance-and-audit.md` |
| Map a stage's data-handling role to real classes | The operator's classification binding (located from the agent's configuration); shape in `methodology/classification-binding-template.md` |
| Style a deck or timeline in the operator's brand | The operator's design-system binding (located from the agent's configuration); shape in `methodology/design-system-binding-template.md` |
| Understand why any of this exists | `methodology/icp-primer.md` |
| See why a past call was made | The relevant foundry's `decision-log/` (or the flowspace's own `decision-log/`) |

## How agents operate here

0. **`CONTEXT.md` is the folder's entry point.** Top-level and queue folders carry a `CONTEXT.md` — read it before operating in that folder. Leaf folders (`reference/`, `decision-log/`, `templates/`) need none: their parent's `CONTEXT.md`, `HUB.md`, or `SKILL.md` describes them. `README.md` exists only at the repo root, as the public landing page. (Inside a scaffolded flowspace, a stage's `CONTEXT.md` is additionally its six-field stage contract.)
0a. **Route "run/use it" intent to `START-HERE.md` first.** When a user's intent is to run a flow or skill, or asks what this repo can do for them — as opposed to building a new one — read `START-HERE.md` before anything else. It runs the capability probe and hands off into the chosen flow's `HUB.md`/skill's `SKILL.md` unchanged. This is the fork against rule 2 below: "run ai-refinement" needs no confirmation beyond the flow's own stage gates; "build a new flow like ai-refinement" does.
1. **Route through the foundry specs.** Building or normalizing a flowspace → `flow-foundry/foundry-spec.md`. Building or normalizing a skill → `skill-foundry/foundry-spec.md`. Don't re-derive method the spec already defines.
2. **Confirm before invoking a foundry.** Foundry work — triage, scaffold, author, adapt, revise — runs only on a confirmed operator instruction. Before starting, restate the starter, its triage classification, and the intended outputs, and get the operator's explicit go-ahead. A starter merely being mentioned, or sitting in a backlog, is not an instruction to build it.
3. **Triage before building.** Classify every starter: primer-brief (clean path), foreign material (vet first — provenance, license, security), or not-worthy (recommend dropping, plainly).
4. **Stamp everything.** Every artifact carries valid frontmatter per `methodology/provenance-spec.md`. New artifacts emit at `truth-level: draft` or `to-review`, never `verified`.
5. **The verified gate is human.** Never promote `truth-level: verified`, never move anything into `icp-flows/` or `produced-skills/`, never mark a review passed. Staging a finished, pre-checked build into the foundry's `review-*` queue (at `to-review`) is the foundry's last move; everything out of that queue — promotion, placement, return — is the operator's. Build, recommend, and present; the operator approves.
6. **Log non-obvious decisions.** Triage drops, security flags, structural choices — one short entry in the relevant foundry's decision log (see `methodology/governance-and-audit.md`).
7. **Propose structure, don't mint it.** New folders, new stages, new document types get proposed to the operator before creation.
8. **Keep this repo public-safe.** If content arriving in a session looks like employer material, personal data, or credentials, stop and flag it instead of committing it.
