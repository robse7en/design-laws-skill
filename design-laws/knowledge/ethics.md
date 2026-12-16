# Ethics Guardrail — Deceptive (Dark) Patterns

Several Laws of UX (Cognitive Bias, Von Restorff, Goal-Gradient, Zeigarnik, Peak-End, Parkinson's)
describe *levers* on human behaviour. Used for the user, they reduce friction. Used against the user,
they become deceptive patterns — and many are now illegal (e.g. EU Digital Services Act Art. 25,
EU Unfair Commercial Practices Directive, US FTC enforcement and "click-to-cancel" actions, CCPA
rules on consent). Deceptive patterns are always a **P0** finding.

Taxonomy based on Harry Brignull's deceptive.design (https://www.deceptive.design/types).

| Pattern | What it looks like | Safe alternative |
|---|---|---|
| **Fake urgency** | Countdown timers that reset; "Offer ends tonight" that never ends | Only show real deadlines; state the actual date |
| **Fake scarcity** | "Only 2 left!" / "12 people viewing" that isn't true | Show real stock/activity data or nothing |
| **Fake social proof** | Invented reviews, testimonials, "Jane just bought…" pop-ups | Real, verifiable reviews with dates |
| **Confirmshaming** | "No thanks, I don't like saving money" | Neutral decline: "No thanks" |
| **Preselection** | Pre-ticked add-ons, newsletter, data-sharing consent | Unchecked by default; opt-in |
| **Sneaking / hidden costs** | Fees revealed only at the final step; items added to cart | Show total cost (incl. fees/tax where possible) up front |
| **Hidden subscription** | Free trial auto-converts without clear disclosure | Clear price, renewal date, reminder before charging |
| **Hard to cancel (roach motel)** | Sign up in 1 click, cancel by phone only | Cancel in the same channel and same number of steps as sign-up |
| **Obstruction** | Making privacy settings or data export deliberately hard | Same prominence for "Reject all" as "Accept all" |
| **Forced action** | Must create an account / share contacts to do an unrelated task | Guest checkout; ask permissions at point of need, with reason |
| **Trick wording** | Double negatives ("Uncheck to not opt out") | Plain, positive wording; one decision per control |
| **Visual interference** | "Accept" bright, "Decline" grey-on-grey link | Equal visual weight for equivalent choices |
| **Nagging** | Repeated prompts after the user said no | Respect "no"; "Don't ask again" option |
| **Disguised ads** | Ads styled as content or download buttons | Clear "Ad"/"Sponsored" labels |
| **Comparison prevention** | Pricing plans that can't be compared | Comparison table with the same rows for every plan |

## Rules for this skill

1. Never recommend any pattern in the left column, even as an "A/B test idea".
2. Persuasion levers (social proof, anchoring, scarcity, progress) are acceptable **only** with real data the product actually has.
3. For any consent, subscription, cancellation, or pricing UI: check this table explicitly and report the result in the review.
4. Equivalent choices get equivalent visual weight (Accept/Reject, Subscribe/Cancel).
5. Destructive or irreversible actions may be de-emphasised and placed away from primary actions — that's error prevention, not a dark pattern — but must remain discoverable and accessible.
