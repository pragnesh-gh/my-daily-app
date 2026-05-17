# Context — My Daily App

Ubiquitous language for the project. Use these exact terms in code, commits,
and conversation so nobody uses 20 words where 1 will do.

## Vision

One app to run your day: tasks, habits, and schedule in a single surface.
"Super app" = it grows beyond a flat to-do list over time.

## Domain terms

> These are starting definitions for a prototype. Sharpen or replace them
> before the data model is locked in.

- **Task** — a single actionable item. Has a title, optional due date, and a
  done/not-done state.
- **Day** — the unit the app is organised around. The user works one Day at
  a time.
- **Today view** — the default screen: the current Day's Tasks.
- **Habit** — a Task that recurs on a schedule and is tracked as a streak
  (planned, not in the prototype yet).
- **Backlog** — Tasks with no Day assigned yet.
- **Streak** — count of consecutive Days a Habit was completed.

## Out of scope (for now)

- Accounts, sync, multi-device — prototype is local-only until proven.
- Notifications.
- Sharing / collaboration.

## Open questions

- Is this web, mobile, or terminal? (Stack decision — see `docs/adr/`.)
- Local-only storage, or a backend?
- Is "Habit" part of v1 or a later phase?
