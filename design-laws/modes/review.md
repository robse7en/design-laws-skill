# Mode: Review

A structured assessment of a finished screen, component or flow. Knowledge files live in
`../knowledge/` (`laws.md`, `heuristics.md`, `accessibility.md`, `ethics.md`, `surfaces.md`,
`snippets.md`).

## 1. Scope

- Identify the target files and everything they render (child components, styles, tokens).
  If the user didn't name a target, ask once.
- Note the context: users, main task, platform (see Build mode, step 1 — `build.md`).
- If a running build or URL is available, look at it too — some issues (real contrast over
  images, layout at narrow widths, focus visibility) can only be confirmed rendered.
  Mark anything you couldn't confirm as **unverified**.

## 2. Collect findings

Walk the surface with `surfaces.md`, then check `accessibility.md` and — for money, consent,
sign-up or cancellation — `ethics.md`. Record each problem as a finding:

| Field | Content |
|---|---|
| ID | F1, F2, … |
| Severity | P0–P3 (below) |
| Dimension | one of the seven below |
| Principle | law / heuristic / WCAG SC it breaks |
| Evidence | `file:line` and what's there |
| Impact | who is affected and how |
| Fix | code change |

### Severity

- **P0 — Blocker.** Some users cannot complete the task, or users are deceived.
  All accessibility failures that block access (keyboard trap, unlabelled controls, contrast far
  below minimum) and every deceptive pattern.
- **P1 — Major.** Task completes but with errors, confusion or significant delay for many users.
- **P2 — Minor.** Noticeable friction or inconsistency; workarounds are obvious.
- **P3 — Polish.** Improves feel or clarity; no measurable obstacle today.

Severity is about user impact, not about which law is involved.

## 3. Rate seven dimensions (0–5 each)

| Dimension | Asks | Main sources |
|---|---|---|
| **Clarity** | Can users tell what this is, what matters, and what to do? | Prägnanz, Von Restorff, Selective Attention, Mental Model, Cognitive Load, Gestalt |
| **Efficiency** | Can they do the main task quickly? | Fitts's, Hick's, Pareto, Tesler's, Nielsen H7 |
| **Feedback** | Does the system respond and show status? | Doherty, response-time limits, Goal-Gradient, Nielsen H1 |
| **Forgiveness** | Are errors prevented and easy to recover from? | Postel's, Nielsen H3/H5/H9, Working Memory, Zeigarnik |
| **Consistency** | Does it match itself, the platform and expectations? | Jakob's, Similarity, Nielsen H4 |
| **Accessibility** | Can everyone use it? | WCAG 2.2 AA (`accessibility.md`) |
| **Integrity** | Is it honest with the user? | `ethics.md`, Cognitive Bias |

Rating anchors: **5** no findings · **4** P3 only · **3** P2s · **2** one P1 · **1** several P1s ·
**0** any P0. A dimension that genuinely doesn't apply (e.g. Integrity on a settings page with no
persuasion) is marked **n/a** and excluded.

**Overall** = sum ÷ (5 × rated dimensions), as a percentage.
**Verdict:** any P0 → **Not ready**. Otherwise ≥ 80% **Good**, 60–79% **Needs work**, < 60% **Not ready**.

## 4. Report format

```markdown
# Design review: <target>
Context: <users> · <main task> · <platform>
Overall: <X>% — <verdict>

| Dimension | Rating |
|---|---|
| Clarity | 4 |
| … | … |

## Findings
### F1 · P0 · Accessibility — <title>
Principle: WCAG 4.1.2 Name, Role, Value
Evidence: `src/Toolbar.tsx:58` — icon-only `<button>` with no accessible name
Impact: screen-reader users hear "button" with no purpose
Fix:
```tsx
<button aria-label="Delete row"><TrashIcon aria-hidden /></button>
```
### F2 · P1 · …

## Fix order
1. F1 (P0, effort S)
2. …

## What's working
<2–4 specific strengths worth keeping>

## Unverified
<anything that needs a rendered check or user testing>
```

Fix order: P0 first, then P1/P2 by impact ÷ effort (S/M/L), P3 last.

## Rules

1. Evidence or it isn't a finding — every finding cites `file:line` and includes a fix.
2. Same problem, same severity, wherever it appears; group repeats into one finding with all locations.
3. Don't invent applicability — if a principle doesn't fit this surface, leave it out.
4. Name strengths too; reviews that only criticise get ignored.
5. Fixes use the project's existing components and tokens and never introduce deceptive patterns.
