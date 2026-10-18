# Markdown-to-PDF Requests: Obsidian and Other Tools 2026-10-17

A follow-up to [[Markdown-to-PDF Market Needs 2026-10-17]]. That report surveyed 30 tools by theme;
this one goes deeper into Obsidian (its forum, changelog, help and the issue trackers of its export
plugins) and adds tools the first report did not cover or covered thinly: note apps (Notion, Bear,
Craft, iA Writer, Ulysses, Anytype, AppFlowy, AFFiNE, SiYuan, Trilium, Notable, Logseq, Joplin,
Zettlr, Typora), web editors (StackEdit, Dillinger, HackMD/CodiMD, Outline, Docmost), VS Code note
tools (Foam, Dendron), documentation and notebook tools (Hugo, Docsify, VitePress, Starlight,
Jupyter, Jupyter Book, MyST, R Markdown, Quarto, Sphinx, Asciidoctor PDF) and slide tools (Slidev,
Marp, Advanced Slides). It ends with proposals for the `rayomd` engine and CLI and for RayoMD GUI
that the first report and the plan do not already contain.

All sources were read on **2026-10-17**; every count below is as of that day.

## Scope and method

**Not repeated.** Threads and issues cited in the first report are not cited again as new
evidence. Where they matter for a proposal they are named with the first report's count and
marked *(first report)*.

**Demand measures.** The same as the first report:

- **GitHub:** the authenticated `gh api search/issues` endpoint sorted by reactions, per
  repository as a whole where it is an export tool (Better Export PDF, Pandoc Plugin, Enhancing
  Export, obsidian-export, Webpage HTML Export, Asciidoctor PDF) and with `pdf`, `export` or `print`
  keywords where it is not. Counts are 👍, comments, state and the year opened. Each issue cited
  was opened and its first post read (`gh api repos/OWNER/REPO/issues/N`).
