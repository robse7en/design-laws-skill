# The Laws of UX, by what the user is doing

The 30 principles collected at [lawsofux.com](https://lawsofux.com), regrouped into six moments of
use. For each: **Rule** (in plain words), **Spot it** (what a problem looks like in code or on
screen), **Fix it**, and **Careful** (how the principle gets misused).

These come from psychology and HCI research. Treat them as strong defaults that explain *why*
something feels wrong — not as substitutes for testing with users.

---

## 1. Seeing — how people read the screen at a glance

**Law of Proximity**
- Rule: things placed close together are read as belonging together.
- Spot it: one uniform gap everywhere; a label sitting nearer the field above it than its own field.
- Fix it: use at least two distinct spacing steps — small inside a group, clearly larger between groups.

**Law of Common Region**
- Rule: a shared boundary (background, border, card) makes items read as a group.
- Spot it: unrelated controls floating on one flat surface; or cards nested three deep.
- Fix it: one light container per group; avoid more than one level of nesting.

**Law of Similarity**
- Rule: items that look alike are assumed to act alike.
- Spot it: two kinds of button for the same action; plain text that turns out to be clickable; a static tag styled like a button.
- Fix it: one look per role. Clickable must look clickable; non-clickable must not.

**Law of Uniform Connectedness**
- Rule: visually linked items (lines, shared colour, enclosure) feel more related than unlinked ones.
- Spot it: a stepper whose steps are separate blobs; a toggle visually detached from what it controls.
- Fix it: connect with a line, a shared container or a shared colour family.

**Law of Prägnanz**
- Rule: people resolve what they see into the simplest shape they can.
- Spot it: busy icons, many competing borders/shadows/colours, decorative noise.
- Fix it: remove anything that carries no meaning; one icon set, one stroke weight, more whitespace.

**Von Restorff Effect**
- Rule: the item that differs from its neighbours is the one noticed and remembered.
- Spot it: nothing stands out — or everything does.
- Fix it: give exactly one element per view the strongest treatment (usually the primary action).
- Careful: don't signal with colour alone (pair with text, icon or weight); don't use emphasis to steer people toward the option that's worse for them.

**Selective Attention**
- Rule: people filter out whatever seems unrelated to their current goal.
- Spot it: important notices in banner-shaped boxes (ignored as ads); key numbers drowned among secondary ones.
- Fix it: put critical messages inline next to the task they affect; demote secondary info in size and colour.

**Aesthetic-Usability Effect**
- Rule: attractive interfaces are perceived as easier to use.
- Spot it: default browser styling, uneven radii and spacing, no hover/pressed/focus states.
- Fix it: a small token set (spacing scale, 2–3 radii, type scale) applied consistently; complete interaction states.
- Careful: good looks make test participants more forgiving — they report fewer problems than they hit. Watch behaviour, not opinions.

---

## 2. Deciding — choosing what to do next

**Hick's Law**
- Rule: more options, and harder-to-compare options, mean slower decisions.
- Spot it: a row of equally loud actions; a settings page with every option at the same level; no default.
- Fix it: one primary action, a recommended default, rare options behind "More".
- Careful: for long lists people *search or scan* rather than deliberate (countries, fonts). Give them type-to-filter instead of splitting the list into nested menus.

**Choice Overload**
- Rule: too many alternatives make people stall, choose badly or leave.
- Spot it: many pricing tiers, huge template galleries with no filtering.
- Fix it: 3–4 headline options, an honest "Recommended", comparison and filtering for larger sets.

**Cognitive Load**
- Rule: every bit of mental effort the interface demands is taken from the task itself.
- Spot it: jargon, everything shown at once, users needing to remember or calculate things the system knows.
- Fix it: plain words, progressive disclosure, defaults, show computed results.
- Careful: some tasks are inherently complex. Remove the effort the *interface* adds; don't oversimplify the task away.

**Cognitive Bias**
- Rule: judgement follows predictable shortcuts — defaults, anchors, framing, what others do.
- Spot it: a risky choice worded neutrally; a default that's bad for most users.
- Fix it: make the safe choice the default; frame consequences clearly ("Deletes 214 files permanently"); show real social proof only.
- Careful: exploiting biases (fake timers, invented "people viewing", pre-ticked add-ons) is a deceptive pattern — see `ethics.md`.

**Tesler's Law**
- Rule: every system has complexity that can't be removed — only moved between the system and the user.
- Spot it: the user configures things the software could work out.
- Fix it: detect, infer and preset; collapse advanced settings.
- Careful: keep an escape hatch for experts who need the control.

**Occam's Razor**
- Rule: prefer the simplest design that does the job.
- Spot it: two ways to do the same thing on one screen; elements nobody can explain the purpose of.
- Fix it: delete, merge, or move; one clear route per task.

**Pareto Principle**
- Rule: a small share of features accounts for most of the use.
- Spot it: every feature given equal prominence.
- Fix it: use real usage data to find the top tasks; make those the fastest paths.
- Careful: the long tail still needs a reachable path — often it's where accessibility and edge-case users live.

---

## 3. Acting — operating the controls

**Fitts's Law**
- Rule: a target is quicker to hit when it's bigger and closer.
- Spot it: small icon buttons, tightly packed links, the main action far from where attention already is, "Delete" right beside "Save".
- Fix it: comfortable hit areas (WCAG 2.2 minimum 24×24 CSS px; aim for 44 px, or 48 dp on Android); grow hit areas with padding; put frequent actions near the content they affect; distance destructive actions.
- Careful: don't make dangerous actions "harder" by fading them — that just fails contrast. Separate them and make them undoable.

**Doherty Threshold**
- Rule: when the system answers within about 400 ms, people stay engaged and productive.
- Spot it: a click that seems to do nothing; full-page spinners for short waits; jerky animation.
- Fix it: acknowledge input instantly, update optimistically, skeletons for waits over a second, real progress and cancel for long jobs (see response-time limits in `heuristics.md`).
- Careful: no fake progress bars or artificial delays dressed up as work.

**Postel's Law**
- Rule: accept input generously; output precisely.
- Spot it: phone numbers rejected for containing spaces; case-sensitive email matching; a single accepted date format with no hint.
- Fix it: normalise whitespace, case and separators; accept paste; explain exactly what's wrong when you must reject.
- Careful: when input is genuinely ambiguous (03/04), confirm the interpretation rather than guess silently.

**Flow**
- Rule: people do their best work when fully absorbed, and interruptions break that state.
- Spot it: "Are you sure?" on reversible actions; modals that pop up mid-task; work lost on navigation.
- Fix it: autosave, undo instead of confirm, non-blocking notifications, keyboard shortcuts for repeated actions.

**Goal-Gradient Effect**
- Rule: motivation rises as the finish line gets closer.
- Spot it: multi-step processes with no sense of how far along you are.
- Fix it: "Step 2 of 4", a progress bar, steps sized so early progress is visible.
- Careful: the progress shown must be true.

**Parkinson's Law**
- Rule: tasks expand to fill the time allowed.
- Spot it: open-ended steps with no expectation set; forms that ask for everything.
- Fix it: say how long it takes, autofill (`autocomplete`), express paths, ask only what's needed now.
- Careful: countdowns only for real deadlines, and always with a way to get more time (WCAG 2.2.1).

---

## 4. Remembering — what stays in the user's head

**Working Memory**
- Rule: people can hold only a little information in mind while they work.
- Spot it: having to remember a code, rule or choice from a previous screen.
- Fix it: keep needed information visible — summaries, persistent selections, rules beside the field; allow copy and paste.

**Miller's Law**
- Rule: short-term memory holds a handful of items (the classic figure is 7 ± 2; later work suggests closer to 4).
- Spot it: users asked to memorise or compare many things at once.
- Fix it: chunk and keep things visible rather than relying on memory.
- Careful: this is about *memory*, not visible menus. "No more than seven nav items" is not what it says — lawsofux.com explicitly warns against using it to justify arbitrary limits.

**Chunking**
- Rule: information grouped into meaningful units is easier to take in.
- Spot it: long unbroken forms, walls of text, long numbers without separators.
- Fix it: sections with headings, `<fieldset>`/`<legend>`, numbers shown in groups.

**Serial Position Effect**
- Rule: the first and last items in a sequence are remembered best.
- Spot it: the most important destination buried mid-list.
- Fix it: key items at the start and end; identity column first, actions last.

**Zeigarnik Effect**
- Rule: unfinished tasks stick in the mind more than finished ones.
- Spot it: drafts that vanish; no indication of what's left.
- Fix it: save drafts, show remaining items, resume where the user left off.
- Careful: don't manufacture "incomplete" tasks just to pull people back.

**Peak-End Rule**
- Rule: an experience is judged mostly by its most intense moment and its ending.
- Spot it: a bare "Success"; dead-end error pages; blank empty states; painful cancellation.
- Fix it: endings that confirm and point to the next step; errors with a way out; empty states that explain and offer a first action; respectful offboarding.

---

## 5. Expecting — what users bring with them

**Jakob's Law**
- Rule: people expect your product to work like the others they use daily.
- Spot it: standard things in unusual places; custom controls that behave unlike native ones.
- Fix it: follow conventions for the platform — logo top-left and account top-right on desktop web, bottom tabs on mobile apps, labels above fields, native controls where possible.
- Careful: conventions differ by platform; iOS and Android are not the same.

**Mental Model**
- Rule: users act on their internal picture of how the system works.
- Spot it: internal terms in the UI, icons that mean something else elsewhere, steps in an unexpected order.
- Fix it: use the users' words (find them through interviews or card sorting), conventional icons with labels, order steps the way users think about the job.

**Paradox of the Active User**
- Rule: people start using software immediately and don't read instructions.
- Spot it: compulsory tours; help hidden in separate docs; controls only explained in a manual.
- Fix it: self-evident controls, inline hints at the moment of need, skippable onboarding that teaches by doing.

---

## 6. Quick index

Aesthetic-Usability (1) · Choice Overload (2) · Chunking (4) · Cognitive Bias (2) · Cognitive Load (2) ·
Doherty Threshold (3) · Fitts's Law (3) · Flow (3) · Goal-Gradient (3) · Hick's Law (2) ·
Jakob's Law (5) · Common Region (1) · Prägnanz (1) · Proximity (1) · Similarity (1) ·
Uniform Connectedness (1) · Mental Model (5) · Miller's Law (4) · Occam's Razor (2) ·
Paradox of the Active User (5) · Pareto (2) · Parkinson's Law (3) · Peak-End (4) · Postel's Law (3) ·
Selective Attention (1) · Serial Position (4) · Tesler's Law (2) · Von Restorff (1) ·
Working Memory (4) · Zeigarnik (4)
