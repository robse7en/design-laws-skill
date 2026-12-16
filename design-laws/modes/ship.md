# Mode: Ship

A fast go/no-go for UI changes. Answer each question **Yes**, **No** or **n/a** (with a reason)
by reading the changed code. Background for each item is in `../knowledge/` (mostly `accessibility.md`, `heuristics.md`, `ethics.md`).

## Scope

The files named by the user; otherwise the UI files changed on this branch
(`git diff --name-only <base>...HEAD`). Only judge what the change touches.

## The 16 questions

**See — can people understand it?**
1. Is there exactly one most-prominent action, and is it the one users most need?
2. Do spacing and containers make the groups obvious?
3. Is text readable — contrast ≥ 4.5:1 (3:1 for large text and control outlines), sensible line length? ⛔
4. Is meaning carried by more than colour alone? ⛔

**Do — can people operate it?**
5. Does everything work with a keyboard, in a logical order, with a visible focus indicator? ⛔
6. Are targets at least 24×24 px (44 px for primary and touch targets) or well spaced?
7. Does every action get a response within a moment (pressed, loading, or optimistic state)?
8. Does it follow the platform's usual patterns for this kind of control or screen?

**Recover — what happens when things go wrong?**
9. Are loading, empty, error and success states all designed?
10. Do error messages say what's wrong and how to fix it, next to the problem, without wiping input?
11. Can destructive actions be undone, or are they clearly confirmed and separated from the primary action?
12. Is free-text input tolerant of spaces, case and common formats?

**Include — is it fair to everyone?**
13. Does every control have a name and every input a label (no placeholder-only labels, no unnamed icon buttons)? ⛔
14. Does motion respect `prefers-reduced-motion`, with nothing flashing?
15. Does the layout hold at 320 px width and at 200% text size?
16. Is it free of deceptive patterns — fake urgency/scarcity/social proof, pre-ticked opt-ins, shaming or obstructive cancellation? ⛔

⛔ = **hard stop**: a "No" here means No-go regardless of the rest.

## Verdict

- **No-go** — any hard stop is "No", or 4+ other "No"s.
- **Go with follow-ups** — no hard stops failed, 1–3 other "No"s. List them as follow-up tasks.
- **Go** — every applicable answer is "Yes".

n/a items don't count either way.

## Output

```markdown
# Ship check: <target> — <Go | Go with follow-ups | No-go>

| # | Question (short) | Answer | Note / fix |
|---|---|---|---|
| 1 | One clear primary action | Yes | |
| 5 | Keyboard + visible focus ⛔ | No | `Menu.tsx:22` uses `<div onClick>` → use `<button>` |
| … | | | |

## Fixes
- **#5** `src/Menu.tsx:22`
```tsx
<button type="button" onClick={open}>Menu</button>
```
```

## Rules

- Read the code; don't answer from assumptions. If something can only be confirmed in a
  running build, say "verify in browser" instead of guessing Yes.
- Keep fixes short (a few lines). Anything bigger → recommend Review mode (`/design-laws review`).
- Done in a few minutes — this is a gate, not an audit.
