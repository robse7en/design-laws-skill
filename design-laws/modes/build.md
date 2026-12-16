# Mode: Build

Turn design principles into specific edits to the code in front of you while it's being written.
Fewer, better recommendations — not a lecture. Paths below are relative to this file.

## Workflow

### 1. Understand the job
Before judging layout, answer from the code, the conversation or by asking once:
- **Who** uses this screen (novice / regular / expert; internal or public)?
- **What** is the one main task on it?
- **Where** does it run (desktop web, mobile web, iOS, Android, TV, kiosk)?

If you can't tell, state your assumption in one line and continue.

### 2. Classify the surface
Match it to a surface type in `../knowledge/surfaces.md` (e.g. form, table, dashboard,
dialog, wizard, checkout, onboarding). A screen can be several — take the top two.

### 3. Pick the laws
From the map, choose **at most six** principles that the current code actually touches.
Look each up in `../knowledge/laws.md` (Laws of UX) or `../knowledge/heuristics.md`
(heuristics, Norman, Gestalt, response times, forms, data viz) for spotting signs and fixes.

### 4. Apply the two gates
These run on every interactive surface regardless of what you picked:
- **Access gate** — `../knowledge/accessibility.md`. Contrast, keyboard, focus, names/labels,
  target size, motion. A failure here is always reported first.
- **Integrity gate** — `../knowledge/ethics.md`. Required whenever the surface
  involves money, subscriptions, consent, sign-up, cancellation or persuasion.

### 5. Respond with change cards
One card per recommendation, most important first:

```
### <short imperative title>            e.g. "Make 'Save' the only primary button"
Why: <principle> — <one sentence on the user impact>
Where: path/to/file.tsx:LINE
Change:
<code — minimal diff or replacement in the user's stack>
```

Close with one line listing anything you deliberately left alone and why
(e.g. "Left the table density as-is: expert users, data-heavy task").

Use `../knowledge/snippets.md` for ready-made code, adapted to the project's framework,
styling approach and existing design tokens.

## House rules

1. **Six cards max.** If there's more, say "N more lower-priority items — switch to Review mode (`/design-laws review`)".
2. **No card without code.** If you can't express the fix as a change, drop the card.
3. **Access and integrity issues outrank everything else.**
4. **Truthful persuasion only.** Never suggest invented urgency, scarcity, reviews or activity,
   pre-ticked opt-ins, shaming decline copy, or cancellation friction.
5. **Numbers are guides.** "Around seven", "under 400 ms", "44 px" are starting points; the task
   and the platform decide. Never cap a list just to hit a number.
6. **Use what exists.** Prefer the project's components and tokens over new values.
7. **Platform first.** On iOS/Android follow the platform guidelines (pt/dp, navigation patterns)
   over web habits.
8. **Recommend testing** with real users for any change that is a judgement call rather than a
   clear violation.
