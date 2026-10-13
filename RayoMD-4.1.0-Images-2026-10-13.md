# RayoMD 4.1.0 Images, 2026-10-13

4.1.0 converts PNG images with transparency 1.6 to 3.6 times faster than 4.0.0, with the
same pixels and smaller streams, and keeps converted images in a persistent cache. This page
has the release's numbers, including the memory the faster conversion costs. How each was
taken, every alternative that was measured and lost, and the checks are in
[`performance.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/performance.md),
section *Image re-encoding, October 2026*.

Setup: AMD Ryzen 5 PRO 4650GE, Linux x86-64 in Docker, g++ 13.3, files on the host's `/tmp`,
one or two pinned CPU cores. A one-shot export is a fresh `rayomd --export` process, start to
exit, median of 40 runs.

## What changed

- A PNG with transparency is inflated whole by libdeflate's decompressor (vendored, MIT)
  instead of zlib a row at a time, and its colour and alpha are compressed by RayoMD's own
  encoder in an image mode instead of zlib's level 1. zlib is no longer linked.
- Colour is split from alpha 16 pixels a step in SSE2; row filters are chosen and applied in
  AVX2 where the CPU has it.
- From 262,144 pixels, a second core compresses the colour while the rest is still decoded.
- On Linux the first image buffers of a process sit on 2 MB pages, which saves most of a
  fresh process's page faults.
- From 32,768 pixels a converted image is kept in the user cache directory, named by the
  SHA-256 of the PNG (SHA-NI where the CPU has it); `--no-image-cache` turns that off. See
  [[CLI Reference]].

Every image decodes back to its source pixels; `verify_cli.py` checks that for every kind of
PNG with transparency. Documents without such a PNG give the same PDF bytes as 4.0.0.

## Speed

| Document | 4.0.0 | 4.1.0, 1 core | 4.1.0, 2 cores | 4.1.0, image kept |
|---|---:|---:|---:|---:|
| 1024x1024 RGBA mascot | 27.31 ms | 12.32 ms (2.2x) | 8.70 ms (3.1x) | 2.18 ms (12.5x) |
| `tester.md` with local images | 28.08 ms | 13.20 ms (2.1x) | 9.53 ms (2.9x) | 3.02 ms (9.3x) |
| 1086x753 screenshot | 10.37 ms | 6.54 ms (1.6x) | 5.31 ms (2.0x) | 1.23 ms (8.4x) |
| 1024x1024 soft shadows | 22.06 ms | 12.15 ms (1.8x) | 9.55 ms (2.3x) | 1.81 ms (12.2x) |
| 2048x2048 illustration | 63.39 ms | 27.84 ms (2.3x) | 23.12 ms (2.7x) | 1.65 ms (38x) |
| 1024x1024 noisy photo | 106.20 ms | 32.72 ms (3.2x) | 29.11 ms (3.6x) | 14.18 ms (7.5x) |
| short ASCII note, no image | 0.90 ms | 0.85 ms | 0.75 ms | |

The image streams are 1 to 49 % smaller: the mascot 301.6 → 238.6 KiB, the illustration
252.3 → 143.0 KiB, the sparse sprites 30.7 → 15.6 KiB.

## Memory

A new image costs more memory than in 4.0.0, which inflated and compressed a row at a time:
4.1.0 keeps the decoded rows whole (about 4 bytes a pixel for RGBA, plus 1 for the alpha), the
first image buffers of a process are rounded up to 2 MB pages on Linux, and on two cores the
colour thread has encoder tables of its own. Peak RSS of a one-shot export, one core:

| Export | 4.0.0 | 4.1.0, new image | 4.1.0, image kept |
|---|---:|---:|---:|
| short ASCII note | 2.9 MiB | 2.8 MiB | 2.8 MiB |
| 1024x1024 mascot | 5.3 MiB | 11.2 MiB | 3.7 MiB |
| `tester.md` with local images | 5.9 MiB | 11.8 MiB | 4.4 MiB |
| 1086x753 screenshot | 4.1 MiB | 8.2 MiB | 3.1 MiB |
| 2048x2048 illustration | 8.2 MiB | 27.9 MiB | 3.3 MiB |
| 1024x1024 noisy photo | 16.4 MiB | 22.2 MiB | 14.7 MiB |
| 48 mascot documents, `--batch`, six workers | 35.3 MiB | 60.0 MiB | |
| the same, `--workers=1` | 20.4 MiB | 21.7 MiB | |

Two cores add up to 0.8 MiB. At the decoder's size limit, an RGBA image of about 24 million
pixels, the decode buffers reach about 120 MiB where 4.0.0 kept a 24 MiB alpha plane. A kept
image needs no decode buffer and takes less memory than in 4.0.0. The image cache on disk holds
at most about 256 MB and can be deleted at any time.

## Against other tools

Re-measured for RayoMD only, in the Debian 12 container of the
[[Markdown-to-PDF Speed Comparison 2026-10-12]], three interleaved rounds of 40 fresh
processes, unpinned:

| `tester.md` | 4.0.0 | 4.1.0, `--no-image-cache` | 4.1.0, image kept |
|---|---:|---:|---:|
| without images | 1.34 ms | 1.37 ms | 1.34 ms |
| with its 1024x1024 PNG | 30.9 ms | 9.7 ms | 2.6 ms |

4.0.0 took 27.9 ms with the PNG in the original session; the other tools were not re-run.
Against their 2026-10-12 times, RayoMD 4.1.0 with the PNG is 8.9 times as fast as glu
(86.5 ms), 15 times Pandoc + Typst (148.5 ms), 180 times md-to-pdf (1,744.8 ms) and 273
times Pandoc + XeLaTeX (2,651.8 ms).
