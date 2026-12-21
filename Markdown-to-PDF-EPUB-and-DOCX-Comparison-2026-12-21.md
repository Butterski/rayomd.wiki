# Markdown to PDF, EPUB and DOCX Comparison 2026-12-21

RayoMD 6.0.0 "More Formats", the release, against Markdown-to-PDF, Markdown-to-EPUB and
Markdown-to-DOCX tools at their current versions, in one session. Each tool converts as a fresh
process, start to exit. The tools read different Markdown subsets and their output looks different,
so this compares the time to a finished file, its memory and its validity, not identical output.
The README's performance section comes from this page.

## Setup

- AMD Ryzen 5 PRO 4650GE (6 cores, 12 threads), Linux 7.0, an Arch Linux Docker image built for
  this run (`rayobench:3`, recipe below), `--network none`, files on tmpfs. A monitor of the load
  ran beside it: besides the tools it saw a database container's health check (a second of
  `mongosh` now and then) and one other short process, on cores other than the pinned ones or
  between runs; the records keep each median's range.
- Four pinned cores (`--cpuset-cpus=3,5,9,11`) for the headline, one (`--cpuset-cpus=3`) beside it.
- Median of 20 runs after one uncounted warm-up, every output checked to be a complete PDF, an
  EPUB container (a ZIP whose first entry is the stored `mimetype`) or a DOCX package. Peak RSS is
  GNU time's `%M` (the largest single process of the tree), median of 5.
- PDF: `tools/benchmark.py competitors` (`scripts/compare_markdown_pdf_tools.py`) for RayoMD, glu,
  Pandoc + Typst, Pandoc + XeLaTeX and md-to-pdf; Qt 6 and Pandoc + WeasyPrint through the same
  `measure()`. EPUB: `tools/benchmark.py competitors-epub`; DOCX: `tools/benchmark.py
  competitors-docx`, which measures Calibre since this run. Both in the `en_US.UTF-8` locale.
- RayoMD: the release asset `rayomd-6.0.0-linux-x64.tar.gz` (1.66 MiB, dynamic, glibc only),
  `--no-image-cache`.
- Documents: `tester-noimg.md` (4,750 bytes) and `tester-local.md` (4,880 bytes, with the
  1024×1024 RGBA mascot PNG), `tester.md` without its fallback tests (the remote and missing images
  and a formula with an unknown TeX command; the first also without the PNG); for EPUB and DOCX
  also a book: the 42 pages of this wiki on 2026-12-21 (643,712 bytes, with its one image), as an
  mdBook (`book.toml` titled `book` with `[output.epub]`, a `SUMMARY.md` in name order) for EPUB and
  as a folder for DOCX.

