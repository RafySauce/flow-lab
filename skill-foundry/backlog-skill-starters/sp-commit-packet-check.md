---
id: sp-commit-packet-check
title: "Skill Primer Brief — Commit Packet Check"
type: skill-primer-brief
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-30
updated: 2026-12-30
owner: operator
source: human+ai
data-class: public
related:
  - "[[commit-packet-check]]"
  - "[[engine-handoff-contract]]"
  - "[[db-copilot-engine-runtime-design]]"
---

# Skill Primer Brief — Commit Packet Check

> Filed from the Copilot runtime design brief
> (`flow-foundry/backlog-flow-starters/db-copilot-engine-runtime-design.md`),
> topic T5. **Built 2026-12-30** as `review-skills/commit-packet-check/`
> (to-review). This brief stays here as the intake record until promotion.

## Purpose

Catch a missing or malformed line in a commit packet before a person
carries it to an engine that can't see the flow. Replaces reading the
packet by eye.

## Triggering intent

Fires before any flow shows a packet as final. Does not fire to review item
content, build the packet, or audit what the executor created.

## Method sketch

- Read the shared contract and the flow's own packet file; never check from
  memory.
- Nine mechanical checks: brief, header, labels, size, item shape, fields,
  decisions, return slip, leftovers.
- Fix only what is already on record. Halt on anything else.
- Failure mode to guard against: filling a gap with a plausible value.

## Inputs and data boundary

The packet, the two contract files, the named schema or registry, and the
carry card. Handling role `ceiling`. Runs on the engine that produced the
packet, today Copilot.

## Demand source

The October to December 2026 usage review: one packet dropped its mandatory
provenance label. Shared by `ai-refinement` Stage 05, `documentarian`
Stage 05 and `comms-builder` Stage 8.

## Definition of done

A planted missing label is caught and fixed from the header; a planted
empty field halts with no value suggested; packets from two flows are
checked by the same text.
