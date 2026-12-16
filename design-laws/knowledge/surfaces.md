# Surface → principles

For each surface: the questions to ask first, then the principles behind them.
Every surface also gets the access gate (`accessibility.md`); money/consent surfaces also get the integrity gate (`ethics.md`). References like "heuristics: …" point to `heuristics.md`.

**Form**
- Is it obvious which label belongs to which field? (Proximity)
- Is it split into sensible sections? (Chunking)
- Will it accept input in the formats people actually type? (Postel's)
- Are errors specific, next to the field, and is the user's input kept? (Nielsen H9, accessibility A11)
- Does it ask only for what's needed now? (Parkinson's, Tesler's)

**Table / list**
- Is the identifying column first and actions last? (Serial Position)
- Can people sort, filter or search the way they expect? (Jakob's, Postel's)
- Do people have to remember a row while scrolling to another? (Working Memory)

**Dashboard**
- Which 2–3 numbers matter most, and do they dominate? (Pareto, Von Restorff, Selective Attention)
- Are related metrics grouped visually? (Common Region, Proximity)
- Do charts communicate without relying on colour alone? (heuristics: data viz, accessibility A3)

**Navigation / sidebar / tabs**
- Is it where people expect it for this platform? (Jakob's)
- Are the most important destinations first and last? (Serial Position)
- Are labels in users' words? (Mental Model)
- Are hover menus forgiving to pointer movement? (heuristics: Steering Law)
- Is it keyboard-navigable, with correct tab/arrow behaviour? (accessibility A4)

**Dialog / modal**
- Is the dialog necessary, or could this be inline or undoable? (Flow)
- Is there one clear primary action, with the destructive one separated? (Von Restorff, Fitts's)
- Does focus move in, stay in, and return on close; does Esc work? (accessibility)

**Wizard / multi-step**
- Can people see where they are and how much is left? (Goal-Gradient)
- Can they go back without losing data, and resume later? (Nielsen H3, Zeigarnik)
- Is information from earlier steps visible when needed? (Working Memory)
- Does the final step feel like a clear finish? (Peak-End)

**Onboarding / first run**
- Can people start doing the real thing straight away? (Paradox of the Active User)
- Is setup reduced to the essentials, with sensible defaults? (Tesler's, Cognitive Load)
- Is it skippable and resumable? (Flow, Zeigarnik)

**Checkout / pricing / subscription** — integrity gate mandatory
- Are there few enough plans to compare, laid out comparably? (Choice Overload)
- Is the total cost visible early? (ethics: hidden costs)
- Are any urgency, scarcity or popularity claims true? (Cognitive Bias, ethics)
- Is cancelling as easy as signing up? (Peak-End, ethics: hard to cancel)

**Search**
- Is it tolerant of typos, case and formatting? (Postel's)
- Does it respond fast and show what was searched? (Doherty, Nielsen H1)
- Are recent or suggested queries offered? (Nielsen H6)

**Notification / toast / status**
- Does it appear where attention already is, and not look like an ad? (Selective Attention)
- Is it announced to screen readers, and do errors stay until dismissed? (accessibility A12)
- Does it offer undo where relevant? (Flow)

**Empty / error / success state**
- Does it explain what happened in plain language? (Mental Model, Nielsen H9)
- Does it offer the next action? (Peak-End)

**Settings**
- Are common settings up front and advanced ones collapsed? (Tesler's, Pareto)
- Are settings grouped and labelled by user goal rather than system structure? (Chunking, Mental Model)

**Card grid / feed**
- Are cards consistent in structure? (Similarity)
- Is each card's clickable area obvious and generous? (Fitts's, Norman: signifiers)

**Landing page / hero**
- Is there one unmistakable primary action? (Von Restorff, Hick's)
- Is the core message understandable in a few seconds? (Prägnanz, Cognitive Load)

**Mobile screen**
- Are main actions reachable with a thumb and large enough? (Fitts's)
- Does it follow iOS / Android navigation conventions? (Jakob's)
- Does it work at small widths and large text sizes? (accessibility A13, A14)

**Data visualisation**
- Is the chart type right for the question? (heuristics: data viz)
- Is the key series emphasised and the rest muted? (Von Restorff, Selective Attention)
- Is there a text or table alternative? (accessibility)
