# versal: inline decorative letters for LaTeX

**Prominent letters that stay in their line, sized from the x-height, with presets and image versals**

<p align="center"> 
<img src="docs/versal-anatomy.png" alt="Anatomy of a versal in its line, with package options">
</p>

The **versal** package typesets a prominent letter inside a line of text, and sizes it from the x-height of the surrounding font. Key-value interface covers text and image versals, presets, post text styling, placement on the descender line, and the box that a versal reports to its line. Neighboring lines move apart only as far as required by the typesetting box. The package grew out of [initial](https://github.com/deltaquebec/initial), its sibling for dropped capitals, and inherits its small-capital post text from the [lettrine package](https://ctan.org/pkg/lettrine?lang=en).

🔗 [Overleaf](https://www.overleaf.com/project/6b1a260f725fc687d53502c7/share#19ac4d02dd4620a1d8ffb56ee0e041890d9f3267adca3b77)

Documentation:

- **[versal-primer.pdf](docs/versal-primer.pdf)**: user primer with drawings measured from the package at compile time, worked examples, and historical precedents

## Features

- **x-height sizing**: glyph height `T = s·x + b`, measured at each call, so a versal is harmonious with surrounding font;
- **cap-height scale**: `scale=1cap` brings the top level with the capitals of the text;
- **descender placement**: `bottom=descender` extends the letter to the descender line and leaves its top in place;
- **in-line layout**: the paragraph stays as set, and `cushion`, `depth`, and `smash` control how far neighboring lines move apart;
- **post text**: the rest of the word in small capitals, bold, italic, typewriter, or slanted, in any combination, with its own color;
- **hyphenation**: the rest of the word can still hyphenate after the versal;
- **image versals**: ornamental letters from any image format of the graphics driver, such as PDF, PNG, and JPG, scaled to the same height;
- **accessibility**: `actualtext` lays the letter over an image versal as invisible text, and tagged PDF marks the image as an artifact;
- **presets**: store reusable configurations under a name via `\newversal{name}{key=value,...}`, nested up to six levels;
- **font styling**: bold, italic, smallcaps, slanted, arbitrary font commands;
- **color and stretch**: any `xcolor` expression, with horizontal and vertical stretch factors;
- **document defaults**: set with `\SetKeys[versal]{...}` or through the `\versalDefault...` registers;
- **headings**: case changers such as `\MakeUppercase` pass the letter through unchanged; bookmarks retain it;
- **debug frame**: `box` draws the glyph box for adjusting offsets and clearance.


## Installation

```bash
# clone repository
git clone https://github.com/deltaquebec/versal.git

# copy .sty file to local texmf tree
mkdir -p ~/texmf/tex/latex/versal
cp versal/src/versal.sty ~/texmf/tex/latex/versal/

# update TeX filename database
texhash ~/texmf
```

Or place `versal.sty` in your project directory.


## Quick start

### Basic usage

```latex
\documentclass{article}
\usepackage{lmodern}
\usepackage{versal}

\begin{document}

\versal{O}[nce upon] a time, in a line of ordinary text.

\end{document}
```

The braces are for the prominent letter; trailing bracket is post text, in small capitals by default. The size rule needs a scalable font: under pdfLaTeX, the default Computer Modern comes in a short list of sizes, so load `lmodern` as above, or `fix-cm` before the class.

### Some uses

```latex
% versals on the special words of a sentence
\versal{W}e the \versal{P}eople of the \versal{U}nited \versal{S}tates

% red bold versal at three x-heights
\versal[scale=3, color=red, bold]{T}[hus] spake Zarathustra.

% top level with the capitals, bottom on the descender line
\versal[scale=1cap, bottom=descender]{M}ary, \versal[scale=1cap, bottom=descender]{M}ary, quite contrary.

% image versal
\versal[scale=4, actualtext=A]{ornamental-A.pdf}[nd] so it begins.

% preset for chapter openings
\newversal{chapter}{scale=4, color=blue, bold}
\versal[preset=chapter]{C}[hapter] one.

% post text in bold italic, with its own color
\versal[post=textbf textit, postcolor=red]{H}[ere be] dragons.

% document defaults
\SetKeys[versal]{scale=3, post=none}
```


## Reference

Keys apply from left to right, so a later key overrides an earlier one. Length keys take any LaTeX length; also accept the unit `descender`, the depth of p in the text font, as in `-descender`, `0.5descender`, or `descender+0.2pt`.

### Size and position

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `scale` | number | 2 | scale factor on the x-height; a value such as `1cap` counts cap heights of the text font |
| `bottom` | length | 0pt | depth of the versal's bottom below the baseline; the top stays in place |
| `voffset` | length | 0pt | vertical shift of the whole versal; positive values raise |
| `hoffset` | length | 0pt | space before the versal; survives a line break |
| `gap` | length | 0pt | kern after the versal |
| `cushion` | length | 0.2ex | reported space above the glyph box |
| `depth` | length | 0pt | reported space below the glyph box |
| `smash` | bool | false | report zero height and depth |

### Stretch

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `hstretch` | float | 1 | horizontal stretch |
| `vstretch` | float | 1 | vertical stretch |
| `stretch` | float | 1 | alias of `hstretch` |


### Typography

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `font` | command | none | font selection command, applied first |
| `bold` | bool | false | bold weight |
| `italic` | bool | false | italic shape; overrides `slanted` |
| `smallcaps` | bool | false | small caps |
| `slanted` | bool | false | slanted shape |
| `color` | color | none | versal color (empty = inherit) |

### Post text

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `post` | words | textsc | styling for post text (textsc; textbf; textit; texttt; textsl), in any combination; other words, such as none, are inert |
| `postcolor` | color | none | post text color (empty = inherit) |


### Accessibility

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `actualtext` | text | none | letter of an image versal, laid over it as invisible text; replaces the image when the file is missing |

### Presets and debugging

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `preset` | name | none | preset to apply at this position in the key list |
| `box` | bool | false | show debug frame around the glyph box |

## Size rule

```
T = s·x + b
```

`T` is the target height of the glyph, `s` the `scale`, `x` the x-height of the versal's font, and `b` the `bottom`. The defaults are `s = 2` and `b = 0pt`. A scale ending in `cap` replaces `x` with the height of H in the text font.

The package finds the font size in up to three passes. The first sets the letter at size `T` and measures its height `h₁`. The second sets it at `T²/h₁`, which brings the height to `T` wherever height grows in proportion to size. A family with several design sizes, such as Latin Modern, can change that proportion between the passes. When the second height `h₂` then misses `T` by more than `T/1000`, a third pass multiplies the size by `T/h₂`, and the closer of the last two results stands. An image versal skips the passes and scales to height `T`.

Line spacing follows the box that the versal reports:

```
height = max(H + v − b, 0) + c
depth  = max(D − v + b, 0) + d
```

`H` and `D` are the height and depth of the glyph box, `v` the `voffset`, `c` the `cushion`, and `d` the `depth`. With `smash`, both dimensions are 0pt.


## Provided commands

| Command | Description |
|---------|-------------|
| `\versal[options]{letter or image}[post]` | main command |
| `\newversal{name}{key=value,...}` | define a preset |
| `\SetKeys[versal]{key=value,...}` | set document defaults, within the current group |
| `\versalStyle` | font commands applied after the font keys (empty by default) |

### Default registers

| Register | Type | Key |
|----------|------|-----|
| `\versalDefaultScale` | macro | `scale` |
| `\versalDefaultBottom` | dimen | `bottom` |
| `\versalDefaultVoffset` | dimen | `voffset` |
| `\versalDefaultHoffset` | dimen | `hoffset` |
| `\versalDefaultGap` | dimen | `gap` |
| `\versalDefaultCushion` | dimen | `cushion` |
| `\versalDefaultDepth` | dimen | `depth` |
| `\ifversalDefaultSmash` | boolean | `smash` |
| `\versalDefaultHstretch` | macro | `hstretch` |
| `\versalDefaultVstretch` | macro | `vstretch` |
| `\versalDefaultColor` | macro | `color` |
| `\versalDefaultPost` | macro | `post` |
| `\versalDefaultPostColor` | macro | `postcolor` |
| `\versalDefaultActualText` | macro | `actualtext` |


## Dependencies

`graphicx`, `xcolor`

All dependencies are available in standard TeX distributions (TeX Live, MiKTeX). The package needs LaTeX 2022-11-01 or newer. Tagging is optional: the package calls the commands of `tagpdf` when they exist.


## Compatibility

**Supported engines and drivers:**

| Engine or driver | Image overlay | Tagged test suite |
|------------------|---------------|-------------------|
| pdfTeX | yes | passes |
| LuaTeX | yes | passes, artifact confirmed |
| XeTeX | yes | passes |
| dvipdfmx | yes, untested | untested |
| dvips, dvisvgm | omitted | untested |

Text versals work with every driver. The size rule needs a scalable font, since it sets the letter at sizes between the standard ones.

**Supported document classes:**
- a versal is an in-line box and is independent of the document class;
- the primer is set in `article`.

**Known limitations:**
- under pdfLaTeX, with the default Computer Modern, LaTeX substitutes the nearest available size and warns, unless `lmodern`, `fix-cm`, or another scalable font is loaded;
- the letter argument is typeset three times, or four when the third sizing pass runs, so a `\stepcounter` in it advances three or four times;
- under pdfTeX, a non-ASCII letter directly after the versal leaves the rest of the word unhyphenated;
- when the third pass lands in yet another design size, the glyph can miss its target height slightly;
- copied text can separate the letter from its word at a `gap` of 0.4pt or more, a `voffset` beyond ±1ex, or a large versal within a line;
- the dvips and dvisvgm drivers omit the `actualtext` overlay;
- headings with post text need `\texorpdfstring` for their bookmarks;
- defining a preset again replaces it.
- 
## Design philosophy

### Why a versal?

The `lettrine` package and my own `initial` reshape a paragraph around a letter that spans several lines. I wanted the other case: a prominent letter that stays inside its line, with a size that follows the text around it and a word that stays whole when the line is copied. The need came from my own worldbuilding documents, where proper names should stand out in running text.

The scribal versal, the German noun capital, and the Egyptian cartouche are historical inspirations: each marks an item inside running text. The name comes from Edward Johnston's *Writing & Illuminating, & Lettering* (1906), where versals mark the beginnings of verses and paragraphs and, by one of his rules, special words in the text.

The primer includes an extended historical section on these precedents, from the Mainz Psalter and the French court manuscripts to Luther's Bible and Champollion's cartouches; probably more than anyone needs for a LaTeX package, but it was interesting to research and write about!

### When to use another tool

- a dropped capital with the paragraph wrapped around it: `lettrine` or `initial`;
- an initial that hangs partly or wholly into the margin: the `lhang` key of `lettrine`;
- a frame around a whole word: `\fbox` or `tcolorbox`, since the `box` key here frames a single glyph for drafts;
- a one-off: `\fontsize` with a size picked by hand.

### What this does wrong

- kerning between the versal and the next letter is manual, through `gap`;
- the sizing passes repeat any side effect in the letter argument;
- a frame around a whole word, the cartouche case, remains an open problem;
- solo passion project; arithmetic errors happen!

## Contributing

Contributions welcome:

1. check existing issues before opening new ones;
2. include minimal working examples for bug reports;
3. follow existing code style;
4. test under pdfLaTeX, LuaLaTeX, and XeLaTeX.

## Future work

- [ ] tagging tests on a current TeX Live
- [ ] screen-reader tests of text and image versals
- [ ] a frame around a whole word, in the manner of a cartouche
- [ ] hyphenation before a non-ASCII letter under pdfTeX
- [ ] precedents outside the Latin script for the primer

## Citation

```bibtex
@misc{versal2026,
  author = {Quigley, Daniel},
  title = {Versal: Inline Decorative Letters for LaTeX},
  year = {2026},
  url = {https://github.com/deltaquebec/versal},
  note = {Public domain}
}
```

## Acknowledgments

This project draws conceptual inspiration from:

- **Edward Johnston**, *Writing & Illuminating, & Lettering* (1906)
- **Daniel Flipo**, the `lettrine` package

Special thanks to:
- the LaTeX community for feedback and testing;
- all contributors who have helped improve these packages.


## License

**Public domain**

`versal.sty` is in the public domain; use, modify, and distribute it as you like.


## Author

**Daniel Quigley**  
[dquigleydev@gmail.com](mailto:dquigleydev@gmail.com)  
[GitHub](https://github.com/deltaquebec)  
[Website](https://dquigley.dev)

---

**Version**: 1.14.0  
**Last updated**: December 2026  
**Status**: Active development
