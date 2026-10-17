# Markdown-to-PDF Market Needs 2026-10-17

What people who turn Markdown into PDF ask for, read from the issue trackers, forums and documentation
of the tools they use, and what that means for the `rayomd` engine and CLI and for RayoMD GUI. This is
about needs, not speed; speed, memory and install size are in
[[Markdown-to-PDF Comparison 2026-10-13]] and the speed comparisons before it.

All sources were read on **2026-10-17**; every count below is as of that day.

## Scope and method

**Products surveyed.** Pandoc ([jgm/pandoc](https://github.com/jgm/pandoc/issues)) with
pandoc-crossref; md-to-pdf ([simonhaenisch/md-to-pdf](https://github.com/simonhaenisch/md-to-pdf/issues));
markdown-pdf ([alanshaw/markdown-pdf](https://github.com/alanshaw/markdown-pdf/issues)); the VS Code
extensions Markdown PDF ([yzane/vscode-markdown-pdf](https://github.com/yzane/vscode-markdown-pdf/issues))
and Markdown Preview Enhanced (MPE,
[shd101wyy/vscode-markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues));
VS Code itself ([microsoft/vscode](https://github.com/microsoft/vscode/issues)); mdBook
([rust-lang/mdBook](https://github.com/rust-lang/mdBook/issues)) and mdbook-pdf
([HollowMan6/mdbook-pdf](https://github.com/HollowMan6/mdbook-pdf/issues)); Obsidian
([forum.obsidian.md](https://forum.obsidian.md/)) and the Better Export PDF plugin
([l1xnan/obsidian-better-export-pdf](https://github.com/l1xnan/obsidian-better-export-pdf/issues)); Typora
([typora/typora-issues](https://github.com/typora/typora-issues/issues)); Joplin
([laurent22/joplin](https://github.com/laurent22/joplin/issues),
[discourse.joplinapp.org](https://discourse.joplinapp.org/)); Zettlr
([Zettlr/Zettlr](https://github.com/Zettlr/Zettlr/issues) and its Discussions); Logseq
([logseq/logseq](https://github.com/logseq/logseq/issues), [discuss.logseq.com](https://discuss.logseq.com/));
MarkText ([marktext/marktext](https://github.com/marktext/marktext/issues)); Marp
([marp-team/marp-cli](https://github.com/marp-team/marp-cli/issues),
[marp-team/marp-vscode](https://github.com/marp-team/marp-vscode/issues)); Quarto
([quarto-dev/quarto-cli](https://github.com/quarto-dev/quarto-cli/issues) and its Discussions); Typst
([typst/typst](https://github.com/typst/typst/issues)) and the Markdown-in-Typst package cmarker
([SabrinaJewson/cmarker.typ](https://github.com/SabrinaJewson/cmarker.typ/issues)); WeasyPrint
([Kozea/WeasyPrint](https://github.com/Kozea/WeasyPrint/issues)); the MkDocs PDF plugins
([orzih/mkdocs-with-pdf](https://github.com/orzih/mkdocs-with-pdf/issues),
[zhaoterryy/mkdocs-pdf-export-plugin](https://github.com/zhaoterryy/mkdocs-pdf-export-plugin/issues),
[adrienbrignon/mkdocs-exporter](https://github.com/adrienbrignon/mkdocs-exporter/issues)) and MkDocs itself;
Docusaurus ([facebook/docusaurus](https://github.com/facebook/docusaurus/issues)) and docs-to-pdf
([jean-humann/docs-to-pdf](https://github.com/jean-humann/docs-to-pdf/issues)); GitBook
([GitbookIO/gitbook](https://github.com/GitbookIO/gitbook/issues)); grip
([joeyespo/grip](https://github.com/joeyespo/grip/issues)); md2pdf
([jmaupetit/md2pdf](https://github.com/jmaupetit/md2pdf/issues)); Mermaid and mermaid-cli
([mermaid-js/mermaid](https://github.com/mermaid-js/mermaid/issues),
[mermaid-js/mermaid-cli](https://github.com/mermaid-js/mermaid-cli/issues)); and HedgeDoc/CodiMD
([hedgedoc/hedgedoc](https://github.com/hedgedoc/hedgedoc/issues),
[hackmdio/codimd](https://github.com/hackmdio/codimd/issues)), found through their PDF-export issues.

**Demand measures.**

- GitHub: the authenticated `gh api search/issues` endpoint, sorted by reactions. Each repository was
  queried as a whole where it is about PDF (Markdown PDF, md-to-pdf, mdbook-pdf, markdown-pdf), and
  with `pdf`/`export` keywords where it is not. Across all repositories, title queries were run for each
  theme (for example `mermaid in:title`, `"page break" in:title`, `"PDF/UA" in:title`). Counts are given
  as 👍, comments, state and the year opened.
- Discourse forums: the topic JSON (`/t/<id>.json`), giving likes, posts and views. Logseq exposes
  feature-request votes (`vote_count`); Obsidian does not, so likes stand in for votes there.
- Documentation: what a tool supports is taken from its own docs, README or changelog.

The numbers are not comparable across trackers. VS Code's tracker has a far larger audience than
md-to-pdf's, and old issues collect more reactions. Keyword search also brings in issues unrelated to
export; those were left out by reading their titles.

**RayoMD baseline.** RayoMD 5.0.0 (`VERSION`): the [README](https://github.com/Butterski/rayomd#features)
sections *Features* and *Boundaries*, AGENTS.md *Product Goal* and *Current Feature Surface*,
[[Native Markdown Support]] and [[Themes]]. RayoMD GUI 1.1.1: the
[README](https://github.com/Butterski/rayomd-gui#features) sections *Features* and *Boundaries*, and
AGENTS.md *Product Goal*.

A few behaviours were checked by exporting small files with a local `rayomd 5.0.0` build
(`build/linux/rayomd --export`) and reading the uncompressed content streams; these are marked
**(observed)**:

- a 300-character code line wraps onto several lines;
- a 25-column pipe table is squeezed to the text width, cutting words by character;
- `<div style="page-break-after: always;"></div>` gives no page break, while `<!-- pagebreak -->` does;
- `[[Other#Heading]]`, `==mark==`, `> [!note] Title` and a `Term` / `: def` pair all print as written;
- a soft line break between two CJK characters becomes a space;
- two exports of the same file one second apart are byte-identical, with no `/CreationDate`.

Estimates of implementation size are the author's and are marked [INFERENCE]: **S** is days, **M** is
weeks, **L** is months of one developer.

**Unreachable.**

- **pandoc-discuss** (Google Groups) renders its threads with JavaScript; none were read.
- **PDF Association pages** on PDF/UA-2, Well-Tagged PDF and the Matterhorn Protocol answered HTTP 403.
- **help.obsidian.md** renders with JavaScript; its source in
  [obsidianmd/obsidian-help](https://github.com/obsidianmd/obsidian-help/blob/master/en/Linking%20notes%20and%20files/PDFs.md)
  was read instead.
- **GitHub Community discussions** are not covered by the issue search API, so github.com feedback
  threads are not included.

## Needs by theme

Each theme gives what users ask for, the evidence with its counts, which tools already do it according
to their own docs, and where RayoMD stands.

### Diagrams (Mermaid, PlantUML, Graphviz)

**Ask.** Diagrams written in fenced blocks, Mermaid above all, should come out in the PDF as they do in
the preview.

**Evidence.**

- **Typora:** the merged "other diagrams" request [typora-issues#1138](https://github.com/typora/typora-issues/issues/1138)
  (126 👍, 196 comments, open, 2018) has the most comments of any Typora issue the `pdf`/`export`
  searches returned; it lists PlantUML, Graphviz, charts and more.
- **Mermaid in Markdown PDF:** [vscode-markdown-pdf#342](https://github.com/yzane/vscode-markdown-pdf/issues/342)
  (37 👍, 22 comments, closed as completed, 2023) and
  [vscode-markdown-pdf#30](https://github.com/yzane/vscode-markdown-pdf/issues/30) (33 👍, 7 comments,
  closed as completed, 2017).
- **Mermaid elsewhere:**
  - [grip#355](https://github.com/joeyespo/grip/issues/355): 39 👍, 3 comments, open, 2022.
  - [typst#161](https://github.com/typst/typst/issues/161): 40 👍, 3 comments, closed as not planned, 2023.
  - [joplin#163](https://github.com/laurent22/joplin/issues/163): 28 👍, 17 comments, closed as completed, 2018.
  - [docusaurus#1258](https://github.com/facebook/docusaurus/issues/1258): 28 👍, 31 comments, closed as completed, 2019.
  - [mdBook#762](https://github.com/rust-lang/mdBook/issues/762): 6 👍, 7 comments, open, 2018.
  - [md-to-pdf#342](https://github.com/simonhaenisch/md-to-pdf/issues/342): 8 👍, open, 2025; the
    most-reacted md-to-pdf issue.
- **VS Code:** Mermaid previews became built in with
  [vscode#293028](https://github.com/microsoft/vscode/issues/293028) (28 👍, 8 comments, closed as
  completed, 2026). [INFERENCE] VS Code users will now expect Mermaid in exported PDFs as well.
- **Obsidian:** "Error in Export to PDF for Mermaid diagrams" has 30 likes, 22 posts and 4,673 views
  (closed bug, [forum.obsidian.md](https://forum.obsidian.md/t/error-in-export-to-pdf-for-mermaid-diagrams/103994)).
  A thread on Mermaid charts overflowing the page has 6,029 views
  ([forum.obsidian.md](https://forum.obsidian.md/t/prevent-mermaid-charts-from-overflowing-the-page-in-export-to-pdf/13381)).
- **PlantUML:**
  - [joplin#1458](https://github.com/laurent22/joplin/issues/1458): 29 👍, 15 comments, closed as completed, 2019.
  - [vscode-markdown-pdf#92](https://github.com/yzane/vscode-markdown-pdf/issues/92): 22 👍, 6 comments, closed as completed, 2018.
  - [typora-issues#297](https://github.com/typora/typora-issues/issues/297): 21 👍, 23 comments, closed as completed, 2016.
  - [mdBook#839](https://github.com/rust-lang/mdBook/issues/839): 10 👍, 5 comments, open, 2018.
- **Graphviz:** [mdBook#730](https://github.com/rust-lang/mdBook/issues/730) (4 👍, 6 comments, open, 2018).
- **The browser dependency is itself a complaint:**
  - [mermaid-cli#750](https://github.com/mermaid-js/mermaid-cli/issues/750) "Why does Mermaid CLI
    require a browser for image generation?" (6 👍, 1 comment, open, 2024).
  - [quarto-cli#10961](https://github.com/quarto-dev/quarto-cli/issues/10961), Mermaid rendering to PDF
    broken with Quarto's Chromium (43 comments, closed as completed, 2024).
  - [quarto-cli#14166](https://github.com/quarto-dev/quarto-cli/issues/14166), Mermaid PDF failing in
    GitLab CI (open, 2026).

**Who satisfies it.** Every surveyed tool whose documentation describes Mermaid in a PDF runs it in a
browser.

- **Mermaid itself** is "a JavaScript based diagramming and charting tool" that renders definitions into
  SVG in the page ([mermaid.js.org](https://mermaid.js.org/intro/)).
- **mermaid-cli** depends on puppeteer ([README](https://github.com/mermaid-js/mermaid-cli#readme)).
- **Quarto** uses "the Chrome or Edge web browser to create a high-quality PNG" for PDF output
  ([quarto.org](https://quarto.org/docs/authoring/diagrams.html)).
- **Markdown PDF** loads Mermaid from `https://unpkg.com/mermaid/dist/mermaid.min.js` and PlantUML from
  `http://www.plantuml.com/plantuml` by default
  ([README](https://github.com/yzane/vscode-markdown-pdf#readme)).
- **MPE** documents Mermaid, PlantUML ("Java is required"), GraphViz, Vega and Kroki, and warns that
  "some diagrams don't work well with file exports such as PDF"
  ([diagrams.md](https://github.com/shd101wyy/markdown-preview-enhanced/blob/master/docs/diagrams.md)).
- **PlantUML** "requires Java" ([plantuml.com](https://plantuml.com/starting)).
- **Kroki** offers one HTTP API for many diagram languages ([kroki.io](https://kroki.io/)).

Pre-rendered Mermaid SVG does not get around the browser either: its labels are HTML in
`foreignObject`. The request to replace that, [mermaid#2688](https://github.com/mermaid-js/mermaid/issues/2688)
(24 👍), was closed on 2025-10-17 as a duplicate, and a maintainer wrote on 2025-10-20 that Mermaid
"uses a browser based svg renderer". Typst declined to draw such SVGs
([typst#1421](https://github.com/typst/typst/issues/1421), 25 👍, closed as not planned).

**RayoMD.** It has no diagram support. A `mermaid` fence prints as code, and an SVG that needs scripts
or HTML (Mermaid's) shows its alt text. Graphviz, matplotlib, Vega-Lite and Plotly SVG files "draw
close to a browser" (README *Features › Images*; [[Native Markdown Support]] *SVG images*).

### Math

**Ask.** LaTeX math in the PDF, typeset rather than shown as source, with numbering and macros.

**Evidence.**

- **Markdown PDF:** [vscode-markdown-pdf#21](https://github.com/yzane/vscode-markdown-pdf/issues/21)
  "how to export pdf with latex" (51 👍, 25 comments) is that repository's most-reacted issue, ahead of
  [vscode-markdown-pdf#276](https://github.com/yzane/vscode-markdown-pdf/issues/276) "Math support"
  (31 👍).
- **Typora:** [typora-issues#888](https://github.com/typora/typora-issues/issues/888) asks for KaTeX
  (36 👍, open, 2017).
- **Numbering:** [typst#380](https://github.com/typst/typst/issues/380) (100 👍, open) and
  [MPE#67](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/67) (5 👍, open).
- **Macros:** [Zettlr#1079](https://github.com/Zettlr/Zettlr/issues/1079) asks for `\newcommand` shared
  across blocks (8 👍, open), and [Zettlr#1966](https://github.com/Zettlr/Zettlr/issues/1966) is a math
  wishlist (12 👍, open).
- **Obsidian:** export bugs are about lost formulas: math missing unless the note was scrolled first
  ([forum.obsidian.md](https://forum.obsidian.md/t/math-is-not-rendered-correctly-in-pdf-export-if-the-document-is-not-fully-scrolled-before/112212),
  2026, open), and formulas in tables not rendered
  ([forum.obsidian.md](https://forum.obsidian.md/t/cannot-render-latex-formula-in-table-in-exported-pdf-while-it-can-be-seen-in-editor/78638)).

**Who satisfies it.**

- **Markdown PDF:** KaTeX in Node, "no network access is required"
  ([README](https://github.com/yzane/vscode-markdown-pdf#readme)).
- **MPE:** KaTeX or MathJax ([math.md](https://github.com/shd101wyy/markdown-preview-enhanced/blob/master/docs/math.md)).
- **Pandoc, Quarto, Typst:** through LaTeX or Typst.
- **md-to-pdf:** MathJax only as a user-built example
  ([README](https://github.com/simonhaenisch/md-to-pdf#readme)).

**RayoMD.** It has math: a TeX subset typeset natively, also in tables, headings and PDF/A, with
`\tag{…}` and the `align`, `cases` and matrix environments (README *Features › Math*;
`docs/development/native_math.md`). Missing:

- `\newcommand` macros;
- automatic equation numbering with `\label`/`\eqref` (README *Boundaries*);
- real `\mathsf`/`\mathfrak` faces;
- typeset formulas under `--pdfua`, which shows them as TeX source (README *Features › Compression,
  archiving and accessibility*).

### Fonts: CJK, right-to-left scripts, emoji

**Ask.** Every script and emoji the source contains should appear in the PDF, without tofu or a
reversed line.

**Evidence.**

- **Emoji:**
  - [typst#144](https://github.com/typst/typst/issues/144) "Emoji do not render in PDFs" (44 👍,
    26 comments, closed as completed, 2023).
  - [mdBook#771](https://github.com/rust-lang/mdBook/issues/771), emoji shortcodes (19 👍, open).
  - [gitbook#1120](https://github.com/GitbookIO/gitbook/issues/1120) (16 👍).
  - Obsidian "Emoji in headings aren't displayed in PDF exports" (11 likes, 3,236 views,
    [forum.obsidian.md](https://forum.obsidian.md/t/emoji-in-headings-arent-displayed-in-pdf-exports/68482)).
- **CJK:**
  - [typst#792](https://github.com/typst/typst/issues/792) asks that a line break between Chinese or
    Japanese characters in the source not become a space (64 👍, 36 comments, closed as completed). CSS
    leaves this rule "UA-defined"
    ([CSS Text 3 §4.1.3](https://www.w3.org/TR/css-text-3/#line-break-transform)).
  - Missing-glyph reports: Obsidian dropping Chinese on macOS
    ([forum.obsidian.md](https://forum.obsidian.md/t/built-in-pdf-export-drops-chinese-characters-on-macos-unless-a-cjk-font-is-forced/113392))
    and [typst#2032](https://github.com/typst/typst/issues/2032).
  - [pandoc#7509](https://github.com/jgm/pandoc/issues/7509), a CJK font taking over smart quotes under
    XeLaTeX (21 comments, open).
- **RTL:**
  - [joplin#3991](https://github.com/laurent22/joplin/issues/3991): 16 👍, 46 comments, open.
  - [typora-issues#1696](https://github.com/typora/typora-issues/issues/1696): 10 👍, 20 comments, open.
  - [WeasyPrint#106](https://github.com/Kozea/WeasyPrint/issues/106): 31 comments, open since 2013.
  - [mdBook#2316](https://github.com/rust-lang/mdBook/issues/2316).
  - Arabic justification [typst#195](https://github.com/typst/typst/issues/195) (9 👍, open).
  - The editor-side [vscode#11770](https://github.com/microsoft/vscode/issues/11770) (310 👍, 193
    comments, open) shows how many people write RTL text, though it is not about PDF.

**Who satisfies it.**

- **Pandoc:** `CJKmainfont` with xeCJK or luatexja, and bidirectional text where "only the xelatex
  engine is fully supported" ([MANUAL](https://pandoc.org/MANUAL.html#language-variables)).
- **Browser-based tools** get shaping and bidi from Chromium.
- **Typst** fixed emoji in [typst#144](https://github.com/typst/typst/issues/144).

**RayoMD.**

- **CJK: has it.** Unicode text uses an embedded subset of a system font, Noto Sans CJK first for
  Chinese, Japanese and Korean (README *Features › Markdown*). A soft line break between CJK
  characters becomes a space (observed).
- **Fallback is per document, not per glyph.** A document "is drawn in one font"
  (`src/core/tiny_pdf.cpp`, comment above `kFallbackFontNames`). [INFERENCE] Mixed scripts need one
  font that covers them all.
- **Emoji: missing.** Common status emoji become "normalized fallback text" ([[Native Markdown Support]]).
- **RTL: missing.** "Arabic and Hebrew are drawn left to right, unshaped" (README *Boundaries*).

### Page layout: page breaks, headers and footers, page numbers, margins, orientation, columns

**Ask.** Users want to control where pages break, page numbers, headers and footers with title, date
and logo, paper size, margins and landscape. Fewer ask for landscape on one page only, or for columns.

**Evidence.**

- **Page breaks:**
  - The Obsidian help thread "Page breaks for PDFs" has **79,783 views** and 49 likes
    ([forum.obsidian.md](https://forum.obsidian.md/t/page-breaks-for-pdfs/13107)). Its answer is
    `<div style="page-break-after: always;"></div>`; one reply says filling a long note with HTML code
    for every page break "doesnt seem like a solution" (posts 2 and 4).
  - Joplin "How to create a new page for PDF export" has 13 likes and 7,432 views
    ([discourse.joplinapp.org](https://discourse.joplinapp.org/t/how-to-create-a-new-page-for-pdf-export/11322)).
  - Trackers: [typora-issues#118](https://github.com/typora/typora-issues/issues/118) "Add page breaks
    and header/footer/page number" (49 👍, closed as completed, 2016);
    [pandoc#1934](https://github.com/jgm/pandoc/issues/1934) (21 👍, 36 comments, open since 2015);
    [marktext#355](https://github.com/marktext/marktext/issues/355); and the request to keep a heading
    with what follows it, [MPE#1163](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/1163).
  - Typst users ask for hints about good and bad break positions
    ([typst#558](https://github.com/typst/typst/issues/558), 22 👍).
- **Page numbers:**
  - Obsidian "Add page numbers to PDF export": 51 likes, 11,996 views
    ([forum.obsidian.md](https://forum.obsidian.md/t/add-page-numbers-to-pdf-export/32525)).
  - [typora-issues#608](https://github.com/typora/typora-issues/issues/608): 22 👍.
  - [marktext#1746](https://github.com/marktext/marktext/issues/1746): 11 👍, open.
- **Headers and footers:**
  - [vscode-markdown-pdf#210](https://github.com/yzane/vscode-markdown-pdf/issues/210), date format in
    the header (19 👍, open).
  - [vscode-markdown-pdf#191](https://github.com/yzane/vscode-markdown-pdf/issues/191), header image
    (8 👍, open).
  - [obsidian-better-export-pdf#195](https://github.com/l1xnan/obsidian-better-export-pdf/issues/195),
    no header on the first page (2 👍).
  - Joplin "Print header/footer" (7 likes,
    [discourse.joplinapp.org](https://discourse.joplinapp.org/t/print-header-footer/1581)).
- **Paper, margins, orientation:**
  - [typora-issues#998](https://github.com/typora/typora-issues/issues/998), page options for export
    and print (26 👍, closed as completed).
  - Joplin landscape "for wide tables" (11 posts, 1,981 views,
    [discourse.joplinapp.org](https://discourse.joplinapp.org/t/export-to-pdf-in-landscape/2124)).
  - One page or one table in landscape:
    [vscode-markdown-pdf#247](https://github.com/yzane/vscode-markdown-pdf/issues/247) (4 👍, closed as
    not planned) and [mkdocs-with-pdf#87](https://github.com/orzih/mkdocs-with-pdf/issues/87).
  - One long page with no breaks:
    [vscode-markdown-pdf#381](https://github.com/yzane/vscode-markdown-pdf/issues/381) (8 👍, open).
- **Columns:** demand is low.
  [vscode-markdown-pdf#159](https://github.com/yzane/vscode-markdown-pdf/issues/159) (2 👍),
  [typora-issues#3349](https://github.com/typora/typora-issues/issues/3349) (4 👍), and an Obsidian
  CSS recipe (8 likes, [forum.obsidian.md](https://forum.obsidian.md/t/column-layout-for-pdf-export-via-css/63281)).

**Who satisfies it.**

- **Typora:** paper size and margins, "Page Break Between Top Headings", and headers/footers with
  `${title}`, `${author}`, `${pageNo}` and `${pageCount}`, overridable per file in YAML
  ([support.typora.io](https://support.typora.io/Export/)).
- **md-to-pdf:** a `page-break` class, Puppeteer header and footer templates whose "font-size defaults
  to 1pt", and margins through `pdf_options` ([README](https://github.com/simonhaenisch/md-to-pdf#readme)).
- **Markdown PDF:** orientation, margins and header/footer templates
  ([README](https://github.com/yzane/vscode-markdown-pdf#readme)).
- **WeasyPrint:** the CSS paged-media margin boxes
  ([docs](https://doc.courtbouillon.org/weasyprint/stable/api_reference.html)).
- **Quarto/Typst:** `columns` and `page-numbering` ([quarto.org](https://quarto.org/docs/output-formats/typst.html)).
- **Obsidian** offers only the file name as title, page size, landscape, three margin presets and a
  downscale percentage. Its help lists no headers, footers or page numbers
  ([help source](https://github.com/obsidianmd/obsidian-help/blob/master/en/Linking%20notes%20and%20files/PDFs.md)).

**RayoMD.**

- **Has:** page breaks with `\pagebreak`, `\newpage` and `<!-- pagebreak -->`; a heading never ends a
  page ([[Native Markdown Support]]).
- **Has:** sizes A3, A4, A5, Letter, Legal, landscape or any `WIDTHxHEIGHT`; margins as presets or
  lengths; "N / M" page numbers (README *Features › Page layout*).
- **Has:** headers and footers with `{title}`, `{author}`, `{subject}`, `{date}`, `{page}`, `{pages}`
  and `{logo}`, through a theme file ([[Themes]]).
- **Missing:** the CSS page-break idiom that Obsidian, Typora and mdbook-pdf users are told to write
  (observed); a "break before every top heading" option; landscape for one section; columns;
  per-page header rules such as no header on the first page.

### Navigation: table of contents, bookmarks, internal links, heading numbering

**Ask.** A TOC with page numbers, PDF bookmarks built from the headings, clickable internal links, and
numbered headings.

**Evidence.**

- **Internal links:** the top Obsidian export request is "PDF export: Make links within same document
  functional", with **310 likes**, 88 posts and 21,286 views, open
  ([forum.obsidian.md](https://forum.obsidian.md/t/pdf-export-make-links-within-same-document-functional/16384)).
  Joplin "hyperlinks inactive" has 25 posts
  ([discourse.joplinapp.org](https://discourse.joplinapp.org/t/note-export-to-pdf-hyperlinks-inactive/2126)).
  Links between files of a combined PDF also break:
  [mkdocs-pdf-export-plugin#43](https://github.com/zhaoterryy/mkdocs-pdf-export-plugin/issues/43)
  (16 comments) and [mkdocs-exporter#52](https://github.com/adrienbrignon/mkdocs-exporter/issues/52).
- **Bookmarks:**
  - Obsidian "use headings as bookmarks in the PDF": 147 likes, 12,747 views
    ([forum.obsidian.md](https://forum.obsidian.md/t/export-to-pdf-export-should-include-a-document-toc-use-headings-as-bookmarks-in-the-pdf-table-of-content/9282)).
  - [vscode-markdown-pdf#109](https://github.com/yzane/vscode-markdown-pdf/issues/109) "TOC to
    PDF-bookmarks": 13 👍, open.
  - [mdBook#1817](https://github.com/rust-lang/mdBook/issues/1817).
  - [marktext#3357](https://github.com/marktext/marktext/issues/3357).
  - Joplin "Export PDF with Bookmarks" (6 likes,
    [discourse.joplinapp.org](https://discourse.joplinapp.org/t/export-pdf-with-bookmarks/22114)).
  - [Zettlr#6552](https://github.com/Zettlr/Zettlr/issues/6552) (2026).
- **TOC:**
  - [md-to-pdf#74](https://github.com/simonhaenisch/md-to-pdf/issues/74): 5 👍, 14 comments, open.
  - [mkdocs-exporter#24](https://github.com/adrienbrignon/mkdocs-exporter/issues/24): 13 👍, open.
  - [gitbook#1223](https://github.com/GitbookIO/gitbook/issues/1223), TOC with page numbers: 14 👍.
- **Heading numbering:**
  - [marktext#1275](https://github.com/marktext/marktext/issues/1275): 32 👍, 17 comments, open.
  - [mdBook#723](https://github.com/rust-lang/mdBook/issues/723): 13 👍, open.
  - [md-to-pdf#10](https://github.com/simonhaenisch/md-to-pdf/issues/10).

**Who satisfies it.**

- **Pandoc:** `--toc`, `--toc-depth` and `-N/--number-sections` ([MANUAL](https://pandoc.org/MANUAL.html#option--number-sections)).
- **Quarto:** `toc` and `number-sections` ([quarto.org](https://quarto.org/docs/output-formats/pdf-basics.html)).
- **mkdocs-with-pdf:** heading numbers h1–h3 ([README](https://github.com/orzih/mkdocs-with-pdf#readme)).
- **Bookmarks:** Marp's `--pdf-outlines` ([README](https://github.com/marp-team/marp-cli#readme)) and
  mdbook-pdf's `generate-document-outline` ([README](https://github.com/HollowMan6/mdbook-pdf#readme)).

**RayoMD.**

- **Has:** headings become bookmarks and `#anchor` targets; links are clickable; a `[TOC]`, or
  `--toc` with `--toc-depth`, gives dot leaders, page numbers and links (README *Features › Markdown*,
  *Tables of contents*).
- **Has:** links between files of a book stay links (README *Features › Books*).
- **Missing:** heading numbering.

### Figures, captions, cross-references and citations

**Ask.** Captions under images and tables, numbered figures and tables, references to them, and
bibliographies.

**Evidence.**

- **Cross-references:** [pandoc#813](https://github.com/jgm/pandoc/issues/813) "internal links to
  tables and figures and headers" (68 👍, **155 comments**, open since 2013).
- **Captions:**
  - [typora-issues#379](https://github.com/typora/typora-issues/issues/379), captions for figures
    (33 👍, closed as completed).
  - [typora-issues#249](https://github.com/typora/typora-issues/issues/249), image size and
    auto-numbered captions (25 👍, open).
  - [typst#1295](https://github.com/typst/typst/issues/1295), short captions for the outline (43 👍).
  - [pandoc#673](https://github.com/jgm/pandoc/issues/673), captions for code blocks.
- **Citations:**
  - [typora-issues#912](https://github.com/typora/typora-issues/issues/912) "Support academic
    referencing" (**120 👍**, 44 comments, open).
  - [typora-issues#294](https://github.com/typora/typora-issues/issues/294) (23 👍).
  - [hedgedoc#2873](https://github.com/hedgedoc/hedgedoc/issues/2873) (15 👍, open).
  - [typst#1097](https://github.com/typst/typst/issues/1097), multiple bibliographies (90 👍).
  - Obsidian "Exporting with citations" (22 likes, 6,435 views,
    [forum.obsidian.md](https://forum.obsidian.md/t/exporting-with-citations/75428)).

**Who satisfies it.**

- **Pandoc:** citations with `--citeproc` and CSL styles from BibTeX, BibLaTeX or CSL JSON/YAML
  ([MANUAL](https://pandoc.org/MANUAL.html#citations)).
- **pandoc-crossref:** numbers "figures, equations, tables and cross-references to them"
  ([docs](https://lierdakil.github.io/pandoc-crossref/)).
- **Quarto:** cross-references and Typst or CSL bibliographies
  ([quarto.org](https://quarto.org/docs/output-formats/typst.html)).
- **cmarker:** supports `[@foo]` citations inside Typst
  ([Typst Universe](https://typst.app/universe/package/cmarker/)).

**RayoMD.**

- **Has:** `<figure>`/`<figcaption>` HTML ([[Native Markdown Support]] *HTML in Markdown*) and
  footnotes linked both ways.
- **Missing:** Markdown captions, numbering and cross-references.
- **Citations:** listed as a non-goal (README *Boundaries*).

### Code blocks

**Ask.** Readable, printable code: highlighting for the language, line numbers, highlighted lines,
long lines that do not run off the page, and light backgrounds when printed.

**Evidence.**

- **Line numbers:**
  - [typst#352](https://github.com/typst/typst/issues/352): 35 👍.
  - [marktext#2605](https://github.com/marktext/marktext/issues/2605): 4 👍, 9 comments.
  - [MPE#727](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/727): line numbers
    starting at a chosen value.
- **Highlighted lines:** [typora-issues#1349](https://github.com/typora/typora-issues/issues/1349)
  (17 👍, 15 comments, open).
- **Wrapping:** [joplin#1343](https://github.com/laurent22/joplin/issues/1343) "long code lines don't
  wrap when notes are printed" (10 comments) and code blocks split across pages
  ([marktext#2609](https://github.com/marktext/marktext/issues/2609)).
- **Printability:**
  - Washed-out inline code: [vscode-markdown-pdf#103](https://github.com/yzane/vscode-markdown-pdf/issues/103)
    (15 👍, open).
  - Dark code backgrounds print badly: Joplin
    ([discourse.joplinapp.org](https://discourse.joplinapp.org/t/how-to-make-joplin-codes-printable/27820)).
  - An Obsidian code-block accessibility request
    ([forum.obsidian.md](https://forum.obsidian.md/t/accessibility-issues-with-code-blocks-in-exported-pdfs/60590)).
- **Highlighter quality:** [markdown-pdf#198](https://github.com/alanshaw/markdown-pdf/issues/198)
  (15 👍) and [mdBook#2467](https://github.com/rust-lang/mdBook/issues/2467) (11 👍).

**Who satisfies it.**

- **Pandoc:** a highlighter for LaTeX/PDF and Typst ([MANUAL](https://pandoc.org/MANUAL.html#syntax-highlighting)).
- **md-to-pdf:** `--highlight-style` ([README](https://github.com/simonhaenisch/md-to-pdf#readme)).
- **Markdown PDF:** highlight.js styles ([README](https://github.com/yzane/vscode-markdown-pdf#readme)).
- **Quarto/LaTeX:** highlighting themes ([quarto.org](https://quarto.org/docs/output-formats/pdf-basics.html)).

**RayoMD.**

- **Has:** 29 languages in GitHub's light theme; `--no-highlight` (README *Features › Code
  highlighting*).
- **Has:** long code lines wrap (observed).
- **Missing:** line numbers, highlighted lines, other colour themes.

### Images

**Ask.** Size control, captions, SVG drawn sharply, remote images, and images embedded in the file.

**Evidence.**

- **Embedding and Base64:** [typora-issues#88](https://github.com/typora/typora-issues/issues/88) "Better
  Base64 Support (embed, export)" (67 👍, 52 comments, open).
- **Sizing:** [typora-issues#249](https://github.com/typora/typora-issues/issues/249) (25 👍),
  [md2pdf#18](https://github.com/jmaupetit/md2pdf/issues/18), and Obsidian image size in export
  ([forum.obsidian.md](https://forum.obsidian.md/t/export-pdf-embedded-image-size/74608)).
- **SVG in PDF:** [quarto-cli#997](https://github.com/quarto-dev/quarto-cli/issues/997) (18 comments, open).
- **Remote images:** [quarto-cli#7962](https://github.com/quarto-dev/quarto-cli/issues/7962) and
  [pandoc#750](https://github.com/jgm/pandoc/issues/750). The opposite view, remote fetching as a
  privacy risk: [typora-issues#4383](https://github.com/typora/typora-issues/issues/4383).
- **Captions:** [MPE#500](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/500).

**RayoMD.**

- **Has:** PNG and JPEG; native SVG; `<img width height>`; images side by side; alt-text fallback
  (README *Features › Images*, *HTML in Markdown*).
- **Has:** URL images behind `--allow-url-images`, on Windows and the curl Linux build.
- **Has:** local images confined to the input folder unless `--allow-unsafe-local-images`.
- **Missing:** `data:` images. A `data:image/png;base64,…` image shows its alt text (observed), and
  links to `data:` are deliberately not clickable (README *Features › Markdown*).
- **Missing:** Markdown size syntax and captions.

### Tables

**Ask.** Wide tables that stay readable, tables kept on one page when they fit, merged cells.

**Evidence.**

- **Wide tables:**
  - [gitbook#1626](https://github.com/GitbookIO/gitbook/issues/1626) "Tables that are too wide are cut
    off" (7 👍) and [gitbook#1442](https://github.com/GitbookIO/gitbook/issues/1442).
  - [pandoc#3929](https://github.com/jgm/pandoc/issues/3929) (9 👍, open).
  - Joplin landscape for wide tables (above).
  - A long table across pages: [mkdocs-exporter#38](https://github.com/adrienbrignon/mkdocs-exporter/issues/38).
  - Not splitting a short table: [pandoc#782](https://github.com/jgm/pandoc/issues/782) (9 comments, open).
- **Merged cells:** [pandoc#1024](https://github.com/jgm/pandoc/issues/1024) (43 👍, 107 comments, closed
  as completed).

**RayoMD.**

- **Has:** pipe tables with alignment; the header row repeats on every page (README *Features ›
  Markdown*).
- **Has:** HTML tables become tables ([[Native Markdown Support]] *HTML in Markdown*).
- **Weak:** a 25-column table is squeezed to the text width and its words are cut by character
  (observed).
- **Missing:** no option shrinks the font, rotates the page or keeps a short table on one page;
  merged cells.

### Markdown dialects: callouts, wiki links, highlights, definition lists, front matter

**Ask.** Users want what their editor shows in the PDF too, especially Obsidian callouts and wiki
links, MkDocs/Docusaurus admonitions, `==highlight==`, definition lists and front-matter properties.

**Evidence.**

- **Admonitions and callouts:**
  - [pandoc#2610](https://github.com/jgm/pandoc/issues/2610) "Add Markdown Admonition Support" (46 👍,
    open since 2015).
  - [MPE#1911](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/1911) "support
    callout" (18 👍, open).
  - [docusaurus#7471](https://github.com/facebook/docusaurus/issues/7471), GFM-style admonitions (9 👍,
    15 comments).
  - [marktext#2115](https://github.com/marktext/marktext/issues/2115) (12 👍).
  - [Zettlr#4982](https://github.com/Zettlr/Zettlr/issues/4982), Obsidian callouts, GitHub alerts and
    MkDocs admonitions (7 👍).
  - Admonitions missing from MkDocs PDFs: [mkdocs-with-pdf#89](https://github.com/orzih/mkdocs-with-pdf/issues/89) (8 👍).
- **Wiki links and embeds:**
  - [typora-issues#1765](https://github.com/typora/typora-issues/issues/1765) (104 👍, 65 comments, open).
  - [pandoc#2923](https://github.com/jgm/pandoc/issues/2923).
  - Obsidian "Transclusion on export" (67 likes,
    [forum.obsidian.md](https://forum.obsidian.md/t/transclusion-on-export/3193)) and "Export all
    linked notes" (45 likes, [forum.obsidian.md](https://forum.obsidian.md/t/export-all-linked-notes/5323)).
- **Highlight:** [marktext#2552](https://github.com/marktext/marktext/issues/2552) `==highlighting==`
  (11 👍).
- **Definition lists:** [vscode-markdown-pdf#108](https://github.com/yzane/vscode-markdown-pdf/issues/108)
  (11 👍, open).
- **Front matter in the PDF:**
  - Obsidian "Properties: option to export to PDF": 118 likes
    ([forum.obsidian.md](https://forum.obsidian.md/t/properties-option-to-export-to-pdf/63899)).
  - [obsidian-better-export-pdf#336](https://github.com/l1xnan/obsidian-better-export-pdf/issues/336) (7 👍).
  - [vscode-markdown-pdf#131](https://github.com/yzane/vscode-markdown-pdf/issues/131) "metadata and
    footnotes support" (17 👍, open).
- **Task lists:** long settled, [pandoc#3051](https://github.com/jgm/pandoc/issues/3051) (75 👍).

**RayoMD.**

- **Has:** GitHub alerts in the five GitHub types; task lists; footnotes; `<mark>` and `<dl>` as HTML
  (README *Features › Markdown*, *HTML in Markdown*).
- **Has:** front-matter metadata in the PDF's `/Info` and XMP, not on the page (README *Features ›
  Document metadata*).
- **Missing:** an alert line must end at `]`, so `> [!note] Title` is a plain quote
  (`src/core/markdown_parser.cpp`, the function above `kAlerts`; observed).
- **Missing:** wiki links, `==highlight==` and Markdown definition lists print as written (observed).
- **Missing:** MkDocs `!!!` and Docusaurus `:::` admonitions.
  [INFERENCE] They print as text; this was not tested.

### Styling: templates, CSS, themes

**Ask.** A house style (fonts, colours, a cover), a PDF look separate from the editor's dark theme, and
settings per document.

**Evidence.**

- **A PDF look apart from the editor:**
  - Obsidian "Export to PDF in a theme other than the current theme": 35 likes
    ([forum.obsidian.md](https://forum.obsidian.md/t/export-to-pdf-in-a-theme-other-than-the-current-theme/8391)).
  - "How to style the PDF with @media print": 18,217 views
    ([forum.obsidian.md](https://forum.obsidian.md/t/how-to-style-the-pdf-with-media-print/9673)).
  - "Customizing PDF export per note": 23,143 views
    ([forum.obsidian.md](https://forum.obsidian.md/t/customizing-pdf-export-per-note/34802)).
  - A Pandoc and Eisvogel recipe: 43 likes, 17,430 views
    ([forum.obsidian.md](https://forum.obsidian.md/t/generate-custom-pdfs-with-pandoc-panrun-and-the-eisvogel-latex-template/22237)).
  - The Linux export that printed white text on white: 27 likes, 35 posts
    ([forum.obsidian.md](https://forum.obsidian.md/t/linux-obsidian-exporting-to-pdf-produces-white-text-on-white-when-color-scheme-is-set-to-adapt-to-system/83571)).
  - Trackers: [typora-issues#597](https://github.com/typora/typora-issues/issues/597),
    [MPE#446](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/446),
    [marktext#683](https://github.com/marktext/marktext/issues/683) (dark theme gives a black PDF), and
    the opposite, a dark-mode PDF:
    [obsidian-better-export-pdf#290](https://github.com/l1xnan/obsidian-better-export-pdf/issues/290).
- **Settings per document:**
  - [vscode-markdown-pdf#173](https://github.com/yzane/vscode-markdown-pdf/issues/173): 4 👍, 6 comments, open.
  - Obsidian YAML overrides ([forum.obsidian.md](https://forum.obsidian.md/t/pdf-export-settings-override-in-the-yaml-frontmatter/93133)).
  - Zettlr, remember the last export profile per file:
    [Zettlr#6002](https://github.com/Zettlr/Zettlr/issues/6002) (closed as completed, 2025).
- **CSS:** [vscode-markdown-pdf#75](https://github.com/yzane/vscode-markdown-pdf/issues/75) (CSS not
  applied to header/footer), [marktext#354](https://github.com/marktext/marktext/issues/354) and
  [Zettlr#2861](https://github.com/Zettlr/Zettlr/issues/2861).

**Who satisfies it.**

- **Typora:** a separate PDF theme (Windows and Linux: "only light themes are supported for PDF
  Export"), `@media print` CSS, per-file YAML overrides and appended HTML for a cover
  ([support.typora.io](https://support.typora.io/Export/)).
- **md-to-pdf:** "front-matter config" and stylesheets ([README](https://github.com/simonhaenisch/md-to-pdf#readme)).
- **MPE:** puppeteer options in front matter
  ([puppeteer.md](https://github.com/shd101wyy/markdown-preview-enhanced/blob/master/docs/puppeteer.md)).
- **Pandoc:** `--template` and Lua filters.
- **Obsidian:** "Exports always use light styling"
  ([help source](https://github.com/obsidianmd/obsidian-help/blob/master/en/Linking%20notes%20and%20files/PDFs.md)).

**RayoMD.**

- **Has:** three styles; a theme file with font faces, heading, link and accent colours, header,
  footer, logo and cover (README *Features › Themes*).
- **Has:** the GUI's interface theme is separate from the PDF (GUI README *Features › Themes*).
- **Missing:** CSS and inline styles are not read (README *Boundaries*).
- **Missing:** no export options from front matter. [INFERENCE] Front matter fills metadata only, per
  README *Features › Document metadata*.

### Accessibility and archiving

**Ask.** Tagged PDF/UA that screen readers can use, PDF/A for archives, and both validated.

**Evidence of demand.**

- **Tagged PDF in Typst:** [typst#133](https://github.com/typst/typst/issues/133) "PDF Accessibility
  (tags, alt text, ...)" (87 👍, closed as completed). It says LaTeX users "are forced to manually mark
  up documents in Adobe Acrobat".
- **PDF/UA-2:** [typst#7006](https://github.com/typst/typst/issues/7006) (16 👍, open).
- **PDF/A-2:** [typst#2942](https://github.com/typst/typst/issues/2942) (31 👍, closed as completed).
- **PDF/A-3 with an embedded XML file:** [typst#4411](https://github.com/typst/typst/issues/4411) (14 👍).
- **Pandoc:** "Option to convert to PDF/A" [pandoc#3215](https://github.com/jgm/pandoc/issues/3215)
  (22 comments, closed as completed).
- **WeasyPrint:** [WeasyPrint#1088](https://github.com/Kozea/WeasyPrint/issues/1088) (26 comments) and
  [WeasyPrint#2482](https://github.com/Kozea/WeasyPrint/issues/2482) (12 comments, open).

**Legal drivers.**

- **European Accessibility Act**, Directive (EU) 2019/882
  ([EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32019L0882)):
  - Member States apply it from 28 June 2025 (Art. 31(2)).
  - It covers services to consumers including consumer banking, e-books and e-commerce (Art. 2(2)).
  - It does not apply to "office file formats published before 28 June 2025" (Art. 2(4)(b)).
    [INFERENCE] Documents published after that date on covered services' sites are in scope.
  - Microenterprises providing services are exempt (Art. 4(5)).
  - Transitional periods run to 28 June 2030 (Art. 32).
  - Annex I Section IV(f) asks e-books for "provision of the structure" and interoperability with
    assistive technology.
- **Web Accessibility Directive**, (EU) 2016/2102
  ([EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016L2102)):
  - Public-sector office files published before 23 September 2018 are excluded unless needed for
    active administrative processes (Art. 1(4)(a)).
  - EN 301 549 v3.2.1 gives presumption of conformity (Implementing Decision (EU) 2021/1339,
    [EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32021D1339)).
- **US ADA Title II rule** (28 CFR 35 subpart H, [Federal Register 2024-04-24](https://www.federalregister.gov/documents/2024/04/24/2024-07758/nondiscrimination-on-the-basis-of-disability-accessibility-of-web-information-and-services-of-state)):
  - It requires WCAG 2.1 AA, and its "conventional electronic documents" include PDF
    ([eCFR § 35.104](https://www.ecfr.gov/api/renderer/v1/content/enhanced/current/title-28?part=35&section=35.104)).
  - An interim final rule of 2026-04-20 moved compliance to **26 April 2027** for entities of 50,000
    people or more and **26 April 2028** for smaller ones
    ([Federal Register](https://www.federalregister.gov/documents/2026/04/20/2026-07663/extension-of-compliance-dates-for-nondiscrimination-on-the-basis-of-disability-accessibility-of-web)).
  - Archived content and preexisting documents are excepted (§ 35.201).
- **Section 508** E205.4: electronic content, non-web documents included, meets WCAG 2.0 AA
  ([access-board.gov](https://www.access-board.gov/ict/)).

**Standards.**

| Standard | Published | Source |
|---|---|---|
| PDF/UA-1 (ISO 14289-1:2014) | 2014-12 | [iso.org](https://www.iso.org/standard/64599.html) |
| PDF/UA-2 (ISO 14289-2:2024) | 2024-03 | [iso.org](https://www.iso.org/standard/82278.html) |
| PDF/A-3 (ISO 19005-3:2012) | 2012-10 | [iso.org](https://www.iso.org/standard/57229.html) |
| PDF/A-4 (ISO 19005-4:2020) | 2020-11 | [iso.org](https://www.iso.org/standard/71832.html) |

veraPDF validates PDF/A-1 to A-4, PDF/UA-1, PDF/UA-2 and WTPDF 1.0, with only the machine-checkable
part of PDF/UA ([docs.verapdf.org](https://docs.verapdf.org/validation/)).

**Who satisfies it.**

- **Typst** 0.14.0 (2025-10-24) tags PDFs by default and added PDF/UA-1 and all PDF/A standards, citing
  the EAA and ADA ([changelog](https://typst.app/docs/changelog/0.14.0/)). `--pdf-standard` takes
  `a-1b`…`a-4e` and `ua-1`, and "PDF/UA-1 and PDF/A-4 are mutually incompatible"
  ([docs](https://typst.app/docs/reference/pdf/)).
- **Pandoc:** `pdfstandard` such as `ua-2` "Requires LuaLaTeX and LaTeX 2023+"; WeasyPrint's PDF/UA is
  experimental ([MANUAL](https://pandoc.org/MANUAL.html#accessible-pdfs-and-pdf-archiving-standards)).
- **WeasyPrint:** `--pdf-variant` takes `pdf/ua-1`, `pdf/ua-2` and the PDF/A variants
  ([docs](https://doc.courtbouillon.org/weasyprint/stable/api_reference.html)).
- **Quarto:** `pdf-standard` via LaTeX ([quarto.org](https://quarto.org/docs/output-formats/pdf-basics.html))
  or Typst, validated with veraPDF, which needs Java ([quarto.org](https://quarto.org/docs/output-formats/typst.html)).
- **Chromium-based tools** (md-to-pdf, Markdown PDF, mdbook-pdf) document no PDF/A or PDF/UA option.

**RayoMD.**

- **Has:** `--pdfa` (PDF/A-3b) and `--pdfua` (tagged PDF/UA-1), together too, passing veraPDF (README
  *Features › Compression, archiving and accessibility*).
- **Has:** reversible PDFs that embed the source, which is exactly what
  [typst#1465](https://github.com/typst/typst/issues/1465) asks for (31 👍, open) (README *Features ›
  Reversible PDFs*).
- **Missing:** under `--pdfua` formulas show as TeX source; there is no PDF/UA-2 and no PDF/A-2b or
  PDF/A-4.

### Batch, books, CI and command-line use

**Ask.** Many files to many PDFs, many files to one PDF, a CLI that scripts and CI can call, watch
mode, containers, and reproducible output.

**Evidence.**

- **A whole book or site to one PDF:**
  - [mdBook#88](https://github.com/rust-lang/mdBook/issues/88) "Support ebooks and pdf export": 89 👍,
    70 comments, open since 2015.
  - [mdBook#815](https://github.com/rust-lang/mdBook/issues/815): 51 👍, open.
  - [docusaurus#969](https://github.com/facebook/docusaurus/issues/969) "PDF Download": 79 👍, open
    since 2018.
  - [mkdocs#374](https://github.com/mkdocs/mkdocs/issues/374) (20 comments).
  - The most-reacted mkdocs-with-pdf issue is "Is this project maintained?"
    ([mkdocs-with-pdf#142](https://github.com/orzih/mkdocs-with-pdf/issues/142), 29 👍), and
    [mkdocs-with-pdf#168](https://github.com/orzih/mkdocs-with-pdf/issues/168) calls the repository
    unmaintained.
- **Several notes or files to one PDF:**
  - Obsidian "Export multiple notes to PDF": 160 likes, 40,734 views
    ([forum.obsidian.md](https://forum.obsidian.md/t/export-multiple-notes-to-pdf/34323)).
  - [typora-issues#824](https://github.com/typora/typora-issues/issues/824): 36 👍, 33 comments, open.
  - Joplin "Export notebook to PDF": 15,671 views
    ([discourse.joplinapp.org](https://discourse.joplinapp.org/t/export-notebook-to-pdf/1801)).
  - [vscode-markdown-pdf#96](https://github.com/yzane/vscode-markdown-pdf/issues/96): 9 👍.
- **A command line:**
  - [typora-issues#1999](https://github.com/typora/typora-issues/issues/1999) "Advanced command line
    interface support": **100 👍**, open.
  - [typora-issues#715](https://github.com/typora/typora-issues/issues/715): 37 👍.
  - Obsidian "Export PDF via command line": 27 likes
    ([forum.obsidian.md](https://forum.obsidian.md/t/export-pdf-via-command-line/19066)).
  - Logseq "Command line to export": 24 votes
    ([discuss.logseq.com](https://discuss.logseq.com/t/command-line-to-export-pages-and-data/2871)).
  - [vscode-markdown-pdf#304](https://github.com/yzane/vscode-markdown-pdf/issues/304).
  - Stdio and globbing: [md-to-pdf#23](https://github.com/simonhaenisch/md-to-pdf/issues/23) and
    [md-to-pdf#22](https://github.com/simonhaenisch/md-to-pdf/issues/22).
- **Watch:** [mermaid-cli#930](https://github.com/mermaid-js/mermaid-cli/issues/930) `--watch` (11 👍).
- **Containers:** [pandoc#3399](https://github.com/jgm/pandoc/issues/3399), official Docker image
  (11 👍, 29 comments); [mkdocs#2136](https://github.com/mkdocs/mkdocs/issues/2136) (19 👍, closed as not
  planned).
- **Reproducible PDFs:** [pandoc#6539](https://github.com/jgm/pandoc/issues/6539), so that unchanged
  sources give unchanged files in git (39 comments).

**Who satisfies it.**

- **md-to-pdf:** watch mode, concurrent files and stdio ([README](https://github.com/simonhaenisch/md-to-pdf#readme)).
- **Marp:** `--watch`, `--server` and `--parallel` ([README](https://github.com/marp-team/marp-cli#readme)).
- **Pandoc:** reads stdin ([MANUAL](https://pandoc.org/MANUAL.html#using-pandoc)).
- **mdBook:** only a print page that "will print the book as a single page" in a browser
  ([mdBook docs](https://rust-lang.github.io/mdBook/format/configuration/renderers.html)).
- **mdbook-pdf** needs Chrome, Chromium or Edge ([README](https://github.com/HollowMan6/mdbook-pdf#readme)).

**RayoMD.**

- **Has:** `--batch` on up to 64 threads; `--recursive`; `--skip-unchanged`; a JSON report; `--stdin`;
  `--stdin-batch`; `--serve` (README *Features › Batch conversion*).
- **Has:** `--book` from a SUMMARY.md (mdBook, GitBook), a folder or a file list, with cross-file
  links (README *Features › Books*).
- **Has:** byte-identical output across runs, with no creation date (observed).
- **Missing:** `--watch`; MkDocs `nav` or Docusaurus sidebars as a book source; a published container
  image or CI action (none in the README, [[Packaging and Releases]] or [[Getting Started]]).

### Security, offline use, install size and reliability

**Ask.** A PDF without a browser, LaTeX or network, that does not break in CI or after an update.
Users raise this as complaints rather than feature requests.

**Evidence.**

- **A native PDF renderer for Pandoc:** [pandoc#6861](https://github.com/jgm/pandoc/issues/6861) "Integrate
  a native PDF renderer … without having to rely on any external dependencies" (34 comments, closed as
  not planned, 2024). Pandoc's INSTALL said "For PDF output, you'll need LaTeX" until
  [pandoc#8769](https://github.com/jgm/pandoc/issues/8769).
- **Logseq:** the top export request (110 votes) carries the tag `estimate-large`
  ([discuss.logseq.com](https://discuss.logseq.com/t/pandoc-plugin-for-exporting-export-to-pdf/1247)).
- **HedgeDoc:** "In 1.5, PDF export was disabled for security reasons" (body of
  [hedgedoc#965](https://github.com/hedgedoc/hedgedoc/issues/965), 10 👍, 29 comments, open). The
  proposed Pandoc route "Has native dependencies".
- **Outdated Chromium:**
  - [vscode-markdown-pdf#341](https://github.com/yzane/vscode-markdown-pdf/issues/341): the extension
    installed Chromium 80, "released over three years ago" (closed as completed 2026).
  - MPE CVE-2025-65716, [MPE#2219](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/2219)
    (closed as completed 2026).
- **md-to-pdf's own README** says its local HTTP server "will be accessible on your local network" for
  the length of the run, and advises "Don't trust markdown content you don't control"
  ([README](https://github.com/simonhaenisch/md-to-pdf#readme)).
- **Pandoc's manual** calls wkhtmltopdf "deprecated" and notes CVE-2022-35583
  ([MANUAL](https://pandoc.org/MANUAL.html#a-note-about-security)).
- **Reliability:**
  - Chromium launches and timeouts: [vscode-markdown-pdf#189](https://github.com/yzane/vscode-markdown-pdf/issues/189)
    (19 comments), [vscode-markdown-pdf#125](https://github.com/yzane/vscode-markdown-pdf/issues/125),
    [MPE#1069](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/1069).
  - CI breakage: [md-to-pdf#92](https://github.com/simonhaenisch/md-to-pdf/issues/92),
    [md-to-pdf#83](https://github.com/simonhaenisch/md-to-pdf/issues/83),
    [marp-cli#702](https://github.com/marp-team/marp-cli/issues/702) (18 comments).
  - Corporate proxies: [marp-vscode#566](https://github.com/marp-team/marp-vscode/issues/566).
  - LaTeX runs: [quarto-cli#3518](https://github.com/quarto-dev/quarto-cli/issues/3518) "running
    xelatex 10 times" and [pandoc#7570](https://github.com/jgm/pandoc/issues/7570) (31 👍).
  - Memory: [Zettlr#3217](https://github.com/Zettlr/Zettlr/issues/3217).
  - Linux export failures in Obsidian: 14 likes
    ([forum.obsidian.md](https://forum.obsidian.md/t/export-pdf-fails-on-linux/83364)).
  - Large output files: [joplin#7314](https://github.com/laurent22/joplin/issues/7314) (17 comments)
    and [mkdocs-with-pdf#84](https://github.com/orzih/mkdocs-with-pdf/issues/84).

**RayoMD.** This is RayoMD's core value:

- **Has:** no browser, LaTeX or Pandoc dependency (AGENTS.md *Product Goal*).
- **Has:** opt-in network; local images confined to the input folder; `javascript:`, `file:` and
  similar links not made clickable (README *Features › Markdown*, *Images*).
- **Has:** `--compress` (README *Features › Compression, archiving and accessibility*).
- Install size and speed are measured in [[Markdown-to-PDF Comparison 2026-10-13]].

### GUI: preview fidelity, print, export dialogs, presets

**Ask.** A preview that shows the real pages, direct printing, an export dialog with the options that
matter, settings remembered per document, export of several notes at once, and mobile export.

**Evidence.**

- **A paginated preview:** "An A4 page view mode" (20 likes, 5,658 views,
  [forum.obsidian.md](https://forum.obsidian.md/t/an-a4-page-view-mode/46339)).
  [typora-issues#1732](https://github.com/typora/typora-issues/issues/1732) "Export / Print Preview"
  (9 👍, open).
  [obsidian-better-export-pdf#339](https://github.com/l1xnan/obsidian-better-export-pdf/issues/339)
  "Display page breaks in preview" (7 👍) and
  [#117](https://github.com/l1xnan/obsidian-better-export-pdf/issues/117) "true pdf dimensions in the
  preview" (6 👍). Joplin "Show position of PDF pagebreaks" (1,453 views,
  [discourse.joplinapp.org](https://discourse.joplinapp.org/t/show-position-of-pdf-pagebreakes/23320)).
  An Obsidian theme author complains of "seemingly random page breaks"
  ([forum.obsidian.md](https://forum.obsidian.md/t/latex-inspired-pdf-export-theme/23354)).
- **Print:**
  - Obsidian "Add printing capability": 140 likes, open, tagged valuable
    ([forum.obsidian.md](https://forum.obsidian.md/t/add-printing-capability-electron-has-the-api/54905)).
  - [vscode#5953](https://github.com/microsoft/vscode/issues/5953) "Support to print the editor
    contents": **626 👍**, 219 comments, open since 2016.
  - Logseq "Add a print function": 13 votes
    ([discuss.logseq.com](https://discuss.logseq.com/t/add-a-print-function-to-the-desktop-app/7032)).
  - Joplin printing bugs (8 likes,
    [discourse.joplinapp.org](https://discourse.joplinapp.org/t/joplin-not-opening-printer/45131)).
- **Export of several notes:** Obsidian's 160 likes (above). Mobile export: 217 likes
  ([forum.obsidian.md](https://forum.obsidian.md/t/mobile-pdf-export/15753)).
- **Settings and dialogs:**
  - Zettlr users want "easy-to-use customised PDF export setting" instead of LaTeX and YAML
    ([Zettlr discussion #3708](https://github.com/Zettlr/Zettlr/discussions/3708), 4 upvotes).
  - Export without a preview dialog:
    [obsidian-better-export-pdf#403](https://github.com/l1xnan/obsidian-better-export-pdf/issues/403).
  - Better export commands: [marp-vscode#311](https://github.com/marp-team/marp-vscode/issues/311) (5 👍).
  - Remember the save location ([forum.obsidian.md](https://forum.obsidian.md/t/export-to-pdf-remember-save-location-or-options-for-default-location/116106)).
- **Images into the editor:** [Zettlr#335](https://github.com/Zettlr/Zettlr/issues/335) "Drag images in
  from desktop, option to also move the image to local folder" (10 👍, 25 comments, open) and
  [Zettlr#812](https://github.com/Zettlr/Zettlr/issues/812).
- **Preview controls:** zoom [MPE#568](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/568)
  (6 👍); preview-to-editor jump [MPE#588](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/588)
  (4 👍); CPU load of live preview [MPE#228](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/228)
  (27 👍, open).

**Who satisfies it.**

- **Typora:** export and print settings in preferences ([support.typora.io](https://support.typora.io/Export/)).
- **Obsidian:** a dialog with page size, landscape, margin and downscale
  ([help source](https://github.com/obsidianmd/obsidian-help/blob/master/en/Linking%20notes%20and%20files/PDFs.md);
  [changelog 0.10.0](https://obsidian.md/changelog/2020-12-14-desktop-v0.10.0)).
- **Zettlr:** prints through Chrome's dialog ([docs](https://docs.zettlr.com/en/export/)).

**RayoMD GUI.**

- **Has:** the preview *is* the exported PDF, drawn by its own rasterizer (AGENTS.md *Product Goal*).
- **Has:** two-way editor and preview sync; zoom; options panel for style, margins, size, theme, TOC,
  page numbers, code colours, PDF/A, PDF/UA, compression and embedded source, remembered between runs
  (GUI README *Features › Editor and preview*, *Export options*).
- **Has:** opens reversible PDFs as their source.
- **Missing:** print; multi-file or book export; presets or per-document settings (none appear in the
  GUI README). Header and footer need a theme file. The editor has no Markdown highlighting (GUI
  README *Boundaries*).

### Editor integrations

**Ask.** Export from the editor already in use, whether VS Code, Obsidian or a terminal pipeline.

**Evidence.** Much of the evidence above comes from the two VS Code PDF extensions' trackers. VS Code's own
tracker asks for print (626 👍) and now renders Mermaid in previews
([vscode#293028](https://github.com/microsoft/vscode/issues/293028)). The Obsidian demands are, in
order of likes:

| Obsidian request | Likes | Forum topic |
|---|---:|---|
| Clickable internal links | 310 | [16384](https://forum.obsidian.md/t/pdf-export-make-links-within-same-document-functional/16384) |
| Mobile export | 217 | [15753](https://forum.obsidian.md/t/mobile-pdf-export/15753) |
| Export several notes | 160 | [34323](https://forum.obsidian.md/t/export-multiple-notes-to-pdf/34323) |
| Headings as bookmarks | 147 | [9282](https://forum.obsidian.md/t/export-to-pdf-export-should-include-a-document-toc-use-headings-as-bookmarks-in-the-pdf-table-of-content/9282) |
| Print | 140 | [54905](https://forum.obsidian.md/t/add-printing-capability-electron-has-the-api/54905) |
| Properties in the PDF | 118 | [63899](https://forum.obsidian.md/t/properties-option-to-export-to-pdf/63899) |
| Page numbers | 51 | [32525](https://forum.obsidian.md/t/add-page-numbers-to-pdf-export/32525) |

Obsidian's help lists none of these as export options and says export is desktop-only. A plugin
fills part of the gap, and its issues repeat the same asks
([obsidian-better-export-pdf](https://github.com/l1xnan/obsidian-better-export-pdf/issues)).

**RayoMD.**

- **Has:** a CLI with `--stdin`, `--serve` and `--stdin-batch` that any editor can call (README
  *Features › Batch conversion*).
- **Has:** the C++ API `rayomd::engine` (AGENTS.md *Product Goal*).
- **Missing:** no published VS Code extension or Obsidian plugin is mentioned in either README.

## Shortlist for RayoMD

Ranking weighs demand against fit and cost. Fit is judged against RayoMD's constraints:

- a tiny native binary, with no browser or LaTeX;
- linear-time parsing of untrusted input, with every rule bounded (AGENTS.md *Current Feature
  Surface*, on the highlighters);
- byte-identical output for documents that do not use a feature, the pattern every opt-in feature in
  AGENTS.md follows ("Without it the PDF bytes stay as they are").

Size and risk are estimates [INFERENCE].

### Engine/CLI

| # | Candidate | Demand evidence | Fit | Size | Risk |
|---:|---|---|---|---|---|
| 1 | **Mermaid drawn natively**: `flowchart`/`graph` and `sequenceDiagram` first; other types keep the code block | The most-reacted issue in md-to-pdf and in grip, the most-commented in Typora's search results, and second only to math in Markdown PDF. [typora-issues#1138](https://github.com/typora/typora-issues/issues/1138) 126 👍; Mermaid issues with 28–40 👍 in grip, Typst, Markdown PDF, Joplin, Docusaurus and VS Code; Obsidian export error 30 likes. Browser dependency: [mermaid-cli#750](https://github.com/mermaid-js/mermaid-cli/issues/750) | Good if built as a bounded parser and a layered layout with fixed iteration caps. Every surveyed tool whose docs describe Mermaid in a PDF uses Chromium, Chrome or Edge, so a native renderer would set RayoMD apart. Only documents with `mermaid` fences change. Tag as Figure with the source as alt text under `--pdfua` | L | High: the syntax is large and growing (Mermaid's own top requests are new diagram types); layout quality will be compared with mermaid.live |
| 2 | **Heading numbering** (`--number-headings`, also in TOC and bookmarks) | [marktext#1275](https://github.com/marktext/marktext/issues/1275) 32 👍; [mdBook#723](https://github.com/rust-lang/mdBook/issues/723) 13 👍; Pandoc `-N` and mkdocs-with-pdf already offer it | Excellent: a counter per level during layout; off by default, so no byte change | S | Low |
| 3 | **Page-break compatibility**: honour `style="page-break-before/after: always"` and `break-before/after: page` on an empty `<div>`/`<p>`, the `page-break` class of md-to-pdf, and a `--break-before-h1` option like Typora's | Obsidian page-break thread 79,783 views, whose answer is that `<div>`; Joplin 7,432 views; [typora-issues#118](https://github.com/typora/typora-issues/issues/118) 49 👍; [pandoc#1934](https://github.com/jgm/pandoc/issues/1934) 21 👍. RayoMD ignores the `<div>` (observed) | Excellent: a literal match on one declaration in the existing HTML-block scanner, not a CSS engine. Documents with such a `<div>` change; their authors meant a break | S | Low |
| 4 | **Callout and note dialects**: Obsidian `> [!type] Title` with its types and fold marker; `==highlight==` as `<mark>`; `[[wiki links]]` to headings and, in books, to files; MkDocs `!!!` and Docusaurus `:::` admonitions; Markdown definition lists | [pandoc#2610](https://github.com/jgm/pandoc/issues/2610) 46 👍; [MPE#1911](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/1911) 18 👍; [typora-issues#1765](https://github.com/typora/typora-issues/issues/1765) 104 👍 (wiki links); Obsidian internal links 310 likes; [vscode-markdown-pdf#108](https://github.com/yzane/vscode-markdown-pdf/issues/108) 11 👍 | Good: line-local, bounded rules that reuse the alert, `<mark>` and anchor paths. Opt-in (`--dialect=obsidian` or front matter), because `[[…]]` and `==` text would otherwise change | S–M | Low–medium: dialects overlap and Obsidian syntax keeps moving |
| 5 | **Editor integrations**: an Obsidian plugin and a VS Code extension that call `rayomd --serve` | Obsidian requests RayoMD already covers: links 310, several notes 160, bookmarks 147, page numbers 51 likes. VS Code: the two PDF extensions' trackers above | Good: no engine change; desktop only, as Obsidian's own export is | M (TypeScript, outside both repos) | Medium: one binary per platform; plugin review; useful only with item 4 |
| 6 | **Captions, numbering, cross-references**: an image alone in a paragraph with a title becomes a captioned figure; `Table:` captions; pandoc-crossref `{#fig:x}` / `@fig:x` | [pandoc#813](https://github.com/jgm/pandoc/issues/813) 68 👍, 155 comments; [typora-issues#379](https://github.com/typora/typora-issues/issues/379) 33 👍; [typora-issues#249](https://github.com/typora/typora-issues/issues/249) 25 👍 | Good: one pass with a forward-reference table, as footnotes already do. Opt-in for the title-to-caption rule | M | Medium: syntax choice; follow pandoc-crossref to stay portable |
| 7 | **Accessibility upgrades**: typeset formulas under `--pdfua` as Formula elements with their TeX as alt text; PDF/UA-2; PDF/A-2b for archives that reject PDF/A-3 attachments | [typst#133](https://github.com/typst/typst/issues/133) 87 👍; [typst#2942](https://github.com/typst/typst/issues/2942) 31 👍; [typst#7006](https://github.com/typst/typst/issues/7006) 16 👍; ADA Title II compliance 26 April 2027/2028; EAA in force since 28 June 2025 | Excellent: extends existing cold paths (`tagged.cpp`); no byte change without the flags | M | Medium: veraPDF must pass; the ISO texts are paid |
| 8 | **Emoji**: per-glyph fallback to an installed emoji font, monochrome outlines first, COLR v0 colour later; optional `:shortcode:` | [typst#144](https://github.com/typst/typst/issues/144) 44 👍; [mdBook#771](https://github.com/rust-lang/mdBook/issues/771) 19 👍; Obsidian emoji-in-headings bug 11 likes | Fair: needs per-glyph fallback, where today a document is drawn in one font; documents with emoji change (today they get fallback text) | M | Medium: font subsetting of colour tables; emoji fonts differ per system |
| 9 | **Diagram renderer hook**: `--diagram=dot:CMD` style mapping of fence languages to a user-chosen command (Graphviz, PlantUML, D2, Kroki) whose SVG or PNG goes through the existing image path and cache | PlantUML 21–29 👍 issues; Graphviz [mdBook#730](https://github.com/rust-lang/mdBook/issues/730); MPE and Markdown PDF already rely on servers and Java | Fair: keeps the binary tiny but runs external programs. Off by default, the command named only on the command line, never in the document. Graphviz SVG already draws well | S | Medium: security review; Mermaid's SVG still needs a PNG |
| 10 | **Export options from front matter** (`rayomd:` key: page size, margins, toc, numbering, page numbers, style) | [vscode-markdown-pdf#173](https://github.com/yzane/vscode-markdown-pdf/issues/173); Obsidian YAML override; Zettlr per-file profile; Typora, md-to-pdf and MPE already do it | Good: the YAML subset reader exists. Keep path- and network-bearing options (theme, URL images, unsafe images) CLI-only | S–M | Medium: an untrusted document choosing options |
| 11 | **Wide tables**: break cells at spaces before characters, shrink the font to a floor, else rotate that table's page | Joplin landscape for wide tables; [gitbook#1626](https://github.com/GitbookIO/gitbook/issues/1626); [pandoc#3929](https://github.com/jgm/pandoc/issues/3929). RayoMD cuts words by character (observed) | Good: table layout is already RayoMD's; changes bytes only for tables that overflow | M | Medium |
| 12 | **Code line numbers and highlighted lines** (`{.numberLines startFrom=…}`, `{hl_lines="2-4"}`) | [typst#352](https://github.com/typst/typst/issues/352) 35 👍; [typora-issues#1349](https://github.com/typora/typora-issues/issues/1349) 17 👍 | Excellent: fence attributes only | S | Low |
| 13 | **CJK soft line breaks**: no space when a source line break falls between two CJK characters | [typst#792](https://github.com/typst/typst/issues/792) 64 👍; RayoMD inserts the space (observed) | Excellent | S | Low: changes CJK documents that have such breaks, which is the fix |
| 14 | **`--watch`** for the CLI | [mermaid-cli#930](https://github.com/mermaid-js/mermaid-cli/issues/930) 11 👍; md-to-pdf, Marp and Typst have it | Good: mtime polling avoids new platform code | S | Low |
| 15 | **Front matter shown on the page** (`--show-properties`: a key/value block after the title) | Obsidian 118 likes; [obsidian-better-export-pdf#336](https://github.com/l1xnan/obsidian-better-export-pdf/issues/336) 7 👍; [vscode-markdown-pdf#131](https://github.com/yzane/vscode-markdown-pdf/issues/131) 17 👍 | Excellent | S | Low |
| 16 | **MkDocs `nav` as a book source** | [docusaurus#969](https://github.com/facebook/docusaurus/issues/969) 79 👍 and [mkdocs#374](https://github.com/mkdocs/mkdocs/issues/374) show docs-site-to-PDF demand; mkdocs-with-pdf is unmaintained ([#142](https://github.com/orzih/mkdocs-with-pdf/issues/142), 29 👍) | Good: books already confine files to the folder | S–M | Low, but limited without item 4's admonitions |
| 17 | **Right-to-left text**: the Unicode bidi algorithm, then Arabic joining | [joplin#3991](https://github.com/laurent22/joplin/issues/3991) 16 👍, 46 comments; [typora-issues#1696](https://github.com/typora/typora-issues/issues/1696); [WeasyPrint#106](https://github.com/Kozea/WeasyPrint/issues/106) | Fair: bidi is linear with a bounded stack; Arabic needs GSUB shaping | L | High |
| 18 | **Container image and CI action** | [pandoc#3399](https://github.com/jgm/pandoc/issues/3399); [mkdocs#2136](https://github.com/mkdocs/mkdocs/issues/2136) 19 👍; CI failures of browser tools ([md-to-pdf#92](https://github.com/simonhaenisch/md-to-pdf/issues/92), [marp-cli#702](https://github.com/marp-team/marp-cli/issues/702)) | Excellent: packaging only, and a static binary needs no runtime | S | Low |

### GUI

| # | Candidate | Demand evidence | Fit | Size | Risk |
|---:|---|---|---|---|---|
| 1 | **Print** from the window | [vscode#5953](https://github.com/microsoft/vscode/issues/5953) 626 👍; Obsidian 140 likes; Logseq 13 votes; Joplin print bugs | Good. On Linux, the desktop portal's `Print` takes "a file descriptor open for reading" and shows a print dialog ([xdg-desktop-portal](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Print.html)). The GUI already has its own D-Bus client (GUI AGENTS.md *Product Goal*) and uses the portal for file dialogs (GUI README *Desktop integration*). On Windows, pages drawn by the GUI's own rasterizer can go to a GDI printer context ([StartDocW](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-startdocw)). [INFERENCE] That portal implementations accept PDF data was not verified | M | Medium: printer and portal variety |
| 2 | **Export a folder, several files or a book** (SUMMARY.md) from the window | Obsidian 160 likes; [typora-issues#824](https://github.com/typora/typora-issues/issues/824) 36 👍; Joplin 15,671 views; [mdBook#88](https://github.com/rust-lang/mdBook/issues/88) 89 👍 | Excellent: the engine's book and batch builders exist (`BuildBookPdf`) | S–M | Low |
| 3 | **Header, footer, cover and fonts edited in the app**, writing a theme file | Obsidian page numbers 51 likes; [vscode-markdown-pdf#210](https://github.com/yzane/vscode-markdown-pdf/issues/210) 19 👍; Joplin header/footer; Zettlr discussion #3708 (settings instead of LaTeX and YAML) | Excellent: a form over [[Themes]] keys; today a theme file is required | S–M | Low |
| 4 | **Presets and per-document settings**: named export presets, remembered per file, optionally written to front matter (engine item 10) | [Zettlr#6002](https://github.com/Zettlr/Zettlr/issues/6002); [vscode-markdown-pdf#173](https://github.com/yzane/vscode-markdown-pdf/issues/173); Obsidian YAML override and save-location requests | Excellent | S | Low |
| 5 | **Insert commands and image drop**: insert page break, TOC and a front-matter template; a dropped or pasted image is copied next to the document and linked | Obsidian page-break thread (79,783 views; typing HTML for every break "doesnt seem like a solution"); [Zettlr#335](https://github.com/Zettlr/Zettlr/issues/335) 10 👍, 25 comments; [Zettlr#812](https://github.com/Zettlr/Zettlr/issues/812) | Good: copying into the document's folder matches the engine's rule that local images lie there | S | Low |
| 6 | **Markdown highlighting in the editor** | Listed as a boundary (GUI README *Boundaries*); no PDF-tracker evidence was collected for it | Good | M | Low |

### Not a fit or out of scope

- **Arbitrary CSS and HTML layout** (stylesheets, classes, floats, flexbox). It needs a browser-grade
  layout engine, against *Product Goal*. Browser tools already serve it
  ([vscode-markdown-pdf#75](https://github.com/yzane/vscode-markdown-pdf/issues/75),
  [marktext#354](https://github.com/marktext/marktext/issues/354)). Engine item 3 takes only the
  page-break declarations.
- **Citations and CSL bibliographies.** [typora-issues#912](https://github.com/typora/typora-issues/issues/912)
  has 120 👍, but a CSL processor and BibTeX reader are large and Pandoc's `--citeproc` does it
  ([MANUAL](https://pandoc.org/MANUAL.html#citations)). The README *Boundaries* already excludes
  citations; pointing users to Pandoc stays the answer.
- **Executable code chunks** (MPE's "may put your security at risk",
  [code-chunk.md](https://github.com/shd101wyy/markdown-preview-enhanced/blob/master/docs/code-chunk.md)).
  Running document code contradicts the hardened, untrusted-input design.
- **PlantUML or full Graphviz layout inside the binary.** PlantUML "requires Java"
  ([plantuml.com](https://plantuml.com/starting)). Use engine item 9.
- **Full Mermaid parity.** Mermaid's most-wanted items are new diagram types
  ([mermaid#2583](https://github.com/mermaid-js/mermaid/issues/2583) Venn, 473 👍;
  [mermaid#1227](https://github.com/mermaid-js/mermaid/issues/1227) network topology, 329 👍). Engine
  item 1 should stay a declared subset.
- **Mobile apps.** Obsidian's mobile export has 217 likes, but RayoMD GUI is Wayland and Win32 by
  design (GUI AGENTS.md *Product Goal*).
- **URL images in the Linux GUI through libcurl.** The Linux executable "needs `libc.so.6` only" (GUI
  AGENTS.md *Product Goal*), so linking libcurl breaks that rule. Demand found is small
  ([quarto-cli#7962](https://github.com/quarto-dev/quarto-cli/issues/7962), 3 👍) and partly opposed on
  privacy grounds ([typora-issues#4383](https://github.com/typora/typora-issues/issues/4383)).
- **Multi-column layout and per-section page styles.** Demand is low (2–4 👍 above) and the layout
  work is large; landscape for a single wide table is covered by engine item 11.
- **Other output formats** (EPUB, DOCX, HTML). Asked for together with PDF in
  [mdBook#88](https://github.com/rust-lang/mdBook/issues/88), but RayoMD is a PDF converter
  (*Product Goal*).
- **Complete LaTeX** (packages, arbitrary macros) and Pandoc filters or templates: README *Boundaries*.
  Simple `\newcommand` macros could be a separate small math item, if wanted.
- **A WYSIWYG editor** like Typora's. The GUI's value is the real PDF beside plain source; no evidence
  here asks RayoMD for it.

## Sources

Accessed 2026-10-17. Each URL appears once.

**Issue and discussion threads**

- [adrienbrignon/mkdocs-exporter#24](https://github.com/adrienbrignon/mkdocs-exporter/issues/24)
- [adrienbrignon/mkdocs-exporter#38](https://github.com/adrienbrignon/mkdocs-exporter/issues/38)
- [adrienbrignon/mkdocs-exporter#52](https://github.com/adrienbrignon/mkdocs-exporter/issues/52)
- [alanshaw/markdown-pdf#198](https://github.com/alanshaw/markdown-pdf/issues/198)
- [facebook/docusaurus#969](https://github.com/facebook/docusaurus/issues/969)
- [facebook/docusaurus#1258](https://github.com/facebook/docusaurus/issues/1258)
- [facebook/docusaurus#7471](https://github.com/facebook/docusaurus/issues/7471)
- [GitbookIO/gitbook#1120](https://github.com/GitbookIO/gitbook/issues/1120)
- [GitbookIO/gitbook#1223](https://github.com/GitbookIO/gitbook/issues/1223)
- [GitbookIO/gitbook#1442](https://github.com/GitbookIO/gitbook/issues/1442)
- [GitbookIO/gitbook#1626](https://github.com/GitbookIO/gitbook/issues/1626)
- [hedgedoc/hedgedoc#965](https://github.com/hedgedoc/hedgedoc/issues/965)
- [hedgedoc/hedgedoc#2873](https://github.com/hedgedoc/hedgedoc/issues/2873)
- [jgm/pandoc#673](https://github.com/jgm/pandoc/issues/673)
- [jgm/pandoc#750](https://github.com/jgm/pandoc/issues/750)
- [jgm/pandoc#782](https://github.com/jgm/pandoc/issues/782)
- [jgm/pandoc#813](https://github.com/jgm/pandoc/issues/813)
- [jgm/pandoc#1024](https://github.com/jgm/pandoc/issues/1024)
- [jgm/pandoc#1934](https://github.com/jgm/pandoc/issues/1934)
- [jgm/pandoc#2610](https://github.com/jgm/pandoc/issues/2610)
- [jgm/pandoc#2923](https://github.com/jgm/pandoc/issues/2923)
- [jgm/pandoc#3051](https://github.com/jgm/pandoc/issues/3051)
- [jgm/pandoc#3215](https://github.com/jgm/pandoc/issues/3215)
- [jgm/pandoc#3399](https://github.com/jgm/pandoc/issues/3399)
- [jgm/pandoc#3929](https://github.com/jgm/pandoc/issues/3929)
- [jgm/pandoc#6539](https://github.com/jgm/pandoc/issues/6539)
- [jgm/pandoc#6861](https://github.com/jgm/pandoc/issues/6861)
- [jgm/pandoc#7509](https://github.com/jgm/pandoc/issues/7509)
- [jgm/pandoc#7570](https://github.com/jgm/pandoc/issues/7570)
- [jgm/pandoc#8769](https://github.com/jgm/pandoc/issues/8769)
- [jmaupetit/md2pdf#18](https://github.com/jmaupetit/md2pdf/issues/18)
- [joeyespo/grip#355](https://github.com/joeyespo/grip/issues/355)
- [Kozea/WeasyPrint#106](https://github.com/Kozea/WeasyPrint/issues/106)
- [Kozea/WeasyPrint#1088](https://github.com/Kozea/WeasyPrint/issues/1088)
- [Kozea/WeasyPrint#2482](https://github.com/Kozea/WeasyPrint/issues/2482)
- [l1xnan/obsidian-better-export-pdf#117](https://github.com/l1xnan/obsidian-better-export-pdf/issues/117)
- [l1xnan/obsidian-better-export-pdf#195](https://github.com/l1xnan/obsidian-better-export-pdf/issues/195)
- [l1xnan/obsidian-better-export-pdf#290](https://github.com/l1xnan/obsidian-better-export-pdf/issues/290)
- [l1xnan/obsidian-better-export-pdf#336](https://github.com/l1xnan/obsidian-better-export-pdf/issues/336)
- [l1xnan/obsidian-better-export-pdf#339](https://github.com/l1xnan/obsidian-better-export-pdf/issues/339)
- [l1xnan/obsidian-better-export-pdf#403](https://github.com/l1xnan/obsidian-better-export-pdf/issues/403)
- [laurent22/joplin#163](https://github.com/laurent22/joplin/issues/163)
- [laurent22/joplin#1343](https://github.com/laurent22/joplin/issues/1343)
- [laurent22/joplin#1458](https://github.com/laurent22/joplin/issues/1458)
- [laurent22/joplin#3991](https://github.com/laurent22/joplin/issues/3991)
- [laurent22/joplin#7314](https://github.com/laurent22/joplin/issues/7314)
- [marktext/marktext#354](https://github.com/marktext/marktext/issues/354)
- [marktext/marktext#355](https://github.com/marktext/marktext/issues/355)
- [marktext/marktext#683](https://github.com/marktext/marktext/issues/683)
- [marktext/marktext#1275](https://github.com/marktext/marktext/issues/1275)
- [marktext/marktext#1746](https://github.com/marktext/marktext/issues/1746)
- [marktext/marktext#2115](https://github.com/marktext/marktext/issues/2115)
- [marktext/marktext#2552](https://github.com/marktext/marktext/issues/2552)
- [marktext/marktext#2605](https://github.com/marktext/marktext/issues/2605)
- [marktext/marktext#2609](https://github.com/marktext/marktext/issues/2609)
- [marktext/marktext#3357](https://github.com/marktext/marktext/issues/3357)
- [marp-team/marp-cli#702](https://github.com/marp-team/marp-cli/issues/702)
- [marp-team/marp-vscode#311](https://github.com/marp-team/marp-vscode/issues/311)
- [marp-team/marp-vscode#566](https://github.com/marp-team/marp-vscode/issues/566)
- [mermaid-js/mermaid#1227](https://github.com/mermaid-js/mermaid/issues/1227)
- [mermaid-js/mermaid#2583](https://github.com/mermaid-js/mermaid/issues/2583)
- [mermaid-js/mermaid#2688](https://github.com/mermaid-js/mermaid/issues/2688)
- [mermaid-js/mermaid-cli#750](https://github.com/mermaid-js/mermaid-cli/issues/750)
- [mermaid-js/mermaid-cli#930](https://github.com/mermaid-js/mermaid-cli/issues/930)
- [microsoft/vscode#5953](https://github.com/microsoft/vscode/issues/5953)
- [microsoft/vscode#11770](https://github.com/microsoft/vscode/issues/11770)
- [microsoft/vscode#293028](https://github.com/microsoft/vscode/issues/293028)
- [mkdocs/mkdocs#374](https://github.com/mkdocs/mkdocs/issues/374)
- [mkdocs/mkdocs#2136](https://github.com/mkdocs/mkdocs/issues/2136)
- [orzih/mkdocs-with-pdf#84](https://github.com/orzih/mkdocs-with-pdf/issues/84)
- [orzih/mkdocs-with-pdf#87](https://github.com/orzih/mkdocs-with-pdf/issues/87)
- [orzih/mkdocs-with-pdf#89](https://github.com/orzih/mkdocs-with-pdf/issues/89)
- [orzih/mkdocs-with-pdf#142](https://github.com/orzih/mkdocs-with-pdf/issues/142)
- [orzih/mkdocs-with-pdf#168](https://github.com/orzih/mkdocs-with-pdf/issues/168)
- [quarto-dev/quarto-cli#997](https://github.com/quarto-dev/quarto-cli/issues/997)
- [quarto-dev/quarto-cli#3518](https://github.com/quarto-dev/quarto-cli/issues/3518)
- [quarto-dev/quarto-cli#7962](https://github.com/quarto-dev/quarto-cli/issues/7962)
- [quarto-dev/quarto-cli#10961](https://github.com/quarto-dev/quarto-cli/issues/10961)
- [quarto-dev/quarto-cli#14166](https://github.com/quarto-dev/quarto-cli/issues/14166)
- [rust-lang/mdBook#88](https://github.com/rust-lang/mdBook/issues/88)
- [rust-lang/mdBook#723](https://github.com/rust-lang/mdBook/issues/723)
- [rust-lang/mdBook#730](https://github.com/rust-lang/mdBook/issues/730)
- [rust-lang/mdBook#762](https://github.com/rust-lang/mdBook/issues/762)
- [rust-lang/mdBook#771](https://github.com/rust-lang/mdBook/issues/771)
- [rust-lang/mdBook#815](https://github.com/rust-lang/mdBook/issues/815)
- [rust-lang/mdBook#839](https://github.com/rust-lang/mdBook/issues/839)
- [rust-lang/mdBook#1817](https://github.com/rust-lang/mdBook/issues/1817)
- [rust-lang/mdBook#2316](https://github.com/rust-lang/mdBook/issues/2316)
- [rust-lang/mdBook#2467](https://github.com/rust-lang/mdBook/issues/2467)
- [shd101wyy/vscode-markdown-preview-enhanced#67](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/67)
- [shd101wyy/vscode-markdown-preview-enhanced#228](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/228)
- [shd101wyy/vscode-markdown-preview-enhanced#446](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/446)
- [shd101wyy/vscode-markdown-preview-enhanced#500](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/500)
- [shd101wyy/vscode-markdown-preview-enhanced#568](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/568)
- [shd101wyy/vscode-markdown-preview-enhanced#588](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/588)
- [shd101wyy/vscode-markdown-preview-enhanced#727](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/727)
- [shd101wyy/vscode-markdown-preview-enhanced#1069](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/1069)
- [shd101wyy/vscode-markdown-preview-enhanced#1163](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/1163)
- [shd101wyy/vscode-markdown-preview-enhanced#1911](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/1911)
- [shd101wyy/vscode-markdown-preview-enhanced#2219](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues/2219)
- [simonhaenisch/md-to-pdf#10](https://github.com/simonhaenisch/md-to-pdf/issues/10)
- [simonhaenisch/md-to-pdf#22](https://github.com/simonhaenisch/md-to-pdf/issues/22)
- [simonhaenisch/md-to-pdf#23](https://github.com/simonhaenisch/md-to-pdf/issues/23)
- [simonhaenisch/md-to-pdf#74](https://github.com/simonhaenisch/md-to-pdf/issues/74)
- [simonhaenisch/md-to-pdf#83](https://github.com/simonhaenisch/md-to-pdf/issues/83)
- [simonhaenisch/md-to-pdf#92](https://github.com/simonhaenisch/md-to-pdf/issues/92)
- [simonhaenisch/md-to-pdf#342](https://github.com/simonhaenisch/md-to-pdf/issues/342)
- [typora/typora-issues#88](https://github.com/typora/typora-issues/issues/88)
- [typora/typora-issues#118](https://github.com/typora/typora-issues/issues/118)
- [typora/typora-issues#249](https://github.com/typora/typora-issues/issues/249)
- [typora/typora-issues#294](https://github.com/typora/typora-issues/issues/294)
- [typora/typora-issues#297](https://github.com/typora/typora-issues/issues/297)
- [typora/typora-issues#379](https://github.com/typora/typora-issues/issues/379)
- [typora/typora-issues#597](https://github.com/typora/typora-issues/issues/597)
- [typora/typora-issues#608](https://github.com/typora/typora-issues/issues/608)
- [typora/typora-issues#715](https://github.com/typora/typora-issues/issues/715)
- [typora/typora-issues#824](https://github.com/typora/typora-issues/issues/824)
- [typora/typora-issues#888](https://github.com/typora/typora-issues/issues/888)
- [typora/typora-issues#912](https://github.com/typora/typora-issues/issues/912)
- [typora/typora-issues#998](https://github.com/typora/typora-issues/issues/998)
- [typora/typora-issues#1138](https://github.com/typora/typora-issues/issues/1138)
- [typora/typora-issues#1349](https://github.com/typora/typora-issues/issues/1349)
- [typora/typora-issues#1696](https://github.com/typora/typora-issues/issues/1696)
- [typora/typora-issues#1732](https://github.com/typora/typora-issues/issues/1732)
- [typora/typora-issues#1765](https://github.com/typora/typora-issues/issues/1765)
- [typora/typora-issues#1999](https://github.com/typora/typora-issues/issues/1999)
- [typora/typora-issues#3349](https://github.com/typora/typora-issues/issues/3349)
- [typora/typora-issues#4383](https://github.com/typora/typora-issues/issues/4383)
- [typst/typst#133](https://github.com/typst/typst/issues/133)
- [typst/typst#144](https://github.com/typst/typst/issues/144)
- [typst/typst#161](https://github.com/typst/typst/issues/161)
- [typst/typst#195](https://github.com/typst/typst/issues/195)
- [typst/typst#352](https://github.com/typst/typst/issues/352)
- [typst/typst#380](https://github.com/typst/typst/issues/380)
- [typst/typst#558](https://github.com/typst/typst/issues/558)
- [typst/typst#792](https://github.com/typst/typst/issues/792)
- [typst/typst#1097](https://github.com/typst/typst/issues/1097)
- [typst/typst#1295](https://github.com/typst/typst/issues/1295)
- [typst/typst#1421](https://github.com/typst/typst/issues/1421)
- [typst/typst#1465](https://github.com/typst/typst/issues/1465)
- [typst/typst#2032](https://github.com/typst/typst/issues/2032)
- [typst/typst#2942](https://github.com/typst/typst/issues/2942)
- [typst/typst#4411](https://github.com/typst/typst/issues/4411)
- [typst/typst#7006](https://github.com/typst/typst/issues/7006)
- [yzane/vscode-markdown-pdf#21](https://github.com/yzane/vscode-markdown-pdf/issues/21)
- [yzane/vscode-markdown-pdf#30](https://github.com/yzane/vscode-markdown-pdf/issues/30)
- [yzane/vscode-markdown-pdf#75](https://github.com/yzane/vscode-markdown-pdf/issues/75)
- [yzane/vscode-markdown-pdf#92](https://github.com/yzane/vscode-markdown-pdf/issues/92)
- [yzane/vscode-markdown-pdf#96](https://github.com/yzane/vscode-markdown-pdf/issues/96)
- [yzane/vscode-markdown-pdf#103](https://github.com/yzane/vscode-markdown-pdf/issues/103)
- [yzane/vscode-markdown-pdf#108](https://github.com/yzane/vscode-markdown-pdf/issues/108)
- [yzane/vscode-markdown-pdf#109](https://github.com/yzane/vscode-markdown-pdf/issues/109)
- [yzane/vscode-markdown-pdf#125](https://github.com/yzane/vscode-markdown-pdf/issues/125)
- [yzane/vscode-markdown-pdf#131](https://github.com/yzane/vscode-markdown-pdf/issues/131)
- [yzane/vscode-markdown-pdf#159](https://github.com/yzane/vscode-markdown-pdf/issues/159)
- [yzane/vscode-markdown-pdf#173](https://github.com/yzane/vscode-markdown-pdf/issues/173)
- [yzane/vscode-markdown-pdf#189](https://github.com/yzane/vscode-markdown-pdf/issues/189)
- [yzane/vscode-markdown-pdf#191](https://github.com/yzane/vscode-markdown-pdf/issues/191)
- [yzane/vscode-markdown-pdf#210](https://github.com/yzane/vscode-markdown-pdf/issues/210)
- [yzane/vscode-markdown-pdf#247](https://github.com/yzane/vscode-markdown-pdf/issues/247)
- [yzane/vscode-markdown-pdf#276](https://github.com/yzane/vscode-markdown-pdf/issues/276)
- [yzane/vscode-markdown-pdf#304](https://github.com/yzane/vscode-markdown-pdf/issues/304)
- [yzane/vscode-markdown-pdf#341](https://github.com/yzane/vscode-markdown-pdf/issues/341)
- [yzane/vscode-markdown-pdf#342](https://github.com/yzane/vscode-markdown-pdf/issues/342)
- [yzane/vscode-markdown-pdf#381](https://github.com/yzane/vscode-markdown-pdf/issues/381)
- [Zettlr/Zettlr#335](https://github.com/Zettlr/Zettlr/issues/335)
- [Zettlr/Zettlr#812](https://github.com/Zettlr/Zettlr/issues/812)
- [Zettlr/Zettlr#1079](https://github.com/Zettlr/Zettlr/issues/1079)
- [Zettlr/Zettlr#1966](https://github.com/Zettlr/Zettlr/issues/1966)
- [Zettlr/Zettlr#2861](https://github.com/Zettlr/Zettlr/issues/2861)
- [Zettlr/Zettlr#3217](https://github.com/Zettlr/Zettlr/issues/3217)
- [Zettlr/Zettlr#3708 (discussion)](https://github.com/Zettlr/Zettlr/discussions/3708)
- [Zettlr/Zettlr#4982](https://github.com/Zettlr/Zettlr/issues/4982)
- [Zettlr/Zettlr#6002](https://github.com/Zettlr/Zettlr/issues/6002)
- [Zettlr/Zettlr#6552](https://github.com/Zettlr/Zettlr/issues/6552)
- [zhaoterryy/mkdocs-pdf-export-plugin#43](https://github.com/zhaoterryy/mkdocs-pdf-export-plugin/issues/43)

**Forums and forum topics**

- <https://forum.obsidian.md/>
- <https://discourse.joplinapp.org/>
- <https://discuss.logseq.com/>
- <https://discourse.joplinapp.org/t/export-notebook-to-pdf/1801>
- <https://discourse.joplinapp.org/t/export-pdf-with-bookmarks/22114>
- <https://discourse.joplinapp.org/t/export-to-pdf-in-landscape/2124>
- <https://discourse.joplinapp.org/t/how-to-create-a-new-page-for-pdf-export/11322>
- <https://discourse.joplinapp.org/t/how-to-make-joplin-codes-printable/27820>
- <https://discourse.joplinapp.org/t/joplin-not-opening-printer/45131>
- <https://discourse.joplinapp.org/t/note-export-to-pdf-hyperlinks-inactive/2126>
- <https://discourse.joplinapp.org/t/print-header-footer/1581>
- <https://discourse.joplinapp.org/t/show-position-of-pdf-pagebreakes/23320>
- <https://discuss.logseq.com/t/add-a-print-function-to-the-desktop-app/7032>
- <https://discuss.logseq.com/t/command-line-to-export-pages-and-data/2871>
- <https://discuss.logseq.com/t/pandoc-plugin-for-exporting-export-to-pdf/1247>
- <https://forum.obsidian.md/t/accessibility-issues-with-code-blocks-in-exported-pdfs/60590>
- <https://forum.obsidian.md/t/add-page-numbers-to-pdf-export/32525>
- <https://forum.obsidian.md/t/add-printing-capability-electron-has-the-api/54905>
- <https://forum.obsidian.md/t/an-a4-page-view-mode/46339>
- <https://forum.obsidian.md/t/built-in-pdf-export-drops-chinese-characters-on-macos-unless-a-cjk-font-is-forced/113392>
- <https://forum.obsidian.md/t/cannot-render-latex-formula-in-table-in-exported-pdf-while-it-can-be-seen-in-editor/78638>
- <https://forum.obsidian.md/t/column-layout-for-pdf-export-via-css/63281>
- <https://forum.obsidian.md/t/customizing-pdf-export-per-note/34802>
- <https://forum.obsidian.md/t/emoji-in-headings-arent-displayed-in-pdf-exports/68482>
- <https://forum.obsidian.md/t/error-in-export-to-pdf-for-mermaid-diagrams/103994>
- <https://forum.obsidian.md/t/export-all-linked-notes/5323>
- <https://forum.obsidian.md/t/export-multiple-notes-to-pdf/34323>
- <https://forum.obsidian.md/t/export-pdf-embedded-image-size/74608>
- <https://forum.obsidian.md/t/export-pdf-fails-on-linux/83364>
- <https://forum.obsidian.md/t/export-pdf-via-command-line/19066>
- <https://forum.obsidian.md/t/export-to-pdf-export-should-include-a-document-toc-use-headings-as-bookmarks-in-the-pdf-table-of-content/9282>
- <https://forum.obsidian.md/t/export-to-pdf-in-a-theme-other-than-the-current-theme/8391>
- <https://forum.obsidian.md/t/export-to-pdf-remember-save-location-or-options-for-default-location/116106>
- <https://forum.obsidian.md/t/exporting-with-citations/75428>
- <https://forum.obsidian.md/t/generate-custom-pdfs-with-pandoc-panrun-and-the-eisvogel-latex-template/22237>
- <https://forum.obsidian.md/t/how-to-style-the-pdf-with-media-print/9673>
- <https://forum.obsidian.md/t/latex-inspired-pdf-export-theme/23354>
- <https://forum.obsidian.md/t/linux-obsidian-exporting-to-pdf-produces-white-text-on-white-when-color-scheme-is-set-to-adapt-to-system/83571>
- <https://forum.obsidian.md/t/math-is-not-rendered-correctly-in-pdf-export-if-the-document-is-not-fully-scrolled-before/112212>
- <https://forum.obsidian.md/t/mobile-pdf-export/15753>
- <https://forum.obsidian.md/t/page-breaks-for-pdfs/13107>
- <https://forum.obsidian.md/t/pdf-export-make-links-within-same-document-functional/16384>
- <https://forum.obsidian.md/t/pdf-export-settings-override-in-the-yaml-frontmatter/93133>
- <https://forum.obsidian.md/t/prevent-mermaid-charts-from-overflowing-the-page-in-export-to-pdf/13381>
- <https://forum.obsidian.md/t/properties-option-to-export-to-pdf/63899>
- <https://forum.obsidian.md/t/transclusion-on-export/3193>

**Product documentation and changelogs**

- <https://github.com/obsidianmd/obsidian-help/blob/master/en/Linking%20notes%20and%20files/PDFs.md>
- <https://obsidian.md/changelog/2020-12-14-desktop-v0.10.0>
- <https://mermaid.js.org/intro/>
- <https://github.com/mermaid-js/mermaid-cli#readme>
- <https://kroki.io/>
- <https://plantuml.com/starting>
- <https://quarto.org/docs/authoring/diagrams.html>
- <https://quarto.org/docs/output-formats/pdf-basics.html>
- <https://quarto.org/docs/output-formats/typst.html>
- <https://github.com/yzane/vscode-markdown-pdf#readme>
- <https://github.com/shd101wyy/markdown-preview-enhanced/blob/master/docs/diagrams.md>
- <https://github.com/shd101wyy/markdown-preview-enhanced/blob/master/docs/math.md>
- <https://github.com/shd101wyy/markdown-preview-enhanced/blob/master/docs/puppeteer.md>
- <https://github.com/shd101wyy/markdown-preview-enhanced/blob/master/docs/code-chunk.md>
- <https://github.com/simonhaenisch/md-to-pdf#readme>
- <https://pandoc.org/MANUAL.html#language-variables>
- <https://pandoc.org/MANUAL.html#option--number-sections>
- <https://pandoc.org/MANUAL.html#citations>
- <https://pandoc.org/MANUAL.html#syntax-highlighting>
- <https://pandoc.org/MANUAL.html#accessible-pdfs-and-pdf-archiving-standards>
- <https://pandoc.org/MANUAL.html#using-pandoc>
- <https://pandoc.org/MANUAL.html#a-note-about-security>
- <https://lierdakil.github.io/pandoc-crossref/>
- <https://support.typora.io/Export/>
- <https://doc.courtbouillon.org/weasyprint/stable/api_reference.html>
- <https://github.com/orzih/mkdocs-with-pdf#readme>
- <https://github.com/marp-team/marp-cli#readme>
- <https://github.com/HollowMan6/mdbook-pdf#readme>
- <https://rust-lang.github.io/mdBook/format/configuration/renderers.html>
- <https://typst.app/universe/package/cmarker/>
- <https://typst.app/docs/changelog/0.14.0/>
- <https://typst.app/docs/reference/pdf/>
- <https://docs.zettlr.com/en/export/>

**Law, standards and platform documentation**

- <https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32019L0882>
- <https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016L2102>
- <https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32021D1339>
- <https://www.federalregister.gov/documents/2024/04/24/2024-07758/nondiscrimination-on-the-basis-of-disability-accessibility-of-web-information-and-services-of-state>
- <https://www.federalregister.gov/documents/2026/04/20/2026-07663/extension-of-compliance-dates-for-nondiscrimination-on-the-basis-of-disability-accessibility-of-web>
- <https://www.ecfr.gov/api/renderer/v1/content/enhanced/current/title-28?part=35&section=35.104>
- <https://www.access-board.gov/ict/>
- <https://www.iso.org/standard/64599.html>
- <https://www.iso.org/standard/82278.html>
- <https://www.iso.org/standard/57229.html>
- <https://www.iso.org/standard/71832.html>
- <https://docs.verapdf.org/validation/>
- <https://www.w3.org/TR/css-text-3/#line-break-transform>
- <https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Print.html>
- <https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-startdocw>

**Issue trackers surveyed**

- <https://github.com/jgm/pandoc/issues>
- <https://github.com/simonhaenisch/md-to-pdf/issues>
- <https://github.com/alanshaw/markdown-pdf/issues>
- <https://github.com/yzane/vscode-markdown-pdf/issues>
- <https://github.com/shd101wyy/vscode-markdown-preview-enhanced/issues>
- <https://github.com/microsoft/vscode/issues>
- <https://github.com/rust-lang/mdBook/issues>
- <https://github.com/HollowMan6/mdbook-pdf/issues>
- <https://github.com/l1xnan/obsidian-better-export-pdf/issues>
- <https://github.com/typora/typora-issues/issues>
- <https://github.com/laurent22/joplin/issues>
- <https://github.com/Zettlr/Zettlr/issues>
- <https://github.com/logseq/logseq/issues>
- <https://github.com/marktext/marktext/issues>
- <https://github.com/marp-team/marp-cli/issues>
- <https://github.com/marp-team/marp-vscode/issues>
- <https://github.com/quarto-dev/quarto-cli/issues>
- <https://github.com/typst/typst/issues>
- <https://github.com/SabrinaJewson/cmarker.typ/issues>
- <https://github.com/Kozea/WeasyPrint/issues>
- <https://github.com/orzih/mkdocs-with-pdf/issues>
- <https://github.com/zhaoterryy/mkdocs-pdf-export-plugin/issues>
- <https://github.com/adrienbrignon/mkdocs-exporter/issues>
- <https://github.com/facebook/docusaurus/issues>
- <https://github.com/jean-humann/docs-to-pdf/issues>
- <https://github.com/GitbookIO/gitbook/issues>
- <https://github.com/joeyespo/grip/issues>
- <https://github.com/jmaupetit/md2pdf/issues>
- <https://github.com/mermaid-js/mermaid/issues>
- <https://github.com/mermaid-js/mermaid-cli/issues>
- <https://github.com/hedgedoc/hedgedoc/issues>
- <https://github.com/hackmdio/codimd/issues>

**RayoMD**

- <https://github.com/Butterski/rayomd#features>
- <https://github.com/Butterski/rayomd-gui#features>
