<div align="center">

# devdeck

[![Beamer theme](https://img.shields.io/badge/Beamer-theme-1F6FEB?labelColor=0D1117)](template/devdeck.sty)
![Slides: dark titles, light content](https://img.shields.io/badge/slides-dark%20titles%20%C2%B7%20light%20content-1F6FEB?labelColor=0D1117)
![Fonts: Fira Sans, Fira Mono](https://img.shields.io/badge/fonts-Fira%20Sans%20%C2%B7%20Fira%20Mono-1F6FEB?labelColor=0D1117)
[![Gallery: Italian, English](https://img.shields.io/badge/gallery-Italian%20%C2%B7%20English-1F6FEB?labelColor=0D1117)](template)
[![Components: panels, cards, metrics, pipelines, code, diagrams, schemas](https://img.shields.io/badge/components-panels%20%C2%B7%20cards%20%C2%B7%20metrics%20%C2%B7%20pipelines%20%C2%B7%20code%20%C2%B7%20diagrams%20%C2%B7%20schemas-1F6FEB?labelColor=0D1117)](template/devdeck.sty)
[![License: MIT](https://img.shields.io/badge/license-MIT-1F6FEB?labelColor=0D1117)](LICENSE)

A Beamer theme for presentations that look like developer documentation, and a command that starts a new presentation from it in seconds. The gallery of example slides is there to copy and adapt.

</div>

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

## License

[MIT](LICENSE)
