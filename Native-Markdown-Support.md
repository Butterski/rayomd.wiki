# Native Markdown Support

What the native renderer of RayoMD 3.1 draws. It is a fast Markdown subset with
GitHub's common extensions, not a full CommonMark or Pandoc implementation.

| Feature | Native support |
|---|---|
| Headings and paragraphs | ATX and Setext headings. Headings become PDF bookmarks and the targets of `#anchor` links (GitHub's anchor rules); a heading never ends a page |
| Bullet and numbered lists | Yes, nested; GitHub task lists (`- [ ]`, `- [x]`) show a checkbox |
| Block quotes | Yes, nested; GitHub alerts (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) get a coloured bar and title |
| Code | Fenced and indented blocks, matching-run code spans; no syntax highlighting |
| Pipe tables | Alignment and inline Markdown in cells; the header row repeats on every page a table reaches |
| Horizontal rules | Yes |
| Explicit page breaks | `\pagebreak`, `\newpage`, and `<!-- pagebreak -->` |
| Inline emphasis | Bold, italic, strikethrough, code spans, and backslash escapes |
| Links | Inline and reference-style (full, collapsed, and shortcut `[label]`), `<…>` autolinks, and bare `http://`, `https://` URLs and email addresses, as clickable PDF annotations |
| Images | Local images; opt-in URL images; alt-text fallback |
| Math | Natively typeset TeX subset: `$...$`, `$$...$$`, and fenced `math` blocks, in text, lists, quotes, headings, and table cells. See [`native_math.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_math.md) |
| HTML | Comments are hidden, `<br>` breaks the line, character references (`&copy;`, `&#169;`, `&#xA9;`) show their character |
| Unicode | Embedded subset of a system font when needed; Latin text stays on the PDF standard fonts. Without any usable font the text is drawn in the standard fonts and the CLI warns about the characters they lack |
| Document title | The YAML front matter's `title:`, else the first heading, as the PDF title; the front matter itself is not shown |
| Page numbers | Opt-in: "N / M" at the foot of every page (`--page-numbers`, `PdfOptions::pageNumbers`) |
| Common status emoji | Normalized fallback text |
| Exact source recovery | Optional reversible PDF profile; disabled by default |

## Deliberate boundaries

Native mode does not provide full CommonMark/Pandoc compatibility, complete LaTeX
math (packages, macros, automatic numbering), syntax highlighting, footnotes,
citations, Pandoc filters/templates, right-to-left scripts (Arabic and Hebrew are
drawn left to right, unshaped), or HTML/CSS layout fidelity.

Missing or unsupported images degrade to useful fallback text instead of
failing the conversion. Unknown or malformed math degrades to readable output.
