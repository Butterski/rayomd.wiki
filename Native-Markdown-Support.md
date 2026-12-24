# Native Markdown Support

What the native renderer draws. It is a fast Markdown subset with GitHub's common
extensions, not a full CommonMark or Pandoc implementation. Entries marked *(since 3.2)*
are new in 3.2.0.

| Feature | Native support |
|---|---|
| Headings and paragraphs | ATX and Setext headings. Headings become PDF bookmarks and the targets of `#anchor` links (GitHub's anchor rules); a heading never ends a page, *since 6.2* not before an image, a diagram or a table either |
| Bullet and numbered lists | Yes, nested; GitHub task lists (`- [ ]`, `- [x]`) show a checkbox. *(since 4.5)* Bullets are drawn as markers by depth (a filled disc, a circle one level in, filled squares deeper) with a hanging indent; *(since 6.2)* everything in an item stands on one edge, its number or checkbox before it |
| Block quotes | Yes, nested; GitHub alerts (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) get a coloured bar and title. *(since 6.2)* In a PDF one panel a page, with its lists, code and tables in it |
| Code | Fenced and indented blocks, matching-run code spans. *(since 3.2)* Fenced code in one of 29 languages is coloured as on GitHub: shell and console, PowerShell, batch, JavaScript, TypeScript, Python, C, C++, C#, Java, Kotlin, Go, Rust, Swift, PHP, Ruby, SQL, HTML, XML, CSS, SCSS, JSON, YAML, TOML, INI, Dockerfile, diff; `--no-highlight` keeps one colour. *(since 6.2)* A tab goes to the next stop of four characters, and a line too long for a PDF's page breaks at a blank, a `/` or a `-` and goes on at its own indent |
| Mermaid diagrams *(since 5.1)* | A ` ```mermaid ` block is drawn as vector graphics, laid out natively in the document's font: flowcharts (`flowchart`/`graph`, all shapes and link types, subgraphs, `classDef`/`class`/`style`), sequence diagrams (participants, actors, messages, activations, notes, frames, `autonumber`), pie charts and, *since 6.0*, state, class and ER diagrams, XY and gantt charts, timelines, quadrant charts, user journeys, kanban boards, packet diagrams, mind maps and git graphs, each a subset. Other types (`sankey-beta`, C4, `block-beta`, …), newer syntax and anything past the limits show their source as a code block, as all do with `--no-diagrams`. See [[Diagrams]] |
| Pipe tables | Alignment and inline Markdown in cells; the header row repeats on every page a table reaches. *(since 6.2)* Columns are as wide as their content wants; where the words of a table do not fit side by side, a DOCX, an ODT, an EPUB and a printed HTML page set it smaller before they break one, and an HTML page scrolls it; separators of one dash (`\|-\|-\|`) and tables of one column are read as on GitHub |
| Footnotes *(since 3.2)* | As on GitHub: `[^label]` and `[^label]:` definitions (also in quotes and list items), numbered by first reference, set after the text with links both ways; *(since 5.2)* with `--footnotes=page` at the foot of the page of their first reference |
| Table of contents *(since 3.2)* | At a `[TOC]` or `[[_TOC_]]` paragraph, or first with `--toc`; dot leaders, page numbers and links; `--toc-depth=N`. *(since 5.1)* `--number-headings[=N]` numbers the headings 1, 1.1, 1.1.1 in the text, the table and the bookmarks (a title heading and `#links` unchanged). *(since 6.2)* A formula in a heading is typeset in the table, and plain text in the bookmarks |
| Obsidian notes *(since 5.1)* | With `--dialect=obsidian`: callouts of all of Obsidian's types with their own titles, folded (printed unfolded) and nested; `==highlights==`; `%%comments%%` left out; `[[note#heading\|text]]` wiki links (to `note.md`, in a book to the note of that name wherever it is); `![[image.png\|300]]` images, sized when on a line of their own. *(since 5.2)* `![[Note]]` on a line of its own prints the note (`#heading` its section, `#^id` its block), found in the vault (`--vault`); block ids left out; `--hide-tags`; `--follow-links=N` and `--backlinks` for a note with the notes it links to. See [[Obsidian Notes]] |
| Horizontal rules | Yes |
| Explicit page breaks | `\pagebreak`, `\newpage`, and `<!-- pagebreak -->`. *(since 5.1)* Also the HTML page breaks other tools are given: an element whose `style` forces one (`page-break-before`/`page-break-after: always`, `break-before`/`break-after: page`) or of class `page-break`, `pagebreak` or `new-page`; `--page-break-before=h1` (or `h2` … `h6`) starts a page before each heading of those levels |
| Inline emphasis | Bold, italic, strikethrough, code spans, and backslash escapes |
| Links | Inline and reference-style (full, collapsed, and shortcut `[label]`), `<…>` autolinks, and bare `http://`, `https://` URLs and email addresses, as clickable PDF annotations |
| Images | Local PNG and JPEG images; opt-in URL images; alt-text fallback. *(since 3.2)* SVG images drawn as vectors, see below. *(since 6.2)* An image inside a sentence, a list item or a cell stands there in EPUB, DOCX, ODT and HTML; a PDF, its PNG pages and slides print `image: ALT` |
| Math | Natively typeset TeX subset: `$...$`, `$$...$$`, and fenced `math` blocks, in text, lists, quotes, headings, and table cells. *(since 4.5)* Set in embedded fonts made from TeX Gyre Termes and Termes Math, subset per document, so formulas look the same in every viewer. See [`native_math.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_math.md) |
| HTML | Comments are hidden, `<br>` breaks the line, character references (`&copy;`, `&#169;`, `&#xA9;`) show their character. *(since 4.6)* Inline tags and HTML blocks as GitHub shows them, see below |
| Unicode | Embedded subset of a system font when needed: TrueType or *(since 4.5)* OpenType with CFF outlines (`.ttf`, `.otf`, `.ttc`; Noto Sans CJK is found where Arch, Debian/Ubuntu and Fedora install it), or one named by `RAYOMD_FONT` / `RAYOMD_FALLBACK_FONT`; Latin text stays on the PDF standard fonts. Without any usable font the text is drawn in the standard fonts and the CLI warns about the characters they lack |
| Persian, Arabic, Hebrew, Urdu | *(after 6.2.1)* Set from the right in a PDF, PNG images and slides, as *since 6.2* in EPUB and HTML: letters joined and vowel signs placed by the font's own tables, English words, numbers, links and code in their own order within a line, blocks with their bullets, numbers, bars and columns on the right. See [below](#text-from-the-right) |
| Document metadata | The YAML front matter's `title:` (else the first heading), *(since 3.2)* `author:`, `subject:` (else `description:`), `keywords:` and `lang:` become the PDF's metadata; the front matter itself is not shown. *(after 6.2.1)* `dir: rtl` or `ltr` is the way the text runs where its language does not say it. *(since 6.0)* The Producer names the version: `RayoMD Native Standard PDF 5.x.y` |
| Page numbers | Opt-in: "N" at the foot of every page (`--page-numbers`, `PdfOptions::pageNumbers`; "N / M" up to 5.3, now with a theme's `footer-center = {page} / {pages}`) |
| Page sizes *(since 3.2)* | A4 by default; A3, A5, Letter, Legal, landscape, or any size (`--page-size`); *(since 5.2)* one long page per document for screens (`--page-size=210mmxauto`) |
| Books *(since 3.2)* | One PDF of several files; see [[Books]] |
| Themes *(since 3.2)* | Font, colours, header, footer, logo and cover; see [[Themes]] |
| Print output *(since 5.2)* | `--black-text`: black text, links and code, light grey fills and diagrams, for black-and-white printers |
| Compression *(since 3.2)* | Opt-in FlateDecode streams (`--compress`) |
| PDF/A-3b and PDF/UA-1 *(since 3.2)* | See [[Archival and Accessible PDFs]] |
| Common status emoji | Normalized fallback text |
| Exact source recovery | Optional reversible PDF profile; disabled by default |
| EPUB 3 and DOCX *(since 6.0)* | The same parse as an EPUB (`--format=epub`: chapters that e-readers reflow, formulas and diagrams as SVG) or a Word document (`--format=docx`: named styles, Word's lists, endnotes and TOC field, formulas as Word's equations, diagrams and SVG images as SVG with a PNG for older readers); see [[CLI Reference]] and the contracts [`native_epub.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_epub.md) and [`native_docx.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_docx.md) |
| Slides *(since 6.1)* | Decks in Marp's and Slidev's Markdown as a PDF, a PPTX or PNG images, in the tools' built-in themes; everything above works on a slide, but for page breaks and tables of contents. See [[Slides]] |
| ODT, HTML and PNG *(since 6.1)* | The same parse as an OpenDocument text (`--format=odt`: named styles, formulas LibreOffice Math edits), one HTML page or a book's folder of pages (`--format=html`: diagrams and formulas as SVG, no script), or the PDF's pages as images (`--format=png`); see [[CLI Reference]] and the contracts [`native_odt.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_odt.md), [`native_html.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_html.md) and [`native_png.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_png.md) |

## SVG images

*(since 3.2)* An image whose file or URL holds SVG is drawn as vectors with RayoMD's own
converter, no browser or library: paths, shapes, transforms, nested `svg`, `symbol` and `use`,
clip paths, linear gradients, opacity, dashes, text (in the document's font) and embedded PNG
and JPEG images. Style sheets of type, class and id selectors apply, as Illustrator writes
them. The charts of matplotlib, Vega-Lite, Plotly and Graphviz draw close to how a browser
shows them.

A radial gradient paints its average colour and a pattern the colour of its first rectangle;
markers, filters and masks are not drawn; italic text stands upright. An SVG that needs a
script, HTML (`foreignObject`), or a style rule RayoMD cannot match (the SVG files Mermaid writes)
shows its alt text instead, as do malformed files and files past the converter's safety limits.
*(since 5.1)* A Mermaid diagram written as a ` ```mermaid ` block is drawn natively, see above.

## Text from the right

*(after 6.2.1 in PDF, PNG and slides; since 6.2 in EPUB and HTML)* Nothing has to be switched on. A document runs from the right by
`dir: rtl` or a `lang` such as `fa`, `ar`, `he` or `ur` in its front matter, else by its first letter; a heading, paragraph, list, quote
or table by its own first letter. In a document from the right one that begins with a Latin word still runs from the right unless more
of its words are Latin, so that a Persian paragraph may begin with an English name. `dir="rtl"` or `dir="ltr"` on an HTML element says it for that block.

- **A line** is put in order by the Unicode Bidirectional Algorithm, as in a browser. Inline code and links in Latin letters keep their
  order, and `C++`, `C#` and `.NET` their signs. `&lrm;`, `&rlm;` and `&zwnj;`, or the characters themselves, work as there.
- **Letters** are joined and marks placed as the font asks (OpenType's GSUB, GPOS and GDEF), Nastaliq too. Lines stand further apart
  where the letters need it.
- **Fonts**: the text's font shows the letters it has, an installed one the others: DejaVu Sans, Noto Naskh Arabic, Noto Sans
  Hebrew, Vazirmatn, Amiri, on Windows Segoe UI or Arial, or any found in the font folders. `RAYOMD_FONT` names one, also a font without Latin
  letters, which are then in the system's; so does a [[theme|Themes]], for all text. Without any the letters are `?` and the CLI
  counts them.
- **In the PDF** each letter is the letter that was written, so words can be searched and copied. Some readers put a blank or a Latin
  word of such a line in another place when they copy it, whatever the PDF holds.
- Lines are not justified. In a DOCX, an ODT and a PPTX the letters are Word's, LibreOffice's or PowerPoint's to join and order, and
  no paragraph is marked as running from the right.

Rules, limits and how it works: [`native_rtl.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_rtl.md); what was
measured: [[Right-to-Left Text Research 2026-12-23]].

## HTML in Markdown

*(since 4.6)* HTML is read as GitHub shows a README, without a browser or CSS:

- **Inline tags**: `<b>`/`<strong>`, `<i>`/`<em>`, `<s>`/`<del>`, `<code>`/`<kbd>`/`<samp>`/`<tt>`,
  `<u>`/`<ins>` (underlined), `<mark>` (highlighted), `<sup>` and `<sub>` (raised and lowered,
  smaller), `<a href>`, `<q>` (quotation marks), `<br>`, and `<img>` as an image among text above. Other
  tags are removed and their text kept.
- **HTML blocks**, as CommonMark ends them: `align="center"`/`"right"` (also on `<p>`, `<div>`,
  headings and table cells) and `<center>` place text, headings and images; an element left
  open aligns the Markdown up to its close tag (`<div align="center">`, Markdown, `</div>`);
  `<h1>`-`<h6>`, `<hr>`, `<pre>`, `<blockquote>`, `<ul>`/`<ol start>`/`<li>`, `<dl>`, tables of
  `<tr>`/`<th>`/`<td>`, `<details>` with its `<summary>` in bold, and `<figure>`/`<figcaption>`
  become their Markdown counterparts. Markdown syntax inside an HTML block shows as written,
  as on GitHub.
- **Images**: `<img width height>` sizes an image (pixels at 0.75 point, or `%` of the text
  width; one of them keeps the aspect ratio); a paragraph of only images, linked or not, shows
  them side by side on as many lines as they need, 6 points apart; when one of them cannot be
  shown, the row is a line of their alt texts.
- **Anchors**: a block element's `id`, `<a id>` or `<a name>` is a target of `#links`, by its exact name,
  also within a book's files.
- **Left out**: `<script>`, `<style>`, `<template>`, `<textarea>`, `<iframe>` and the like with
  their content; links and images with `javascript:` and similar URLs.

Style attributes, classes and CSS are not read, except *(since 5.1)* the page breaks above;
colours and fonts come from the theme.

## Deliberate boundaries

Native mode does not provide full CommonMark/Pandoc compatibility, complete LaTeX
math (packages, macros, automatic numbering), highlighting for every language, citations,
Pandoc filters/templates, paragraphs from the right in a DOCX, an ODT or a PPTX (up to 6.2.1 also in a PDF, its PNG pages and
slides, where Arabic and Hebrew are drawn left to right, unjoined), justified lines, complete SVG, or HTML/CSS layout fidelity (inline styles and CSS are not read).

Missing or unsupported images degrade to useful fallback text instead of
failing the conversion. Unknown or malformed math degrades to readable output.
