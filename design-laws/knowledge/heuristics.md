# Extended Principles (beyond the 30 Laws of UX)

Well-established principles that the Laws of UX collection doesn't cover (or only touches on).
Each entry: **Rule · Violation signals · Fix**. Sources listed at the bottom.

---

## A. Nielsen's 10 Usability Heuristics (NN/g, 1994; updated 2020)

| # | Heuristic | Violation signals | Fix |
|---|---|---|---|
| H1 | **Visibility of system status** | Click with no response; unknown save state; silent background jobs | Immediate feedback, "Saved" / "Saving…" indicator, progress for long tasks |
| H2 | **Match between system and real world** | Internal jargon, DB field names, codes in UI | User vocabulary, natural order, real-world metaphors |
| H3 | **User control and freedom** | No undo, no cancel, no back, trapped in modals/wizards | Undo, Cancel, Esc closes, back works, editable previous steps |
| H4 | **Consistency and standards** | Same action named/styled differently; non-platform patterns | Design system components, consistent labels, platform conventions (→ Jakob's) |
| H5 | **Error prevention** | Easy-to-make slips; destructive action next to primary; free text where a picker fits | Constraints (pickers, masks), good defaults, confirm *only* irreversible actions, inline validation on blur |
| H6 | **Recognition rather than recall** | Users must remember codes, options, prior inputs | Visible options, recent items, autocomplete, persistent context (→ Working Memory) |
| H7 | **Flexibility and efficiency of use** | Experts forced through novice paths | Shortcuts, bulk actions, saved filters, command palette — hidden from novices until useful |
| H8 | **Aesthetic and minimalist design** | Irrelevant info competing with relevant info | Remove or demote; progressive disclosure (→ Prägnanz, Occam) |
| H9 | **Help users recognize, diagnose and recover from errors** | "Error 500", "Invalid input", red border only | Plain-language message: what happened + why + how to fix, next to the field, focus moved to it |
| H10 | **Help and documentation** | No help where tasks are complex | Contextual help, searchable docs, linked from the point of need |

## B. Norman's Interaction Principles (*The Design of Everyday Things*)

- **Affordances & signifiers** — the UI must *signal* what can be done. Buttons look pressable, links look like links, draggable items show a handle and `cursor: grab`. Violation: flat text that's secretly clickable; hover-only controls on touch devices.
- **Feedback** — every action produces an immediate, informative response (→ Doherty, H1).
- **Mapping** — controls relate spatially/logically to their effect (slider direction = value direction; the control sits next to what it changes).
- **Constraints** — prevent invalid actions rather than reporting them later (disable impossible options *with an explanation*, use typed inputs).
- **Conceptual model** — the UI makes the system's model obvious (→ Mental Model).
- **Slips vs mistakes** — slips (wrong action, right goal) are prevented by spacing, undo, and confirmation; mistakes (wrong goal) by clearer information.

## C. Additional Gestalt Principles

Laws of UX includes Proximity, Similarity, Common Region, Uniform Connectedness, Prägnanz. Also useful:

- **Figure–Ground** — users separate foreground from background. Modals need a clear scrim; overlays need contrast against what's under them.
- **Closure** — people complete incomplete shapes. A partially-visible card at the edge of a carousel signals "scroll for more".
- **Continuity** — elements on a line or curve are seen as related. Align to a grid; misalignments read as errors.
- **Common Fate** — elements that move together are grouped. Animate related elements together; animate unrelated ones separately.
- **Focal Point** — what stands out is seen first (closely related to Von Restorff).

## D. Response-Time Limits (Nielsen 1993, after Miller 1968 & Card et al. 1991)

| Delay | Perception | Required feedback |
|---|---|---|
| ≤ 0.1 s | Instantaneous | Just show the result |
| ≤ 1 s | Flow of thought uninterrupted, delay noticed | Usually none; avoid flashing spinners |
| ≤ 10 s | Attention held | Busy indicator / skeleton |
| > 10 s | Attention lost | Determinate progress (% or time remaining) + cancel; let the user do other things |

Pairs with Doherty Threshold (<400 ms). Implementation tip: delay showing a spinner by ~300–500 ms so fast responses don't flash.

## E. Steering Law (Accot & Zhai, 1997)

Time to move a pointer through a *tunnel* grows with the tunnel's length and shrinks with its width. Applies to cascading/hover menus and narrow sliders.
- **Violation:** Nested hover submenus that close when the pointer leaves a thin path.
- **Fix:** Wide menu items, submenu open/close delay (~300 ms) or "safe triangle" hover intent, click-to-open on touch, avoid >2 levels of cascading.

## F. Reading & Scanning Patterns

- **F-pattern** (text-heavy pages) / **layer-cake** (scanning headings) — users scan headings and the first words of lines. Front-load headings and links with the information-carrying words ("Pricing for teams", not "Click here to learn about pricing").
- **Banner blindness** — users ignore anything that looks like an ad (boxed, colourful, at the top or right rail). Put important messages inline near the related task.
- **Readable measure** — body text line length ~45–75 characters (`max-width: 65ch`), line-height ≥ 1.5 for body text (also supports WCAG 1.4.12).
- **Plain language** — short sentences, common words, active voice, one idea per sentence. Write for the least expert user who must use the screen.

## G. Forms (consolidated best practice)

- Single-column layout; group with `<fieldset>`; labels above inputs (persistent — placeholder is not a label).
- Mark optional fields rather than required ones when most are required (or mark both explicitly).
- Validate on blur / submit, not on every keystroke; never clear the user's input on error.
- Use correct `type`, `inputmode`, and `autocomplete` attributes — the cheapest UX win on mobile.
- Show password rules up front; allow paste into password and code fields (WCAG 3.3.8).
- Don't ask twice for the same info in one process (WCAG 3.3.7).
- Primary action labelled with the outcome ("Create account", not "Submit").

## H. Data Visualization

- Choose the chart for the question (comparison → bar; trend → line; part-to-whole with ≤5 parts → stacked bar, rarely pie).
- Start bar-chart axes at zero. Label directly instead of using a distant legend.
- Never encode meaning in colour alone; use patterns, labels, or position too (WCAG 1.4.1, 1.4.11).
- Provide the underlying data as a table or text summary for screen-reader users.

---

## Sources

- Jakob Nielsen, "10 Usability Heuristics for User Interface Design", NN/g — https://www.nngroup.com/articles/ten-usability-heuristics/
- Jakob Nielsen, "Response Times: The 3 Important Limits", NN/g — https://www.nngroup.com/articles/response-times-3-important-limits/
- Don Norman, *The Design of Everyday Things* (revised ed., 2013)
- J. Accot & S. Zhai, "Beyond Fitts' Law: Models for Trajectory-Based HCI Tasks", CHI 1997
- NN/g, "F-Shaped Pattern of Reading on the Web" — https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/
- NN/g, "Banner Blindness Revisited" — https://www.nngroup.com/articles/banner-blindness-old-and-new-findings/
- Nelson Cowan, "The magical number 4 in short-term memory", *Behavioral and Brain Sciences*, 2001
