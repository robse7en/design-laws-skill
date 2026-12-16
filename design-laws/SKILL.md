---
name: design-laws
description: >
  Design advisor, reviewer and ship gate for user interfaces. Applies the Laws of UX, Nielsen's
  heuristics, Norman's interaction principles, Gestalt perception, WCAG 2.2 accessibility and a
  no-dark-patterns rule to real UI code, always answering with file:line evidence and code changes.
  Use while building any screen, component, flow, form, navigation, dashboard, onboarding,
  checkout or empty/error state; when asked to "review the design", "audit the UX", "rate this UI",
  "how usable is this"; when asked "ready to ship?", "can I merge?", "pre-release check"; or when
  the user mentions "design laws", "laws of UX", "UX principles", "accessibility" or "dark patterns".
  Skip for backend, API, database or other non-visual work.
---

# Design Laws

One skill, three modes. Pick the mode, then load **only** that mode's file and the knowledge
files it asks for.

## Pick a mode

| The user is… | Mode | Load |
|---|---|---|
| building or changing UI, asking how to make something better | **Build** | `modes/build.md` |
| asking for an assessment, audit, rating or critique of finished UI | **Review** | `modes/review.md` |
| asking whether a change is ready to merge, release or ship | **Ship** | `modes/ship.md` |

Explicit invocations: `/design-laws` (or `/design-laws build`), `/design-laws review [target]`,
`/design-laws ship [target]`.

If the intent is unclear, default to **Build** for work in progress and **Review** when the user
points at existing, finished code. Mention the other modes in one line at the end.

## Always true, in every mode

1. **Evidence and code.** Every point cites `file:line` and comes with a concrete change.
2. **Access and integrity first.** Accessibility failures and deceptive patterns outrank all
   other findings.
3. **Truthful persuasion only.** Never suggest invented urgency, scarcity, reviews or activity,
   pre-ticked opt-ins, shaming decline copy, or cancellation friction.
4. **Numbers are guides.** The task and the platform decide; recommend user testing for
   judgement calls.
5. **Use what exists.** Prefer the project's components, tokens and platform conventions.

## Knowledge (load on demand)

| File | Contents |
|---|---|
| `knowledge/laws.md` | The 30 Laws of UX, grouped by what the user is doing |
| `knowledge/surfaces.md` | Questions to ask per surface type (form, table, checkout, …) |
| `knowledge/heuristics.md` | Nielsen, Norman, Gestalt, response times, Steering Law, reading, forms, data viz |
| `knowledge/accessibility.md` | WCAG 2.2 AA essentials and a manual test routine |
| `knowledge/ethics.md` | Deceptive patterns and honest alternatives |
| `knowledge/snippets.md` | Copy-ready code for common fixes |
