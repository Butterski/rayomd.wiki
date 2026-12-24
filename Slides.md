# Slides

*(since 6.1)* RayoMD writes decks in the Markdown of [Marp](https://marp.app) and
[Slidev](https://sli.dev) as PDF slides, as a PowerPoint file (PPTX) with real text, tables and
equations, or as an image a slide, without a browser or Node.js:

```sh
rayomd --export deck.md deck.pdf
rayomd --export deck.md deck.pptx
rayomd --export deck.md deck.png                      # deck-001.png, deck-002.png, ...
rayomd --export talk.md talk.pptx --slides=slidev
```

Two sample decks show everything below:
[`slides_marp.md`](https://github.com/Butterski/rayomd/blob/master/docs/slides_marp.md) and
[`slides_slidev.md`](https://github.com/Butterski/rayomd/blob/master/docs/slides_slidev.md).

## When a file is a deck

| | PDF, PNG | PPTX |
|---|---|---|
| `marp: true` in the front matter | slides | slides |
| no such line | pages | slides |
| `--slides`, `--slides=marp`, `--slides=slidev` | slides | slides |
| `--no-slides` | pages | slides |

EPUB, DOCX, ODT and HTML read a deck as an ordinary document. `--slides` takes one file, not a book,
and slides have no PDF/UA tags (both exit code 2). *(since 6.2)* A Slidev deck exported as pages gets a
note on standard error that `--slides` makes slides of it.

Without `--slides=marp` or `--slides=slidev` the file shows its syntax: `marp:` in the front matter, or
another key or theme only Marp has (`paginate`, `headingDivider`, `gaia`, …), is Marp's; Slidev's own keys there (`layout`, `transition`, `colorSchema`, `canvasWidth`, …), a line such
as `::right::` or a front matter inside the file is Slidev's; else it is read as Marp's. A document
without a `---` rule is divided at its level 1 and 2 headings, so any report gives a first set of slides.

## Marp

```markdown
---
marp: true
theme: gaia
paginate: true
footer: Quarterly review
---

<!-- _class: lead -->

# Quarterly review

---

![bg right:40%](charts/revenue.svg)

## Revenue

- Up **12 %** on last year
- Growth $g = \frac{Q_3 - Q_2}{Q_2}$

<!-- Mention the new office. -->
```

Rules (`---`, `***`, `___`) part the slides; with `headingDivider: 2` every heading of level 1 and 2
does too (a list, `[1, 3]`, names the levels).

**Directives** stand in the front matter or in a comment:

- of the deck: `theme` (`default`, `gaia`, `uncover`), `size` (`16:9`, `4:3`), `headingDivider`,
  `title`, `author`, `description`, `keywords`, `lang`;
- of a slide and all after it, or with a `_` of that slide alone (`<!-- _paginate: skip -->`):
  `paginate` (`true`, `false`, `hold`, `skip`), `header`, `footer`, `class` (`invert`; in gaia also
  `lead` and `gaia`), `backgroundColor`, `backgroundImage: url(a.png)`, `backgroundSize`, `color`.
  Headers and footers are text: images in them are left out.

**Pictures**: `![bg](a.png)` lies behind the slide (`cover`, the default, `contain`, `auto`, `50%`,
`w:300`, `h:200`), `![bg left](a.png)` or `![bg right:33%](a.png)` beside the text; several share the
place, one below the other with `vertical`. `![w:200](a.png)` and `![h:3em](a.png)` size a picture in
the text. Filters (`blur`, `sepia`, …) are left out.

`# <!-- fit --> Title` is as wide as the slide. A comment that is no directive is a speaker note.
As in Marp, a line break in a paragraph is a line break on the slide.

## Slidev

```markdown
---
theme: seriph
layout: cover
background: cover.jpg
---

# Talk

---
layout: two-cols
---

# Left

- What is said here

::right::

# Right

![A chart](chart.svg)
```

A line `---` parts the slides, the lines after it up to the next `---` are the slide's front matter.

- Of the deck: `theme` (`default`, `seriph`), `aspectRatio`, `canvasWidth`, `colorSchema: dark`,
  `defaults`, and the metadata.
- Of a slide: `layout` (`default`, `center`, `cover`, `intro`, `section`, `statement`, `fact`, `quote`,
  `two-cols`, `two-cols-header`, `image`, `image-left`, `image-right`, `iframe` and its two sides, whose
  address is shown as a link, `end`, `full`, `none`), `class` (`text-center`, `text-right`),
  `background`, `image`, `backgroundSize`, `zoom`, `hide`, `src`.
- `src: ./intro.md#2,4-6` puts the slides of another file there; the file must lie in the deck's folder.
- `<v-click>`, `<v-clicks>` and other components are left out and what they hold is shown, every step at
  once; of a magic-move block the last step. `<Toc>`, `<Link to="3">` and `[…](/3)` work; `<Youtube>` and
  `<Tweet>` are links. `/logo.png` is `public/logo.png`.
- The last comment of a slide is its note.

`--page-numbers` numbers the slides (in a Marp deck those that `paginate` leaves without a number).

## What a slide holds

All of [[Native Markdown Support]]: highlighted code, tables, formulas, [[Diagrams]], alerts, footnotes
(at the foot of the slide that refers to them first), HTML, links to a heading (`#agenda`) or a slide
(`#3`). A slide with more on it than fits is drawn smaller until it does, pictures and diagrams first,
and *(since 6.2)* a long list stands in two or three columns before its text gets small; code with long
lines is drawn smaller before its lines break. *(since 6.2)* Type, spaces, tables, quotes and lists are
the themes' own, measured against Marp's and Slidev's output, seriph in Times; a deck in any alphabet has
real bold, italic and monospaced letters where the system has such fonts.

*(after 6.2.1)* Persian, Arabic, Hebrew and Urdu stand at the right in a PDF and in PNG images, bullets, numbers, quotes and
tables with them; see [[Native Markdown Support]]. A PPTX leaves that to PowerPoint.

A slide is 960 × 540 points (16:9), 720 × 540 (4:3) or of the ratio `aspectRatio` gives; PNGs have
1920 × 1080 pixels at the default `--dpi=144`.

`--theme=FILE` (see [[Themes]]) gives slides the company's font, its colours in the light look and,
where the deck sets none, its header, footer and logo (*since 6.2* in a PPTX too); a PDF or PNG its cover,
*since 6.2* only before a deck without a title slide of its own. `--black-text` prints every slide black on white.
The deck decides its pages: style and margin words, `--page-size`, `--toc`, `--number-headings`,
`--page-break-before` and `--footnotes=page` have no effect.

## PowerPoint files

The slides stand where the PDF has them, as PowerPoint's own objects: the title and the text in
placeholders, bullets and automatic numbers, tables, code in its colours, pictures (an SVG or diagram
with a PNG for Office before 2019), links between slides, page numbers as fields, speaker notes under
their slides, and a master for each look of the deck, so that a slide added in PowerPoint matches.

Formulas are equations PowerPoint 2010 and later edits. Programs that do not read them there
(LibreOffice, Google Slides) show a picture of a display formula and, of one in a line, its letters
with raised and lowered scripts (6.1: its TeX). Text is in Arial, whose letters are as wide as the
Helvetica the layout measured, in seriph in Times New Roman, or in the theme's font; for other scripts PowerPoint picks its own font and may break lines elsewhere, which the text
boxes' shrinking takes up.

## Not supported

Style sheets (`style`, `<style>`, utility classes), theme packages and custom Marp themes, image
filters, Vue components, slide transitions, and Obsidian's note embeds in a deck (they are links).

The engineering contracts, with every rule and limit, are
[`native_slides.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_slides.md),
[`native_pptx.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_pptx.md) and
[`native_png.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_png.md).
