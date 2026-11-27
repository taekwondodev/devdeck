# @TITLE@

Beamer slides built with the devdeck theme. The source is `main.tex`, the output is `main.pdf`. Slide text is @LANGUAGE@; keep it @LANGUAGE@.

## Content and sources

The user decides the content of every section. Before writing a section, state what it must contain and where each fact comes from, then wait for the user's decision. Wording the user dictates for a slide is accepted as stated.

Every claim on a slide traces to a source listed here. Check the source before changing a fact. Numbers go stale when their source changes: recount every number from its source before a final build.

Sources of truth:

- (none yet: add each source the user names, with its path or URL)

## Theme

`devdeck.sty` is the theme. Its macros and TikZ diagram styles are documented in its comments. Card and panel tones: `Accent`, `Danger`, `Success`, `Violet`, `Attention`.

`main.tex` starts as a gallery. Each frame preceded by a `devdeck:example` (or `devdeck:esempio`) comment shows one component and when to use it. To write a slide, copy the example whose structure fits the message, adapt it and delete its marker comment. Delete the examples the deck does not use. A deck is finished when `grep -n '^% devdeck:e' main.tex` prints nothing.

## Visual design

The audience reads developer documentation; the look follows it. Respect these constraints on every slide:

- Use only `devdeck.sty`. Title, section and pause slides are dark (`Night`), content slides are light. Fira Sans for text, Fira Mono for code. No third-party logos, watermarks, badges or decorative backgrounds.
- Color carries meaning. `Accent` marks structure, code and arrows. `Danger` risks and limits, `Attention` partial solutions and trade-offs, `Success` outcomes and checks, `Violet` only as a secondary distinction. Color an item only when its tone means something.
- Monospace only for code, commands, API paths, states, identifiers and the `01`-style numbering.
- One message per slide, stated by its title. Prefer structure (a flow of panels, numbered features, a pipeline, a diagram, a metric) over paragraphs in boxes; at most three boxes per slide.
- Readable from the back of a room: card and panel text at least 9pt, target 10pt or more; ragged-right text; short descriptions instead of sentences.
- Fill the slide: no empty lower half, no content past the footer. A slide that does not fit gets less text, not smaller type.
- Diagrams are TikZ with the `deck` styles, labels in @LANGUAGE@, readable at projection size. Redraw an unreadable image in TikZ with the theme colors.
- Reuse the theme components (`\flowpanel`, `\feature`, `\card`, `\lead`, `\pipeline`, `\metric`, `\steps`, `\bullets`). A new visual pattern becomes a documented macro in `devdeck.sty`, not one-off styling in `main.tex`.

## Gotchas

- A frame that starts with a brace group takes it as the frame subtitle; start the body with a macro such as `\lead`.
- `\steps`, `\bullets` and `\pipeline` split items on commas. Wrap an item that contains a comma in braces: `{{one, two}, three}`.
- In a TikZ node, `\\` inside a brace group is an error. Break lines in `\nodetext` arguments and `\pipeline` details, which handle it; do not wrap node text in your own braces with a font change.
- TikZ `align=left` shrinks interword spaces at large font sizes; nodes with large text reset `\spaceskip` (see the title and section slides in `devdeck.sty`).
- Write `^` as `\caret`; `\^{}` renders wrong inside `\cmd`.
- In `\codeblock`, write `"` as `\textquotedbl{}` and braces as `\{ \}`.
- `\date{\today}` prints the build date. Set the presentation date before the final build.
- Images go in `figures/`. Convert an SVG with `rsvg-convert -f pdf`.

## Build and verify

`./check` builds `main.pdf`, fails on LaTeX errors or overfull boxes, and renders slides as PNG into a new directory each run (`./check 7` renders slide 7, `./check 7 9` slides 7 to 9).

A change is done when:

1. `./check` exits 0.
2. Every changed slide has been inspected as an image from that run.
