# Markdown-to-DOCX Comparison 2026-12-18

RayoMD from `master` after 5.3.0 (branch `epub` at `44abc7e`: DOCX with Office Math, themes and
SVG pictures) against Pandoc 3.14, each converting as a fresh process, start to exit. The two read
different Markdown subsets and write different styles, so this compares the time to a finished
file, its size, its memory and its validity, not identical output.

## Setup

- AMD Ryzen 5 PRO 4650GE (6 cores, 12 threads), Linux 7.0. Both tools in one container,
  `pandoc/core:3.14.0` (Alpine) with Python and GNU time added, `--cpuset-cpus=3,5,9,11`,
  `--network none`, the documents on the host's ext4 (`/tmp`).
- `tools/benchmark.py competitors-docx` (`scripts/compare_markdown_docx_tools.py`): the median of
  21 runs after one uncounted warm-up, every output checked to be a DOCX package; peak RSS is GNU
  time's `%M`, median of 5.
- RayoMD: the static Linux build (2.5 MiB), `rayomd --export IN OUT.docx --no-image-cache`; the
  book `rayomd --book FOLDER OUT.docx --no-image-cache`.
- Pandoc: `pandoc IN -o OUT.docx -f markdown+tex_math_single_backslash-raw_tex` (so `\(...\)` and
  `\[...\]` are formulas, as RayoMD reads them), its other defaults, syntax highlighting on; the
  book its files in name order with `--metadata title=book`.
- Documents: `tester-noimg.md`, `tester.md` without its image lines (4,846 bytes: headings, lists,
  tables, code in four languages, quotes, links and 21 formulas); the 43 pages of this wiki as one
  document (628,387 bytes).

## Results

| Document | Tool | Time (min to max) | × RayoMD | DOCX | Parts | Peak memory |
|---|---|---:|---:|---:|---:|---:|
| `tester-noimg.md` | **RayoMD** | **1.35 ms** (1.32 to 1.50) | 1× | 9,892 B | 9 | 2.6 MiB |
| | Pandoc 3.14 | 657.12 ms (649.54 to 688.80) | 487× | 15,391 B | 16 | 261.3 MiB |
| wiki, 43 pages | **RayoMD** | **21.34 ms** (21.10 to 22.09) | 1× | 330,706 B | 9 | 11.3 MiB |
| | Pandoc 3.14 | 3,037.32 ms (3,014.35 to 3,121.67) | 142× | 346,434 B | 16 | 348.5 MiB |

All four files pass the Open XML SDK's validator (DocumentFormat.OpenXml 3.5.1,
`FileFormatVersions.Microsoft365`) without an error.

- Most of Pandoc's time on a short document is its syntax highlighting: with
  `--syntax-highlighting=none` the same conversion took 74 ms (measured 2026-12-18 for the plan of
  the DOCX writer).
- RayoMD writes only the parts a document uses (no theme, web settings or font table without
  `--embed-fonts`) and a style per role rather than a run per word: its `document.xml` is 27 KB
  against Pandoc's 34 KB for `tester-noimg.md`, 2.35 MB against 3.00 MB for the wiki.
- Formulas: both write Office Math, RayoMD 21 in `tester-noimg.md`, Pandoc 20 (a ` ```math `
  fence is code to Pandoc).
- The wiki's only ` ```mermaid ` block is an example inside a Markdown fence, so neither drew a
  diagram. A diagram costs RayoMD the PNG it writes beside the SVG: README.md's (0.6 megapixels)
  adds about 4.8 ms to a fresh export.

## Reproduce

```sh
grep -v '!\[' tester.md > tester-noimg.md
python3 tools/benchmark.py competitors-docx -- --rayomd build/static/rayomd \
  --document tester-noimg.md --book-folder wiki --runs 21 --rss-runs 5
```

The record (`record.json`) and a summary (`summary.md`) are written under
`benchmark-output/markdown-docx-tools`, the last output of each tool under `outputs`. See also
[[Markdown-to-EPUB and PDF Comparison 2026-12-18]] and
[`native_docx.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_docx.md),
the format's contract.
