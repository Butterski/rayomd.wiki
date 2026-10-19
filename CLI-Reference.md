# CLI Reference

Only input and output paths are required for a normal export:

```sh
rayomd --export input.md output.pdf
```

Windows uses `rayomd.exe`; Linux and WSL commonly use `./rayomd`. Options marked
*(since 3.2)* are new in 3.2.0.

## Commands

```text
rayomd --version
rayomd --doctor
rayomd --export input.md output.pdf native elegant normal
rayomd --export input.md reversible.pdf native elegant normal --embed-source
rayomd --book docs/SUMMARY.md manual.pdf --toc
rayomd --inspect-source reversible.pdf
rayomd --recover-source reversible.pdf recovered.md
rayomd --stdin output.pdf native elegant normal
rayomd --batch input-folder output-folder native modern normal --workers=4
rayomd --stdin-batch output-folder native modern normal
rayomd --serve output-folder native modern normal
rayomd --bench input.md bench-output-folder 5000 modern normal
```

| Mode | Use case |
|---|---|
| `--version` | Print the compiled project version |
| `--doctor` | Diagnose capabilities, fonts, temporary output, and a smoke export |
| `--inspect-source` | Validate and describe an embedded RayoMD source profile |
| `--recover-source` | Recover byte-exact Markdown from a validated reversible PDF |
| `--export` | Convert one Markdown file |
| `--book` | One PDF of several Markdown files *(since 3.2)*; see [[Books]] |
| `--stdin` | Read Markdown from stdin and create one PDF |
| `--batch` | Convert every `.md` file in a folder; see [[Batch Conversion]] |
| `--stdin-batch` | Read Markdown file paths from stdin |
| `--serve` | Keep one process warm and read paths from stdin |
| `--bench` | Measure native PDF generation time and output size |

Styles are `elegant`, `modern`, and `tech`. Margins are `compact`, `normal`,
`wide`, `margin=0.75in`, or `margin=54pt`.

The word `native` before the style is still accepted and changes nothing: RayoMD has one
engine. Pandoc mode was removed in 4.4.0; `pandoc` in that place now fails with exit
code `2`.

## Flags

Resources:

- `--allow-url-images` enables HTTP/HTTPS fetching with private/local network protections.
- `--allow-unsafe-local-images` permits trusted documents to escape the source directory.
- `--embed-source` opts native workflows into exact Markdown recovery. See [[Reversible PDFs]].
  Not with `--book` (exit code 2).
- `--no-image-cache` *(since 4.1)* keeps no re-encoded image. By default a PNG with
  transparency of 32,768 pixels or more is re-encoded once and kept in the user cache
  directory (`$XDG_CACHE_HOME/rayomd/images`, else `~/.cache/rayomd/images`; on Windows
  `%LOCALAPPDATA%\RayoMD\cache\images`), named by the SHA-256 of the PNG, so a later export
  of the same image, in any process, skips decoding it: the 1024x1024 mascot alone exports in
  about 2 ms instead of 9 to 14. The PDF is the same either way. The directory holds at most
  about 256 MB, the least recently used images removed first; deleting it is always safe.
  `--bench` never uses it.
- A process that converts several documents (`--serve`, `--batch`, `--stdin-batch`, the Windows
  app) also keeps decoded images in memory for the next document. *(Since 4.2.2)* an image file
  that changed on disk (another size, time or file) is read again.

Pages:

- `--page-numbers` writes "N / M" at the foot of every page (since 3.1).
- `--page-size=SIZE` *(since 3.2)*: `a4` (the default), `a3`, `a5`, `letter` or `legal`, each
  also with `-landscape` (`a4-landscape`), or `WIDTHxHEIGHT` with a unit of `mm`, `cm`, `in`
  or `pt` (`210x297mm`, `6x9in`). Each side is kept between 2 and 200 inches.
  *(Since 5.2)* `WIDTHxauto` (`210mmxauto`, `8.5inxauto`; no preset, no `-landscape`) makes one
  long page for reading on screen: no page breaks but the ones asked for (`\pagebreak`, HTML page
  breaks, `--page-break-before`), each page ending just below its text. Images, diagrams and
  formulas are still fitted to a page of the width × √2, as are a theme's cover and a book's title
  pages. A document longer than 200 inches (about 900 lines) goes on in a second long page. Page
  numbers and a theme's footer sit at the foot of each page; PDF/A and PDF/UA stay valid. The
  desktop app shows such pages in strips.
- `--page-break-before=hN` *(since 5.1)* starts a new page before each heading of level 1 to N
  (`h1`: every `#` heading, as chapters), except where the page is still empty.
- `--footnotes=page` *(since 5.2)* sets each footnote at the foot of the page of its first
  reference, below a short rule, as a book does; a line that leaves no room for its notes moves to
  the next page with them, a note referenced only from another note goes with that one, and a note
  too tall for a page with its line stays after the text. On a long page (`WIDTHxauto`) the notes
  follow the page's text. `--footnotes=end`, the default, sets them after the text, as GitHub does.

