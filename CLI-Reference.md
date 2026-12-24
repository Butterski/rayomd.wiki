# CLI Reference

Only the input path is required for a normal export:

```sh
rayomd --export input.md output.pdf
rayomd --export input.md            # input.pdf beside it (since 6.0)
```

Windows uses `rayomd.exe`; Linux and WSL commonly use `./rayomd`. Options marked
*(since 3.2)* are new in 3.2.0.

## Commands

```text
rayomd --help
rayomd --version
rayomd --doctor
rayomd --export input.md output.pdf native elegant normal
rayomd --export input.md output.epub --toc
rayomd --export input.md output.docx --toc
rayomd --export deck.md deck.pptx
rayomd --export input.md output.html --toc
rayomd --export input.md reversible.pdf native elegant normal --embed-source
rayomd --book docs/SUMMARY.md manual.pdf --toc
rayomd --book docs/ site --format=html
rayomd --inspect-source reversible.pdf
rayomd --recover-source reversible.pdf recovered.md
rayomd --stdin output.pdf native elegant normal
rayomd --batch input-folder output-folder native modern normal --workers=4
rayomd --batch input-folder output-folder --format=epub
rayomd --batch input-folder output-folder --format=docx
rayomd --stdin-batch output-folder native modern normal
rayomd --serve output-folder native modern normal
rayomd --serve --json native modern normal
rayomd --bench input.md bench-output-folder 5000 modern normal
```

