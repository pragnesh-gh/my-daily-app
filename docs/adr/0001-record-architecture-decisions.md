# 1. Record architecture decisions

Date: 2026-05-17

## Status

Accepted

## Context

This is a prototype that may evolve. Decisions made early (stack, storage,
data model) need to be discoverable later, especially since the project will
be continued across different devices and sessions.

## Decision

We will record architecturally significant decisions as ADRs in this
directory (`docs/adr/`). One Markdown file per decision, numbered
sequentially, using this template (Status / Context / Decision / Consequences).

## Consequences

- A new contributor — or a fresh Claude Code session — can read `docs/adr/`
  to understand why the project is the way it is.
- Each significant change of direction adds a new ADR rather than editing
  history.
- Next ADR (`0002`) should record the chosen tech stack.