Output *(since 3.2)*:

- `--compress` writes page content, fonts and CMaps as FlateDecode streams with RayoMD's own
  DEFLATE encoder: text-heavy PDFs come out two to five times smaller, at some export time.
- `--fast-images` *(since 4.7)* re-encodes PNGs with transparency in a faster mode of the
  encoder (one match candidate a position, incompressible data skipped sooner): their image
  streams come out a few percent larger (0.6 to 2.6 % on seven RGBA screenshots) and decode to
  the same pixels; a 1024x1024 PNG converts about 1 ms sooner on one CPU. Such streams are
  cached apart from the default ones (`*.fast.rimg`).
- `--toc` puts a table of contents first (after a title heading), with dot leaders, page
  numbers and links; a `[TOC]` or `[[_TOC_]]` paragraph places one without the flag.
  `--toc-depth=N` (1 to 6, default 3) sets how many heading levels it lists.
- `--number-headings[=N]` *(since 5.1)* numbers the headings 1, 1.1, 1.1.1, N levels deep (1 to
  6, default 3), in the text, the table of contents and the bookmarks. A document's title heading
  (its only level-1 heading, first) stays unnumbered, a skipped level shows 0 (1.0.1), and
  `#links` still go by the heading's own text. In a book the numbers run across the files.
- `--dialect=obsidian` *(since 5.1)* reads Obsidian's Markdown: callouts with titles,
  `==highlights==`, `%%comments%%`, `[[wiki links]]` and `![[embedded images]]`, and *(since
  5.2)* prints the notes embedded on a line of their own (`![[Note]]`); see [[Obsidian Notes]].
  `--dialect=github`, the default, reads none of it. With the Obsidian dialect *(since 5.2)*:
  - `--vault=DIR`: the folder embedded and linked notes must lie in and are found in by name
    (default: the input's folder); the note's local images may then lie anywhere in it.
  - `--embeds=link`: embedded notes stay links (`--embeds=content`, the default, prints them).
  - `--hide-tags`: Obsidian's `#tags` are left out.
- `--follow-links[=N]` *(since 5.2, with `--export`)* makes one PDF of the note and the notes it
  links to, N links deep (1 to 6, default 1), at most 1,000 notes; a warning on stderr says how
  many were left out (exit code 0). Not with `--embed-source` or `--stdin` (exit code 2).
- `--backlinks` *(since 5.2)*: in a book (`--book`, `--follow-links`) each file ends with "Linked
  from:" and links to the files that link to it.
- `--black-text` *(since 5.2)* is for black-and-white printers: text, links, code and bars in
  black, fills and diagrams in light greys (the luminance of their colours); images keep their
  colours.
- `--no-diagrams` *(since 5.1)* shows ` ```mermaid ` blocks as their source in a code block; by
  default flowcharts, sequence diagrams and pie charts are drawn.
- `--no-highlight` draws every code block in one colour; by default fenced code in one of 29
  languages is coloured as on GitHub.
- `--theme=FILE` applies a company look: font (`font`, and *since 4.5* `font-bold`,
  `font-italic`, `font-bold-italic`), colours, header, footer, logo and cover; see [[Themes]].
- `--pdfa` writes PDF/A-3b and `--pdfua` tagged PDF/UA-1; see
  [[Archival and Accessible PDFs]].

Batches:

- `--workers=N` sets the native folder/stdin-batch worker limit from 1 to 64 (automatic mode
  uses one per CPU the process may run on, at most 6).
- `--recursive`, `--skip-unchanged` and `--report=FILE` *(since 3.2)*; see
  [[Batch Conversion]].

## Exit codes

| Code | Meaning |
|---:|---|
| `0` | Success |
| `2` | Missing or invalid arguments |
| `3` | Input file or stdin could not be read; with `--book`, a file the book lists is missing or listed twice |
| `11` | No longer returned since 3.1: without a usable system font, the document is drawn in the PDF standard fonts and a warning counts the characters they lack |
| `12` | Native exporter could not write the PDF (or a batch report) |
| `14` | Embedded source exceeds 10 MiB |
| `15` | Embedded source is not valid UTF-8 |
| `16` | Reversible PDF would exceed the 256 MiB recovery limit |
| `17` | The theme's fonts cannot be read or are no TrueType or OpenType fonts; the message lists every font path of the theme *(since 3.2)* |
| `18` | `--pdfa` or `--pdfua` without a TrueType or OpenType font to embed (set `RAYOMD_FONT`) *(since 3.2)* |
| `20` | Until 4.3.1: Pandoc export failed or was unsupported, and the Windows build's `--serve` ended with it after `quit` when a document had failed (since then it ends with the last error's code, as on Linux) |
| `30` | PDF has no reversible RayoMD profile |
| `31` | Reversible profile version is unsupported |
| `32` | PDF/profile is corrupt, invalid UTF-8, or fails validation |
| `33` | PDF or recovered source exceeds a configured limit |
| `34` | Recovery destination already exists |