| Tool | Version | Command |
|---|---|---|
| RayoMD | 6.0.0 | `rayomd --export IN OUT.pdf native modern normal --no-image-cache`; `OUT.epub`, `OUT.docx`; a book `rayomd --book src/SUMMARY.md OUT.epub`, `rayomd --book FOLDER OUT.docx` |
| glu | 0.0.65 (release `glu-linux-amd64`) | `glu -q -o OUT IN` |
| Qt 6 | `qt6-base` 6.12.1 | the 110-line `QTextDocument::setMarkdown` + `QPrinter` program of 2026-10-13, IBM Plex Mono 11 pt |
| Pandoc | 3.15 (the release's static `pandoc-3.15-linux-amd64`) | `pandoc IN -o OUT -f markdown+tex_math_single_backslash-raw_tex`; a PDF with `--pdf-engine=typst`, `xelatex` or (`-t html`) `weasyprint` and `--no-highlight`; a book its files in order with `--metadata title=book` |
| Typst | 0.15.1 | through Pandoc |
| WeasyPrint | 70.0 | through Pandoc |
| XeLaTeX | TeX Live 2026 | through Pandoc |
| md-to-pdf | 5.2.5, Node.js 26.15.1, Chromium 159 | `scripts/md_to_pdf_runner.cjs` |
| Calibre | 9.19.0 | `ebook-convert IN OUT.epub --formatting-type=markdown --epub-version=3`; `ebook-convert IN OUT.docx --formatting-type=markdown` (`QT_QPA_PLATFORM=offscreen`) |
| mdBook + mdbook-epub | 0.5.4 and 0.5.4 (release binaries) | `mdbook build BOOK -d OUT` with `[output.epub]` |

## PDF

Four cores:

| Tool | Without images | × RayoMD | With the PNG | × RayoMD |
|---|---:|---:|---:|---:|
| **RayoMD 6.0.0** | **1.38 ms** | 1× | **7.69 ms** | 1× |
| glu 0.0.65 | 66.65 ms | 48× | 93.09 ms | 12× |
| Qt 6.12.1 | 72.13 ms | 52× | 123.70 ms | 16× |
| Pandoc + Typst | 237.56 ms | 172× | 271.54 ms | 35× |
| Pandoc + WeasyPrint | 926.65 ms | 671× | 1,202.48 ms | 156× |
| md-to-pdf | 1,742.95 ms | 1,263× | 1,832.28 ms | 238× |
| Pandoc + XeLaTeX | 2,022.06 ms | 1,465× | 3,288.46 ms | 428× |

One core:

| Tool | Without images | × RayoMD | With the PNG | × RayoMD |
|---|---:|---:|---:|---:|
| **RayoMD 6.0.0** | **1.44 ms** | 1× | **10.95 ms** | 1× |
| glu | 71.37 ms | 50× | 107.20 ms | 9.8× |
| Qt 6 | 72.95 ms | 51× | 124.54 ms | 11× |
| Pandoc + Typst | 237.90 ms | 165× | 276.56 ms | 25× |
| Pandoc + WeasyPrint | 947.12 ms | 658× | 1,219.94 ms | 111× |
| Pandoc + XeLaTeX | 2,082.63 ms | 1,446× | 3,379.68 ms | 309× |
| md-to-pdf | 2,236.62 ms | 1,553× | 2,338.14 ms | 214× |

| Tool | Peak RSS, `tester-noimg.md` | Installed size beyond the Arch base image |
|---|---:|---:|
| **RayoMD** | **3.6 MiB** | **1.7 MiB** |
| glu | 38.3 MiB | 27 MiB |
| Qt 6 | 37.6 MiB | 358 MiB (comes with any Qt desktop) |
| Pandoc + Typst | 126.2 MiB | 213 MiB (Pandoc 168, Typst 45) |
| Pandoc + WeasyPrint | 126.4 MiB | 488 MiB |
| md-to-pdf | 196.2 MiB | 1,075 MiB (Node.js, npm, 40 MiB of modules, Chromium) |
| Pandoc + XeLaTeX | 339.6 MiB | 990 MiB |

Formulas: RayoMD, Typst and XeLaTeX typeset them; glu, Qt and md-to-pdf print the TeX source;
WeasyPrint prints MathML text and the TeX annotation. In a running process an export of
`tester-noimg.md` takes RayoMD 0.15 ms (`--bench`, 1,000 exports, median of 7).

## EPUB

Four cores:

| Tool | Without images | × RayoMD | With the PNG | × RayoMD | Book of 42 files | × RayoMD |
|---|---:|---:|---:|---:|---:|---:|
| **RayoMD 6.0.0** | **2.05 ms** | 1× | **2.60 ms** | 1× | **13.98 ms** | 1× |
| mdBook + mdbook-epub | – | | – | | 55.73 ms | 4.0× |
| Pandoc 3.15 | 57.03 ms | 28× | 64.67 ms | 25× | 1,644.32 ms | 118× |
| Calibre 9.19.0 | 753.92 ms | 368× | 795.34 ms | 306× | – | |

One core:

| Tool | Without images | × RayoMD | With the PNG | × RayoMD | Book of 42 files | × RayoMD |
|---|---:|---:|---:|---:|---:|---:|
| **RayoMD 6.0.0** | **2.18 ms** | 1× | **2.72 ms** | 1× | **18.26 ms** | 1× |
| mdBook + mdbook-epub | – | | – | | 65.34 ms | 3.6× |
| Pandoc | 56.45 ms | 26× | 64.21 ms | 24× | 1,638.52 ms | 90× |
| Calibre | 840.89 ms | 386× | 880.95 ms | 324× | – | |

An EPUB keeps the PNG as it is (0.6 ms for RayoMD to read and store 254 KB), where a PDF converts
it. On four cores RayoMD deflates the EPUB's entries in parallel; the others run one process. In a
running process (`--bench`) an EPUB of `tester-noimg.md` takes 0.40 ms on four cores, 0.77 ms on
one.

| Tool | Peak RSS (without images / book) | EPUB size (without images / with the PNG / book) | Installed size beyond the Arch base image |
|---|---:|---:|---:|
| **RayoMD** | **3.8 / 10.5 MiB** | 31,820 / 285,555 / 1,146,844 B | **1.7 MiB** |
| mdBook + mdbook-epub | – / 12.1 MiB | – / – / 1,091,458 B | 26 MiB |
| Pandoc | 128.0 / 210.2 MiB | 11,677 / 260,594 / 1,090,298 B | 168 MiB |
| Calibre | 129.7 MiB / – | 18,446 / 764,867 / – B | 1,802 MiB |

RayoMD's EPUB of `tester-noimg.md` is the largest because its 19 formulas are SVG files; Pandoc
writes them as MathML inside the text.

EPUBCheck 5.4.0 on each tool's last output:

| Tool | Without images | With the PNG | Book |
|---|---|---|---|
| **RayoMD** | no messages | no messages | no messages |
| mdBook + mdbook-epub | – | – | 4 errors: `<input>` (task-list checkboxes, 3) is not allowed in EPUB's XHTML, a fragment identifier not defined |
| Pandoc | 2 errors: no `dc:title` (the Markdown has no title in its front matter), `mathml` not declared for the navigation document, whose headings have formulas | the same 2 | no messages (the title given) |
| Calibre | no messages | no messages | – |

In the C locale (`LANG` unset, as in a container) Calibre writes the language `C`, which EPUBCheck
refuses (OPF-092); Pandoc 3.15 writes `en-US` (3.11 wrote `C` too). These runs set `en_US.UTF-8`.
RayoMD writes the front matter's `lang`, else `und`, whatever the locale.

| | RayoMD | Pandoc | Calibre | mdBook + mdbook-epub |
|---|---|---|---|---|
| Formulas | SVG images, the TeX as alt text | MathML (shown where the reading system renders MathML) | TeX source as text | TeX source as text |
| Code | coloured (29 languages) | coloured | one colour | one colour |
| Mermaid | drawn as SVG | source as code | source as code | source as code |
| Chapters | at page breaks; a book's files | at level-1 headings | by its chapter detection | a book's files |

## DOCX

Four cores:

| Tool | Without images | × RayoMD | With the PNG | × RayoMD | Book of 42 files | × RayoMD |
|---|---:|---:|---:|---:|---:|---:|
| **RayoMD 6.0.0** | **1.45 ms** | 1× | **2.02 ms** | 1× | **13.91 ms** | 1× |
| Pandoc 3.15 | 64.08 ms | 44× | 71.74 ms | 36× | 1,118.92 ms | 80× |
| Calibre 9.19.0 | 688.00 ms | 474× | 710.32 ms | 352× | – | |

One core:

| Tool | Without images | × RayoMD | With the PNG | × RayoMD | Book of 42 files | × RayoMD |
|---|---:|---:|---:|---:|---:|---:|
| **RayoMD 6.0.0** | **1.55 ms** | 1× | **2.11 ms** | 1× | **22.48 ms** | 1× |
| Pandoc | 63.31 ms | 41× | 71.57 ms | 34× | 1,120.49 ms | 50× |
| Calibre | 764.04 ms | 493× | 790.93 ms | 375× | – | |

| Tool | Peak RSS (without images / book) | DOCX size (without images / with the PNG / book) | Installed size beyond the Arch base image |
|---|---:|---:|---:|
| **RayoMD** | **3.3 / 11.7 MiB** | 9,826 / 263,895 / 1,187,184 B | **1.7 MiB** |
| Pandoc | 128.7 / 220.1 MiB | 15,341 / 264,582 / 1,115,983 B | 168 MiB |
| Calibre | 99.1 MiB / – | 7,852 / 754,735 / – B | 1,802 MiB |

The Open XML SDK's validator (DocumentFormat.OpenXml 3.5.1, `FileFormatVersions.Microsoft365`, the
repository's `tests/docx_validator`) finds no error in RayoMD's and Pandoc's files and 73 schema
errors in each of Calibre's (elements out of order and empty attribute values in `styles.xml`).
RayoMD and Pandoc write the formulas as Office Math, Calibre as TeX source; RayoMD and Pandoc colour
code. In a running process (`--bench`) a DOCX of `tester-noimg.md` takes 0.25 ms on four cores,
0.27 ms on one.

## RayoMD by format

RayoMD 6.0.0 alone, each document as a PDF, an EPUB and a DOCX: a plain loop of fresh processes
onto an existing file, median of 40 (the comparison's `measure()` gave 0.01 to 0.08 ms more for
the same files). Four cores, then one:

| Document | PDF | EPUB | DOCX | PDF, one core | EPUB, one core | DOCX, one core |
|---|---:|---:|---:|---:|---:|---:|
| Short note, ASCII (829 B) | 0.76 ms | 0.90 ms | 1.10 ms | 0.88 ms | 0.94 ms | 1.12 ms |
| Short note, Polish | 0.86 ms | 0.84 ms | 0.98 ms | 0.91 ms | 0.88 ms | 1.03 ms |
| Essay, 10,000 words | 1.18 ms | 1.60 ms | 1.70 ms | 1.22 ms | 1.63 ms | 1.73 ms |
| `tester-noimg.md` | 1.30 ms | 2.04 ms | 1.40 ms | 1.35 ms | 2.08 ms | 1.46 ms |
| `tester-local.md` (the PNG) | 7.47 ms | 2.58 ms | 1.95 ms | 11.74 ms | 2.63 ms | 2.02 ms |
| README of 4.3.1 (two images, four diagrams) | 10.54 ms | 2.69 ms | 12.41 ms | 15.19 ms | 2.76 ms | 17.43 ms |
| `--bench`, `tester-noimg.md` (in a running process) | 0.15 ms | 0.40 ms | 0.25 ms | 0.15 ms | 0.77 ms | 0.27 ms |

A PDF converts a PNG with transparency (on up to four cores); an EPUB stores it; a DOCX stores it
and writes a PNG of each diagram beside its SVG, which is most of the README's DOCX time.

The static edition (`rayomd-6.0.0-linux-x64-static`, 2.6 MiB) starts 0.19 to 0.30 ms sooner than
the dynamic one on one core, median of 60: a short note takes 0.60 ms as a PDF, 0.72 ms as an EPUB
and 0.90 ms as a DOCX, `tester-noimg.md` 1.14, 1.94 and 1.23 ms.

## RayoMD release by release

The README's table: one-shot PDF export onto an existing PDF, one pinned core, median of 40, the
six releases in this session (release assets, dynamic Linux builds; `--no-image-cache` from 4.4.0).

| Document | 3.2.0 | 4.0.0 | 4.4.0 | 4.6.0 | 5.2.5 | 6.0.0 |
|---|---:|---:|---:|---:|---:|---:|
| Short note, ASCII | 1.83 ms | 0.98 ms | 0.76 ms | 0.79 ms | 0.78 ms | 0.79 ms |
| Short note, Polish | 2.88 ms | 1.39 ms | 0.88 ms | 0.90 ms | 0.88 ms | 0.91 ms |
| Essay, 10,000 words | 2.52 ms | 1.66 ms | 1.31 ms | 1.34 ms | 1.19 ms | 1.21 ms |
| `tester.md`, no images | 3.34 ms | 1.77 ms | 1.27 ms | 1.37 ms | 1.33 ms | 1.34 ms |
| README of 4.3.1 (Unicode text), without its images | 4.02 ms, 270 KB | 2.43 ms, 270 KB | 1.75 ms, 221 KB | 1.87 ms, 216 KB | 1.92 ms, 218 KB | 2.16 ms, 221 KB |
| One 1024×1024 RGBA PNG | 92.83 ms | 30.45 ms | 10.69 ms | 10.82 ms | 10.60 ms | 10.41 ms |

6.0.0 is within 4 % of 5.2.5 on every row but the README's, whose three `xychart-beta` blocks it
draws as charts (new in 6.0) where 5.2.5 showed them as code. With its two images, re-encoded every
run, the README takes 6.0.0 15.09 ms, 3.15 ms with the image cache; the PNG from the cache 1.72 ms.
Peak RSS for 6.0.0: 2.9 to 3.5 MiB on the text documents, 8.8 MiB with the PNG and 10.0 MiB for
the README with its images.

## Against 2026-12-18

- Pandoc 3.15, the project's static release binary, starts far sooner than Arch's `pandoc-cli` 3.11
  of 2026-12-18 and the `pandoc/core:3.14.0` image: an EPUB of `tester-noimg.md` 57 ms here
  against 768 ms, a DOCX 64 ms against 657 ms, a PDF through Typst 238 ms against 353 ms, through
  WeasyPrint 927 against 1,042 and through XeLaTeX 2,022 against 2,154; its peak RSS is a third to
  a half of what it was. Its output still colours code.
- RayoMD 6.0.0 took 1.38 ms for the PDF on four cores, where `master` at `367ef6b` took 1.25 ms
  on 2026-12-18 and 5.2.5 1.34 ms on 2026-10-20, each in its own session; in this session 6.0.0 is
  within 1 % of 5.2.5 on `tester.md`. The EPUB took 2.05 ms against 1.99, the DOCX 1.45 ms against
  1.35 (then the static build, in Pandoc's container).
- glu 0.0.65 takes 67 ms where 0.0.63 took 64; Qt and md-to-pdf are within 1 % of 2026-12-18.
- The book is new: the 42 pages of the wiki with its image, the same files for EPUB and DOCX (on
  2026-12-18, 32 pages for EPUB and 43 for DOCX).

## Reproduce

The container (`docker build -t rayobench:2 .`, then `rayobench:3` adds Pandoc 3.15):

```dockerfile
FROM archlinux:latest
RUN pacman -Syu --noconfirm --needed \
      qt6-base gcc cmake make pkgconf python poppler qpdf time unzip jre-openjdk-headless \
      pandoc-cli typst texlive-xetex texlive-latexextra texlive-fontsrecommended texlive-plaingeneric \
      python-weasyprint nodejs npm chromium calibre \
      ttf-dejavu noto-fonts noto-fonts-cjk noto-fonts-emoji fontconfig \
    && pacman -Scc --noconfirm
RUN sed -i 's/^#en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen && locale-gen
ENV PUPPETEER_SKIP_DOWNLOAD=1 PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
RUN mkdir -p /opt/node && cd /opt/node && npm init -y >/dev/null && npm install md-to-pdf@5.2.5 >/dev/null
RUN mkdir -p /opt/glu && cd /opt/glu \
    && curl -sSL -o glu.tgz https://github.com/boxesandglue/glu/releases/download/v0.0.65/glu-linux-amd64.tar.gz \
    && tar xzf glu.tgz && rm glu.tgz && find /opt/glu -type f -name glu -exec ln -sf {} /usr/local/bin/glu \;
RUN curl -sSL -o /tmp/mdbook.tgz https://github.com/rust-lang/mdBook/releases/download/v0.5.4/mdbook-v0.5.4-x86_64-unknown-linux-gnu.tar.gz \
    && tar xzf /tmp/mdbook.tgz -C /usr/local/bin && rm /tmp/mdbook.tgz \
    && curl -sSL -o /usr/local/bin/mdbook-epub https://github.com/Michael-F-Bryan/mdbook-epub/releases/download/v0.5.4/mdbook-epub-linux-amd64 \
    && chmod +x /usr/local/bin/mdbook-epub
RUN curl -sSL -o /tmp/epubcheck.zip https://github.com/w3c/epubcheck/releases/download/v5.4.0/epubcheck-5.4.0.zip \
    && unzip -q /tmp/epubcheck.zip -d /opt && rm /tmp/epubcheck.zip
```

```dockerfile
FROM rayobench:2
RUN curl -sSL -o /tmp/pandoc.tgz https://github.com/jgm/pandoc/releases/download/3.15/pandoc-3.15-linux-amd64.tar.gz \
    && tar xzf /tmp/pandoc.tgz -C /opt && rm /tmp/pandoc.tgz && ln -sf /opt/pandoc-3.15/bin/pandoc /usr/local/bin/pandoc
```

In it, with the repository at `/src`, the documents in `/tmp/corpus`, the mdBook in `/tmp/book`
and the same pages as a folder in `/tmp/wiki`, on `--cpuset-cpus=3,5,9,11` and then `3`:

```sh
export LANG=en_US.UTF-8 QT_QPA_PLATFORM=offscreen
R=rayomd-6.0.0-linux-x64/rayomd
FROM=markdown+tex_math_single_backslash-raw_tex
python3 /src/tools/benchmark.py competitors -- --rayomd $R --node-modules /opt/node/node_modules \
  --glu /usr/local/bin/glu --document /tmp/corpus/tester-noimg.md --pandoc-from $FROM --runs 20 --root pdf
python3 /src/tools/benchmark.py competitors-epub -- --rayomd $R --document /tmp/corpus/tester-noimg.md \
  --document /tmp/corpus/tester-local.md --book /tmp/book --runs 20 --rss-runs 5 --root epub
python3 /src/tools/benchmark.py competitors-docx -- --rayomd $R --document /tmp/corpus/tester-noimg.md \
  --document /tmp/corpus/tester-local.md --book-folder /tmp/wiki --runs 20 --rss-runs 5 --root docx
```

The PDF run takes one document at a time (also `tester-local.md`). See also
[[Markdown-to-EPUB and PDF Comparison 2026-12-18]], [[Markdown-to-DOCX Comparison 2026-12-18]] and
[[Markdown-to-PDF Comparison 2026-10-13]] for the PDF tools' page renders.
