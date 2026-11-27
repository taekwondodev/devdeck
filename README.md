# devdeck

A Beamer theme for presentations that look like developer documentation, and a command that starts a new presentation from it in seconds.

- Dark title and section slides, light content slides, Fira Sans and Fira Mono.
- Components for the usual technical slides: flows of panels, numbered features, cards, metrics, pipelines, code blocks, component, sequence and state diagrams, database schemas.
- A gallery of example slides, in Italian or English, to copy and adapt.

![Four slides of the English gallery: title, flow of panels, component diagram, state machine](docs/slides.png)

## Requirements

- A TeX distribution with pdfLaTeX and `latexmk`. A full TeX Live (or MacTeX) has every package; on a minimal one (BasicTeX, `texlive-latex-base`), install the rest:
  ```sh
  tlmgr install latexmk fira tcolorbox kvoptions
  ```
- poppler for `./check`: `brew install poppler` on macOS, `poppler-utils` on Debian and Ubuntu.
- bash and perl, present on macOS and Linux.

## Install

```sh
git clone https://github.com/taekwondodev/devdeck.git
cd devdeck
mkdir -p ~/.local/bin
ln -s "$PWD/bin/new-deck" ~/.local/bin/new-deck
```

The link puts `new-deck` on `PATH` if `~/.local/bin` is on it; otherwise run `bin/new-deck` from the clone.

To have an agent write a presentation, start it in this repository: `AGENTS.md` tells it how to create the deck and agree on the content with you.

## Usage

```sh
new-deck my-talk                      # asks language, title, subtitle, author, institution
new-deck --lang en --title "My talk" my-talk
cd my-talk
./check                               # build main.pdf, fail on overfull boxes, render slides as PNG
```

The new folder holds:

| File | What it is |
| --- | --- |
| `main.tex` | your presentation, starting as the gallery of example slides |
| `devdeck.sty` | the theme, copied: later theme changes do not touch this deck |
| `check` | build and render script; `./check 7` renders only slide 7 |
| `AGENTS.md` | design rules and gotchas for an agent editing the deck |
| `figures/` | images; convert SVG with `rsvg-convert -f pdf` |

Each example slide in `main.tex` follows a `devdeck:esempio` / `devdeck:example` comment that says what it is for. Keep the ones you need, adapt them, delete the rest.

## Accent color

The accent is the blue `1F6FEB`. To change it for one deck:

```latex
\usepackage[accent=8250DF,glow=B392F0]{devdeck}
```

`glow` is the lighter accent used on dark slides.

## Development

`bin/selftest` scaffolds an Italian and an English deck, builds both and prints where the slides were rendered. See `AGENTS.md` for the rules of this repository.

## License

[MIT](LICENSE)
