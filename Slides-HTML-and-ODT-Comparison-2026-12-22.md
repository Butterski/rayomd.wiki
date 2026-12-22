# Slides, HTML and ODT Comparison 2026-12-22

The outputs new in RayoMD 6.1.0, against the tools whose Markdown they read or whose files they
write: slide decks as PDF, PPTX and PNG images against Marp CLI, Slidev and Pandoc, and HTML and ODT against
Pandoc. Each tool converts as a fresh process, start to exit. The tools draw their own themes and read their
own subsets, so this compares the time to finished files, their memory and what they hold, not identical
slides.

## Setup

- AMD Ryzen 5 PRO 4650GE (6 cores, 12 threads), Linux 7.0, a Debian 12 Docker image built for this run (recipe
  below), `--network none`, files on tmpfs, nothing else running.
- Four pinned cores (`--cpuset-cpus=3,5,9,11`), median of 20 runs, for the headline; one core
  (`--cpuset-cpus=3`), median of 10, beside it. One uncounted warm-up; every output checked to be a PDF, a PPTX
  package, a PNG, an HTML file to its end or an ODT package. Peak RSS is GNU time's `%M` (the largest single
  process of the tree), median of 5.
- Slides: `tools/benchmark.py competitors-slides` (`scripts/compare_markdown_slides_tools.py`) on the repository's
  two sample decks: `docs/slides_marp.md` (10 slides in Marp's Markdown: a title, lists, code, a table, a picture
  beside the text, formulas, alerts, a list that is too long, a Mermaid diagram) and `docs/slides_slidev.md` (16
  slides, every built-in layout of Slidev once). Both show the 1024×1024 mascot PNG with transparency.
- HTML and ODT: `tester-noimg.md` and `tester-local.md` as in
  [[Markdown-to-PDF EPUB and DOCX Comparison 2026-12-21]].
- RayoMD: a static build of what became 6.1.0, `--no-image-cache`, so that the PNG is converted every run, as
  the other tools do.

