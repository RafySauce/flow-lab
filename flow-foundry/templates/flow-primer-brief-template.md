---
id: fp-<slug>
title: "Flow Primer Brief — <Workflow Name>"
type: flow-primer-brief
artifact-version: "1.0"
status: living
truth-level: to-review
created: YYYY-MM-DD
updated: YYYY-MM-DD
owner: <accountable human>
source: <human | human+ai>
data-class: public   # this repo; in your tenancy, a class name from your scheme
related: []
---

# Flow Primer Brief — <Workflow Name>

> Intake path 1 for the flow-foundry: crystallized intent, written down *before* scaffolding starts. If you can't fill the sections below, the exploration isn't done — finish thinking before building. File the completed brief in `flow-foundry/backlog-flow-starters/` as `fp-<slug>.md`.

## Purpose

One or two sentences: what problem this workflow solves, for whom, and how often it recurs. (A workflow that won't recur doesn't earn a flowspace.)

## Trigger and cadence

What kicks off a run (an event, a date, a request) and how often runs happen.

## Stage sketch

Best current guess at the stages, in order, one line each — name + what happens there. Mark stages you're unsure about with `(?)`. Estimate review intensity per the U-curve: first and last stages heavy by default.

| # | Stage | What happens | Review intensity (est.) |
|---|---|---|---|
| 1 | | | heavy |
| 2 | | | light |
| … | | | |
| n | | | heavy |

## Data profile

How sensitive each stage's sources are, in data-handling roles (`publishable`, `ceiling`, `above-ceiling`; see `methodology/provenance-spec.md`), and any stage-specific boundaries you already know (e.g., "stage 2 reads raw mail: strictest screen, Copilot only"). Name roles, not your scheme's class names; the classification binding maps them at run time.

## Layer-3 inventory

Capabilities the stages will lean on: existing skills to reference, logic that's one-off, and suspected gaps (candidate skill-primer-briefs).

## Source-repo

Which internal GitLab repo/path the instance will live in (the source-repo — the sole source of truth), and which external systems (Confluence, Jira, ServiceNow, …) the flow will read from or write to.

## Open questions

Anything unresolved that the foundry must surface (not silently decide) during setup.
