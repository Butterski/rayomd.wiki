# RayoMD documentation

RayoMD is a tiny native Markdown-to-PDF converter focused on fast startup,
small packaged binaries, and predictable deployment. Its native renderer writes
PDF bytes directly from C++17 without requiring a browser, Pandoc, or LaTeX.

The current release is **3.1.0**. It adds GitHub task lists and alerts, bare URL
and email links, shortcut reference links, bookmarks with `#anchor` links, a PDF
title, opt-in page numbers, HTML comments, `<br>` and character references, and
page-break fixes (headings stay with their text, table headers repeat) to 3.0's
natively typeset TeX-subset math; see [[Native Markdown Support]].

On `master`, after 3.1.0: page sizes, batch reports with `--recursive` and
`--skip-unchanged` ([[Batch Conversion]]), opt-in compression, front-matter metadata,
[[Themes]], PDF/A-3b and tagged PDF/UA-1 ([[Archival and Accessible PDFs]]), footnotes,
code highlighting in 29 languages, tables of contents, [[Books]], and SVG images drawn as
vectors. The [[RayoMD 2.6.0 Performance Snapshot]] remains the latest dated snapshot; the
[per-change measurements](https://github.com/Butterski/rayomd/blob/master/docs/development/performance.md)
stay beside the code.

## Start here

- [[Getting Started]] — install, build, and make a first PDF
- [[CLI Reference]] — export, book, batch, stdin, serve, and benchmark modes
- [[Batch Conversion]] — folders, reports, and incremental runs
- [[Books]] — one PDF of a `SUMMARY.md`, a folder, or files
- [[Themes]] — company fonts, colours, headers, footers, and cover pages
- [[Archival and Accessible PDFs]] — PDF/A-3b and tagged PDF/UA-1
- [[Native Markdown Support]] — the supported subset and its boundaries
- [[C++ API]] — embed the native exporter
- [[Reversible PDFs]] — opt-in exact Markdown recovery
- [[Benchmarks]] — dated results, methodology, and reproduction notes
- [[Performance Watcher]] — verification, benchmarks, and regression gates
- [[Packaging and Releases]] — artifacts and lightweight-package boundaries
- [[Brand Assets]] — mascot and icon contribution guidance

The [main repository](https://github.com/Butterski/rayomd) remains authoritative
for source code, release files, build scripts, CI fixtures, and version-specific
benchmark records. This wiki contains the longer user and engineering guides.

## Choosing an engine

Use native RayoMD when the document is simple, speed matters, and the package
must remain small. Use Pandoc, a browser renderer, or LaTeX when you need full
CommonMark/Pandoc extensions, complete LaTeX math, templates, filters, citations,
or HTML/CSS fidelity.

RayoMD's native renderer is intentionally a fast Markdown subset, not a Pandoc
clone.