| Mode | Use case |
|---|---|
| `--help`, `-h` | Print every command and option by topic on standard output *(since 6.0)*; without arguments the help goes to standard error with exit code `2`, and an argument error ends with a line pointing to `--help` |
| `--version` | Print the compiled project version |
| `--doctor` | Diagnose capabilities, fonts, temporary output, and a smoke export |
| `--inspect-source` | Validate and describe an embedded RayoMD source profile |
| `--recover-source` | Recover byte-exact Markdown from a validated reversible PDF |
| `--export` | Convert one Markdown file; the output may be left out *(since 6.0)* |
| `--book` | One PDF of several Markdown files *(since 3.2)*, or with `--format=html` a folder of linked pages *(since 6.1)*; see [[Books]] |
| `--stdin` | Read Markdown from stdin and create one PDF |
| `--batch` | Convert every `.md` file in a folder (and `.markdown`, in any letter case, since 6.0); see [[Batch Conversion]] |
| `--stdin-batch` | Read Markdown file paths from stdin |
| `--serve` | Keep one process warm and read paths from stdin |
| `--serve --json` | Keep one process warm for a front end: one JSON request a line, each with its own input, output and flags; see [Serve protocol](#serve-protocol---serve---json) |
| `--bench` | Measure native PDF generation time and output size |

Styles are `elegant`, `modern`, and `tech`. Margins are `compact`, `normal`,
`wide`, `margin=0.75in`, `margin=54pt`, or `margin=1.5cm` (cm and mm since 6.0).

The word `native` before the style is still accepted and changes nothing: RayoMD has one
engine. Pandoc mode was removed in 4.4.0; `pandoc` in that place now fails with exit
code `2`.

## Paths, arguments and messages *(since 6.0)*

Where `--export` writes:

- No output, or an option, a style or a margin in its place: the input's name with `.pdf`, beside
  the input (`--export notes.md --toc` writes `notes.pdf`; up to 5.3 it wrote `--toc.pdf`).
- A folder (a name ending in a separator, or a folder that exists): the input's name with `.pdf`
  in it (`--export notes.md pdfs/`).
- `-`: the PDF on standard output, for `--export` and `--stdin` (`cat a.md | rayomd --stdin - | lp`);
  refused with exit code 2 while standard output is a terminal.
- Any other name: as given, `.pdf` added unless it ends in `.pdf` in any letter case.
- PNG images *(since 6.1)*: one page under the name given (`notes.png`); more as `notes-001.png`,
  `notes-002.png`, … (three digits, more from 1,000 pages). Files of a longer earlier export stay.
  `-` takes one page only (exit code 2 for more).
- An output that would be the input itself is refused with exit code 2; so is a folder as
  `--stdin`'s output. A Markdown input whose bytes are a PDF's is refused with exit code 3.

Arguments:

- `--help` and `-h` anywhere print the help, `--version` the version (`-v` only first).
- Options before the command are moved after it: `rayomd --toc --export a.md` is
  `rayomd --export a.md --toc`.
- The options that take a value take it after `=` or as the next argument (`--page-size a5`,
  `--theme corp.theme`); a digit after `--number-headings` or `--follow-links` is their level.
- An argument that is no option is answered with the nearest the help shows ("Did you mean
  --page-numbers?"), the form of an option missing its value, or where an option or a file goes.
- `--bench` refuses an iteration count that is no number from 1.

Messages go to standard error on both command lines (`rayomd.exe` wrote its errors on standard
output up to 5.3); standard output keeps what was asked for (`--serve`'s replies, `--doctor`,
`--inspect-source`, a PDF to `-`). A file that cannot be read or written is named with the reason
(`(No such file or directory)`, `(a folder, not a file)`, `(its folder does not exist)`). Warnings,
the PDF written: characters no font has (naming a `RAYOMD_FONT` or `RAYOMD_FALLBACK_FONT` that
cannot be read), images that could not be shown (with the flags that would admit them), empty
standard input, a batch folder without Markdown files. `--stdin`, `--stdin-batch` and `--serve`
say so when they read a terminal.

Environment: `RAYOMD_FONT` names the font for text the standard PDF fonts cannot show, for
`--pdfa` and `--pdfua`, and for PNG images on a system without a face like Helvetica;
`RAYOMD_FALLBACK_FONT` a font for the characters that one lacks. *(after 6.2.1)* A font without Latin letters, as most
Arabic ones are, shows as `RAYOMD_FONT` the letters it has, and the system's font the rest.

## Flags

Output format *(since 6.0)*:

- `--format=FORMAT` writes a PDF (`pdf`), an EPUB 3 (`epub`), a Word document (`docx`) and, *after
  6.0*, PowerPoint slides (`pptx`), an OpenDocument text (`odt`), an HTML page (`html`) or PNG images
  (`png`). Without it, an output named `.pdf`, `.epub`, `.docx`, `.pptx`, `.odt`, `.html` (also
  `.htm`) or `.png` (any letter case) decides, else the build's first format (PDF); `--format=epub`
  with an output named `.pdf` (and every other mismatch) is refused with exit code 2, and any other
  name gets the format's extension. `--book`, `--batch`, `--stdin`, `--stdin-batch`, `--serve`,
  `--serve --json` and `--bench` take it. A build without a format (`RAYOMD_FORMATS=pdf`, or any
  list of `pdf;epub;docx;pptx;odt;html;png`) refuses it with exit code 2; `--doctor` prints the built
  formats (`formats=pdf,epub,docx,pptx,odt,html,png`).
- EPUB: the reading system lays the text out; `--page-size`, margins, styles, `--page-numbers` and
  a theme's header, footer and logo do not apply (its colours, fonts and cover do).
- DOCX: Word lays the text out in named styles (Heading 1 to 6, Quote, the code and table styles);
  `--page-size`, margins, the style's text size, `--page-numbers` and a theme's font, colours,
  header, footer, logo and cover set the document. Footnotes are Word's endnotes
  (`--footnotes=page`: footnotes), the table of contents Word's TOC field already filled with linked
  entries (Word offers to update it and adds the page numbers), formulas Word's own equations
  (Office Math), diagrams and SVG images SVG pictures with a PNG RayoMD draws for older readers. A
  theme font file that is no TrueType or OpenType font leaves Arial (the PDF refuses it, exit code
  17). Format details: [`native_docx.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_docx.md).
- PPTX *(since 6.1)*: always slides, a deck in Marp's or Slidev's Markdown or any document divided at
  its headings; see [[Slides]]. The deck decides the size; page options do not apply, a theme's font,
  colours and, *since 6.2*, header, footer and logo do. Not with `--book` or `--follow-links` (exit code 2). Format details:
  [`native_pptx.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_pptx.md).
- ODT *(since 6.1)*: LibreOffice lays the text out in named styles; the options of a DOCX apply in the
  same way. The table of contents links to the headings and shows their pages, formulas are
  LibreOffice Math objects (MathML with their StarMath source). Format details:
  [`native_odt.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_odt.md).
- HTML *(since 6.1)*: one page complete in itself (style, images as `data:` URIs, diagrams and formulas
  as SVG; no script, nothing loaded). `--page-size`, margins, styles, `--page-numbers` and a theme's
  header and footer do not apply; its colours, cover and fonts (`--embed-fonts`) do. Links to files
  outside the document stay as written. `--book PATHS... FOLDER --format=html`, no path named as a
  format's file, writes a folder: `index.html`, a page a file, `style.css`, `img/`; files already there
  stay. Format details:
  [`native_html.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_html.md).
- PNG *(since 6.1)*: the pages a PDF of the same options has, or a deck's slides, an image each.
  `--dpi=N` (36 to 600, default 144) sets the pixels an inch takes. Text in the PDF standard fonts is
  drawn in the system's Liberation Sans, Arial, DejaVu Sans or the next it has. Format details:
  [`native_png.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_png.md).
- PDF only: `--compress`, `--fast-images`, `--pdfa`, `--pdfua`, `--embed-source`.
- `--embed-fonts` embeds a theme's font files whole into an EPUB or an HTML page, and a theme's
  TrueType faces into a DOCX as Word embeds fonts (obfuscated `.odttf` parts; OpenType fonts with
  PostScript outlines are not embedded) and into an ODT as they are, 32 MiB at most; font licences
  often forbid it. Without it the reader's own fonts are used.

Slides *(since 6.1; PDF, PPTX, PNG)*; see [[Slides]]:

- A file with `marp: true` in its front matter is a deck: a page, a slide or an image a slide.
- `--slides` reads a file without it as slides too, in the syntax its front matter and separators
  show; `--slides=marp` and `--slides=slidev` name the syntax. Not with EPUB, DOCX, ODT or HTML
  output, `--book`, `--follow-links` or `--pdfua` (exit code 2).
- `--no-slides` prints a deck as the pages of an ordinary document (a PPTX is slides all the same).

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
  about 2 ms instead of 9 to 14. *Since 6.0*, a DOCX's PNGs of its diagrams and SVG images
  (32,768 pixels or more; *since 6.1* a PPTX's and an ODT's) are kept there too, named by the SHA-256 of what draws them (the
  fonts' files, the scale, the SVG): a document of 16 diagrams exports again in 5.8 ms instead of
  60. The output is the same either way. The directory holds at most about 256 MB, the least
  recently used entries removed first; deleting it is always safe. `--bench` never uses it.
- A process that converts several documents (`--serve`, `--batch`, `--stdin-batch`, the Windows
  app) also keeps decoded images in memory for the next document. *(Since 4.2.2)* an image file
  that changed on disk (another size, time or file) is read again.

Pages:

- `--page-numbers` writes "N" at the foot of every page (since 3.1; "N / M" up to 5.3). A
  `--theme` with `footer-center = {page} / {pages}` gives "N / M".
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
  default the fifteen types of [[Diagrams]] are drawn (flowcharts, sequence diagrams and pie
  charts before 6.0).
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

## Serve protocol (`--serve --json`)

*(Since 5.3.)* Protocol 1, for front ends that drive one warm process request by request (editor
plugins, agent tools, scripts). A running process exports each further document in about 0.16 ms
(tester.md, 2026-10-20), against 1.3 ms for a fresh one.

```sh
rayomd --serve --json [style] [margin] [export flags]
```

- The first line on standard output is `{"rayomd":"<VERSION>","protocol":1}`. Standard output then
  carries answers only; warnings (characters without a glyph) go to standard error.
- Standard input: one request a line, a JSON object in UTF-8 (a `\r` before the line break is
  ignored). An empty line gets no answer; a line `quit` or `exit`, or the end of the input, ends the
  session with exit code 0 (12 when standard output could not be written).
- A request has these fields and no other:

  | Field | Value |
  |---|---|
  | `id` | Optional string or integer, sent back as it came |
  | `input` | Path of a Markdown file |
  | `markdown` | The Markdown text instead of `input` (exactly one of the two) |
  | `source_path` | With `markdown`: the file the text stands for; relative images resolve from it, as for `--export` of that file |
  | `output` | Path of the output; the format's extension (`.pdf`, or as `--format` in `args` says) is appended when it does not end in it |
  | `args` | Optional array of strings: the export flags of the command line, style and margin included |

  ```json
  {"id":"7","input":"notes/a.md","output":"out/a.pdf","args":["--toc","--page-size=a5"]}
  {"id":"8","markdown":"# Title\n…","source_path":"notes/b.md","output":"out/b.pdf"}
  ```
- Each request starts from the options of the serve command line, then reads its `args` with the
  same parser as the command line, so every export flag works in both. The batch flags
  (`--report`, `--workers`, `--recursive`, `--skip-unchanged`) and `--follow-links` are refused, in a
  request and on the serve command line (exit code 2). Books stay a one-shot `rayomd --book`.
- One answer a request, in order: the `--report` record with the request's `id` first.

  ```json
  {"id":"7","input":"notes/a.md","output":"out/a.pdf","status":"ok","code":0,"pages":3,"bytes":41234,"ms":0.412,"missing_characters":0,"failed_images":0}
  ```

  `input` is the `input` path, or `source_path` (maybe empty) for `markdown`; `output` the path
  written. A failed request has `"status":"error"`, the exit `code` the command line would give
  (2 for a malformed request or a bad flag, 3 for an unreadable input, 10 and up for an export
  error, 12 for an unwritable output) and `error`; the session goes on. The id is sent back when
  it was read before the error.
- A request line holds at most 32 MiB (33,554,432 bytes); a longer one is answered with an error,
  without an id, and skipped without being held whole. Send larger documents by `input`.
- The reader takes exactly this shape (one object of strings, integers and one array of strings;
  `\u` escapes with surrogate pairs; valid UTF-8) and refuses anything else, including unknown
  fields, duplicate fields, `null` and NUL characters in paths and flags.
- The client that started the process is trusted with its flags (`--allow-url-images`,
  `--allow-unsafe-local-images`, `--theme`): a front end that serves untrusted callers enforces
  its own policy.
- The PDFs are byte for byte those of `rayomd --export` with the same flags. `--serve` without
  `--json` keeps its replies.

## Exit codes

| Code | Meaning |
|---:|---|
| `0` | Success |
| `1` | `--doctor`: a check failed (`status=failed`) |
| `2` | Missing or invalid arguments; *(since 6.0)* an output that would replace the input, or `-` while standard output is a terminal |
| `3` | Input file or stdin could not be read; *(since 6.0)* a Markdown input that is a PDF; with `--book`, a file the book lists is missing or listed twice |
| `11` | *After 6.0*: PNG output without any font to draw text with (set `RAYOMD_FONT`). For PDFs no longer returned since 3.1: without a usable system font, the document is drawn in the PDF standard fonts and a warning counts the characters they lack |
| `12` | Native exporter could not write the PDF (or a batch report); *(since 6.0)* a batch's second input of one PDF (`a.md`, `a.markdown`) |
| `14` | Embedded source exceeds 10 MiB |
| `15` | Embedded source is not valid UTF-8 |
| `16` | Reversible PDF would exceed the 256 MiB recovery limit |
| `17` | The theme's fonts cannot be read, are no TrueType or OpenType fonts or have no Latin letters; the message lists every font path of the theme *(since 3.2)* |
| `18` | `--pdfa` or `--pdfua` without a TrueType or OpenType font to embed (set `RAYOMD_FONT`) *(since 3.2)* |
| `20` | *Since 6.0*: an EPUB or a DOCX (*since 6.1*: a PPTX, an ODT or HTML output; a PNG page's pixels) would pass 1 GiB or the memory there is. Until 4.3.1: Pandoc export failed or was unsupported, and the Windows build's `--serve` ended with it after `quit` when a document had failed (*since 6.0* it ends with the last failed document's code, as on Linux; until then with 10 and the last build error) |
| `30` | PDF has no reversible RayoMD profile |
| `31` | Reversible profile version is unsupported |
| `32` | PDF/profile is corrupt, invalid UTF-8, or fails validation |
| `33` | PDF or recovered source exceeds a configured limit |
| `34` | Recovery destination already exists |
