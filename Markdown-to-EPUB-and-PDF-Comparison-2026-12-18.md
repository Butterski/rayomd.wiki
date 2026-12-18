# Markdown-to-EPUB and PDF Comparison 2026-12-18

RayoMD from `master` after 5.3.0 (commit `367ef6b`, the first with EPUB output) against
Markdown-to-EPUB tools (Pandoc, Calibre's `ebook-convert`, mdBook with mdbook-epub) and against
the Markdown-to-PDF tools of [[Markdown-to-PDF Comparison 2026-10-20]], at their current versions,
in one session. Each tool converts as a fresh process, start to exit. The tools render different
Markdown subsets and look different, so this compares time to a finished file, its memory and its
validity, not identical output.

## Setup

- AMD Ryzen 5 PRO 4650GE (6 cores, 12 threads), Linux 7.0, an Arch Linux Docker image built for
  this run (`rayobench:1`, recipe below), `--network none`, files on tmpfs, nothing else running
  (a monitor of every CPU's load ran beside it; a first attempt, in which every tool took about
  twice as long on one core as here and in October, was thrown away).
- Four pinned cores (`--cpuset-cpus=3,5,9,11`) for the headline, one (`--cpuset-cpus=3`) beside it.
- Median of 20 runs after one uncounted warm-up; every PDF checked to be a complete PDF, every
  EPUB to be an EPUB container (a ZIP whose first entry is the stored `mimetype`). Peak RSS is GNU
  time's `%M` (the largest single process), median of 5.
- EPUB: `tools/benchmark.py competitors-epub` (`scripts/compare_markdown_epub_tools.py`), in the
  `en_US.UTF-8` locale. PDF: `tools/benchmark.py competitors` (`scripts/compare_markdown_pdf_tools.py`)
  for RayoMD, glu, Pandoc + Typst, Pandoc + XeLaTeX and md-to-pdf; Qt 6 and Pandoc + WeasyPrint
  through the same `measure()`, as before.
- RayoMD: the Release build of `367ef6b` (1.4 MiB, dynamic, glibc only), `--no-image-cache`.
- Documents: `tester-noimg.md` (4,750 bytes) and `tester-local.md` (4,880 bytes, with the
  1024×1024 RGBA mascot PNG), `tester.md` without its fallback tests; for EPUB also a book of the 32
  pages of this wiki (285 KB of Markdown, a `SUMMARY.md` and an mdBook `book.toml`).

| Tool | Version | Command |
|---|---|---|
| RayoMD | `367ef6b` | `rayomd --export IN OUT.epub --no-image-cache`; a book `rayomd --book src/SUMMARY.md OUT.epub`; a PDF `rayomd --export IN OUT.pdf native modern normal --no-image-cache` |
| Pandoc | 3.11 (`pandoc-cli` 3.11-120) | `pandoc IN -o OUT.epub -f markdown+tex_math_single_backslash-raw_tex`; a book: its files in `SUMMARY.md`'s order and `--metadata title=book` |
| Calibre | 9.19.0 | `ebook-convert IN OUT.epub --formatting-type=markdown --epub-version=3` (`QT_QPA_PLATFORM=offscreen`) |
| mdBook + mdbook-epub | 0.5.4 and 0.5.4 (release binaries) | `mdbook build BOOK -d OUT` with `[output.epub]` |
| glu | 0.0.63 (release `glu-linux-amd64`) | `glu -q -o OUT IN` |
| Qt 6 | `qt6-base` 6.12.1 | the 110-line `QTextDocument::setMarkdown` + `QPrinter` program of 2026-10-13, IBM Plex Mono 11 pt |
| Pandoc + Typst | Pandoc 3.11, Typst 0.15.1 | `pandoc IN -o OUT --pdf-engine=typst …` |
| Pandoc + WeasyPrint | Pandoc 3.11, WeasyPrint 70.0 | `pandoc IN -o OUT -t html --pdf-engine=weasyprint …` |
| Pandoc + XeLaTeX | Pandoc 3.11, TeX Live 2026 | `pandoc IN -o OUT --pdf-engine=xelatex …` |
| md-to-pdf | 5.2.5, Node.js 26.15.1, Chromium 159 | `scripts/md_to_pdf_runner.cjs` |

## EPUB

Four cores:

| Tool | Without images | × RayoMD | With the PNG | × RayoMD | Book of 32 files | × RayoMD |
|---|---:|---:|---:|---:|---:|---:|
| **RayoMD** | **1.99 ms** | 1× | **2.70 ms** | 1× | **9.13 ms** | 1× |
| mdBook + mdbook-epub | – | | – | | 38.37 ms | 4.2× |
| Calibre | 754.56 ms | 379× | 782.64 ms | 290× | – | |
| Pandoc | 768.32 ms | 386× | 773.48 ms | 286× | 2,338.82 ms | 256× |

One core:

| Tool | Without images | × RayoMD | With the PNG | × RayoMD | Book of 32 files | × RayoMD |
|---|---:|---:|---:|---:|---:|---:|
| **RayoMD** | **2.14 ms** | 1× | **2.88 ms** | 1× | **10.71 ms** | 1× |
| mdBook + mdbook-epub | – | | – | | 43.45 ms | 4.1× |
| Calibre | 838.80 ms | 392× | 875.86 ms | 304× | – | |
| Pandoc | 774.64 ms | 362× | 776.02 ms | 269× | 2,355.60 ms | 220× |

An EPUB keeps the PNG as it is, so it costs RayoMD 0.7 ms (reading and storing 254 KB) where a
PDF costs 6 to 10 ms (the PNG re-encoded). On four cores RayoMD deflates the EPUB's entries in
parallel; Calibre and Pandoc run one process. In a running process (`--bench`) an EPUB of
`tester-noimg.md` takes 0.82 ms on one core.

| Tool | Peak RSS (without images / book) | EPUB size (without images / with the PNG / book) | Installed size beyond the Arch base image |
|---|---:|---:|---:|
| **RayoMD** | **3.9 / 8.5 MiB** | 31,820 / 285,555 / 1,002,403 B | **1.4 MiB** |
| mdBook + mdbook-epub | – / 11.0 MiB | – / – / 957,107 B | 26 MiB |
| Calibre | 132 MiB / – | 30,706 / 765,944 / – B | 1.8 GiB |
| Pandoc | 391 / 451 MiB | 11,689 / 260,602 / 942,022 B | 0.48 GiB |

RayoMD's EPUB of `tester-noimg.md` is the largest of the three because its 19 formulas are SVG
files; Pandoc writes them as MathML inside the text.

### Validity and content

EPUBCheck 5.4.0 on each tool's last output:

| Tool | Without images | With the PNG | Book |
|---|---|---|---|
| **RayoMD** | no messages | no messages | no messages |
| mdBook + mdbook-epub | – | – | 3 errors: `<input>` (task-list checkboxes) is not allowed in EPUB's XHTML |
| Calibre | no messages | no messages | – |
| Pandoc | 2 errors: no `dc:title` (the Markdown has no title in its front matter), `mathml` not declared for the navigation document, whose headings have formulas | the same 2 | no messages (the title given) |

In the C locale (`LANG` unset, as in a container), Pandoc and Calibre write the language `C`,
which EPUBCheck refuses (OPF-092); these runs set `en_US.UTF-8`. RayoMD writes the front matter's
`lang`, else `und`, whatever the locale.

| | RayoMD | Pandoc | Calibre | mdBook + mdbook-epub |
|---|---|---|---|---|
| Formulas | SVG images, the TeX as alt text | MathML (shown where the reading system renders MathML) | TeX source as text | TeX source as text |
| Code | coloured (29 languages) | coloured | one colour | one colour |
| Mermaid | drawn as SVG | source as code | source as code | source as code |
| Chapters | at page breaks; a book's files | at level-1 headings | by its chapter detection | a book's files |

## PDF

Four cores:

| Tool | Without images | × RayoMD | With the PNG | × RayoMD |
|---|---:|---:|---:|---:|
| **RayoMD** | **1.25 ms** | 1× | **7.48 ms** | 1× |
| glu 0.0.63 | 64.34 ms | 51× | 91.31 ms | 12× |
| Qt 6.12.1 | 72.02 ms | 58× | 123.26 ms | 16× |
| Pandoc + Typst | 352.71 ms | 282× | 383.31 ms | 51× |
| Pandoc + WeasyPrint | 1,042.24 ms | 834× | 1,313.33 ms | 176× |
| md-to-pdf | 1,725.51 ms | 1,380× | 1,823.57 ms | 244× |
| Pandoc + XeLaTeX | 2,154.00 ms | 1,723× | 3,390.91 ms | 453× |

One core:

| Tool | Without images | × RayoMD | With the PNG | × RayoMD |
|---|---:|---:|---:|---:|
| **RayoMD** | **1.31 ms** | 1× | **11.01 ms** | 1× |
| Qt 6 | 72.11 ms | 55× | 124.80 ms | 11× |
| glu | 74.31 ms | 57× | 105.91 ms | 9.6× |
| Pandoc + Typst | 361.23 ms | 276× | 392.57 ms | 36× |
| Pandoc + WeasyPrint | 1,059.02 ms | 808× | 1,327.48 ms | 121× |
| Pandoc + XeLaTeX | 2,208.85 ms | 1,686× | 3,502.47 ms | 318× |
| md-to-pdf | 2,214.12 ms | 1,690× | 2,317.48 ms | 210× |

| Tool | Peak RSS, `tester-noimg.md` | Installed size beyond the Arch base image |
|---|---:|---:|
| **RayoMD** | **3.4 MiB** | **1.4 MiB** |
| glu | 37.7 MiB | 27 MiB |
| Qt 6 | 38.0 MiB | 358 MiB (comes with any Qt desktop) |
| md-to-pdf | 208.7 MiB | 1.0 GiB (Node.js, npm, 40 MiB of modules, Chromium) |
| Pandoc + Typst | 241.9 MiB | 0.53 GiB |
| Pandoc + WeasyPrint | 243.0 MiB | 0.79 GiB |
| Pandoc + XeLaTeX | 340.2 MiB | 1.3 GiB |

Against 2026-10-20 (RayoMD 5.2.5, the tools' October versions): RayoMD 1.25 ms against 1.34 on
four cores and 1.31 against 1.39 on one; glu 0.0.63 takes 64 ms where 0.0.46 took 55; the other
tools are within 10 % of their October times. Formulas: RayoMD, Typst and
XeLaTeX typeset them; glu, Qt and md-to-pdf print the TeX source; WeasyPrint prints MathML text and
the TeX annotation. In a running process an export of `tester-noimg.md` takes 0.15 ms
(`--bench`, 1,000 exports, median of 7).

## Reproduce

The container (`docker build -t rayobench:1 .`):

```dockerfile
FROM archlinux:latest
RUN pacman -Syu --noconfirm --needed \
      qt6-base gcc cmake make pkgconf python poppler qpdf time \
      pandoc-cli typst texlive-xetex texlive-latexextra texlive-fontsrecommended texlive-plaingeneric \
      python-weasyprint nodejs npm chromium calibre \
      ttf-dejavu noto-fonts noto-fonts-cjk noto-fonts-emoji fontconfig \
    && pacman -Scc --noconfirm
ENV PUPPETEER_SKIP_DOWNLOAD=1 PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
RUN mkdir -p /opt/node && cd /opt/node && npm init -y >/dev/null && npm install md-to-pdf@5.2.5 >/dev/null
RUN mkdir -p /opt/glu && cd /opt/glu \
    && curl -sSL -o glu.tgz https://github.com/boxesandglue/glu/releases/download/v0.0.63/glu-linux-amd64.tar.gz \
    && tar xzf glu.tgz && rm glu.tgz && find /opt/glu -type f -name glu -exec ln -sf {} /usr/local/bin/glu \;
RUN curl -sSL -o /tmp/mdbook.tgz https://github.com/rust-lang/mdBook/releases/download/v0.5.4/mdbook-v0.5.4-x86_64-unknown-linux-gnu.tar.gz \
    && tar xzf /tmp/mdbook.tgz -C /usr/local/bin && rm /tmp/mdbook.tgz \
    && curl -sSL -o /usr/local/bin/mdbook-epub https://github.com/Michael-F-Bryan/mdbook-epub/releases/download/v0.5.4/mdbook-epub-linux-amd64 \
    && chmod +x /usr/local/bin/mdbook-epub
```

In it, with the repository at `/src` and the documents beside it (the book an mdBook folder whose
`book.toml` has the title `book` and `[output.epub]`; generate `en_US.UTF-8` with `locale-gen` first):

```sh
LANG=en_US.UTF-8 QT_QPA_PLATFORM=offscreen python3 /src/tools/benchmark.py competitors-epub -- \
  --rayomd rayomd --document tester-noimg.md --document tester-local.md --book book \
  --runs 20 --rss-runs 5 --root epub
python3 /src/tools/benchmark.py competitors -- --rayomd rayomd --node-modules /opt/node/node_modules \
  --glu /usr/local/bin/glu --document tester-noimg.md \
  --pandoc-from markdown+tex_math_single_backslash-raw_tex --runs 20 --root pdf
```
