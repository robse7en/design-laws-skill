# Snippets

Small, framework-neutral starting points. Adapt to the project's framework and tokens —
these are examples, not a design system. React/Tailwind and plain CSS are shown where useful.

## Spacing that shows grouping
```css
:root { --space-tight: 0.375rem; --space-field: 1.25rem; --space-section: 2.5rem; }
.field   { display: grid; gap: var(--space-tight); }
.fields  { display: grid; gap: var(--space-field); }
.section + .section { margin-top: var(--space-section); }
```

## Bigger hit area, same visual size
```css
.icon-btn { position: relative; inline-size: 1.25rem; block-size: 1.25rem; }
.icon-btn::after { content: ""; position: absolute; inset: -0.75rem; } /* ≈44px target */
```

## Focus that's always visible
```css
:where(a, button, input, select, textarea, [tabindex]):focus-visible {
  outline: 2px solid var(--focus, #2563eb);
  outline-offset: 2px;
}
/* Keep focused items clear of sticky bars (WCAG 2.4.11) */
html { scroll-padding-block: var(--header-h, 4rem) var(--footer-h, 0); }
```

## Motion that's cheap and optional
```css
.pressable { transition: transform 120ms ease-out, background-color 120ms ease-out; }
.pressable:active { transform: scale(0.98); }
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; scroll-behavior: auto !important; }
}
```

## Don't flash a spinner for fast responses
```tsx
function useDelayedFlag(active: boolean, delayMs = 400) {
  const [show, setShow] = useState(false);
  useEffect(() => {
    if (!active) { setShow(false); return; }
    const t = setTimeout(() => setShow(true), delayMs);
    return () => clearTimeout(t);
  }, [active, delayMs]);
  return show;
}
// const showSpinner = useDelayedFlag(isLoading);
```

## Undo instead of "Are you sure?"
```tsx
async function archive(item: Item) {
  hide(item.id);                                   // optimistic
  const undo = showToast(`"${item.name}" archived`, { action: "Undo", timeoutMs: 8000 });
  if (await undo.clicked) return unhide(item.id);
  await api.archive(item.id);
}
```

## A field that explains its error
```tsx
<div className="grid gap-1.5">
  <label htmlFor="phone">Mobile number</label>
  <input id="phone" type="tel" autoComplete="tel" inputMode="tel"
         aria-invalid={!!err} aria-describedby={err ? "phone-err" : "phone-hint"} />
  <p id="phone-hint" className="text-sm text-muted-foreground">We'll text a code to this number.</p>
  {err && <p id="phone-err" className="text-sm text-red-700">{err}</p>}
</div>
```

## Forgiving input
```ts
export const clean = {
  email: (s: string) => s.trim().toLowerCase(),
  digits: (s: string) => s.replace(/\D/g, ""),
  spaces: (s: string) => s.replace(/\s+/g, " ").trim(),
};
```

## Progress you can trust
```tsx
<nav aria-label="Checkout progress">
  <ol className="flex gap-4 text-sm">
    {steps.map((s, i) => (
      <li key={s} aria-current={i === current ? "step" : undefined}
          className={i <= current ? "font-semibold" : "text-muted-foreground"}>
        {i + 1}. {s}
      </li>
    ))}
  </ol>
</nav>
```

## Hide the advanced stuff
```html
<details>
  <summary>Advanced settings</summary>
  <!-- rarely changed options -->
</details>
```

## Empty state with a way forward
```tsx
<section className="grid place-items-center gap-3 py-16 text-center">
  <h2 className="text-lg font-semibold">No invoices yet</h2>
  <p className="max-w-prose text-muted-foreground">Invoices you send will appear here with their payment status.</p>
  <Button onClick={createInvoice}>Create an invoice</Button>
</section>
```

## Status that screen readers hear
```tsx
<p role="status" aria-live="polite">{saving ? "Saving…" : saved ? "All changes saved" : ""}</p>
```

## Native dialog
```tsx
<dialog ref={ref} aria-labelledby="t" onClose={onClose}>
  <h2 id="t">Remove member?</h2>
  <p>Sam will lose access to 3 projects. You can invite them again later.</p>
  <form method="dialog" className="flex justify-end gap-2">
    <button value="cancel">Keep member</button>
    <button value="confirm">Remove member</button>
  </form>
</dialog>
```

## Long choice lists: filter, don't nest
```tsx
{options.length > 15
  ? <Combobox options={options} placeholder="Type to search…" />
  : <Select options={options} />}
```

## Readable text
```css
.prose { max-inline-size: 65ch; line-height: 1.6; }
```