- **GitHub Discussions:** the GraphQL `search(type: DISCUSSION)` endpoint, counted as upvotes.
- **Discourse forums:** `search.json` with `order:likes` and `order:views` for `pdf`, `export` and
  `print`, then the topic JSON (`/t/<id>.json`) of every hit whose title matched, giving likes
  (the topic's `like_count`, as in the first report), posts, views, state and, where the forum
  has votes (Logseq, Anytype), `vote_count`. 590 Obsidian topics, 300 Joplin, 252 Logseq, 221
  Anytype, 153 Hugo, 106 Jupyter, 82 Bear and 482 Posit (R Markdown) topics were fetched. The
  first post of each topic cited was read.
- **Install base:** Obsidian's own
  [`community-plugin-stats.json`](https://raw.githubusercontent.com/obsidianmd/obsidian-releases/master/community-plugin-stats.json)
  (cumulative downloads per plugin, 8,976 plugins listed). Downloads are not users, but they are
  the only first-party size measure Obsidian publishes.
- **What a tool supports:** its own documentation, README or changelog only. Notion, Bear, Craft,
  iA Writer and Ulysses have no public issue tracker for these requests; for them only first-party
  documentation is used, and Bear's own community forum where it exists.

Counts are not comparable across trackers, and old threads collect more likes and views. Help
threads with many views and few likes show how many people searched for an answer, not how many
asked for a feature.

**RayoMD baseline.** RayoMD 5.1 as described in the README *Features* and *Boundaries*, AGENTS.md
*Current Feature Surface*, [[Obsidian Notes]], [[Books]] and `docs/development/markdown_features_plan.md`
section 6, and issues [#29](https://github.com/Butterski/rayomd/issues/29) (CSS subset) and
[#30](https://github.com/Butterski/rayomd/issues/30) (VS Code extension); RayoMD GUI 1.2.0 (its
README). Four behaviours were checked in the source and are marked **(source read)**:

- a folder book takes "The Markdown files of a directory, not those of its subdirectories"
  (`src/core/book.cpp`, comment above `ListDirectory`);
- an Obsidian image embed `![[name.png]]` becomes an image whose path is the name as written,
  relative to the note, with no search of the vault (`src/core/dialect_rewrite.cpp`,
  `Converter::Embed`);
- front-matter `aliases` are not read anywhere in `src/core` (no match for `aliases` outside the
  highlighter);
- footnotes are "set after the text" ([[Native Markdown Support]], *Footnotes*), not at the foot
  of the page.

Estimates of size are the author's and are marked [INFERENCE] where they stand alone: **S** is
days, **M** is weeks, **L** is months of one developer.

**Unreachable or not used.**

- **help.obsidian.md** renders with JavaScript; its source in
  [obsidianmd/obsidian-help](https://github.com/obsidianmd/obsidian-help) was read instead, as in
  the first report.
- **Obsidian forum search** answered HTTP 429 (rate limit) to the query `pdf bookmarks order:likes`
  twice; the other 45 queries were retried until they answered.
- **forum.zettlr.com** answered 404; **forum.standardnotes.org** 526; **community.affine.pro** 500;
  **forum.affine.pro**, **forum.ia.net**, **forum.ulysses.app**, **forum.craft.do** and
  **community.notion.so** did not answer. Standard Notes' GitHub repository has issues disabled.
- **SiYuan's forum** (ld246.com) was not read; SiYuan's GitHub issues were.
- **GitHub Community discussions** (`community/community`): the GraphQL discussion search for
  `pdf`, `export`, `print`, `wiki` and `mermaid` returned no thread about exporting a README or wiki
  to PDF; the only `pdf in:title` hit is about viewing PDF files in the browser
  ([#48074](https://github.com/orgs/community/discussions/48074), 30 upvotes). No GitHub demand is
  reported from it.
- **Microsoft Loop** and Teams were not surveyed: no PDF-export tracker was found.
- **Reddit** was not used.

## Obsidian

### What Obsidian itself offers

- **Export to PDF** (desktop only): "Include file name as title", page size (A3, A4, A5, Legal,
  Letter, Tabloid), landscape, margin (Default, Minimal, None) and downscale percent. "Exports
  always use light styling"; a CSS snippet changes the look
  ([help source, *Export a note to PDF*](https://github.com/obsidianmd/obsidian-help/blob/master/en/Linking%20notes%20and%20files/PDFs.md)).
  There are still no headers, footers, page numbers, bookmarks or multi-note export.
- **Embedded notes are expanded** in Obsidian's own export: 0.13.25 "Fixed export to PDF doesn't
  expand embedded notes and instead show a scrollbar"
  ([changelog](https://obsidian.md/changelog/2022-02-18-desktop-v0.13.25/)).
- **Bases** (Obsidian's database views) "are now fully exported when using “Export to PDF.”"
  since 1.11 ([changelog](https://obsidian.md/changelog/2026-01-12-desktop-v1.11.4/)).
- **Mermaid:** "Fixed mermaid export to PDF render error" in 1.10.3
  ([changelog](https://obsidian.md/changelog/2025-11-11-desktop-v1.10.3/)).
- **Internal links:** 0.9.12 stopped generating "clickable app://obsidian.md links for internal
  links" ([changelog](https://obsidian.md/changelog/2020-11-10-desktop-v0.9.12/)). No later
  changelog entry makes them work, and the request to do so, the first report's top Obsidian
  request (310 likes), is still open.
- **Canvas** exports only as a PNG image (full canvas or viewport, zoom, logo, privacy mode)
  ([help source, *Export a canvas as an image*](https://github.com/obsidianmd/obsidian-help/blob/master/en/Plugins/Canvas.md)).
- **Obsidian CLI** arrived in 1.12, "a command line interface that lets you control Obsidian from
  your terminal" ([changelog](https://obsidian.md/changelog/2026-02-27-desktop-v1.12.4/)). It
  "requires the Obsidian app to be running", and its reference lists no PDF or export command
  ([help source](https://github.com/obsidianmd/obsidian-help/blob/master/en/Extending%20Obsidian/Obsidian%20CLI.md);
  no match for `pdf` in its 1,532 lines). The first report's request for PDF export from the
  command line (27 likes) is therefore still open in Obsidian.

### Size of the export-plugin market

From Obsidian's [`community-plugin-stats.json`](https://raw.githubusercontent.com/obsidianmd/obsidian-releases/master/community-plugin-stats.json),
cumulative downloads:

| Plugin | What it does for export | Downloads | Repository |
|---|---|---:|---|
| Dataview | queries whose output exists only in the app | 5,154,828 | [blacksmithgu/obsidian-dataview](https://github.com/blacksmithgu/obsidian-dataview) |
| Advanced Canvas | Canvas extensions | 920,957 | [Developer-Mike/obsidian-advanced-canvas](https://github.com/Developer-Mike/obsidian-advanced-canvas) |
| Advanced Slides | slides, PDF through the browser | 840,002 | [MSzturc/obsidian-advanced-slides](https://github.com/MSzturc/obsidian-advanced-slides) |
| Pandoc Plugin | Pandoc (LaTeX) export | 561,445 | [OliverBalfour/obsidian-pandoc](https://github.com/OliverBalfour/obsidian-pandoc) |
| Enhancing Export | Pandoc export | 463,243 | [mokeyish/obsidian-enhancing-export](https://github.com/mokeyish/obsidian-enhancing-export) |
| Better Export PDF | Electron PDF with bookmarks, page numbers, several files | 357,637 | [l1xnan/obsidian-better-export-pdf](https://github.com/l1xnan/obsidian-better-export-pdf) |
| Longform | compiles scenes into one manuscript | 191,702 | [kevboh/longform](https://github.com/kevboh/longform) |
| Webpage HTML Export | vault to HTML | 158,583 | [KosmosisDire/obsidian-webpage-export](https://github.com/KosmosisDire/obsidian-webpage-export) |
| Print | system print dialog, also folders | 53,262 | [marijnbent/obsidian-print](https://github.com/marijnbent/obsidian-print) |
| Advanced PDF Export | presets, page breaks, live preview | 21,557 | [shrekbytes/advanced-pdf-export](https://github.com/shrekbytes/advanced-pdf-export) |
| Dataview Serializer | writes Dataview output into the note as Markdown | 20,568 | [dsebastien/obsidian-dataview-serializer](https://github.com/dsebastien/obsidian-dataview-serializer) |
| PDF break page | a hotkey that inserts a page break | 18,032 | [corentin-godefroy/Obsidian-BreakPage](https://github.com/corentin-godefroy/Obsidian-BreakPage) |
| Canvas2Document | turns a canvas into a linear document | 17,652 | [slnsys/obsidian-canvas2document](https://github.com/slnsys/obsidian-canvas2document) |

The five plugins that write PDF or print (Pandoc Plugin, Enhancing Export, Better Export PDF,
Print, Advanced PDF Export) total **1,457,144** downloads. Their READMEs show what users install
them for: Better Export PDF lists "export preview", "outline bookmarks", custom margins, page
numbers, "PDF metadata from front matter", "internal links within file", "multiple Markdown files
(folder or specified files) into one PDF file", batch export and "all content onto a single page"
([README](https://github.com/l1xnan/obsidian-better-export-pdf#readme)); Print prints "selected
notes" and "all notes in a folder" ([README](https://github.com/marijnbent/obsidian-print#readme));
Advanced PDF Export has "seven style presets", code themes, Mermaid and "auto-insert [page
breaks] before every H1 or H2" ([README](https://github.com/shrekbytes/advanced-pdf-export#readme)).
All of them run inside the Electron app ("Desktop only — requires the Obsidian desktop app (uses
Electron's print pipeline)", Advanced PDF Export README) or call Pandoc.

### Forum threads not in the first report

Ordered by theme; likes, posts, views, state and year as of 2026-10-17.

**The original request and general export.**

- [Export to PDF](https://forum.obsidian.md/t/export-to-pdf/2606) (238 likes, 67 posts, 70,220
  views, closed, 2020), now in the feature archive. Its first post already asks to "Make PDF from
  combination of articles sharing a hashtag" and to "Select manually articles for printing and
  make single PDF with option to rearrange articles" — neither exists in Obsidian today.
- [How can I export Obsidian files?](https://forum.obsidian.md/t/how-can-i-export-obsidian-files/1099)
  (26 likes, 11 posts, 75,994 views, closed, 2020).

**A whole vault or folder as one document.**

- [PDF Export the entire vault with backlinks](https://forum.obsidian.md/t/pdf-export-the-entire-vault-with-backlinks/13227)
  (24 likes, 19 posts, 17,101 views, open, 2021).
- [Will pay for dev: Vault to PDF](https://forum.obsidian.md/t/will-pay-for-dev-vault-to-pdf/33335)
  (18 likes, 8 posts, 1,734 views, open, 2022): notes sorted by title, "Automatic page numbers",
  "An automatically-generated ToC", an index.
- [Export entire vault as a book](https://forum.obsidian.md/t/export-entire-vault-as-a-book/32845)
  (13 likes, 1 post, 2,119 views, open, 2022): links that "display their page number".
- [How to export multiple notes as a single PDF document?](https://forum.obsidian.md/t/how-to-export-multiple-notes-as-a-single-pdf-document/77159)
  (2 likes, 4 posts, 10,010 views, closed, 2024): the user built one note that embeds the
  sections, but "The embedded sections are indented and have a “quotation stripe”" and "the
  embedded chapters are not included in the TOC".
- [How do I export an entire Vault to a Single File?](https://forum.obsidian.md/t/how-do-i-export-an-entire-vault-to-a-single-file/81878)
  (1 like, 3 posts, 9,682 views, closed, 2024).
- [Export a complete vault as single html](https://forum.obsidian.md/t/export-a-complete-vault-as-single-html/6757)
  (58 likes, 34 posts, 13,989 views, open, 2020), and the Webpage HTML Export announcement
  [HTML Export Plugin](https://forum.obsidian.md/t/html-export-plugin/51743) (57 likes, 65 posts,
  47,690 views, open, 2023). HTML, not PDF, but the same "whole vault, offline, one file" need.

**Linked notes and transclusion.**

- [Robust export tool: Pull in links when exporting](https://forum.obsidian.md/t/robust-export-tool-pull-in-links-when-exporting/3937)
  (19 likes, 5 posts, 1,375 views, open, 2020): "prompt you to pull in all related notes … decide
  the order … Bonus if the wiki links can help you jump around the document".
- [Advanced Export/Print Plugin](https://forum.obsidian.md/t/advanced-export-print-plugin/44231)
  (5 likes, 4 posts, 9,568 views, open, 2022): include all internally linked notes "in an
  appendix within the PDF".
- [Export transcluded notes to text (or a new note)](https://forum.obsidian.md/t/export-transcluded-notes-to-text-or-a-new-note/46257)
  (14 likes, 8 posts, 2,811 views, open, 2022): transclusion "has been used to write articles,
  books, and even dissertations", and in the PDF "the transclusion is often formatted differently
  than the rest of the text".
- [Transclusion left border in callout not printed in PDF](https://forum.obsidian.md/t/transclusion-left-border-in-callout-not-printed-in-pdf/49086)
  (0 likes, 2 posts, 813 views, open, 2022).
- [Take folded headers and lists into consideration when exporting to PDF](https://forum.obsidian.md/t/take-folded-headers-and-lists-into-consideration-when-exporting-to-pdf/16427)
  (11 likes, 4 posts, 707 views, open, 2021): keep folded parts folded (Anytype users ask the
  opposite, below).

**Canvas.**

- [Exporting Canvas to HTML (and PDF)](https://forum.obsidian.md/t/exporting-canvas-to-html-and-pdf/60331)
  (37 likes, 22 posts, 32,275 views, open, 2023): a developer-console script, so that "external
  links in your canvas will be clickable in the PDF".
- [Add SVG export feature to Canvas](https://forum.obsidian.md/t/add-svg-export-feature-to-canvas/54379)
  (57 likes, 13 posts, 6,171 views, open, 2023): PNG "is not suitable to create and share
  clickable visuals".
- [Canvas: Export Canvas as Image File](https://forum.obsidian.md/t/canvas-export-canvas-as-image-file/49832)
  (13 likes, 5 posts, 23,204 views, closed, 2022), since served by the PNG export above.
- [Export canvas into pdfs](https://forum.obsidian.md/t/export-canvas-into-pdfs/58193) (12 likes,
  2 posts, 1,692 views, open, 2023).
- [Export / Get canvas content as a text list](https://forum.obsidian.md/t/export-get-canvas-content-as-a-text-list/52948)
  (11 likes, 1 post, 1,339 views, open, 2023).
- A canvas file is open JSON: nodes of type `text` ("plain text with Markdown syntax"), `file`,
  `link` and `group` with integer `x`, `y`, `width`, `height`, and edges with sides, arrow ends,
  colours and labels ([JSON Canvas 1.0](https://jsoncanvas.org/spec/1.0/)).

**Dataview and Bases.**

- [Bases: Export to PDF not showing Bases content](https://forum.obsidian.md/t/bases-export-to-pdf-not-showing-bases-content/101158)
  (19 likes, 9 posts, 1,238 views, closed, 2025), fixed in 1.11 (above).
- [Option to make a pdf Export from bases](https://forum.obsidian.md/t/option-to-make-a-pdf-export-from-bases/101090)
  (9 likes, 4 posts, 885 views, closed, 2025) and
  [Add “Export to PDF…” support for Bases](https://forum.obsidian.md/t/add-export-to-pdf-support-for-bases/114612)
  (4 likes, 2 posts, 116 views, open, 2026): "Respect current filters, sorting, and visible columns".
- [Export Dataview as CSV](https://forum.obsidian.md/t/export-dataview-as-csv/37719) (23 likes,
  7 posts, 14,584 views, closed, 2022). CSV, not PDF.

**Page layout.**

- [Export PDF with page number](https://forum.obsidian.md/t/export-pdf-with-page-number/10255)
  (13 likes, 7 posts, 4,283 views, closed, 2020), with a CSS `@page` attempt that does not work.
- [How to make a Footer (and header) in PDF export](https://forum.obsidian.md/t/how-to-make-a-footer-and-header-in-pdf-export/22121)
  (1 like, 2 posts, 6,302 views, closed, 2021): Pandoc "raises its own issues with formatting (and
  the external dependency outside of obsidian)".
- [Page breaks for PDF (again)](https://forum.obsidian.md/t/page-breaks-for-pdf-again/101637)
  (10 likes, 3 posts, 6,431 views, closed, 2025): pages should break "Not during a paragraph or
  item".
- [Ability to choose where page breaks in PDF](https://forum.obsidian.md/t/ability-to-choose-where-page-breaks-in-pdf/27120)
  (3 likes, 4 posts, 8,050 views, closed, 2021).
- [Displaying Page Breaks in both the Preview and Editor View](https://forum.obsidian.md/t/displaying-page-breaks-in-both-the-preview-and-editor-view/10022)
  (10 likes, 8 posts, 1,839 views, open, 2020).
- [Exporting notes to a one-page PDF](https://forum.obsidian.md/t/exporting-notes-to-a-one-page-pdf/20413)
  (0 likes, 3 posts, 6,180 views, closed, 2021): "one long one-page PDF file".
- [Export one slide per one PDF page](https://forum.obsidian.md/t/export-one-slide-per-one-pdf-page/17627)
  (10 likes, 3 posts, 4,739 views, closed, 2021).

**Footnotes.**

- [Make footnotes inside exported PDFs work](https://forum.obsidian.md/t/make-footnotes-inside-exported-pdfs-work/9020)
  (9 likes, 5 posts, 1,849 views, open, 2020): reference links are "just colored pieces of text".
- [PDF export of note with footnotes based on pages](https://forum.obsidian.md/t/pdf-export-of-note-with-footnotes-based-on-pages/77131)
  (0 likes, 3 posts, 830 views, closed, 2024): a mixed Persian and English book moving from DOCX,
  wanting footnotes at the foot of each page.

**Look, fonts and printing on paper.**

- [PDF export theme?](https://forum.obsidian.md/t/pdf-export-theme/12023) (14 likes, 5 posts,
  8,088 views, closed, 2021): the user's theme "makes for an illegible PDF".
- [Export To PDF with no color theme](https://forum.obsidian.md/t/export-to-pdf-with-no-color-theme/68231)
  (9 likes, 12 posts, 4,735 views, open, 2023): on "a monochrome printer, highlighted (red) words …
  may appear as light grey".
- [PDF Export with Black Text](https://forum.obsidian.md/t/pdf-export-with-black-text/15435)
  (2 likes, 6 posts, 6,356 views, closed, 2021).
- [How to change font size of exported pdf?](https://forum.obsidian.md/t/how-to-change-font-size-of-exported-pdf/60345)
  (2 likes, 3 posts, 6,891 views, closed, 2023).
- Font bugs of the Electron export:
  [Pdf Export Changed Fonts on Me](https://forum.obsidian.md/t/pdf-export-changed-fonts-on-me/55383)
  (11 likes, 15 posts, 5,101 views, closed, 2023);
  [PDF Export Font Style Always Glitches](https://forum.obsidian.md/t/pdf-export-font-style-always-glitches/55008)
  (10 likes, 30 posts, 3,889 views, closed, 2023);
  [Exported PDF on macOS produces backward text with copy+paste](https://forum.obsidian.md/t/exported-pdf-on-macos-produces-backward-text-with-copy-paste/50998)
  (10 likes, 14 posts, 3,760 views, closed, 2022).
- [PDF Export is ignoring YAML CSS class](https://forum.obsidian.md/t/pdf-export-is-ignoring-yaml-css-class/19731)
  (20 likes, 10 posts, 3,421 views, closed, 2021): per-note styling through `cssclass`.
- [Exclude Tags From Export](https://forum.obsidian.md/t/exclude-tags-from-export/10242) (10 likes,
  4 posts, 1,545 views, open, 2020): inline tags "all over the place within my documents".

**Printing.** The first report counted "Add printing capability" (140 likes). More threads ask the
same:

- [What methods are there to PRINT with Obsidian?](https://forum.obsidian.md/t/what-methods-are-there-to-print-with-obsidian/54629)
  (14 likes, 4 posts, **44,558 views**, closed, 2023): "everyone literally just keeps saying:
  “Export to PDF, then Print”".
- [Print](https://forum.obsidian.md/t/print/3506) (20 likes, 9 posts, 12,941 views, closed, 2020).
- [Print pdf](https://forum.obsidian.md/t/print-pdf/441) (26 likes, 4 posts, 1,277 views, open, 2020).
- [Print file capability](https://forum.obsidian.md/t/print-file-capability/2169) (17 likes,
  11 posts, 1,206 views, closed, 2020).
- [Print plugin](https://forum.obsidian.md/t/print-plugin/73753) (16 likes, 7 posts, 3,056 views,
  open, 2023).

**Images and attachments.**

- [Images are not visible when I try to convert markdown to PDF](https://forum.obsidian.md/t/images-are-not-visible-when-i-try-to-convert-markdown-to-pdf/1722)
  (13 likes, 16 posts, 9,535 views, closed, 2020).
- [Export all images/attachments embedded in a note](https://forum.obsidian.md/t/export-all-images-attachments-embedded-in-a-note/15162)
  (17 likes, 3 posts, 3,402 views, open, 2021).
- [Embedded PDFs export as blank space (sometimes)](https://forum.obsidian.md/t/embedded-pdfs-export-as-blank-space-sometimes/80801)
  (0 likes, 2 posts, 517 views, closed, 2024).

**Already served by RayoMD.** [Internal heading links in exported pdf](https://forum.obsidian.md/t/internal-heading-links-in-exported-pdf/16276)
(29 likes, 8 posts, 4,516 views, closed, 2021) and
[PDF generation: Support YAML frontmatter to fill in PDF metadata](https://forum.obsidian.md/t/pdf-generation-support-yaml-frontmatter-to-fill-in-pdf-metadata/14141)
(11 likes, 4 posts, 1,939 views, open, 2021) ask for what RayoMD already does (clickable heading
links; front matter in `/Info` and XMP).

### Export-plugin issue trackers

**Pandoc Plugin** ([issues](https://github.com/OliverBalfour/obsidian-pandoc/issues), 561,445
downloads). Its most-reacted issues are about combining notes, not PDF styling:

- [obsidian-pandoc#41](https://github.com/OliverBalfour/obsidian-pandoc/issues/41) "Export a
  markdown folder as a single document" (47 👍, 4 comments, open, 2021): files in name order such
  as "000 Introduction, 002 Chapter 1".
- [obsidian-pandoc#43](https://github.com/OliverBalfour/obsidian-pandoc/issues/43) "export from
  outline, and/or nested inclusions" (23 👍, 1 comment, open, 2021): a nested list of `[[page]]`
  links as the order of a manuscript, and `![[page_2]]` that itself embeds `![[page_3]]`.
- Image paths: [obsidian-pandoc#81](https://github.com/OliverBalfour/obsidian-pandoc/issues/81)
  "Pandoc cannot find image file unless full relative path is used" (15 👍, 11 comments, open,
  2021) and [obsidian-pandoc#118](https://github.com/OliverBalfour/obsidian-pandoc/issues/118)
  (11 👍, 8 comments, open, 2022).
- [obsidian-pandoc#88](https://github.com/OliverBalfour/obsidian-pandoc/issues/88) "Maintainer
  status and future ownership?" (16 👍, 17 comments, open, 2021) and
  [obsidian-pandoc#188](https://github.com/OliverBalfour/obsidian-pandoc/issues/188) "PDF Export
  to LaTeX broken after recent Obsidian update" (6 👍, 9 comments, open, 2023).
- [obsidian-pandoc#174](https://github.com/OliverBalfour/obsidian-pandoc/issues/174) "Comments are
  displayed in output" (6 👍, open, 2023); [obsidian-pandoc#23](https://github.com/OliverBalfour/obsidian-pandoc/issues/23)
  "Embed syntax with block references doesn't work" (5 👍, 6 comments, open, 2021);
  [obsidian-pandoc#80](https://github.com/OliverBalfour/obsidian-pandoc/issues/80) "transclusions
  don't work" (1 👍, 5 comments, open, 2021).

**Enhancing Export** ([issues](https://github.com/mokeyish/obsidian-enhancing-export/issues),
463,243 downloads):

- [obsidian-enhancing-export#74](https://github.com/mokeyish/obsidian-enhancing-export/issues/74)
  "Make plugin compatible with wikilinks and all paths" (5 👍, 23 comments, closed as completed,
  2023).
- [obsidian-enhancing-export#14](https://github.com/mokeyish/obsidian-enhancing-export/issues/14)
  "Embedded notes are not exported" (4 👍, 13 comments, open, 2022): "only the link is shown".
- [obsidian-enhancing-export#291](https://github.com/mokeyish/obsidian-enhancing-export/issues/291)
  Mermaid (4 👍, open, 2025); [#148](https://github.com/mokeyish/obsidian-enhancing-export/issues/148)
  block-reference embeds (2 👍, open, 2024).

**Better Export PDF** (357,637 downloads). The first report cited #117, #195, #290, #336, #339 and
#403; beyond those:

- [obsidian-better-export-pdf#409](https://github.com/l1xnan/obsidian-better-export-pdf/issues/409)
  "Internal links not working and linked notes not being exported with PDF" (4 👍, open, 2025).
- [obsidian-better-export-pdf#107](https://github.com/l1xnan/obsidian-better-export-pdf/issues/107)
  "Define page's separation in the preview" (4 👍, 7 comments, open, 2024).
- [obsidian-better-export-pdf#400](https://github.com/l1xnan/obsidian-better-export-pdf/issues/400)
  "PDF Bookmark Link to Locations" (3 👍, 6 comments, open, 2025): bookmarks no longer go to their
  headings.
- [obsidian-better-export-pdf#454](https://github.com/l1xnan/obsidian-better-export-pdf/issues/454)
  "Mermaid arrowheads (marker-end) disappear" (2 👍, open, 2026);
  [#442](https://github.com/l1xnan/obsidian-better-export-pdf/issues/442) Chinese text disappearing
  on macOS (3 comments, open, 2026).
- [obsidian-better-export-pdf#412](https://github.com/l1xnan/obsidian-better-export-pdf/issues/412)
  "Bases Table are not rendered" (1 👍, 3 comments, open, 2025);
  [#348](https://github.com/l1xnan/obsidian-better-export-pdf/issues/348) "Orphans and widows"
  (1 👍, open, 2024); [#124](https://github.com/l1xnan/obsidian-better-export-pdf/issues/124)
  header/footer data "from each document's YAML" (1 👍, closed as completed, 2024);
  [#366](https://github.com/l1xnan/obsidian-better-export-pdf/issues/366) "Export failed." (29
  comments, open, 2024).

**Webpage HTML Export** (158,583 downloads): its most-reacted issue is
[obsidian-webpage-export#49](https://github.com/KosmosisDire/obsidian-webpage-export/issues/49)
"Execute plugin outside Obsidian / from command line" (**42 👍**, 33 comments, open, 2023), then
[#140](https://github.com/KosmosisDire/obsidian-webpage-export/issues/140) "exporting using github
actions" (7 👍, 6 comments, open, 2023) and [#607](https://github.com/KosmosisDire/obsidian-webpage-export/issues/607)
a Node.js API (4 👍, open, 2025). Also [#207](https://github.com/KosmosisDire/obsidian-webpage-export/issues/207)
"Embedded pages / transclusions are not exported correctly" (6 👍, 9 comments, closed as completed,
2023), [#668](https://github.com/KosmosisDire/obsidian-webpage-export/issues/668) Bases (6 👍,
9 comments, open, 2025), export by tag [#27](https://github.com/KosmosisDire/obsidian-webpage-export/issues/27)
(2 👍, open, 2023) and [#323](https://github.com/KosmosisDire/obsidian-webpage-export/issues/323)
(3 👍, open, 2024), and [#95](https://github.com/KosmosisDire/obsidian-webpage-export/issues/95)
"Include embedded files in export (pdf, or attachments)" (1 👍, 8 comments, closed as completed,
2023).

**obsidian-export** (a Rust CLI that turns a vault into plain Markdown,
[issues](https://github.com/zoni/obsidian-export/issues)): [obsidian-export#97](https://github.com/zoni/obsidian-export/issues/97)
"Export notes with their attachments in the subfolders" (3 👍, open, 2022),
[#102](https://github.com/zoni/obsidian-export/issues/102) Dataview (3 👍, 4 comments, open, 2022),
[#141](https://github.com/zoni/obsidian-export/issues/141) Canvas (1 👍, open, 2023),
[#315](https://github.com/zoni/obsidian-export/issues/315) inline tags for `--only-tags` (1 👍,
open, 2024).

**Dataview** (5,154,828 downloads): [obsidian-dataview#42](https://github.com/blacksmithgu/obsidian-dataview/issues/42)
"“Burning out” dataviews" (**118 👍, 142 comments**, open, 2021). The first post wants a query's
result frozen into the note; the maintainer replied on 2021-03-19 (47 👍) that people ask for it
"for another application (Obsidian Publish)" and on 2022-02-14 (57 👍) planned "Export to Markdown"
and "Freeze as Markdown" modes. The third-party Dataview Serializer now writes query output as
Markdown so it "appears on Obsidian Publish websites" ([README](https://github.com/dsebastien/obsidian-dataview-serializer#readme)).
Also [obsidian-dataview#2373](https://github.com/blacksmithgu/obsidian-dataview/issues/2373)
"Make static version of note with the dataview output" (1 👍, open, 2024) and
[#1046](https://github.com/blacksmithgu/obsidian-dataview/issues/1046) "Data loss when generating
PDF using Data View JS query" (6 comments, open, 2022).

**Longform** (191,702 downloads): [longform#169](https://github.com/kevboh/longform/issues/169)
selecting scenes for the compile (4 👍, 8 comments, open, 2023), [#121](https://github.com/kevboh/longform/issues/121)
"Expand Wikilink Note content" (2 👍, 6 comments, open, 2022), [#142](https://github.com/kevboh/longform/issues/142)
"Export via Pandoc" (2 👍, 8 comments, open, 2023).

**Advanced Slides** (840,002 downloads): [obsidian-advanced-slides#208](https://github.com/MSzturc/obsidian-advanced-slides/issues/208)
"Print (save to pdf) is broken in Firefox" (5 👍, closed as completed, 2023) and
[#277](https://github.com/MSzturc/obsidian-advanced-slides/issues/277) PDF with vertical slides
(2 👍, open, 2023).

### What an Obsidian vault needs that RayoMD 5.1 lacks

RayoMD's `--dialect=obsidian` reads callouts, highlights, comments, wiki links and image embeds,
and in a book finds a linked note by its name anywhere in the book ([[Obsidian Notes]]). Against
the threads above, a vault exported as one PDF still lacks:

- **Subfolders.** A folder book takes only the folder's own Markdown files (source read). A vault
  is a tree of folders.
- **Attachments by name.** Obsidian writes `![[Pasted image 20240101.png]]` and finds the file in
  the vault's attachment folder; RayoMD looks for it beside the note (source read). The same
  problem filled the Pandoc plugins' trackers (obsidian-pandoc#81, #118; enhancing-export#74).
- **Note embeds.** `![[Note]]` is a link (README *Obsidian notes*), while Obsidian's own export
  expands it (changelog 0.13.25).
- **Aliases.** `[[Alias]]` resolved through a note's front-matter `aliases` is not read (source
  read).
- **Chapter titles for notes without a heading.** Obsidian notes are titled by their file name
  (the export's "Include file name as title" option). RayoMD's book bookmarks "nest the files'
  headings" ([[Books]]); [INFERENCE] a note without a heading gets no bookmark or TOC entry of its
  own.
- **Selection.** By tag, front-matter property or a hand-made order (the 238-like request);
  linked notes as an appendix; backlinks.
- **Inline `#tags`, Dataview and Bases blocks** print as text or code.

## Other tools

Each section gives the highest-demand PDF-export requests found, then what the tool's own
documentation says it does where that matters.

### Logseq (deeper)

Logseq's forum has votes. The first report cited the top export request (Pandoc and PDF, 110
votes), the command line (24 votes) and print (13 votes). Beyond those:

- [Option to export pages or whole namespaces including assets](https://discuss.logseq.com/t/option-to-export-pages-or-whole-namespaces-including-assets/14049)
  (13 votes, 1 post, 1,207 views, open, 2023): "~2000 assets".
- [Add either export to html or ability to copy while preserving format](https://discuss.logseq.com/t/add-either-export-to-html-or-ability-to-copy-while-preserving-format/1130)
  (17 likes, 8 votes, 14 posts, 5,613 views, open, 2021).
- [A Way To Export PDF as of (Jan 30 2024)?](https://discuss.logseq.com/t/a-way-to-export-pdf-as-of-jan-30-2024/24785)
  (6 posts, 7,220 views, open, 2024): "Im not that technical nor do I want to be".
- [Print an entire page](https://discuss.logseq.com/t/print-an-entire-page/1145) (7 posts, 6,976
  views, open, 2021): Chrome's print "does not work well".
- [How to export to Word and maintain the outline structure?](https://discuss.logseq.com/t/how-to-export-to-word-and-maintain-the-outline-structure/18746)
  (8 posts, 4,672 views, open, 2023): convert "hierarchy levels" into headings for long-form
  writing.
- Linked references in the export: [Export page with linked content to markdown](https://discuss.logseq.com/t/export-page-with-linked-content-to-markdown/9530)
  (8 likes, 1,900 views, open, 2022); [Export linked references with the page](https://discuss.logseq.com/t/export-linked-references-with-the-page/23287)
  (4 likes, 8 posts, 1,699 views, open, 2023): "send a PDF of the issues that a particular customer
  had"; [How to export or copy a page and include linked references?](https://discuss.logseq.com/t/how-to-export-or-copy-a-page-and-include-linked-references/26251)
  (3 likes, 8 posts, 2,780 views, open, 2024).
- Query results in the export: [How to export query results as markdown or rich text?](https://discuss.logseq.com/t/how-to-export-query-results-as-markdown-or-rich-text/20363)
  (18 likes, 20 posts, 3,204 views, open, 2023); GitHub discussion
  [logseq#7919](https://github.com/logseq/logseq/discussions/7919) (15 upvotes).
- GitHub discussion [logseq#11307](https://github.com/logseq/logseq/discussions/11307) (3 upvotes,
  2024) asks Logseq to invite the Better Export PDF author to write a PDF exporter.

### Joplin (deeper)

- [Export of multiple notes linked together, with custom level of recursivity](https://discourse.joplinapp.org/t/export-of-multiple-notes-linked-together-with-custom-level-of-recursivity/20949)
  (9 likes, 8 posts, 1,368 views, closed, 2021): internal links "do not export to .html or to
  .pdf".
- [Links to other notes in exported HTML](https://discourse.joplinapp.org/t/links-to-other-notes-in-exported-html/5601)
  (12 likes, 14 posts, 3,115 views, open, 2020).
- [Pandoc markdown with preview and export](https://discourse.joplinapp.org/t/pandoc-markdown-with-preview-and-export/1471)
  (25 likes, 15 posts, 6,832 views, open, 2019): wants configurable "chapter-numbering, individual
  footnotes, table of contents, … pagenumbering".
- [Export to pdf](https://discourse.joplinapp.org/t/export-to-pdf/25243) (5 posts, 6,084 views,
  closed, 2022); [Option to specify page size for PDF export](https://discourse.joplinapp.org/t/option-to-specify-page-size-for-pdf-export/2090)
  (6 posts, 2,208 views, open, 2019); [Pagebreak After Heading on PDF Export](https://discourse.joplinapp.org/t/pagebreak-after-heading-on-pdf-export/6672)
  (8 posts, 2,180 views, open, 2020): `break-after: avoid-page` ignored; [How to reduce font size
  of exported PDF](https://discourse.joplinapp.org/t/how-to-reduce-font-size-of-exported-pdf/5488)
  (3 likes, 1,950 views, open, 2020).
- GitHub: [joplin#5943](https://github.com/laurent22/joplin/issues/5943) "Export to pdf doesn't
  include pdfs" (1 👍, **34 comments**, open, 2022): an attached PDF is in the file but cannot be
  opened from it; [joplin#12708](https://github.com/laurent22/joplin/issues/12708) macOS printing
  and PDF export broken (closed as not planned, 2025); [joplin#15721](https://github.com/laurent22/joplin/issues/15721)
  handwritten notes exported "white ink on white paper" (open, 2026).

### Typora (deeper)

The first report cited the CLI (100 👍), several documents (36 👍), page options and numbers. Newer
or smaller:

- [typora-issues#6528](https://github.com/typora/typora-issues/issues/6528) "Full CLI Support …
  Export, Automation" (8 👍, open, **2026**): the CLI request is still being filed.
- [typora-issues#1451](https://github.com/typora/typora-issues/issues/1451) "Expose export options
  from 3rd party tools, like Pandoc" (12 👍, closed as completed, 2018);
  [#2948](https://github.com/typora/typora-issues/issues/2948) "Custom PDF export" (7 👍, closed
  as completed, 2019).
- Defects: [#3662](https://github.com/typora/typora-issues/issues/3662) math blocks with gaps in
  PDF (7 👍, closed as completed); [#3131](https://github.com/typora/typora-issues/issues/3131)
  "hyperlink lost in exported pdf" (4 👍, 7 comments, closed as completed);
  [#770](https://github.com/typora/typora-issues/issues/770) empty last page (4 👍, 9 comments);
  [#6655](https://github.com/typora/typora-issues/issues/6655) "PDF export missing table of
  contents on macOS 27" (3 👍, open, 2026); [#6656](https://github.com/typora/typora-issues/issues/6656)
  print dialog crash on Wayland (1 👍, open, 2026); [#6141](https://github.com/typora/typora-issues/issues/6141)
  "Text is printed dark gray instead of black" (5 comments, open, 2024).
- [#410](https://github.com/typora/typora-issues/issues/410) "reference (and include) other
  Markdown files" (7 👍, closed as completed, 2016).

### Zettlr (deeper)

- [Zettlr#1162](https://github.com/Zettlr/Zettlr/issues/1162) "Embed other notes in a note" (8 👍,
  **28 comments**, open, 2020): include `a.md` in `b.md` "when you export the file to .pdf or
  .docx".
- [Zettlr#532](https://github.com/Zettlr/Zettlr/issues/532) admonitions (10 👍, 20 comments, closed
  as completed, 2020); [Zettlr#640](https://github.com/Zettlr/Zettlr/issues/640) references to
  equations and sections (6 👍, closed as completed, 2020);
  [Zettlr#1842](https://github.com/Zettlr/Zettlr/issues/1842) "Execute arbitrary command for
  export" (3 👍, 12 comments, closed as completed, 2021); [Zettlr#6416](https://github.com/Zettlr/Zettlr/issues/6416)
  "Repeat Last Export Action" (1 👍, open, 2026).
- Discussions: [#3644](https://github.com/Zettlr/Zettlr/discussions/3644) projects, TOC and Zotero
  for papers (5 upvotes); [#2749](https://github.com/Zettlr/Zettlr/discussions/2749) heading colours
  in exported PDFs (3 upvotes); [#3604](https://github.com/Zettlr/Zettlr/discussions/3604) "Section
  numbers not generated automatically" (1 upvote).

### Notion (documentation only)

From [Export your content](https://www.notion.com/help/export-your-content):

- PDF export has `Include content`, `Page format` and `Scale percent`. Subpages as PDF only on
  Business and Enterprise, and then as "separate PDF files" in a zip. "Custom emojis will not be
  appear in PDF exports." "If a PDF export fails, Notion will instead export as HTML."
- "There is no way to print directly from the Notion desktop app."
- Markdown export: "Callout blocks will be exported as HTML, as there is no Markdown equivalent";
  databases become CSV.

[INFERENCE] People leaving Notion arrive with Markdown whose callouts are HTML; no demand count
for converting that export to PDF was found.

### Bear (documentation and Bear's forum)

- PDF, HTML, DOCX, JPG and ePub export need Bear Pro; several notes can be exported at once;
  "Convert wiki note links to HTML links" applies to HTML export
  ([Export Notes in Different Formats](https://bear.app/faq/export-your-notes/)).
- Forum: [Export PDF while Retaining Typography Settings](https://community.bear.app/t/feature-request-export-pdf-while-retaining-typography-settings/13356)
  (15 likes, 6 posts, open, 2024); [Break page support on PDF export](https://community.bear.app/t/break-page-support-on-pdf-export/16047)
  (6 likes, 5 posts, open, 2025), also wanting to "preview the export to manage some break
  section"; [FR: Printing Options (Font Size/Spacing)](https://community.bear.app/t/fr-printing-options-font-size-spacing/19272)
  (4 likes, open, 2026): typography "is for viewing on screen, not for output";
  [Table cut off during pdf export or print](https://community.bear.app/t/table-cut-off-during-pdf-export-or-print/13395)
  (2 likes, **17 posts**, open, 2024); [URL-links … not clickable if they are in a Table](https://community.bear.app/t/url-links-in-exported-pdf-files-are-not-clickable-if-they-are-in-a-table/15978)
  (3 likes, open, 2025); [WikiLinks on export to PDF & ePub?](https://community.bear.app/t/wikilinks-on-export-to-pdf-epub/19812)
  (1 like, open, 2026); [Black text option for PDF/HTML export](https://community.bear.app/t/black-text-option-for-pdf-html-export/19773)
  (1 like, open, 2026): grey text prints as "a halftone/dotted pattern" on a laser printer.

### Craft, iA Writer, Ulysses (documentation only)

What commercial writing apps put in their PDF export dialogs, as a reference for RayoMD GUI:

- **Craft:** paper size, font size, "Show Document Title", "Show Page Numbers", "Show Watermark",
  "Show Tags", "Use Style", "Dark Mode"; bulk PDF export of several documents on Mac and iPad; the
  sidebar table of contents "is not included in PDF exports"
  ([Craft Help Center](https://support.craft.do/en/import-and-export/export/document)).
- **iA Writer:** the PDF uses the preview's template; "title page, headers, or footers" and page
  numbers are set in `Templates` → `Printing & PDF Export`; paper size from Page Setup
  ([Export, Share, Print](https://ia.net/writer/support/preview/export-share-print)).
- **Ulysses:** sheets, groups, filters or a whole project export to one document with a style and
  page size and table-of-contents settings; "material sheets" are left out when a group is
  exported ([Export](https://help.ulysses.app/en_US/export-publishing/export)).

### Anytype

- Forum: [Better PDF export / print](https://community.anytype.io/t/better-pdf-export-print/1260)
  (50 likes, **31 votes**, 20 posts, 1,925 views, open, 2021): customizable header and footer
  ("Page num / all pages, copyright, title, author, current chapter, date"), margins, branding, a
  background template, selectable fonts, "Table of contents", "Start page".
- [Expand all toggle blocks when exporting to PDF](https://community.anytype.io/t/expand-all-toggle-blocks-when-exporting-to-pdf/8470)
  (10 likes, 1 vote, open, 2023); [Page break for printing](https://community.anytype.io/t/page-break-for-printing/5326)
  (8 likes, 8 votes, open, 2022); [URL exported to PDF doesn't work](https://community.anytype.io/t/url-exported-to-pdf-doesnt-work/8733)
  (6 likes, 3 votes, open, 2023); dark-mode exports
  ([26235](https://community.anytype.io/t/exporting-to-pdf-in-dark-mode-creates-different-and-unexpected-results/26235),
  5 likes, 5 votes; [27732](https://community.anytype.io/t/pdf-exports-with-black-background-when-in-dark-mode/27732),
  6 likes, 11 posts; both open, 2025); [Exported PDF only one page?](https://community.anytype.io/t/exported-pdf-only-one-page/28941)
  (7 likes, open, 2025), a regression.
- GitHub: [anytype-ts#1985](https://github.com/anyproto/anytype-ts/issues/1985) "One paged PDF"
  (1 👍, open, 2026); [anytype-ts#1200](https://github.com/anyproto/anytype-ts/issues/1200) dark
  mode unreadable without background (2 👍, closed as completed, 2025).

### AppFlowy and AFFiNE

- **AppFlowy:** [AppFlowy#2938](https://github.com/AppFlowy-IO/AppFlowy/issues/2938) "Export to
  PDF" (20 👍, 9 comments, closed as completed, 2023) and [AppFlowy#409](https://github.com/AppFlowy-IO/AppFlowy/issues/409)
  (19 👍, 14 comments, closed as completed, 2022); [AppFlowy#3521](https://github.com/AppFlowy-IO/AppFlowy/issues/3521)
  table of contents (9 👍, 16 comments, closed as completed); [AppFlowy#1302](https://github.com/AppFlowy-IO/AppFlowy/issues/1302)
  print (2 👍, 9 comments); [AppFlowy#3334](https://github.com/AppFlowy-IO/AppFlowy/issues/3334)
  "Bulk export all md files" (23 👍, 13 comments, open, 2023), "to use with something else (like
  Obsidian)".
- **AFFiNE:** [AFFiNE#12128](https://github.com/toeverything/AFFiNE/issues/12128) export whiteboard
  frames as PNG/SVG (14 👍, open, 2025); [AFFiNE#13524](https://github.com/toeverything/AFFiNE/issues/13524)
  frames to PowerPoint or PDF (4 👍, open, 2025); [AFFiNE#8846](https://github.com/toeverything/AFFiNE/issues/8846)
  "Missing PDF Export Option and Print Doesn't Work" (3 👍, closed as completed, 2024). Mermaid
  ([AFFiNE#12932](https://github.com/toeverything/AFFiNE/issues/12932), 18 👍) and RTL
  ([AFFiNE#8966](https://github.com/toeverything/AFFiNE/issues/8966), 13 👍) are not PDF issues but
  repeat the first report's themes.

### SiYuan (what a large competitor shipped)

SiYuan's issues are mostly filed by its maintainers and carry few reactions, so they show what was
built rather than demand. All closed as completed: a footer template
([siyuan#7478](https://github.com/siyuan-note/siyuan/issues/7478), 9 comments, 2023); watermarks
([siyuan#9961](https://github.com/siyuan-note/siyuan/issues/9961), 2023, made free in
[siyuan#16044](https://github.com/siyuan-note/siyuan/issues/16044), 2 👍); asset files embedded as
PDF attachments ([siyuan#7414](https://github.com/siyuan-note/siyuan/issues/7414), 13 comments,
2023); a bookmark outline ([siyuan#779](https://github.com/siyuan-note/siyuan/issues/779), 2020);
page breaks before chosen heading levels ([siyuan#20561](https://github.com/siyuan-note/siyuan/issues/20561),
2026); referenced documents shown as footnotes with anchors instead of being exported
([siyuan#13611](https://github.com/siyuan-note/siyuan/issues/13611), 2024); custom CSS
([siyuan#9376](https://github.com/siyuan-note/siyuan/issues/9376), 2 👍, 11 comments); Chinese
missing on macOS 26 ([siyuan#16039](https://github.com/siyuan-note/siyuan/issues/16039), 2025); no
PDF export on Linux ([siyuan#3635](https://github.com/siyuan-note/siyuan/issues/3635), 28 comments,
2021). A paged export preview was declined ([siyuan#12441](https://github.com/siyuan-note/siyuan/issues/12441),
closed as not planned, 2024).

### Trilium

[Trilium#3810](https://github.com/TriliumNext/Trilium/issues/3810) "Option to print subtree" (3 👍,
13 comments, closed as not planned, 2023): "print the note and it's sub-tree";
[Trilium#7967](https://github.com/TriliumNext/Trilium/issues/7967) "Can't print or export to PDF on
Linux Wayland" (5 👍, 18 comments, closed as completed, 2025); [Trilium#5053](https://github.com/TriliumNext/Trilium/issues/5053)
"Export to PDF option" (3 👍, closed as completed, 2024); [Trilium#9420](https://github.com/TriliumNext/Trilium/issues/9420)
Typst export (4 👍, open, 2026).

### Notable

[notable#530](https://github.com/notable/notable/issues/530) "Automatic table of content" (**60 👍**,
11 comments, open, 2019), with `[toc]` as the proposed marker; [notable#600](https://github.com/notable/notable/issues/600)
"Export multiple notes to a single file" (9 👍, 10 comments, open, 2019): "print / export all the
notes in a notebook as one pdf"; [notable#454](https://github.com/notable/notable/issues/454) "Print
support" (6 👍, open, 2019).

### StackEdit, Dillinger, HackMD/CodiMD

- **StackEdit:** [stackedit#1322](https://github.com/benweet/stackedit/issues/1322) "mermaid diagrams
  invisible in pdf export" (8 👍, open, 2018); [stackedit#980](https://github.com/benweet/stackedit/issues/980)
  "Custom header when export to PDF" (4 👍, open, 2016); [stackedit#1257](https://github.com/benweet/stackedit/issues/1257)
  garbled Chinese in PDF (2 👍, open, 2018); [stackedit#1641](https://github.com/benweet/stackedit/issues/1641)
  "Is stackedit is being maintained?" (18 👍, 17 comments, open, 2020).
- **Dillinger:** [dillinger#801](https://github.com/joemccann/dillinger/issues/801) custom fonts for
  PDF (7 👍, open, 2021); [dillinger#885](https://github.com/joemccann/dillinger/issues/885) "PDF
  export broken on dillinger.io - “Could not find Chrome”" (5 👍, open, **2026**);
  [dillinger#676](https://github.com/joemccann/dillinger/issues/676) custom CSS (4 👍, open);
  [dillinger#870](https://github.com/joemccann/dillinger/issues/870) emoji in PDF (open, 2025).
- **HackMD/CodiMD:** [codimd#33](https://github.com/hackmdio/codimd/issues/33) "Export to pdf"
  (13 👍, 15 comments, closed as completed, 2015); [codimd#48](https://github.com/hackmdio/codimd/issues/48)
  "Use pandoc" (18 👍, closed as completed); [codimd#808](https://github.com/hackmdio/codimd/issues/808)
  CLI (6 👍, 11 comments, closed as completed, 2018); [codimd#1725](https://github.com/hackmdio/codimd/issues/1725)
  "PDF printing does not yet support Chinese" (2 👍, closed as completed, 2021);
  [codimd#241](https://github.com/hackmdio/codimd/issues/241) DeckTape PDF for slides (4 👍).
  HedgeDoc's disabled PDF export is in the first report.

### Outline and Docmost

- **Outline:** [outline#6756](https://github.com/outline/outline/issues/6756) "Add option to include
  TOC in exported documents" (5 👍, 10 comments, closed as completed, 2024);
  [outline#4270](https://github.com/outline/outline/issues/4270) PDF export (2 👍, closed as
  completed, 2022); [outline#12441](https://github.com/outline/outline/issues/12441) "Images are
  missing in pdf export" (open, 2026).
- **Docmost:** [docmost#100](https://github.com/docmost/docmost/issues/100) transclusion (18 👍,
  closed as completed, 2024); [docmost#2193](https://github.com/docmost/docmost/issues/2193) manual
  page breaks for PDF export (1 👍, closed as completed, 2026); [docmost#1042](https://github.com/docmost/docmost/issues/1042)
  more export options (2 👍, closed as completed, 2025).

### Foam and Dendron (VS Code)

- **Foam:** the `pdf` and `export` searches returned no PDF-export issue; its users rely on VS Code
  extensions (first report).
- **Dendron:** [dendron#1698](https://github.com/dendronhq/dendron/issues/1698) "Export Markdown
  Preview to PDF Natively" (9 👍, open, 2021); [dendron#1204](https://github.com/dendronhq/dendron/issues/1204)
  PDF export in Preview V2 (4 👍, closed as completed, 2021); [dendron#2093](https://github.com/dendronhq/dendron/issues/2093)
  "export Markdown notes with backlinks" (1 👍, open, 2022).

### Static-site docs: Hugo, Docsify, VitePress, Starlight

- **Hugo:** [hugo#6332](https://github.com/gohugoio/hugo/issues/6332) "Investigate PDF as an output
  format" (**60 👍**, 27 comments, closed as not planned, 2019): "a simple PDF with an index would be
  nice". Forum: [Generate Hugo website as a PDF](https://discourse.gohugo.io/t/generate-hugo-website-as-a-pdf/22855)
  (10 likes, 15 posts, **22,722 views**, open, 2020), which needs to "order page in the right way
  before converting"; [PDF of official Hugo documentation?](https://discourse.gohugo.io/t/pdf-of-official-hugo-documentation/20778)
  (8 likes, 6 posts, 2,666 views, open, 2019); [Printed Documentation](https://discourse.gohugo.io/t/printed-documentation/3147)
  (3 posts, 4,424 views, 2016); [Export a resume as a PDF](https://discourse.gohugo.io/t/export-a-resume-as-a-pdf/4138)
  (7 posts, 6,950 views, 2016).
- **Docsify, VitePress, Starlight:** little tracker demand —
  [docsify#291](https://github.com/docsifyjs/docsify/issues/291) (0 👍, 6 comments, 2017),
  [vitepress#593](https://github.com/vuejs/vitepress/issues/593) (0 👍, 5 comments, closed as not
  planned, 2022), [starlight#770](https://github.com/withastro/starlight/issues/770) (1 👍, 2023).
  Docusaurus (79 👍) and MkDocs are in the first report.

### Jupyter, Jupyter Book, MyST

- **nbconvert** ([issues](https://github.com/jupyter/nbconvert/issues)):
  [nbconvert#552](https://github.com/jupyter/nbconvert/issues/552) "Pdf doesn't include images"
  (**45 👍**, 37 comments, open, 2017), a LaTeX "Emergency stop" on a Markdown image;
  [nbconvert#1099](https://github.com/jupyter/nbconvert/issues/1099) "Jupyter notebook -> pdf error"
  (37 👍, 43 comments, open, 2019), "Failed to run "xelatex""; [nbconvert#713](https://github.com/jupyter/nbconvert/issues/713)
  notebook slides to PDF (33 👍, open, 2017); cell attachments missing
  ([nbconvert#1057](https://github.com/jupyter/nbconvert/issues/1057), 20 👍, open;
  [nbconvert#1079](https://github.com/jupyter/nbconvert/issues/1079), 19 👍, closed as completed);
  [nbconvert#1660](https://github.com/jupyter/nbconvert/issues/1660) "Setting paper size and margins
  in webpdf" (13 👍, open, 2021): "no margin at all on the top and the bottom";
  [nbconvert#799](https://github.com/jupyter/nbconvert/issues/799) "XeLaTeX not found on PATH" (3 👍,
  39 comments, open, 2018).
- **Forum:** [Notebook-as-PDF](https://discourse.jupyter.org/t/notebook-as-pdf-save-notebooks-as-pdfs/4264)
  (13 likes, 7 posts, 12,749 views, open, 2020), whose three ideas are "no page breaks", "use
  chromium (byebye latex!)" and "attaches the original notebook to the PDF";
  [Download as PDF via Latex with no page-breaks](https://discourse.jupyter.org/t/looking-for-a-way-to-download-as-pdf-via-latex-with-no-page-breaks/7459)
  (5 posts, 12,393 views, open, 2021); [NBConvert to PDF: works from command line, doesn't work from
  Notebook Interface](https://discourse.jupyter.org/t/nbconvert-to-pdf-works-from-command-line-doesnt-work-from-notebook-interface/953)
  (3 likes, 12,000 views, 2019); [Convert notebook to pdf](https://discourse.jupyter.org/t/convert-notebook-to-pdf/1227)
  (11,186 views, 2019); [Nbconvert failed: PDF creating failed](https://discourse.jupyter.org/t/nbconvert-failed-pdf-creating-failed/3240)
  (7,813 views, 2020).
- **Jupyter Book:** [jupyter-book#1106](https://github.com/jupyter-book/jupyter-book/issues/1106)
  "Generating a PDF of an entire Jupyter Book" (11 👍, 10 comments, open, 2020), for "offline
  reading"; **MyST:** [mystmd#271](https://github.com/jupyter-book/mystmd/issues/271) code wrapping
  in PDF (2 👍, open, 2023). **mdBook:** [mdBook#2480](https://github.com/rust-lang/mdBook/issues/2480)
  "Include *.ipynb files" (2 👍, open, 2024).

### R Markdown (Posit forum)

Help threads with very large view counts, nearly all about LaTeX:
[R Markdown doesn't create pdf file ("Latex failed to compile")](https://forum.posit.co/t/r-markdown-doesnt-create-pdf-file-latex-failed-to-compile/92247)
(54,475 views, 2021); [inputenc Error: Unicode character](https://forum.posit.co/t/rmarkdown-to-pdf-package-inputenc-error-unicode-character-a-u-0094-inputenc-not-set-up-for-use-with-latex/40201)
(5 likes, 50,036 views, 2019); [R knit to PDF - how to wrap long lines](https://forum.posit.co/t/r-knit-to-pdf-how-to-wrap-long-lines/14829)
(5 likes, 49,961 views, 2018); [RStudio can't find pdflatex](https://forum.posit.co/t/rstudio-cant-find-pdflatex-no-miktex-or-tinytex/49790)
(5 likes, 10 posts, 49,099 views, 2020); [Can't control position of tables and figures](https://forum.posit.co/t/cant-control-position-of-tables-and-figures-in-knitted-pdf-document/37364)
(8 likes, 39,908 views, 2019); [Custom Fonts in RMarkdown PDF](https://forum.posit.co/t/custom-fonts-in-rmarkdown-pdf/2098)
(15 likes, 36,856 views, 2017), for "my organization's brand standards";
[Wrap column name in pdf table](https://forum.posit.co/t/wrap-column-name-in-pdf-table-from-knitr-kable/3278)
(14 likes, 33,019 views, 2017); [Knit to pdf with css/html](https://forum.posit.co/t/knit-to-pdf-with-css-html-or-convert-html-file-to-pdf-file/24128)
(27 likes, 19 posts, 31,427 views, 2019); [Appending a pre-existing PDF](https://forum.posit.co/t/appending-a-pre-existing-pdf-to-a-new-created-by-r-markdown/45641)
(**22 likes**, 6 posts, 24,177 views, 2019): "append the original PDF files or images of the PDF
pages". All closed. R code chunks need R, which RayoMD will not run; the threads show what report
writers expect of the PDF.

### Quarto (deeper)

[quarto-cli#4677](https://github.com/quarto-dev/quarto-cli/issues/4677) other PDF tools for
Reveal.js slides (21 👍, 20 comments, open, 2023); [quarto-cli#7039](https://github.com/quarto-dev/quarto-cli/issues/7039)
"Rethink the way to output PDF from any format" (10 👍, open, 2023);
[quarto-cli#7734](https://github.com/quarto-dev/quarto-cli/issues/7734) "Callout Blocks in PDF
Divided Awkwardly" (4 👍, open, 2023); [quarto-cli#2438](https://github.com/quarto-dev/quarto-cli/issues/2438)
Mermaid cropped in PDF (2 👍, 6 comments, open, 2022); [quarto-cli#13954](https://github.com/quarto-dev/quarto-cli/issues/13954)
Typst books (2 👍, closed as completed, 2026).

### Slides: Slidev, Marp, Advanced Slides

[slidev#116](https://github.com/slidevjs/slidev/issues/116) "can not export to pdf" (7 👍,
34 comments, closed as completed, 2021); [slidev#865](https://github.com/slidevjs/slidev/issues/865)
PDF render timeout (3 👍, 11 comments); [slidev#2426](https://github.com/slidevjs/slidev/issues/2426)
"Ability to Create Tagged PDFs" (2 👍, open, 2026); [slidev#1984](https://github.com/slidevjs/slidev/issues/1984)
"PDF links to other pages are not clickable" (2 👍, open, 2024); [marp-cli#261](https://github.com/marp-team/marp-cli/issues/261)
"Export PDF with presenter notes (Handouts)" (6 👍, open, 2020); [marp-cli#199](https://github.com/marp-team/marp-cli/issues/199)
"Fallback to Microsoft Edge if not installed Chrome" (3 👍, closed as completed, 2020). With
nbconvert#713 (33 👍), quarto-cli#4677 (21 👍) and Advanced Slides' 840,002 downloads, slides to PDF
is a sizeable need, and every one of these tools prints through a browser.

### Asciidoctor PDF (what document writers expect)

A native PDF converter for AsciiDoc whose closed requests show what writers of long documents ask
for once the basics work: [asciidoctor-pdf#73](https://github.com/asciidoctor/asciidoctor-pdf/issues/73)
"Display footnotes at bottom of page instead of inline" (**27 👍**, 13 comments, closed as
completed, 2014) and [#1086](https://github.com/asciidoctor/asciidoctor-pdf/issues/1086) (3 👍);
[#233](https://github.com/asciidoctor/asciidoctor-pdf/issues/233) TOC location (18 👍);
[#353](https://github.com/asciidoctor/asciidoctor-pdf/issues/353) floating images (14 👍,
22 comments); [#327](https://github.com/asciidoctor/asciidoctor-pdf/issues/327) two columns (11 👍);
[#826](https://github.com/asciidoctor/asciidoctor-pdf/issues/826) "Allow images to be resolved from
multiple locations" (11 👍, 12 comments); [#38](https://github.com/asciidoctor/asciidoctor-pdf/issues/38)
"Hint to prevent page break" (8 👍, **48 comments**): keep a heading and a short poem together;
[#606](https://github.com/asciidoctor/asciidoctor-pdf/issues/606) header on title and TOC pages
(8 👍, 29 comments); [#74](https://github.com/asciidoctor/asciidoctor-pdf/issues/74) "page break
before sections configurable" (7 👍, 16 comments), which RayoMD 5.1 now has.

### Sphinx and others

[sphinx#1907](https://github.com/sphinx-doc/sphinx/issues/1907) "no SVG support in PDFs" (4 👍,
closed as completed, 2015); [sphinx#4318](https://github.com/sphinx-doc/sphinx/issues/4318)
numbered toctree has no effect in PDF (2 👍, open). Low PDF-specific demand on the tracker.
Elsewhere, [typst#145](https://github.com/typst/typst/issues/145) "Allow inserting PDFs as figures"
(**237 👍, 168 comments**, closed as completed, 2023) and [pandoc#553](https://github.com/jgm/pandoc/issues/553)
"include files" (28 👍, 113 comments, open since 2012) are the largest single counts found for two
of the proposals below.

## Relation to the first report

**Strengthened.**

- **Several notes in one PDF** (first report GUI item 2): obsidian-pandoc#41 (47 👍), four new
  Obsidian vault threads (24 + 18 + 13 likes, 17,101 + 10,010 + 9,682 views), notable#600 (9 👍),
  Trilium#3810, Logseq linked-reference threads; Craft, Bear and Ulysses all document multi-document
  export.
- **Print** (first report GUI item 1): five more Obsidian threads (93 likes; one with 44,558 views),
  the Print plugin's 53,262 downloads, Logseq "Print an entire page" (6,976 views), notable#454,
  AppFlowy#1302, Trilium#7967, Anytype "Print Is Buggy" (16 likes), and Notion's own "There is no
  way to print directly from the Notion desktop app".
- **A command line without the editor running:** obsidian-webpage-export#49 (42 👍) and #140 (7 👍),
  typora-issues#6528 (2026), codimd#808, and Obsidian's new CLI, which needs the app running and
  has no PDF command.
- **HTML page breaks and breaks before headings** (shipped in 5.1): Obsidian 101637 and 27120
  (6,431 and 8,050 views), Bear 16047, Anytype 5326 (8 votes), docmost#2193, siyuan#20561,
  asciidoctor-pdf#74, Joplin 6672.
- **Headers, footers, page numbers:** Anytype 1260 (50 likes, 31 votes), Obsidian 10255 and 22121,
  stackedit#980, asciidoctor-pdf#606, Craft's and iA Writer's dialogs.
- **A PDF look separate from the editor:** Obsidian 12023 (8,088 views) and 68231, Bear 13356
  (15 likes), Anytype dark-mode reports, slidev#80.
- **Mermaid in PDF:** stackedit#1322 (8 👍), enhancing-export#291, better-export-pdf#454, Obsidian
  1.10.3's fix, quarto-cli#2438.
- **Wide tables:** Bear 13395 (17 posts), Posit 3278 and 19285 (33,019 and 32,746 views).
- **Code that wraps:** Posit 14829 (49,961 views), mystmd#271.
- **Brand fonts:** Posit 2098 (36,856 views), dillinger#801.
- **Browser and LaTeX dependence as a failure source:** dillinger#885 (Chrome missing, 2026),
  nbconvert#1099 and #799, the Posit LaTeX threads (54,475 and 49,099 views), slidev#865,
  Trilium#7967 and typora-issues#6656 (printing on Wayland).
- **Automatic TOC:** notable#530 (60 👍), outline#6756, AppFlowy#3521 — RayoMD has it.

**Contradicted or qualified.**

- **Note embeds.** The first report counted "Transclusion on export" (67 likes) with wiki links,
  and RayoMD 5.1 links note embeds instead of copying them in. But Obsidian's own export has
  expanded embeds since 0.13.25; users complain only that the embedded text looks different
  (46257, 77159). For Obsidian users RayoMD's current behaviour is below the baseline they know.
- **Bookmarks.** The first report listed Better Export PDF as filling the bookmark gap;
  better-export-pdf#400 (2025) reports its bookmarks no longer go to their headings.
- **Obsidian and the command line.** The first report treated PDF from the command line as missing
  in Obsidian. Obsidian now has a CLI (1.12); PDF is still missing from it, so the conclusion holds,
  with a narrower reason.
- **Columns** stay low but not nil: asciidoctor-pdf#327 (11 👍) adds to the 2–4 👍 found before.
- **Citations** remain out of scope, with more demand than counted then: codimd#419 (29 👍).

## Proposals for RayoMD

Ranking weighs the evidence against fit with *Product Goal* (AGENTS.md: "very small packaged
binaries", "fast startup and conversion", "no browser, LaTeX, or Pandoc dependency"; "a fast
Markdown subset, not a full Pandoc clone") and the rules every planned item follows: bounded,
linear work on untrusted input, and unchanged bytes for documents that do not use the feature.
**Confirms** marks an item already in the plan (section 6 or an earlier section), in issue #29 or
#30, or in the first report's shortlist; the column then says what the new evidence adds. Evidence
sums add like units only (👍 with 👍, likes with likes). Sizes and risks are estimates
[INFERENCE].

### Engine/CLI

| # | Proposal | Need in one line | Evidence (2026-10-17) | Users from | Fit | Size | Risk | Status |
|---:|---|---|---|---|---|---|---|---|
| 1 | **Note transclusion** `![[Note]]`, `![[Note#Heading]]` under `--dialect=obsidian` | Compose a long text from notes and get one seamless PDF | 103 👍 over 10 issues: [pandoc#553](https://github.com/jgm/pandoc/issues/553) 28, [obsidian-pandoc#43](https://github.com/OliverBalfour/obsidian-pandoc/issues/43) 23, [docmost#100](https://github.com/docmost/docmost/issues/100) 18, [Zettlr#1162](https://github.com/Zettlr/Zettlr/issues/1162) 8, [typora-issues#410](https://github.com/typora/typora-issues/issues/410) 7, [obsidian-webpage-export#207](https://github.com/KosmosisDire/obsidian-webpage-export/issues/207) 6, [obsidian-pandoc#23](https://github.com/OliverBalfour/obsidian-pandoc/issues/23) 5, [obsidian-enhancing-export#14](https://github.com/mokeyish/obsidian-enhancing-export/issues/14) 4, [#148](https://github.com/mokeyish/obsidian-enhancing-export/issues/148) 2, [longform#121](https://github.com/kevboh/longform/issues/121) 2. Forum: 81 likes (Transclusion on export 67 *(first report)*, [46257](https://forum.obsidian.md/t/export-transcluded-notes-to-text-or-a-new-note/46257) 14); [77159](https://forum.obsidian.md/t/how-to-export-multiple-notes-as-a-single-pdf-document/77159) 10,010 views. Obsidian's export already expands embeds ([0.13.25](https://obsidian.md/changelog/2022-02-18-desktop-v0.13.25/)) | Obsidian, Zettlr, Typora, Docmost, Pandoc, Longform | Good. Draw the embedded note as part of the text, not as a quote, and let its headings join the TOC and bookmarks, which are exactly the two complaints in 77159. Bounded depth, cycle check, the book's 128 MiB budget, files confined to the book's folder | M | Medium: cycles, budgets, heading anchors that repeat | **Confirms** plan §3 item 4 ("Note embeds … come later"); the evidence ranks it first |
| 2 | **An Obsidian vault as a book**: `--book` over subfolders (as parts), attachments found by name in the vault, `aliases` in link resolution, the file name as chapter title for a note without a heading, selection by tag or front-matter property | One PDF of a vault or a folder of it, with working links and images | 👍: [obsidian-pandoc#41](https://github.com/OliverBalfour/obsidian-pandoc/issues/41) 47, [#81](https://github.com/OliverBalfour/obsidian-pandoc/issues/81) 15, [#118](https://github.com/OliverBalfour/obsidian-pandoc/issues/118) 11, [asciidoctor-pdf#826](https://github.com/asciidoctor/asciidoctor-pdf/issues/826) 11, [obsidian-enhancing-export#74](https://github.com/mokeyish/obsidian-enhancing-export/issues/74) 5, [obsidian-export#97](https://github.com/zoni/obsidian-export/issues/97) 3, [obsidian-webpage-export#323](https://github.com/KosmosisDire/obsidian-webpage-export/issues/323) 3, [#27](https://github.com/KosmosisDire/obsidian-webpage-export/issues/27) 2 = 97. Likes: [2606](https://forum.obsidian.md/t/export-to-pdf/2606) 238 (asks for notes "sharing a hashtag" in one PDF), Export multiple notes 160 *(first report)*, [13227](https://forum.obsidian.md/t/pdf-export-the-entire-vault-with-backlinks/13227) 24, [33335](https://forum.obsidian.md/t/will-pay-for-dev-vault-to-pdf/33335) 18, [32845](https://forum.obsidian.md/t/export-entire-vault-as-a-book/32845) 13 = 453 | Obsidian, Logseq (namespaces with assets, 13 votes) | Good: books, the name index for wiki links and folder confinement exist; this widens their inputs. Selection by tag reads front matter and inline `#tags` only | M | Medium: name collisions (Obsidian picks the shortest path), symlinks, the 128 MiB cap on large vaults | New; extends 5.1's book wiki links |
| 3 | **Linked notes and backlinks**: `--follow-links[=N]` adds the notes a note links to (to depth N) as appendix chapters; `--backlinks` ends each chapter with the notes that link to it | Send one note with the context it depends on | Likes: Export All Linked Notes 45 *(first report)*, [13227](https://forum.obsidian.md/t/pdf-export-the-entire-vault-with-backlinks/13227) 24, [3937](https://forum.obsidian.md/t/robust-export-tool-pull-in-links-when-exporting/3937) 19, [Joplin 20949](https://discourse.joplinapp.org/t/export-of-multiple-notes-linked-together-with-custom-level-of-recursivity/20949) 9, [Logseq 9530](https://discuss.logseq.com/t/export-page-with-linked-content-to-markdown/9530) 8, [44231](https://forum.obsidian.md/t/advanced-export-print-plugin/44231) 5, [Logseq 23287](https://discuss.logseq.com/t/export-linked-references-with-the-page/23287) 4 = 114; 44231 9,568 views. 👍: [obsidian-better-export-pdf#409](https://github.com/l1xnan/obsidian-better-export-pdf/issues/409) 4, [dendron#2093](https://github.com/dendronhq/dendron/issues/2093) 1 | Obsidian, Joplin, Logseq, Dendron | Good: a breadth-first walk over the book's link index with a depth cap; backlinks are the same index reversed | S–M | Low | New |
| 4 | **PDF files as images and appended pages**: `![](figure.pdf)` or `![[report.pdf#page=3]]` draws a page as a form XObject; optionally attach linked files to the PDF | Put a PDF figure, scan or appendix into the document | [typst#145](https://github.com/typst/typst/issues/145) **237 👍, 168 comments**; [Posit 45641](https://forum.posit.co/t/appending-a-pre-existing-pdf-to-a-new-created-by-r-markdown/45641) 22 likes, 24,177 views; [joplin#5943](https://github.com/laurent22/joplin/issues/5943) 34 comments; [siyuan#7414](https://github.com/siyuan-note/siyuan/issues/7414) 13 comments (attachments, shipped); [obsidian-webpage-export#95](https://github.com/KosmosisDire/obsidian-webpage-export/issues/95) 8 comments; [Obsidian 80801](https://forum.obsidian.md/t/embedded-pdfs-export-as-blank-space-sometimes/80801) | Typst, R Markdown, Joplin, SiYuan, Obsidian | Good: a page's content stream and resources copied into a form XObject, the way SVG already becomes one; attachments reuse the PDF/A-3 file-attachment path of reversible PDFs. Needs a bounded PDF object reader in the engine (the GUI has one for its preview) | M | High: a PDF reader on untrusted input (fuzzing, object-count and depth caps, encrypted files refused); PDF/A rules for copied content | New |
| 5 | **Footnotes at the foot of the page** (`--footnotes=page`; today they are set after the text) | Book-style footnotes for long documents | 👍: [asciidoctor-pdf#73](https://github.com/asciidoctor/asciidoctor-pdf/issues/73) 27, [#1086](https://github.com/asciidoctor/asciidoctor-pdf/issues/1086) 3, [mdBook#2169](https://github.com/rust-lang/mdBook/issues/2169) 1 = 31; [rst2pdf#110](https://github.com/rst2pdf/rst2pdf/issues/110) 18 comments; [Obsidian 9020](https://forum.obsidian.md/t/make-footnotes-inside-exported-pdfs-work/9020) 9 likes; [Obsidian 77131](https://forum.obsidian.md/t/pdf-export-of-note-with-footnotes-based-on-pages/77131) 830 views; [Joplin 1471](https://discourse.joplinapp.org/t/pandoc-markdown-with-preview-and-export/1471) ("individual footnotes", 25 likes) | Asciidoctor, Obsidian, mdBook, Joplin | Good: footnotes are already numbered and linked both ways; this reserves space at the page bottom while paginating. Off by default | M | Medium: a note that does not fit, footnotes in tables and quotes, PDF/UA reading order | New |
| 6 | **One long page** (`--page-size=210mmxauto`: page height grows to the content) | A PDF for screens, with no page breaks | Views: [Jupyter 4264](https://discourse.jupyter.org/t/notebook-as-pdf-save-notebooks-as-pdfs/4264) 12,749 (13 likes), [Jupyter 7459](https://discourse.jupyter.org/t/looking-for-a-way-to-download-as-pdf-via-latex-with-no-page-breaks/7459) 12,393, [Obsidian 20413](https://forum.obsidian.md/t/exporting-notes-to-a-one-page-pdf/20413) 6,180 = 31,322. 👍: [vscode-markdown-pdf#381](https://github.com/yzane/vscode-markdown-pdf/issues/381) 8 *(first report)*, [gotenberg#421](https://github.com/gotenberg/gotenberg/issues/421) 4, [anytype-ts#1985](https://github.com/anyproto/anytype-ts/issues/1985) 1 = 13. Better Export PDF lists it as a feature | Jupyter, Obsidian, Anytype, VS Code | Excellent: any `WIDTHxHEIGHT` exists; lay out on an unbounded page, then set the MediaBox. [INFERENCE] Viewers limit page size, so very long documents need a cap or a split; the limit was not checked for this report | S | Low | New |
| 7 | **Jupyter notebooks as input** (`.ipynb`): Markdown cells, code cells highlighted, stored outputs (text, PNG, SVG) and cell attachments; nothing executed | A notebook to PDF without LaTeX or Chromium | 👍: [nbconvert#552](https://github.com/jupyter/nbconvert/issues/552) 45, [#1099](https://github.com/jupyter/nbconvert/issues/1099) 37, [#1057](https://github.com/jupyter/nbconvert/issues/1057) 20, [#1079](https://github.com/jupyter/nbconvert/issues/1079) 19, [#1660](https://github.com/jupyter/nbconvert/issues/1660) 13, [jupyter-book#1106](https://github.com/jupyter-book/jupyter-book/issues/1106) 11, [mdBook#2480](https://github.com/rust-lang/mdBook/issues/2480) 2 = 147. Jupyter forum views: 12,749 + 12,000 + 11,186 + 7,813 = 43,748 | Jupyter, Jupyter Book, mdBook | Good: a bounded JSON reader that emits Markdown; outputs are base64 images, so it depends on `data:` images (plan §6). Never runs code, matching "Not a fit: executing code blocks" | M | Medium: large outputs, many MIME types (HTML outputs fall back to text) | New; depends on the `data:` images backlog item |
| 8 | **Docs-site books**: order a folder book by front-matter `weight` ([Hugo](https://gohugo.io/methods/page/weight/)), `sidebar_position` ([Docusaurus](https://docusaurus.io/docs/sidebar/autogenerated)), `nav_order` ([Just the Docs](https://just-the-docs.com/docs/navigation/main/order/)) or `sidebar.order` ([Starlight](https://starlight.astro.build/reference/frontmatter/)); Hugo's `_index.md` ("has a special role in Hugo", [docs](https://gohugo.io/content-management/organization/)) as a section's first page, where today a folder book leaves out names beginning with `_` (source read) | One PDF of a documentation site in the site's order | [hugo#6332](https://github.com/gohugoio/hugo/issues/6332) 60 👍, 27 comments; [Hugo 22855](https://discourse.gohugo.io/t/generate-hugo-website-as-a-pdf/22855) 22,722 views ("order page in the right way"); [Hugo 20778](https://discourse.gohugo.io/t/pdf-of-official-hugo-documentation/20778) 8 likes; [jupyter-book#1106](https://github.com/jupyter-book/jupyter-book/issues/1106) 11 👍; [starlight#770](https://github.com/withastro/starlight/issues/770) 1 👍; Docusaurus "PDF Download" 79 👍 *(first report)* | Hugo, Docusaurus, Jekyll, Starlight, Jupyter Book | Excellent: the YAML subset reader exists; ordering is a sort key in `ListDirectory` | S | Low | **Confirms** plan §6 "MkDocs `nav` as a book source"; adds front-matter ordering for the other generators |
| 9 | **Print-safe output**: `--black-text` (pure black body text, grey callout and highlight fills, no coloured text) and, under the Obsidian dialect, `--hide-tags` for inline `#tags` | A PDF that prints legibly on a black-and-white printer and shows no working tags | Likes: [Obsidian 12023](https://forum.obsidian.md/t/pdf-export-theme/12023) 14, [10242](https://forum.obsidian.md/t/exclude-tags-from-export/10242) 10, [68231](https://forum.obsidian.md/t/export-to-pdf-with-no-color-theme/68231) 9, [Anytype 27732](https://community.anytype.io/t/pdf-exports-with-black-background-when-in-dark-mode/27732) 6, [26235](https://community.anytype.io/t/exporting-to-pdf-in-dark-mode-creates-different-and-unexpected-results/26235) 5, [Obsidian 15435](https://forum.obsidian.md/t/pdf-export-with-black-text/15435) 2, [Bear 19773](https://community.bear.app/t/black-text-option-for-pdf-html-export/19773) 1 = 47; [typora-issues#6141](https://github.com/typora/typora-issues/issues/6141) 5 comments. Craft has a "Show Tags" toggle ([docs](https://support.craft.do/en/import-and-export/export/document)) | Obsidian, Bear, Anytype, Typora, Craft | Excellent: palette switches; a theme sets heading, link and accent colours but has no body-text key ([[Themes]]) | S | Low | New |
| 10 | **Canvas to PDF** (`.canvas`, JSON Canvas 1.0): one page sized to the canvas, text cards laid out as Markdown in their boxes, file cards as images or note titles with links, groups, edges with arrowheads and labels | A vector, clickable canvas instead of a PNG | Likes: [54379](https://forum.obsidian.md/t/add-svg-export-feature-to-canvas/54379) 57, [60331](https://forum.obsidian.md/t/exporting-canvas-to-html-and-pdf/60331) 37, [49832](https://forum.obsidian.md/t/canvas-export-canvas-as-image-file/49832) 13, [58193](https://forum.obsidian.md/t/export-canvas-into-pdfs/58193) 12, [52948](https://forum.obsidian.md/t/export-get-canvas-content-as-a-text-list/52948) 11 = 130; views 32,275 + 23,204. 👍: [AFFiNE#12128](https://github.com/toeverything/AFFiNE/issues/12128) 14, [AFFiNE#13524](https://github.com/toeverything/AFFiNE/issues/13524) 4, [obsidian-export#141](https://github.com/zoni/obsidian-export/issues/141) 1. Canvas2Document 17,652 downloads | Obsidian, AFFiNE | Good: positions come from the file, so no layout algorithm is needed; arrows and boxes as the Mermaid renderer draws them. Text that overflows a card must be clipped or shrunk | M–L | Medium: a new input format, huge canvases (cap nodes, page size) | New |
| 11 | **Keep-together rules**: no page break inside a short callout, code block, figure or list item; widow and orphan control for paragraphs | Pages that do not split a block for one line | 👍: [asciidoctor-pdf#38](https://github.com/asciidoctor/asciidoctor-pdf/issues/38) 8 (48 comments), [quarto-cli#7734](https://github.com/quarto-dev/quarto-cli/issues/7734) 4, [obsidian-better-export-pdf#348](https://github.com/l1xnan/obsidian-better-export-pdf/issues/348) 1 = 13. Likes: [Obsidian 101637](https://forum.obsidian.md/t/page-breaks-for-pdf-again/101637) 10 (6,431 views, "Not during a paragraph or item"), [Anytype 5326](https://community.anytype.io/t/page-break-for-printing/5326) 8 (8 votes), [Posit 37364](https://forum.posit.co/t/cant-control-position-of-tables-and-figures-in-knitted-pdf-document/37364) 8 (39,908 views) | Asciidoctor, Quarto, Obsidian, Anytype, R Markdown | Good: a look-ahead of one block, bounded by a size threshold. [INFERENCE] which blocks RayoMD already keeps together beyond headings was not tested | S–M | Medium: changes page breaks of existing documents unless opt-in | New |
| 12 | **Slides**: `--slides` reads `---` as a slide break onto 16:9 pages with larger type, Marp's `marp: true` front matter as a hint | Slides to PDF without a browser | [nbconvert#713](https://github.com/jupyter/nbconvert/issues/713) 33 👍, [quarto-cli#4677](https://github.com/quarto-dev/quarto-cli/issues/4677) 21, [marp-cli#261](https://github.com/marp-team/marp-cli/issues/261) 6, [slidev#2426](https://github.com/slidevjs/slidev/issues/2426) 2, [slidev#1984](https://github.com/slidevjs/slidev/issues/1984) 2, [obsidian-advanced-slides#277](https://github.com/MSzturc/obsidian-advanced-slides/issues/277) 2 = 66 👍; [Obsidian 17627](https://forum.obsidian.md/t/export-one-slide-per-one-pdf-page/17627) 10 likes, 4,739 views; Advanced Slides 840,002 downloads | Jupyter, Quarto, Marp, Slidev, Obsidian | Fair: page breaks, landscape sizes and themes exist; fitting a slide's content to one page (shrink or warn) is new. Transitions, fragments and HTML layouts are out | M | Medium: users expect Marp's themes and directives | New |
| 13 | **Obsidian plugin** on `rayomd --serve` | Export from inside Obsidian with RayoMD's output | The five PDF/print plugins total 1,457,144 downloads ([stats](https://raw.githubusercontent.com/obsidianmd/obsidian-releases/master/community-plugin-stats.json)); [obsidian-webpage-export#49](https://github.com/KosmosisDire/obsidian-webpage-export/issues/49) 42 👍 for exports that do not need the app; Obsidian's CLI has no PDF command | Obsidian | Good: no engine change beyond #30's JSON-lines serve mode; desktop only, as Obsidian's export is | M (TypeScript, outside both repos) | Medium: binaries per platform, plugin review | **Confirms** the first report's item 5; issue #30 covers VS Code only |
| 14 | **Dataview and Bases blocks**: under the dialect, a `dataview`, `dataviewjs` or `base` fence prints as a short "query not rendered" note instead of its source; frozen output (Dataview Serializer, `<!-- Start Dataview Export -->` comments) prints as written | No query code in a shared PDF | [obsidian-dataview#42](https://github.com/blacksmithgu/obsidian-dataview/issues/42) 118 👍, 142 comments; likes [101158](https://forum.obsidian.md/t/bases-export-to-pdf-not-showing-bases-content/101158) 19, [101090](https://forum.obsidian.md/t/option-to-make-a-pdf-export-from-bases/101090) 9, [114612](https://forum.obsidian.md/t/add-export-to-pdf-support-for-bases/114612) 4 = 32; 👍 [obsidian-webpage-export#668](https://github.com/KosmosisDire/obsidian-webpage-export/issues/668) 6, [obsidian-export#102](https://github.com/zoni/obsidian-export/issues/102) 3, [obsidian-better-export-pdf#412](https://github.com/l1xnan/obsidian-better-export-pdf/issues/412) 1 | Obsidian | The demand is for the query **results**. Running Dataview (JavaScript and a vault index) conflicts with *Product Goal* and the untrusted-input design. A subset of Bases (a table of notes' properties filtered by simple conditions, inside a book) is conceivable later but large. The fallback note is all that fits now | S (fallback) | Low | New; results are not a fit |

### GUI

| # | Proposal | Need in one line | Evidence (2026-10-17) | Users from | Fit | Size | Risk | Status |
|---:|---|---|---|---|---|---|---|---|
| 1 | **Print** | Paper without exporting first | Likes: [Obsidian 441](https://forum.obsidian.md/t/print-pdf/441) 26, [3506](https://forum.obsidian.md/t/print/3506) 20, [2169](https://forum.obsidian.md/t/print-file-capability/2169) 17, [73753](https://forum.obsidian.md/t/print-plugin/73753) 16, [54629](https://forum.obsidian.md/t/what-methods-are-there-to-print-with-obsidian/54629) 14 = 93, plus Add printing capability 140 *(first report)*; views 44,558 + 12,941; Print plugin 53,262 downloads; [Logseq 1145](https://discuss.logseq.com/t/print-an-entire-page/1145) 6,976 views; [notable#454](https://github.com/notable/notable/issues/454) 6 👍; [Trilium#7967](https://github.com/TriliumNext/Trilium/issues/7967) 5 👍; Notion's desktop app cannot print ([docs](https://www.notion.com/help/export-your-content)) | Obsidian, Notion, Logseq, Notable, Trilium | Good (portal `Print` on Linux, GDI on Windows, from the GUI's own pages) | M | Medium | **Confirms** plan §6 GUI "Print" |
| 2 | **Export several notes as one PDF**: a folder, a selection or a tag, in an order the user drags into place, with the vault options of engine items 1–3 | One document from many notes, arranged by hand | Likes: [2606](https://forum.obsidian.md/t/export-to-pdf/2606) 238 ("option to rearrange articles"), Export multiple notes 160 *(first report)*; 👍 [obsidian-pandoc#41](https://github.com/OliverBalfour/obsidian-pandoc/issues/41) 47, [notable#600](https://github.com/notable/notable/issues/600) 9, [Trilium#3810](https://github.com/TriliumNext/Trilium/issues/3810) 3 (13 comments); Craft, Bear and Ulysses document multi-document export | Obsidian, Notable, Trilium, Ulysses users | Excellent: `BuildBookPdf` exists; the order becomes a file list | S–M | Low | **Confirms** plan §6 GUI "Export a folder, several files or a book"; adds ordering and tag selection |
| 3 | **Writing-app export toggles**: title page, page numbers, header and footer text, base font size, show or hide tags, black text | The few switches Craft and iA Writer offer, without a theme file | [Anytype 1260](https://community.anytype.io/t/better-pdf-export-print/1260) 50 likes, 31 votes; [Bear 13356](https://community.bear.app/t/feature-request-export-pdf-while-retaining-typography-settings/13356) 15, [Bear 19272](https://community.bear.app/t/fr-printing-options-font-size-spacing/19272) 4; [Obsidian 10255](https://forum.obsidian.md/t/export-pdf-with-page-number/10255) 13; font-size help threads [Obsidian 60345](https://forum.obsidian.md/t/how-to-change-font-size-of-exported-pdf/60345) 6,891 and [Joplin 5488](https://discourse.joplinapp.org/t/how-to-reduce-font-size-of-exported-pdf/5488) 1,950 views; [Craft](https://support.craft.do/en/import-and-export/export/document) and [iA Writer](https://ia.net/writer/support/preview/export-share-print) docs | Anytype, Bear, Obsidian, Joplin, Craft, iA Writer | Excellent: options over existing engine settings; base font size needs an engine option [INFERENCE: none is listed in the README] | S–M | Low | Partly **confirms** plan §6 GUI "Header, footer, cover and fonts edited in the app"; font size and toggles are new |
| 4 | **Page boundaries in the editor**: a rule in the editor's gutter where each PDF page starts, from the preview build's source map | Know where pages break while writing | [Obsidian 10022](https://forum.obsidian.md/t/displaying-page-breaks-in-both-the-preview-and-editor-view/10022) 10 likes; [obsidian-better-export-pdf#107](https://github.com/l1xnan/obsidian-better-export-pdf/issues/107) 4 👍 and #339 7 👍 *(first report)*; [Bear 16047](https://community.bear.app/t/break-page-support-on-pdf-export/16047) wants to "preview the export to manage some break section" | Obsidian, Bear | Excellent: the source map (`PdfOptions::sourceMap`) already maps editor lines to page positions | S | Low | New |
| 5 | **Presets per document** | Re-export with the same settings | [Zettlr#6416](https://github.com/Zettlr/Zettlr/issues/6416) "Repeat Last Export Action" 1 👍; [Logseq 7028](https://discuss.logseq.com/t/revamp-export-dialog/7028) 5 votes; [obsidian-better-export-pdf#124](https://github.com/l1xnan/obsidian-better-export-pdf/issues/124) per-document header data 1 👍 | Zettlr, Logseq, Obsidian | Excellent | S | Low | **Confirms** plan §6 GUI "Named presets"; little new demand |

### Not a fit, from this survey

- **Running Dataview, DataviewJS, Logseq queries or R/Python chunks.** The demand is real
  (obsidian-dataview#42, 118 👍; Logseq query threads), but it means executing code or a vault
  database inside a converter of untrusted Markdown. Frozen output exports as text (engine item 14).
- **Arbitrary per-note CSS** (`cssclass`, Obsidian 19731, 20 likes; siyuan#9376). Only the bounded
  subset of issue #29.
- **Mobile export.** Joplin's Android thread (7 likes) and the first report's Obsidian mobile thread
  (217 likes) stand; RayoMD GUI is Wayland and Win32 by design.
- **Watermarks** (SiYuan ships them) and **presenter-note handouts** (marp-cli#261): no demand
  beyond single trackers.
- **Slide transitions, fragments and editable PowerPoint** (slidev, AFFiNE#13524): browser and
  Office formats, outside a PDF converter.

## Proposed next steps for RayoMD

Each maps to the subsystem that AGENTS.md's *Architecture Map* (engine) or *Repository Layout* (GUI)
assigns.

1. **Note transclusion** (engine item 1). `src/core/dialect_rewrite.cpp` `Converter::Embed`: a
   non-image target becomes an include marker instead of `WikiLink`; `src/core/book.cpp` resolves
   it through the book's name index and folder confinement and charges `kMaxBookBytes`;
   `src/core/contents.cpp` lists the included headings. A single-note export resolves embeds
   beside the note under the same rules.
2. **Vault books** (engine item 2). `src/core/book.cpp`: a recursive `ListDirectory` mode (the
   recursive collection of `src/common/batch_report.cpp` exists for `--batch`), subfolders as
   parts, a vault-wide attachment name index for image embeds handed to `dialect_rewrite.cpp`,
   `aliases` read with the front matter in `src/core/markdown_parser.cpp`, the file stem as chapter
   title for headingless notes; flags in `src/cli/main_cli.cpp` and `src/win32/main_windows_cli.cpp`.
3. **Linked notes and backlinks** (engine item 3). `src/core/book.cpp`: a bounded breadth-first walk
   over the link targets the book already resolves; backlinks rendered as a short list per chapter
   in `src/core/tiny_pdf.cpp` (`BuildBookPdf`).
4. **One long page and print-safe output** (engine items 6 and 9), the cheapest wins.
   `src/core/export_options.cpp` (page-size parsing of `auto`, the new flags), page assembly and
   palette in `src/core/tiny_pdf.cpp`, `src/core/theme.cpp` for a body-text colour key; tag hiding
   in `src/core/dialect_rewrite.cpp`.
5. **Footnotes at the foot of the page** (engine item 5). `src/core/footnotes.cpp` keeps numbering;
   both renderers in `src/core/tiny_pdf.cpp` reserve the note area while breaking pages;
   `src/core/tagged.cpp` places the notes in reading order under `--pdfua`.
6. **Docs-site ordering** (engine item 8), together with the planned MkDocs `nav` source.
   `src/core/book.cpp` `ListDirectory`: sort by `weight`, `sidebar_position`, `nav_order` or
   `sidebar.order` when present, else by name as today.
7. **PDF pages as images** (engine item 4). A new `src/core/pdf_import.h/.cpp` (at `-Os`, like
   `svg.cpp`) that copies one page into a form XObject with caps on objects, depth and stream size;
   resolved in `ImageRegistry::ResolveSource` under `src/core/access_policy.cpp`; a fuzz target in
   `tests/fuzz/`. Start with unencrypted, non-object-stream PDFs and refuse the rest to the alt-text
   fallback.
8. **Jupyter notebooks** (engine item 7) after `data:` images (plan §6). A new
   `src/core/notebook.h/.cpp` that turns `.ipynb` JSON into Markdown blocks and image sources;
   selected by extension in `src/cli/main_cli.cpp` and by `--book` for folders of notebooks.
9. **GUI: page boundaries, export toggles, several-note export** (GUI items 4, 3, 2). Page rules in
   the editor from the source map (`src/app/`, drawn by the text editor in `src/ui/`); the toggles
   in the export settings and options panel (`src/app/`); multi-note export through the engine's
   book builder from the main window (`src/app/`), with the platform file dialogs in
   `src/platform/linux/` (portal) and `src/platform/win32/`.
10. **GUI print** (GUI item 1, planned). `src/platform/linux/` desktop portal `Print`;
    `src/platform/win32/` GDI from the pages the GUI already rasterizes (`src/gfx/`, `src/pdf/`).

## Sources

Accessed 2026-10-17. Each URL appears once. Sources of the first report are not repeated except
where this report cites them anew.

**GitHub issues**

- [anyproto/anytype-ts#1200](https://github.com/anyproto/anytype-ts/issues/1200)
- [anyproto/anytype-ts#1985](https://github.com/anyproto/anytype-ts/issues/1985)
- [AppFlowy-IO/AppFlowy#409](https://github.com/AppFlowy-IO/AppFlowy/issues/409)
- [AppFlowy-IO/AppFlowy#1302](https://github.com/AppFlowy-IO/AppFlowy/issues/1302)
- [AppFlowy-IO/AppFlowy#2938](https://github.com/AppFlowy-IO/AppFlowy/issues/2938)
- [AppFlowy-IO/AppFlowy#3334](https://github.com/AppFlowy-IO/AppFlowy/issues/3334)
- [AppFlowy-IO/AppFlowy#3521](https://github.com/AppFlowy-IO/AppFlowy/issues/3521)
- [asciidoctor/asciidoctor-pdf#38](https://github.com/asciidoctor/asciidoctor-pdf/issues/38)
- [asciidoctor/asciidoctor-pdf#73](https://github.com/asciidoctor/asciidoctor-pdf/issues/73)
- [asciidoctor/asciidoctor-pdf#74](https://github.com/asciidoctor/asciidoctor-pdf/issues/74)
- [asciidoctor/asciidoctor-pdf#233](https://github.com/asciidoctor/asciidoctor-pdf/issues/233)
- [asciidoctor/asciidoctor-pdf#327](https://github.com/asciidoctor/asciidoctor-pdf/issues/327)
- [asciidoctor/asciidoctor-pdf#353](https://github.com/asciidoctor/asciidoctor-pdf/issues/353)
- [asciidoctor/asciidoctor-pdf#606](https://github.com/asciidoctor/asciidoctor-pdf/issues/606)
- [asciidoctor/asciidoctor-pdf#826](https://github.com/asciidoctor/asciidoctor-pdf/issues/826)
- [asciidoctor/asciidoctor-pdf#1086](https://github.com/asciidoctor/asciidoctor-pdf/issues/1086)
- [benweet/stackedit#980](https://github.com/benweet/stackedit/issues/980)
- [benweet/stackedit#1257](https://github.com/benweet/stackedit/issues/1257)
- [benweet/stackedit#1322](https://github.com/benweet/stackedit/issues/1322)
- [benweet/stackedit#1641](https://github.com/benweet/stackedit/issues/1641)
- [blacksmithgu/obsidian-dataview#42](https://github.com/blacksmithgu/obsidian-dataview/issues/42)
- [blacksmithgu/obsidian-dataview#1046](https://github.com/blacksmithgu/obsidian-dataview/issues/1046)
- [blacksmithgu/obsidian-dataview#2373](https://github.com/blacksmithgu/obsidian-dataview/issues/2373)
- [dendronhq/dendron#1204](https://github.com/dendronhq/dendron/issues/1204)
- [dendronhq/dendron#1698](https://github.com/dendronhq/dendron/issues/1698)
- [dendronhq/dendron#2093](https://github.com/dendronhq/dendron/issues/2093)
- [docmost/docmost#100](https://github.com/docmost/docmost/issues/100)
- [docmost/docmost#1042](https://github.com/docmost/docmost/issues/1042)
- [docmost/docmost#2193](https://github.com/docmost/docmost/issues/2193)
- [docsifyjs/docsify#291](https://github.com/docsifyjs/docsify/issues/291)
- [gohugoio/hugo#6332](https://github.com/gohugoio/hugo/issues/6332)
- [gotenberg/gotenberg#421](https://github.com/gotenberg/gotenberg/issues/421)
- [hackmdio/codimd#33](https://github.com/hackmdio/codimd/issues/33)
- [hackmdio/codimd#48](https://github.com/hackmdio/codimd/issues/48)
- [hackmdio/codimd#241](https://github.com/hackmdio/codimd/issues/241)
- [hackmdio/codimd#419](https://github.com/hackmdio/codimd/issues/419)
- [hackmdio/codimd#808](https://github.com/hackmdio/codimd/issues/808)
- [hackmdio/codimd#1725](https://github.com/hackmdio/codimd/issues/1725)
- [jgm/pandoc#553](https://github.com/jgm/pandoc/issues/553)
- [joemccann/dillinger#676](https://github.com/joemccann/dillinger/issues/676)
- [joemccann/dillinger#801](https://github.com/joemccann/dillinger/issues/801)
- [joemccann/dillinger#870](https://github.com/joemccann/dillinger/issues/870)
- [joemccann/dillinger#885](https://github.com/joemccann/dillinger/issues/885)
- [jupyter/nbconvert#552](https://github.com/jupyter/nbconvert/issues/552)
- [jupyter/nbconvert#713](https://github.com/jupyter/nbconvert/issues/713)
- [jupyter/nbconvert#799](https://github.com/jupyter/nbconvert/issues/799)
- [jupyter/nbconvert#1057](https://github.com/jupyter/nbconvert/issues/1057)
- [jupyter/nbconvert#1079](https://github.com/jupyter/nbconvert/issues/1079)
- [jupyter/nbconvert#1099](https://github.com/jupyter/nbconvert/issues/1099)
- [jupyter/nbconvert#1660](https://github.com/jupyter/nbconvert/issues/1660)
- [jupyter-book/jupyter-book#1106](https://github.com/jupyter-book/jupyter-book/issues/1106)
- [jupyter-book/mystmd#271](https://github.com/jupyter-book/mystmd/issues/271)
- [KosmosisDire/obsidian-webpage-export#27](https://github.com/KosmosisDire/obsidian-webpage-export/issues/27)
- [KosmosisDire/obsidian-webpage-export#49](https://github.com/KosmosisDire/obsidian-webpage-export/issues/49)
- [KosmosisDire/obsidian-webpage-export#95](https://github.com/KosmosisDire/obsidian-webpage-export/issues/95)
- [KosmosisDire/obsidian-webpage-export#140](https://github.com/KosmosisDire/obsidian-webpage-export/issues/140)
- [KosmosisDire/obsidian-webpage-export#207](https://github.com/KosmosisDire/obsidian-webpage-export/issues/207)
- [KosmosisDire/obsidian-webpage-export#323](https://github.com/KosmosisDire/obsidian-webpage-export/issues/323)
- [KosmosisDire/obsidian-webpage-export#607](https://github.com/KosmosisDire/obsidian-webpage-export/issues/607)
- [KosmosisDire/obsidian-webpage-export#668](https://github.com/KosmosisDire/obsidian-webpage-export/issues/668)
- [kevboh/longform#121](https://github.com/kevboh/longform/issues/121)
- [kevboh/longform#142](https://github.com/kevboh/longform/issues/142)
- [kevboh/longform#169](https://github.com/kevboh/longform/issues/169)
- [l1xnan/obsidian-better-export-pdf#107](https://github.com/l1xnan/obsidian-better-export-pdf/issues/107)
- [l1xnan/obsidian-better-export-pdf#124](https://github.com/l1xnan/obsidian-better-export-pdf/issues/124)
- [l1xnan/obsidian-better-export-pdf#348](https://github.com/l1xnan/obsidian-better-export-pdf/issues/348)
- [l1xnan/obsidian-better-export-pdf#366](https://github.com/l1xnan/obsidian-better-export-pdf/issues/366)
- [l1xnan/obsidian-better-export-pdf#400](https://github.com/l1xnan/obsidian-better-export-pdf/issues/400)
- [l1xnan/obsidian-better-export-pdf#409](https://github.com/l1xnan/obsidian-better-export-pdf/issues/409)
- [l1xnan/obsidian-better-export-pdf#412](https://github.com/l1xnan/obsidian-better-export-pdf/issues/412)
- [l1xnan/obsidian-better-export-pdf#442](https://github.com/l1xnan/obsidian-better-export-pdf/issues/442)
- [l1xnan/obsidian-better-export-pdf#454](https://github.com/l1xnan/obsidian-better-export-pdf/issues/454)
- [laurent22/joplin#5943](https://github.com/laurent22/joplin/issues/5943)
- [laurent22/joplin#12708](https://github.com/laurent22/joplin/issues/12708)
- [laurent22/joplin#15721](https://github.com/laurent22/joplin/issues/15721)
- [marp-team/marp-cli#199](https://github.com/marp-team/marp-cli/issues/199)
- [marp-team/marp-cli#261](https://github.com/marp-team/marp-cli/issues/261)
- [mokeyish/obsidian-enhancing-export#14](https://github.com/mokeyish/obsidian-enhancing-export/issues/14)
- [mokeyish/obsidian-enhancing-export#74](https://github.com/mokeyish/obsidian-enhancing-export/issues/74)
- [mokeyish/obsidian-enhancing-export#148](https://github.com/mokeyish/obsidian-enhancing-export/issues/148)
- [mokeyish/obsidian-enhancing-export#291](https://github.com/mokeyish/obsidian-enhancing-export/issues/291)
- [MSzturc/obsidian-advanced-slides#208](https://github.com/MSzturc/obsidian-advanced-slides/issues/208)
- [MSzturc/obsidian-advanced-slides#277](https://github.com/MSzturc/obsidian-advanced-slides/issues/277)
- [notable/notable#454](https://github.com/notable/notable/issues/454)
- [notable/notable#530](https://github.com/notable/notable/issues/530)
- [notable/notable#600](https://github.com/notable/notable/issues/600)
- [OliverBalfour/obsidian-pandoc#23](https://github.com/OliverBalfour/obsidian-pandoc/issues/23)
- [OliverBalfour/obsidian-pandoc#41](https://github.com/OliverBalfour/obsidian-pandoc/issues/41)
- [OliverBalfour/obsidian-pandoc#43](https://github.com/OliverBalfour/obsidian-pandoc/issues/43)
- [OliverBalfour/obsidian-pandoc#80](https://github.com/OliverBalfour/obsidian-pandoc/issues/80)
- [OliverBalfour/obsidian-pandoc#81](https://github.com/OliverBalfour/obsidian-pandoc/issues/81)
- [OliverBalfour/obsidian-pandoc#88](https://github.com/OliverBalfour/obsidian-pandoc/issues/88)
- [OliverBalfour/obsidian-pandoc#118](https://github.com/OliverBalfour/obsidian-pandoc/issues/118)
- [OliverBalfour/obsidian-pandoc#174](https://github.com/OliverBalfour/obsidian-pandoc/issues/174)
- [OliverBalfour/obsidian-pandoc#188](https://github.com/OliverBalfour/obsidian-pandoc/issues/188)
- [outline/outline#4270](https://github.com/outline/outline/issues/4270)
- [outline/outline#6756](https://github.com/outline/outline/issues/6756)
- [outline/outline#12441](https://github.com/outline/outline/issues/12441)
- [quarto-dev/quarto-cli#2438](https://github.com/quarto-dev/quarto-cli/issues/2438)
- [quarto-dev/quarto-cli#4677](https://github.com/quarto-dev/quarto-cli/issues/4677)
- [quarto-dev/quarto-cli#7039](https://github.com/quarto-dev/quarto-cli/issues/7039)
- [quarto-dev/quarto-cli#7734](https://github.com/quarto-dev/quarto-cli/issues/7734)
- [quarto-dev/quarto-cli#13954](https://github.com/quarto-dev/quarto-cli/issues/13954)
- [rst2pdf/rst2pdf#110](https://github.com/rst2pdf/rst2pdf/issues/110)
- [rust-lang/mdBook#2169](https://github.com/rust-lang/mdBook/issues/2169)
- [rust-lang/mdBook#2480](https://github.com/rust-lang/mdBook/issues/2480)
- [siyuan-note/siyuan#779](https://github.com/siyuan-note/siyuan/issues/779)
- [siyuan-note/siyuan#3635](https://github.com/siyuan-note/siyuan/issues/3635)
- [siyuan-note/siyuan#7414](https://github.com/siyuan-note/siyuan/issues/7414)
- [siyuan-note/siyuan#7478](https://github.com/siyuan-note/siyuan/issues/7478)
- [siyuan-note/siyuan#9376](https://github.com/siyuan-note/siyuan/issues/9376)
- [siyuan-note/siyuan#9961](https://github.com/siyuan-note/siyuan/issues/9961)
- [siyuan-note/siyuan#12441](https://github.com/siyuan-note/siyuan/issues/12441)
- [siyuan-note/siyuan#13611](https://github.com/siyuan-note/siyuan/issues/13611)
- [siyuan-note/siyuan#16039](https://github.com/siyuan-note/siyuan/issues/16039)
- [siyuan-note/siyuan#16044](https://github.com/siyuan-note/siyuan/issues/16044)
- [siyuan-note/siyuan#20561](https://github.com/siyuan-note/siyuan/issues/20561)
- [slidevjs/slidev#80](https://github.com/slidevjs/slidev/issues/80)
- [slidevjs/slidev#116](https://github.com/slidevjs/slidev/issues/116)
- [slidevjs/slidev#865](https://github.com/slidevjs/slidev/issues/865)
- [slidevjs/slidev#1984](https://github.com/slidevjs/slidev/issues/1984)
- [slidevjs/slidev#2426](https://github.com/slidevjs/slidev/issues/2426)
- [sphinx-doc/sphinx#1907](https://github.com/sphinx-doc/sphinx/issues/1907)
- [sphinx-doc/sphinx#4318](https://github.com/sphinx-doc/sphinx/issues/4318)
- [toeverything/AFFiNE#8846](https://github.com/toeverything/AFFiNE/issues/8846)
- [toeverything/AFFiNE#8966](https://github.com/toeverything/AFFiNE/issues/8966)
- [toeverything/AFFiNE#12128](https://github.com/toeverything/AFFiNE/issues/12128)
- [toeverything/AFFiNE#12932](https://github.com/toeverything/AFFiNE/issues/12932)
- [toeverything/AFFiNE#13524](https://github.com/toeverything/AFFiNE/issues/13524)
- [TriliumNext/Trilium#3810](https://github.com/TriliumNext/Trilium/issues/3810)
- [TriliumNext/Trilium#5053](https://github.com/TriliumNext/Trilium/issues/5053)
- [TriliumNext/Trilium#7967](https://github.com/TriliumNext/Trilium/issues/7967)
- [TriliumNext/Trilium#9420](https://github.com/TriliumNext/Trilium/issues/9420)
- [typora/typora-issues#410](https://github.com/typora/typora-issues/issues/410)
- [typora/typora-issues#770](https://github.com/typora/typora-issues/issues/770)
- [typora/typora-issues#1451](https://github.com/typora/typora-issues/issues/1451)
- [typora/typora-issues#2948](https://github.com/typora/typora-issues/issues/2948)
- [typora/typora-issues#3131](https://github.com/typora/typora-issues/issues/3131)
- [typora/typora-issues#3662](https://github.com/typora/typora-issues/issues/3662)
- [typora/typora-issues#6141](https://github.com/typora/typora-issues/issues/6141)
- [typora/typora-issues#6528](https://github.com/typora/typora-issues/issues/6528)
- [typora/typora-issues#6655](https://github.com/typora/typora-issues/issues/6655)
- [typora/typora-issues#6656](https://github.com/typora/typora-issues/issues/6656)
- [typst/typst#145](https://github.com/typst/typst/issues/145)
- [vuejs/vitepress#593](https://github.com/vuejs/vitepress/issues/593)
- [withastro/starlight#770](https://github.com/withastro/starlight/issues/770)
- [zoni/obsidian-export#97](https://github.com/zoni/obsidian-export/issues/97)
- [zoni/obsidian-export#102](https://github.com/zoni/obsidian-export/issues/102)
- [zoni/obsidian-export#141](https://github.com/zoni/obsidian-export/issues/141)
- [zoni/obsidian-export#315](https://github.com/zoni/obsidian-export/issues/315)
- [Zettlr/Zettlr#532](https://github.com/Zettlr/Zettlr/issues/532)
- [Zettlr/Zettlr#640](https://github.com/Zettlr/Zettlr/issues/640)
- [Zettlr/Zettlr#1162](https://github.com/Zettlr/Zettlr/issues/1162)
- [Zettlr/Zettlr#1842](https://github.com/Zettlr/Zettlr/issues/1842)
- [Zettlr/Zettlr#6416](https://github.com/Zettlr/Zettlr/issues/6416)

**GitHub discussions**

- [community/community#48074](https://github.com/orgs/community/discussions/48074)
- [logseq/logseq#7919](https://github.com/logseq/logseq/discussions/7919)
- [logseq/logseq#11307](https://github.com/logseq/logseq/discussions/11307)
- [Zettlr/Zettlr#2749](https://github.com/Zettlr/Zettlr/discussions/2749)
- [Zettlr/Zettlr#3604](https://github.com/Zettlr/Zettlr/discussions/3604)
- [Zettlr/Zettlr#3644](https://github.com/Zettlr/Zettlr/discussions/3644)

**Obsidian forum topics**

- <https://forum.obsidian.md/t/export-to-pdf/2606>
- <https://forum.obsidian.md/t/how-can-i-export-obsidian-files/1099>
- <https://forum.obsidian.md/t/what-methods-are-there-to-print-with-obsidian/54629>
- <https://forum.obsidian.md/t/print/3506>
- <https://forum.obsidian.md/t/print-pdf/441>
- <https://forum.obsidian.md/t/print-file-capability/2169>
- <https://forum.obsidian.md/t/print-plugin/73753>
- <https://forum.obsidian.md/t/pdf-export-the-entire-vault-with-backlinks/13227>
- <https://forum.obsidian.md/t/will-pay-for-dev-vault-to-pdf/33335>
- <https://forum.obsidian.md/t/export-entire-vault-as-a-book/32845>
- <https://forum.obsidian.md/t/export-a-complete-vault-as-single-html/6757>
- <https://forum.obsidian.md/t/html-export-plugin/51743>
- <https://forum.obsidian.md/t/how-to-export-multiple-notes-as-a-single-pdf-document/77159>
- <https://forum.obsidian.md/t/how-do-i-export-an-entire-vault-to-a-single-file/81878>
- <https://forum.obsidian.md/t/export-transcluded-notes-to-text-or-a-new-note/46257>
- <https://forum.obsidian.md/t/robust-export-tool-pull-in-links-when-exporting/3937>
- <https://forum.obsidian.md/t/advanced-export-print-plugin/44231>
- <https://forum.obsidian.md/t/take-folded-headers-and-lists-into-consideration-when-exporting-to-pdf/16427>
- <https://forum.obsidian.md/t/transclusion-left-border-in-callout-not-printed-in-pdf/49086>
- <https://forum.obsidian.md/t/exporting-canvas-to-html-and-pdf/60331>
- <https://forum.obsidian.md/t/add-svg-export-feature-to-canvas/54379>
- <https://forum.obsidian.md/t/canvas-export-canvas-as-image-file/49832>
- <https://forum.obsidian.md/t/export-canvas-into-pdfs/58193>
- <https://forum.obsidian.md/t/export-get-canvas-content-as-a-text-list/52948>
- <https://forum.obsidian.md/t/bases-export-to-pdf-not-showing-bases-content/101158>
- <https://forum.obsidian.md/t/option-to-make-a-pdf-export-from-bases/101090>
- <https://forum.obsidian.md/t/add-export-to-pdf-support-for-bases/114612>
- <https://forum.obsidian.md/t/export-dataview-as-csv/37719>
- <https://forum.obsidian.md/t/export-pdf-with-page-number/10255>
- <https://forum.obsidian.md/t/how-to-make-a-footer-and-header-in-pdf-export/22121>
- <https://forum.obsidian.md/t/page-breaks-for-pdf-again/101637>
- <https://forum.obsidian.md/t/ability-to-choose-where-page-breaks-in-pdf/27120>
- <https://forum.obsidian.md/t/displaying-page-breaks-in-both-the-preview-and-editor-view/10022>
- <https://forum.obsidian.md/t/exporting-notes-to-a-one-page-pdf/20413>
- <https://forum.obsidian.md/t/export-one-slide-per-one-pdf-page/17627>
- <https://forum.obsidian.md/t/make-footnotes-inside-exported-pdfs-work/9020>
- <https://forum.obsidian.md/t/pdf-export-of-note-with-footnotes-based-on-pages/77131>
- <https://forum.obsidian.md/t/pdf-export-theme/12023>
- <https://forum.obsidian.md/t/export-to-pdf-with-no-color-theme/68231>
- <https://forum.obsidian.md/t/pdf-export-with-black-text/15435>
- <https://forum.obsidian.md/t/how-to-change-font-size-of-exported-pdf/60345>
- <https://forum.obsidian.md/t/pdf-export-changed-fonts-on-me/55383>
- <https://forum.obsidian.md/t/pdf-export-font-style-always-glitches/55008>
- <https://forum.obsidian.md/t/exported-pdf-on-macos-produces-backward-text-with-copy-paste/50998>
- <https://forum.obsidian.md/t/pdf-export-is-ignoring-yaml-css-class/19731>
- <https://forum.obsidian.md/t/exclude-tags-from-export/10242>
- <https://forum.obsidian.md/t/images-are-not-visible-when-i-try-to-convert-markdown-to-pdf/1722>
- <https://forum.obsidian.md/t/export-all-images-attachments-embedded-in-a-note/15162>
- <https://forum.obsidian.md/t/embedded-pdfs-export-as-blank-space-sometimes/80801>
- <https://forum.obsidian.md/t/internal-heading-links-in-exported-pdf/16276>
- <https://forum.obsidian.md/t/pdf-generation-support-yaml-frontmatter-to-fill-in-pdf-metadata/14141>

**Other forum topics**

- <https://discuss.logseq.com/t/option-to-export-pages-or-whole-namespaces-including-assets/14049>
- <https://discuss.logseq.com/t/add-either-export-to-html-or-ability-to-copy-while-preserving-format/1130>
- <https://discuss.logseq.com/t/a-way-to-export-pdf-as-of-jan-30-2024/24785>
- <https://discuss.logseq.com/t/print-an-entire-page/1145>
- <https://discuss.logseq.com/t/how-to-export-to-word-and-maintain-the-outline-structure/18746>
- <https://discuss.logseq.com/t/export-page-with-linked-content-to-markdown/9530>
- <https://discuss.logseq.com/t/export-linked-references-with-the-page/23287>
- <https://discuss.logseq.com/t/how-to-export-or-copy-a-page-and-include-linked-references/26251>
- <https://discuss.logseq.com/t/how-to-export-query-results-as-markdown-or-rich-text/20363>
- <https://discuss.logseq.com/t/revamp-export-dialog/7028>
- <https://discourse.joplinapp.org/t/export-of-multiple-notes-linked-together-with-custom-level-of-recursivity/20949>
- <https://discourse.joplinapp.org/t/links-to-other-notes-in-exported-html/5601>
- <https://discourse.joplinapp.org/t/pandoc-markdown-with-preview-and-export/1471>
- <https://discourse.joplinapp.org/t/export-to-pdf/25243>
- <https://discourse.joplinapp.org/t/option-to-specify-page-size-for-pdf-export/2090>
- <https://discourse.joplinapp.org/t/pagebreak-after-heading-on-pdf-export/6672>
- <https://discourse.joplinapp.org/t/how-to-reduce-font-size-of-exported-pdf/5488>
- <https://community.anytype.io/t/better-pdf-export-print/1260>
- <https://community.anytype.io/t/expand-all-toggle-blocks-when-exporting-to-pdf/8470>
- <https://community.anytype.io/t/page-break-for-printing/5326>
- <https://community.anytype.io/t/url-exported-to-pdf-doesnt-work/8733>
- <https://community.anytype.io/t/exporting-to-pdf-in-dark-mode-creates-different-and-unexpected-results/26235>
- <https://community.anytype.io/t/pdf-exports-with-black-background-when-in-dark-mode/27732>
- <https://community.anytype.io/t/exported-pdf-only-one-page/28941>
- <https://community.bear.app/t/feature-request-export-pdf-while-retaining-typography-settings/13356>
- <https://community.bear.app/t/break-page-support-on-pdf-export/16047>
- <https://community.bear.app/t/fr-printing-options-font-size-spacing/19272>
- <https://community.bear.app/t/table-cut-off-during-pdf-export-or-print/13395>
- <https://community.bear.app/t/url-links-in-exported-pdf-files-are-not-clickable-if-they-are-in-a-table/15978>
- <https://community.bear.app/t/wikilinks-on-export-to-pdf-epub/19812>
- <https://community.bear.app/t/black-text-option-for-pdf-html-export/19773>
- <https://discourse.gohugo.io/t/generate-hugo-website-as-a-pdf/22855>
- <https://discourse.gohugo.io/t/pdf-of-official-hugo-documentation/20778>
- <https://discourse.gohugo.io/t/printed-documentation/3147>
- <https://discourse.gohugo.io/t/export-a-resume-as-a-pdf/4138>
- <https://discourse.jupyter.org/t/notebook-as-pdf-save-notebooks-as-pdfs/4264>
- <https://discourse.jupyter.org/t/looking-for-a-way-to-download-as-pdf-via-latex-with-no-page-breaks/7459>
- <https://discourse.jupyter.org/t/nbconvert-to-pdf-works-from-command-line-doesnt-work-from-notebook-interface/953>
- <https://discourse.jupyter.org/t/convert-notebook-to-pdf/1227>
- <https://discourse.jupyter.org/t/nbconvert-failed-pdf-creating-failed/3240>
- <https://forum.posit.co/t/r-markdown-doesnt-create-pdf-file-latex-failed-to-compile/92247>
- <https://forum.posit.co/t/rmarkdown-to-pdf-package-inputenc-error-unicode-character-a-u-0094-inputenc-not-set-up-for-use-with-latex/40201>
- <https://forum.posit.co/t/r-knit-to-pdf-how-to-wrap-long-lines/14829>
- <https://forum.posit.co/t/rstudio-cant-find-pdflatex-no-miktex-or-tinytex/49790>
- <https://forum.posit.co/t/cant-control-position-of-tables-and-figures-in-knitted-pdf-document/37364>
- <https://forum.posit.co/t/custom-fonts-in-rmarkdown-pdf/2098>
- <https://forum.posit.co/t/wrap-column-name-in-pdf-table-from-knitr-kable/3278>
- <https://forum.posit.co/t/sizing-tables-in-pdf-documents-using-knitr-and-kableextra/19285>
- <https://forum.posit.co/t/knit-to-pdf-with-css-html-or-convert-html-file-to-pdf-file/24128>
- <https://forum.posit.co/t/appending-a-pre-existing-pdf-to-a-new-created-by-r-markdown/45641>

**Product documentation, changelogs and data**

- <https://github.com/obsidianmd/obsidian-help>
- <https://github.com/obsidianmd/obsidian-help/blob/master/en/Linking%20notes%20and%20files/PDFs.md>
- <https://github.com/obsidianmd/obsidian-help/blob/master/en/Plugins/Canvas.md>
- <https://github.com/obsidianmd/obsidian-help/blob/master/en/Extending%20Obsidian/Obsidian%20CLI.md>
- <https://obsidian.md/changelog.xml>
- <https://obsidian.md/changelog/2020-11-10-desktop-v0.9.12/>
- <https://obsidian.md/changelog/2022-02-18-desktop-v0.13.25/>
- <https://obsidian.md/changelog/2025-11-11-desktop-v1.10.3/>
- <https://obsidian.md/changelog/2026-01-12-desktop-v1.11.4/>
- <https://obsidian.md/changelog/2026-02-27-desktop-v1.12.4/>
- <https://raw.githubusercontent.com/obsidianmd/obsidian-releases/master/community-plugin-stats.json>
- <https://github.com/l1xnan/obsidian-better-export-pdf#readme>
- <https://github.com/marijnbent/obsidian-print#readme>
- <https://github.com/shrekbytes/advanced-pdf-export#readme>
- <https://github.com/dsebastien/obsidian-dataview-serializer#readme>
- <https://github.com/slnsys/obsidian-canvas2document>
- <https://github.com/corentin-godefroy/Obsidian-BreakPage>
- <https://github.com/Developer-Mike/obsidian-advanced-canvas>
- <https://jsoncanvas.org/spec/1.0/>
- <https://www.notion.com/help/export-your-content>
- <https://bear.app/faq/export-your-notes/>
- <https://support.craft.do/en/import-and-export/export/document>
- <https://ia.net/writer/support/preview/export-share-print>
- <https://help.ulysses.app/en_US/export-publishing/export>
- <https://gohugo.io/methods/page/weight/>
- <https://gohugo.io/content-management/organization/>
- <https://docusaurus.io/docs/sidebar/autogenerated>
- <https://just-the-docs.com/docs/navigation/main/order/>
- <https://starlight.astro.build/reference/frontmatter/>

**Obsidian plugin repositories** (the download table)

- <https://github.com/blacksmithgu/obsidian-dataview>
- <https://github.com/MSzturc/obsidian-advanced-slides>
- <https://github.com/OliverBalfour/obsidian-pandoc>
- <https://github.com/mokeyish/obsidian-enhancing-export>
- <https://github.com/l1xnan/obsidian-better-export-pdf>
- <https://github.com/kevboh/longform>
- <https://github.com/KosmosisDire/obsidian-webpage-export>
- <https://github.com/marijnbent/obsidian-print>
- <https://github.com/shrekbytes/advanced-pdf-export>
- <https://github.com/dsebastien/obsidian-dataview-serializer>

**Cited from the first report**

- [yzane/vscode-markdown-pdf#381](https://github.com/yzane/vscode-markdown-pdf/issues/381)

**Issue trackers and forums surveyed**

- <https://github.com/OliverBalfour/obsidian-pandoc/issues>
- <https://github.com/mokeyish/obsidian-enhancing-export/issues>
- <https://github.com/zoni/obsidian-export/issues>
- <https://github.com/KosmosisDire/obsidian-webpage-export/issues>
- <https://github.com/blacksmithgu/obsidian-dataview/issues>
- <https://github.com/kevboh/longform/issues>
- <https://github.com/MSzturc/obsidian-advanced-slides/issues>
- <https://github.com/siyuan-note/siyuan/issues>
- <https://github.com/TriliumNext/Trilium/issues>
- <https://github.com/toeverything/AFFiNE/issues>
- <https://github.com/AppFlowy-IO/AppFlowy/issues>
- <https://github.com/anyproto/anytype-ts/issues>
- <https://github.com/notable/notable/issues>
- <https://github.com/benweet/stackedit/issues>
- <https://github.com/joemccann/dillinger/issues>
- <https://github.com/outline/outline/issues>
- <https://github.com/docmost/docmost/issues>
- <https://github.com/foambubble/foam/issues>
- <https://github.com/dendronhq/dendron/issues>
- <https://github.com/jupyter/nbconvert/issues>
- <https://github.com/jupyter-book/jupyter-book/issues>
- <https://github.com/jupyter-book/mystmd/issues>
- <https://github.com/rstudio/rmarkdown/issues>
- <https://github.com/slidevjs/slidev/issues>
- <https://github.com/asciidoctor/asciidoctor-pdf/issues>
- <https://github.com/sphinx-doc/sphinx/issues>
- <https://github.com/gohugoio/hugo/issues>
- <https://github.com/docsifyjs/docsify/issues>
- <https://github.com/vuejs/vitepress/issues>
- <https://github.com/withastro/starlight/issues>
- <https://community.anytype.io/>
- <https://community.bear.app/>
- <https://discourse.gohugo.io/>
- <https://discourse.jupyter.org/>
- <https://forum.posit.co/>

**RayoMD**

- [[Markdown-to-PDF Market Needs 2026-10-17]]
- [[Obsidian Notes]]
- [[Books]]
- [[Themes]]
- [[Native Markdown Support]]
- <https://github.com/Butterski/rayomd/issues/29>
- <https://github.com/Butterski/rayomd/issues/30>
