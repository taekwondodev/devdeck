# devdeck

A Beamer theme and a scaffolder for presentations that look like developer documentation. The theme comes from the orbit exam deck (`~/Developer/orbit-presentazione`), generalized.

## Layout

- `template/`: everything `bin/new-deck` copies into a new deck. `devdeck.sty` is the single source of the theme; `it/main.tex` and `en/main.tex` are the example galleries; `AGENTS.md` is the deck's agent instructions, with `@TITLE@` and `@LANGUAGE@` filled in by `new-deck`; `check` builds and renders a deck.
- `bin/new-deck`: creates a deck. `bin/selftest`: scaffolds and builds both languages.
- `skills/devdeck/SKILL.md`: the agent skill for writing a deck. It owns the workflow; `template/AGENTS.md` owns the design rules and gotchas. Keep each rule in one of the two.

## Rules

- A deck copies `devdeck.sty` and never reads it from this repository, so a finished deck keeps building unchanged. A theme change reaches only new decks.
- The two galleries are translations of each other, frame by frame and line by line. Change both in the same commit.
- Every macro and TikZ style in `devdeck.sty` is documented in a comment next to its definition, and appears in at least one gallery frame.
- A new visual pattern becomes a documented macro in `devdeck.sty`, then a gallery frame, then a line in `template/AGENTS.md` if it has a gotcha.
- Agent-facing text (this file, `template/AGENTS.md`, the skill) is English with no em-dashes.

## Verify

A change is done when `bin/selftest` exits 0 and every slide affected by the change has been inspected as an image in both languages from the directories it prints.