| Tool | Version | Command |
|---|---|---|
| RayoMD | 6.1.0 | `rayomd --export deck.md deck.pdf --no-image-cache`, `deck.pptx`, `deck.png`; Slidev's deck with `--slides=slidev`; `IN OUT.html`, `IN OUT.odt` |
| Marp CLI | 4.5.1 (marp-core 4.4.0), Chromium 156 | `marp --no-stdin --allow-local-files deck.md -o deck.pdf`, `deck.pptx`; `--images png` |
| Slidev | 53.5.2, playwright-chromium 1.66.1 | `slidev export deck.md --format pdf --output deck.pdf`, `pptx`, `png` |
| Pandoc | 3.15 (the release's static binary) | `pandoc deck.md -o deck.pptx`; `pandoc IN -o OUT.html -f markdown+tex_math_single_backslash-raw_tex -s --embed-resources --mathml`; `pandoc IN -o OUT.odt -f …` |

## Slides

Four cores:

| Deck, output | RayoMD | Marp CLI | × RayoMD | Slidev | × RayoMD | Pandoc | × RayoMD |
|---|---:|---:|---:|---:|---:|---:|---:|
| Marp's, PDF | **6.90 ms** | 1,935 ms | 280× | – | | – | |
| Marp's, PPTX | **4.84 ms** | 2,814 ms | 581× | – | | 91.1 ms | 19× |
| Marp's, PNG | **22.9 ms** | 2,255 ms | 99× | – | | – | |
| Slidev's, PDF | **6.84 ms** | – | | 5,302 ms | 775× | – | |
| Slidev's, PPTX | **3.42 ms** | – | | 7,761 ms | 2,269× | – | |
| Slidev's, PNG | **31.5 ms** | – | | 6,967 ms | 221× | – | |

One core:

| Deck, output | RayoMD | Marp CLI | Slidev | Pandoc |
|---|---:|---:|---:|---:|
| Marp's, PDF | **10.4 ms** | 2,850 ms | – | – |
| Marp's, PPTX | **5.55 ms** | 3,774 ms | – | 91.3 ms |
| Marp's, PNG | **33.0 ms** | 3,077 ms | – | – |
| Slidev's, PDF | **10.3 ms** | – | 8,866 ms | – |
| Slidev's, PPTX | **3.43 ms** | – | 11,947 ms | – |
| Slidev's, PNG | **51.6 ms** | – | 11,149 ms | – |

Most of RayoMD's PDF time is the mascot PNG, which a PDF needs decoded and compressed again. With the image cache,
its default, Marp's deck takes 1.99 ms as a PDF and 3.33 ms as a PPTX from the second export on: a PPTX stores the
file, and the cache keeps the pictures drawn of its formula and diagram. Without the mascot the deck takes 1.17 ms as
a PDF, 2.41 as a PPTX and 15.6 as PNGs.

| Tool | Peak RSS (PDF / PPTX / PNG) | Size of the outputs (PDF / PPTX / PNGs) |
|---|---:|---:|
| RayoMD, Marp's deck | 10.2 / 6.2 / 44.8 MiB | 279 / 321 / 970 KB |
| Marp CLI | 207 / 220 / 209 MiB | 365 / 1,228 / 495 KB |
| Pandoc | – / 76 / – MiB | – / 288 / – KB |
| RayoMD, Slidev's deck | 10.5 / 4.1 / 45.6 MiB | 271 / 294 / 1,714 KB |
| Slidev | 419 / 422 / 417 MiB | 354 / 1,988 / 1,639 KB |

RayoMD's PNGs have 1920×1080 pixels (`--dpi=144`, the default), Marp CLI's 1280×720 and Slidev's 1960×1104.

What the PPTX files hold (runs of text, pictures, tables and equations on the slides):

| Tool | Slides | Text runs | Pictures | Tables | Equations | A slide is |
|---|---:|---:|---:|---:|---:|---|
| RayoMD, Marp's deck | 10 | 153 | 3 | 1 | 5 | text, tables and equations PowerPoint edits, where the PDF has them |
| Marp CLI | 10 | 0 | – | 0 | 0 | a picture as its background, the notes as text |
| Pandoc | 11 | 182 | 1 | 1 | 5 | text in Pandoc's layouts: no theme, no backgrounds, a picture's keywords as its caption |
| RayoMD, Slidev's deck | 16 | 74 | 5 | 1 | 3 | as above |
| Slidev | 22 (one a click) | 0 | – | 0 | 0 | a picture as its background, the notes as text |

RayoMD draws Mermaid diagrams, GitHub's alerts and task lists in Marp's Markdown, which Marp CLI shows as text;
CSS, themes from packages, image filters, animations and Vue components are Marp's and Slidev's alone (RayoMD
leaves them out and keeps the text, see [[Slides]]).

## HTML and ODT

Four cores (one core is within 0.1 ms for RayoMD and 1 ms for Pandoc):

| Document, output | RayoMD | Pandoc 3.15 | × RayoMD | Size, RayoMD / Pandoc |
|---|---:|---:|---:|---:|
| `tester-noimg.md`, HTML | **0.99 ms** | 79.2 ms | 80× | 49 / 21 KB |
| `tester-noimg.md`, ODT | **1.46 ms** | 71.4 ms | 49× | 17 / 26 KB |
| `tester-local.md` (the PNG), HTML | **1.95 ms** | 113.5 ms | 58× | 726 / 1,035 KB |
| `tester-local.md`, ODT | **2.00 ms** | 93.0 ms | 46× | 271 / 772 KB |

Peak RSS: RayoMD 2.1 to 3.0 MiB, Pandoc 129 to 142 MiB. RayoMD's HTML has the formulas as SVG, the same in every
browser and mail program, Pandoc's as MathML; both ODTs have them as formulas LibreOffice edits.

## RayoMD by format

A plain loop of fresh processes of the dynamic build onto an existing file, median of 40, four cores, then one;
PDF, EPUB and DOCX files are 6.0.0's byte for byte:

| Document | PDF | EPUB | DOCX | HTML | ODT | PPTX | PNG |
|---|---:|---:|---:|---:|---:|---:|---:|
| Short note, ASCII (829 B) | 0.75 ms | 1.00 ms | 1.12 ms | 0.77 ms | 1.17 ms | 1.40 ms | 6.59 ms |
| Essay, 10,000 words | 1.06 ms | 1.48 ms | 1.57 ms | 0.97 ms | 1.57 ms | 3.79 ms | 51.8 ms |
| `tester-noimg.md` | 1.19 ms | 1.80 ms | 1.31 ms | 1.06 ms | 1.56 ms | 4.15 ms | 14.1 ms |
| `tester-local.md` (the PNG) | 7.01 ms | 2.37 ms | 1.82 ms | 1.87 ms | 2.05 ms | 4.91 ms | 22.1 ms |
| Marp's sample deck | 6.99 ms | – | – | – | – | 5.01 ms | 23.0 ms |
| `--bench`, `tester-noimg.md` (in a running process) | 0.15 ms | 0.41 ms | 0.27 ms | 0.16 ms | 0.41 ms | 1.14 ms | 5.85 ms |

| One core | PDF | EPUB | DOCX | HTML | ODT | PPTX | PNG |
|---|---:|---:|---:|---:|---:|---:|---:|
| Short note, ASCII | 0.78 ms | 0.99 ms | 1.08 ms | 0.78 ms | 1.19 ms | 1.42 ms | 6.59 ms |
| Essay, 10,000 words | 1.06 ms | 1.47 ms | 1.57 ms | 0.98 ms | 1.58 ms | 4.17 ms | 105.8 ms |
| `tester-noimg.md` | 1.20 ms | 1.92 ms | 1.32 ms | 1.10 ms | 1.55 ms | 4.11 ms | 17.0 ms |
| `tester-local.md` | 10.5 ms | 2.42 ms | 1.82 ms | 1.88 ms | 2.06 ms | 4.91 ms | 33.8 ms |
| Marp's sample deck | 10.5 ms | – | – | – | – | 5.69 ms | 32.9 ms |

The PNGs are 2, 19 and 5 pages of A4 at 144 pixels an inch (1190×1684), the PPTX 4, 31 and 2 slides.

## Reproduce

```dockerfile
FROM node:22
RUN apt-get update -qq && apt-get install -y -qq --no-install-recommends \
      chromium fonts-liberation fonts-dejavu-core time python3
ENV PUPPETEER_SKIP_DOWNLOAD=1 CHROME_PATH=/usr/bin/chromium
RUN npm install -g @marp-team/marp-cli @slidev/cli @slidev/theme-default @slidev/theme-seriph \
      playwright-chromium && npx --yes playwright install chromium
```

with Pandoc's release binary on `PATH`, and in the repository:

```sh
python3 tools/benchmark.py competitors-slides -- --rayomd build/static/rayomd --runs 20 --rss-runs 5 \
  --root benchmark-output/competitors-slides
```

Slidev writes a cache into `node_modules` beside the deck: run it on a copy of `docs/`.
