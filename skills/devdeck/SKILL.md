---
name: devdeck
description: Create or edit a PDF presentation with the devdeck Beamer theme. Use when the user asks for slides, a presentation or a talk, or when a folder contains devdeck.sty.
---

# devdeck

A devdeck presentation is a folder with `main.tex`, `devdeck.sty`, `./check` and `AGENTS.md`. The deck's `AGENTS.md` holds the design rules, gotchas and sources of truth; this skill is the workflow around it.

## 1. Locate or create the deck

- If the working folder or the folder the user names contains `devdeck.sty`, use it.
- Otherwise create one with `new-deck`. Ask the user for the slide language (`it` or `en`) and the title when they have not said them; then run, without a terminal:

  ```sh
  new-deck --lang it --title "..." --subtitle "..." --author "..." --institute "..." DIR
  ```

  `new-deck --help` lists the options. If `new-deck` is not on `PATH`, the script is `bin/new-deck` in the devdeck repository (`~/Developer/devdeck` on the author's machine).

Done when `./check` exits 0 in the deck folder.

## 2. Load the rules

Read the deck's `AGENTS.md` in full, the comments in `devdeck.sty`, and the example frames in `main.tex` (each follows a `devdeck:example` or `devdeck:esempio` comment). Every later step follows `AGENTS.md`; when it and this skill disagree, `AGENTS.md` wins, because the user edits it per deck.

## 3. Agree on the outline

The user owns the content. Propose the sections and, for each slide, its title as one message, the example frame that will carry it, and the source of each fact. Record every source the user names under "Sources of truth" in `AGENTS.md`. Wait for the user's decision before writing a section.

Done when the user has approved the outline of the section you are about to write.

## 4. Write the slides

For each approved slide, copy the example frame whose structure fits the message, adapt it and delete its marker comment. Put sections in order with `\section` followed by `\sectionslide`. Delete the example frames the deck does not use.

## 5. Verify

Run `./check` for the changed slides and look at every rendered image. Fix overflow by cutting text, not by shrinking type; fix an empty lower half by adding structure or spacing.

Done when `./check` exits 0, every changed slide has been seen as an image from the latest run, and, for a finished deck, `grep -n '^% devdeck:e' main.tex` prints nothing.
