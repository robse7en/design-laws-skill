# Accessibility Baseline — WCAG 2.2 AA Essentials

Accessibility is a **gate**, not polish: a failure that blocks access is a P0 finding; other failures are at least P1.
This is the high-frequency subset relevant to frontend code reviews — not a full conformance audit.
For full conformance use automated tools (axe, Lighthouse) **plus** manual keyboard and screen-reader testing; automated tools catch only a minority of issues.

Spec: https://www.w3.org/TR/WCAG22/

| # | Check | WCAG SC (level) | Violation signals | Fix |
|---|---|---|---|---|
| A1 | **Text contrast** ≥ 4.5:1 (≥ 3:1 for ≥ 24px, or ≥ 18.66px bold) | 1.4.3 (AA) | Light-grey body text, text on images, `opacity` on text | Use token colours checked against background; overlay scrim behind text on images |
| A2 | **Non-text contrast** ≥ 3:1 for control boundaries, focus indicators, meaningful icons/graph parts | 1.4.11 (AA) | Inputs with hairline `#e5e5e5` borders on white, icon-only buttons too faint | Darker borders / filled inputs, stronger icon colour |
| A3 | **Not colour alone** | 1.4.1 (A) | Red border as the only error cue; status by colour dot only; links not underlined in body text | Add icon, text, pattern, or underline |
| A4 | **Keyboard operable**, no keyboard trap | 2.1.1, 2.1.2 (A) | `<div onClick>`, custom dropdowns without key handling, focus stuck in widget | Native `<button>`/`<a>`/`<select>`; if custom, follow WAI-ARIA APG patterns |
| A5 | **Visible focus** | 2.4.7 (AA) | `outline: none` with no replacement | `:focus-visible { outline: 2px solid var(--ring); outline-offset: 2px; }` |
| A6 | **Focus not obscured** by sticky headers/footers/cookie bars | 2.4.11 (AA, new in 2.2) | Focused element hidden under a sticky bar | `scroll-padding-top/bottom` equal to sticky element height |
| A7 | **Logical focus order** | 2.4.3 (A) | Positive `tabindex`, DOM order ≠ visual order | Fix DOM order; never `tabindex > 0` |
| A8 | **Target size** ≥ 24×24 CSS px or enough spacing | 2.5.8 (AA, new in 2.2) | Tiny icon buttons packed together | Expand hit area (padding / `::before`), add spacing |
| A9 | **Dragging alternative** — anything done by dragging can be done with a single pointer | 2.5.7 (AA, new in 2.2) | Drag-only reorder, drag-only sliders/maps | Add up/down buttons, click-to-place, input fields |
| A10 | **Labels & names** — every input has a programmatic label; icon buttons have accessible names | 1.3.1, 3.3.2, 4.1.2 (A) | Placeholder-as-label, `<button><Icon/></button>` with no name | `<label for>`, `aria-label` on icon buttons, `alt` on meaningful images (`alt=""` on decorative) |
| A11 | **Error identification & suggestion** | 3.3.1 (A), 3.3.3 (AA) | "Invalid input", error only by colour, errors not announced | Text error tied via `aria-describedby`, `aria-invalid`, focus/summary on submit |
| A12 | **Status messages announced** | 4.1.3 (AA) | Toasts/"Saved" invisible to screen readers | `role="status"` / `aria-live="polite"` (`assertive` only for urgent) |
| A13 | **Reflow** at 320 CSS px width without 2-D scrolling | 1.4.10 (AA) | Fixed-width layouts, horizontal scroll at 400% zoom | Responsive layout; tables may scroll within their own container |
| A14 | **Text resize & spacing** tolerated | 1.4.4, 1.4.12 (AA) | Fixed-height containers clipping text, `px` font sizes that ignore zoom | `rem` units, no fixed heights on text containers |
| A15 | **Motion** — respect reduced motion; no flashing > 3/s; pausable auto-moving content | 2.3.1 (A), 2.2.2 (A), 2.3.3 (AAA) | Parallax/auto-carousels with no pause, ignores OS setting | `@media (prefers-reduced-motion: reduce)`, pause controls |
| A16 | **Timing adjustable** | 2.2.1 (A) | Session/countdown timeouts with no warning | Warn before timeout and allow extension |
| A17 | **Redundant entry** — don't make users re-enter info in the same process | 3.3.7 (A, new in 2.2) | Re-typing shipping address as billing | "Same as shipping" checkbox, pre-fill |
| A18 | **Accessible authentication** — no cognitive test (memorise/transcribe/puzzle) without an alternative | 3.3.8 (AA, new in 2.2) | Blocking paste into password/OTP fields, CAPTCHA puzzles only | Allow paste & password managers, support passkeys/magic links |
| A19 | **Consistent help** location across pages | 3.2.6 (A, new in 2.2) | Help link moves around | Keep help/contact in the same relative place |
| A20 | **Page language & titles, landmarks, headings** | 3.1.1, 2.4.2 (A), 1.3.1 | Missing `lang`, generic `<title>`, skipped heading levels, no `<main>` | `<html lang="en">`, unique titles, one `h1`, `<header>/<nav>/<main>` |

## Dialogs (most common custom-widget failure)

```jsx
// Prefer the native element — it handles focus trapping, Esc, and inertness of the page.
<dialog ref={ref} aria-labelledby="dlg-title" onClose={onClose}>
  <h2 id="dlg-title">Delete project?</h2>
  <p>This permanently deletes 214 files.</p>
  <button onClick={() => ref.current.close()}>Cancel</button>
  <button onClick={confirm}>Delete project</button>
</dialog>
// ref.current.showModal(); — and return focus to the trigger on close.
```

## Quick manual test (5 minutes)

1. Unplug the mouse: Tab through the page. Can you see focus everywhere and reach/operate everything? Can you escape every widget?
2. Zoom to 200% and 400% (or 320 px wide window). Does anything clip or overlap?
3. Turn on OS reduced motion. Do animations stop?
4. Run axe DevTools / Lighthouse accessibility and fix what it flags.
5. Spot-check with a screen reader (NVDA on Windows, VoiceOver on macOS/iOS, TalkBack on Android): are buttons named, errors and status messages announced?
