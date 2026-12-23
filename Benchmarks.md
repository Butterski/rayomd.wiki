# Benchmarks

RayoMD benchmark claims are dated, scoped, and reproducible. Hardware, storage,
fonts, compiler, tool versions, and document shape all affect results.

## Current release

- 6.2.0 by itself, in all seven formats beside 6.1.0: the README's
  [by format](https://github.com/Butterski/rayomd#by-format), and with 160 KB of tables, README.md, batches,
  memory and file sizes, what each step gained and what lost:
  [`performance.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/performance.md).
  The comparisons below ran 6.0.0 and 6.1.0; a PDF takes as long as theirs, every other format less.
- [[Markdown-to-PDF EPUB and DOCX Comparison 2026-12-21]] - RayoMD 6.0.0 against the PDF tools
  (glu, Qt 6, Pandoc with Typst, WeasyPrint and XeLaTeX, md-to-pdf), the EPUB tools (Pandoc 3.15,
  Calibre, mdBook + mdbook-epub) and the DOCX tools (Pandoc 3.15, Calibre) in one session, on one
  and four cores: time, memory, size, EPUBCheck and the Open XML SDK's validator; RayoMD by format;
  the README's release-by-release table, 3.2.0 to 6.0.0.
- [[Slides HTML and ODT Comparison 2026-12-22]] - the outputs new in 6.1.0: slide decks as
  PDF, PPTX and PNG images against Marp CLI 4.5.1, Slidev 53.5.2 and Pandoc 3.15, HTML and ODT
  against Pandoc, on one and four cores: time, memory, size and what the PPTX files hold; RayoMD in
  all seven formats.
- [[RayoMD 4.4.0 Speed 2026-10-13]] - one-shot and warm exports against 4.3.1: page faults,
  the dynamic loader, `libm.so`, the output write, the text paths and allocations, with the
  byte checks and what was measured and not taken.
- [[RayoMD 4.3.0 Text 2026-10-13]] - Unicode text as two-byte strings and plain code blocks
  against 4.2.2: one-shot and warm times, PDF sizes, the text and pixel checks, and the one-byte
  PDF/A text that was measured and not taken.
- [[RayoMD 4.2.1 Images 2026-10-13]] - PNG conversion against 4.2.0 and 4.1.0 on one, two and
  four cores, paired Paeth unfiltering, the inflater against libdeflate, and what was measured
  and not taken.
- [[RayoMD 4.2.0 Images 2026-10-13]] - PNG conversion against 4.1.0 on one, two and four
  cores, RayoMD's own inflater against libdeflate, and peak memory.
- [[RayoMD 4.1.0 Images 2026-10-13]] - PNG conversion against 4.0.0 on one and two cores, the
  persistent image cache, peak memory, and RayoMD's re-measured time in the cross-tool
  container.
- [[RayoMD 2.6.0 Performance Snapshot]] - the warm/cold `tester.md` image matrix
  on Windows and WSL plus the Windows fresh-process 2.5 to 2.6 comparison,
  including hashes, correctness checks, storage scope, and acceptance caveats.

The README intentionally carries only the compact current matrix and headline.
Cross-tool comparisons remain dated historical evidence because the tools have
different rendering scope and their runtimes age independently.

## Specialized reports

- [[RayoMD tester.md Warm Benchmark 2026-07-17]] - warm in-process native
  generation; excludes startup, input reading, and timed output writing.
- [[Reversible PDF Feature Benchmark 2026-07-13]] - embedding, recovery,
  hostile-input limits, workflows, output size, and memory.
- [[RayoMD 2.2.0 Optimization Audit 2026-07-13]] - profiling, concurrency,
  compiler experiments, and release evidence.
- [[Performance Watcher]] - maintained commands and regression gates.

## Cross-tool archive

- [[Markdown-to-DOCX Comparison 2026-12-18]] - RayoMD with DOCX output (`master` after 5.3.0)
  against Pandoc 3.14 (`tester.md` without images and the 43 pages of this wiki as one document:
  time, memory, size, parts, the Open XML SDK's validator), on four cores.
- [[Markdown-to-EPUB and PDF Comparison 2026-12-18]] - RayoMD with EPUB output (`master` after
  5.3.0) against Pandoc, Calibre and mdBook + mdbook-epub as EPUB (`tester.md` with and without
  its PNG and a book of 32 files: time, memory, size, EPUBCheck), and against the PDF tools of
  2026-10-20 at their current versions, on one and four cores.
- [[Markdown-to-PDF Comparison 2026-10-20]] - RayoMD 5.2.5 against the same six tools in one
  session (`tester.md` with and without its PNG, one and four cores), RayoMD 4.6.0 against 5.2.5,
  and the README's release-by-release table (3.2.0 to 5.2.5).
- [[Markdown-to-PDF Comparison 2026-10-13]] - RayoMD 4.3.1, glu, Qt 6's rich-text printing,
  Pandoc + Typst, Pandoc + WeasyPrint, `md-to-pdf` and Pandoc + XeLaTeX on `tester.md`, with
  and without its PNG, on one and four cores, with memory, install size and page renders.
- [[Markdown-to-PDF Speed Comparison 2026-10-12]] - RayoMD 4.0.0, glu, Pandoc + Typst,
  `md-to-pdf` and Pandoc + XeLaTeX on `tester.md`, with and without its PNG, on Linux.
- [[Markdown-to-PDF Speed Comparison 2026-07-13]] - RayoMD 2.2.0, Pandoc +
  XeLaTeX, and `md-to-pdf` on three synthetic Windows cases.
- [[Markdown-to-PDF Speed Comparison 2026-07-11]] - earlier version of the
  same three-tool campaign.
- [[RayoMD vs Pandoc 2026-06-18]] - focused local Windows export comparison.
- [[Commercial Benchmark Campaign 2026-06-06]] - large synthetic inputs,
  batching, and serve mode.

## Engineering archive

- [[Performance History]] - every performance change from the October 2026 engine pass to the
  two DOCX passes of December 2026, dated, with its measurements, checks, and what was measured
  and not taken.
- [[Optimization Progress]] - accepted and rejected native-path experiments.
- [[Optimization Research Notes]] - research sources and follow-up candidates.
- [[EPUB Optimisation Research 2026-12-17]] - the literature on faster DEFLATE, parallel ZIP
  entries, SIMD scanning and digests behind the EPUB optimisations of 2026-12-17, ranked.
- [[Issue 20 Completion Matrix]] - reversible-PDF completion evidence.

## Reading the numbers

- Warm `--bench` timing measures repeated in-process PDF, EPUB or DOCX byte generation.
- Export and batch timing includes process and file I/O.
- Synthetic inputs are not a representative customer corpus.
- Linux/WSL storage matters: native ext4 can be dramatically faster than
  `/mnt/*` for many small files.
- Native RayoMD implements a narrower feature set than Pandoc and browser-based
  renderers. Speed comparisons are not claims of feature or visual equivalence.

Use [[Performance Watcher]] for current before/after measurements, and
[[Performance History]] for what each change since the October 2026 engine pass
gained.
