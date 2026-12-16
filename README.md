# design-laws-skill

An agent skill that applies established design principles to real UI code — the Laws of UX,
Nielsen's usability heuristics, Norman's interaction principles, Gestalt perception,
WCAG 2.2 accessibility, and a firm no-dark-patterns rule.

## One skill, three modes

| Mode | Invoke | Use it | You get |
|---|---|---|---|
| **Build** | `/design-laws` | While building | Up to six change cards: principle, `file:line`, code |
| **Review** | `/design-laws review <target>` | When a feature is done | Seven-dimension rating, P0–P3 findings with fixes, fix order |
| **Ship** | `/design-laws ship <target>` | Before merging | 16 yes/no questions, hard stops, Go / No-go |

The skill also picks the mode from natural requests — "how do I make this form better?",
"audit this page", "ready to merge?".

## Layout

```
design-laws/
  SKILL.md              router: picks a mode, shared rules
  modes/
    build.md            advise while building
    review.md           full assessment
    ship.md             pre-merge gate
  knowledge/
    laws.md             the 30 Laws of UX, grouped by what the user is doing
    surfaces.md         questions to ask per surface type
    heuristics.md       Nielsen, Norman, Gestalt, response times, Steering Law, reading, forms, data viz
    accessibility.md    WCAG 2.2 AA essentials + manual test routine
    ethics.md           deceptive patterns and honest alternatives
    snippets.md         copy-ready code for common fixes
```

Only `SKILL.md` loads up front; the agent reads a mode file and the knowledge it needs on demand.

## Install

Copy the `design-laws/` folder into your agent's skills directory
(e.g. `~/.claude/skills/design-laws/` or `~/.hermes/skills/design/design-laws/`).

## Stance

- **Few, specific recommendations** beat long lists.
- **Every recommendation comes with code.**
- **Accessibility and honesty are gates**, not nice-to-haves.
- **Numbers are guides** — the task and the platform decide; test with real users.

## Sources

- Jon Yablonski, [Laws of UX](https://lawsofux.com)
- Nielsen Norman Group — [10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/), [Response Times](https://www.nngroup.com/articles/response-times-3-important-limits/)
- Don Norman, *The Design of Everyday Things*
- W3C, [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- Harry Brignull, [deceptive.design](https://www.deceptive.design)

## License

MIT — see [LICENSE](./LICENSE).
