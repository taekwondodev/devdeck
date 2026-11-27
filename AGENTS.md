# devdeck

A Beamer theme and a scaffolder for presentations that look like developer documentation.

## Creating a presentation

When the user asks for slides, a presentation or a talk, follow these steps.

### 1. Create the deck

Ask the user for the slide language (`it` or `en`), the title, the author and the destination folder when they have not said them. Then run, without a terminal:

```sh
bin/new-deck --lang it --title "..." --subtitle "..." --author "..." --institute "..." DIR
```

A missing value becomes a placeholder in `main.tex`; `bin/new-deck --help` lists the options.

Done when `./check` exits 0 in the new folder.

### 2. Load the deck's rules

Read the new deck's `AGENTS.md` in full, the comments in its `devdeck.sty`, and the example frames in its `main.tex` (each follows a `% devdeck:example` or `% devdeck:esempio` comment). From here on the work happens in the deck folder and follows its `AGENTS.md`.

### 3. Agree on the outline

The user owns the content. Propose the sections and, for each slide, its title as one message, the example frame that will carry it, and the source of each fact. Record every source the user names under "Sources of truth" in the deck's `AGENTS.md`. Wait for the user's decision before writing a section.

Done when the user has approved the outline of the section you are about to write.

### 4. Write and verify

For each approved slide, copy the example frame whose structure fits the message, adapt it and delete its marker comment. Delete the example frames the deck does not use. Verify as the deck's `AGENTS.md` describes.

Done when `./check` exits 0, every changed slide has been seen as an image from the latest run, and, for a finished deck, `grep -n '^% devdeck:e' main.tex` prints nothing.

## Maintaining the template

### Layout

- `template/`: everything `bin/new-deck` copies into a new deck. `devdeck.sty` is the single source of the theme; `it/main.tex` and `en/main.tex` are the example galleries; `AGENTS.md` is the deck's agent instructions (design rules, gotchas, build), with `@TITLE@` and `@LANGUAGE@` filled in by `new-deck`; `check` builds and renders a deck.
- `bin/new-deck`: creates a deck. `bin/selftest`: scaffolds and builds both languages.
- `docs/slides.png`: the README screenshot, slides 1, 4, 12 and 14 of an English deck titled `devdeck`, tiled 2x2 with `pdfjam --nup 2x2 --frame true` and rendered with `pdftoppm -r 120`. Regenerate it when those slides change.

### Rules

- A deck copies `devdeck.sty` and never reads it from this repository, so a finished deck keeps building unchanged. A theme change reaches only new decks.
- The two galleries are translations of each other, frame by frame and line by line. Change both in the same commit.
- Every macro and TikZ style in `devdeck.sty` is documented in a comment next to its definition, and appears in at least one gallery frame.
- A new visual pattern becomes a documented macro in `devdeck.sty`, then a gallery frame, then a line in `template/AGENTS.md` if it has a gotcha.
- The deck workflow lives in this file and the design rules in `template/AGENTS.md`; keep each rule in one of the two.
- Agent-facing text (this file and `template/AGENTS.md`) is English with no em-dashes.

### Verify

A change is done when `bin/selftest` exits 0 and every slide affected by the change has been inspected as an image in both languages from the directories it prints.
