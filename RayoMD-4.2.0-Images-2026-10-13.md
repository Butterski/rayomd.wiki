# RayoMD 4.2.0 Images, 2026-10-13

4.2.0 converts new PNG images with transparency faster than 4.1.0 on one core and more so on
several, in a fraction of the memory: it decodes them with its own inflater a row at a time
and compresses them on up to four cores. This page has the release's numbers. How each was
taken, the designs that were measured and lost, and the checks are in
[`performance.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/performance.md),
section *Image re-encoding, October 2026*.

Setup: AMD Ryzen 5 PRO 4650GE, Linux x86-64 in Docker, g++ 13.3, files on the host's `/tmp`,
one, two or four pinned CPU cores. A one-shot export is a fresh `rayomd --export` process,
start to exit, median of 40 runs; images converted anew (`--no-image-cache`) unless kept.

## What changed

- **RayoMD's own inflater** (`src/core/inflate.cpp`) instead of libdeflate's decompressor. It
  hands out each PNG row from a window of the last 32 KB and a chunk instead of inflating the
  whole image. Two-level decode tables, a fast loop that looks up the next code before its
  refill, up to three literals a refill, 16-byte copies.
- **No plane held whole.** Each row is filtered straight into the buffer of the compression
  segment it belongs to; a segment's buffer is reused once the segment is compressed.
- **Segments on helper threads.** Each plane is compressed in segments (1 MiB, halving to
  128 KiB at the end, with 2 KiB of history), which up to three helper threads of a
  process-wide pool take as their first block arrives and follow block by block. The stream is
  the same however many threads compress it. A decode asks for helpers only for CPUs no other
  decode holds, within its share of the pool, so a busy `--batch` asks for none.
- **AVX2 Adler-32** where the CPU has it: 15.6 → 20.2 GB/s.
- libdeflate is no longer linked into any executable; it stays in the source as the core
  tests' reference.

Every image decodes back to its source pixels. The streams are within 0.3 % of 4.1.0's, so
images in 4.1.0's persistent cache are converted again once (the cache's encoding generation
went up). Documents without such a PNG give the same PDF bytes as 4.1.0 and 4.0.0.

## Speed

| Document | 4.1.0, 1 core | 4.2.0, 1 core | 4.1.0, 2 cores | 4.2.0, 2 cores | 4.1.0, 4 cores | 4.2.0, 4 cores |
|---|---:|---:|---:|---:|---:|---:|
| 1024x1024 RGBA mascot | 12.27 ms | 11.55 ms | 8.69 ms | 7.66 ms | 8.69 ms | 7.23 ms |
| `tester.md` with local images | 13.17 ms | 12.50 ms | 9.54 ms | 8.54 ms | 9.54 ms | 8.10 ms |
| 1086x753 screenshot | 6.45 ms | 5.49 ms | 5.25 ms | 3.78 ms | 5.36 ms | 4.43 ms |
| 2048x2048 illustration | 27.70 ms | 25.40 ms | 22.96 ms | 20.23 ms | 22.99 ms | 19.27 ms |
| 1024x1024 noisy photo | 33.30 ms | 33.71 ms | 29.53 ms | 26.55 ms | 29.52 ms | 27.03 ms |
| short ASCII note, no image | 0.87 ms | 0.86 ms | 0.78 ms | 0.77 ms | 0.77 ms | 0.77 ms |

An image kept in the persistent cache takes as long as in 4.1.0: the mascot 2.15 ms, the
illustration 1.66 ms. The noisy photo is mostly literals, where the new inflater is still
slower than libdeflate's (below), so on one core it is 1.2 % slower than 4.1.0.

Repeated in one process (`DecodeImageBytes`, 300 runs, p50), one core: the mascot 8.67 → 8.37 ms,
the screenshot 3.97 → 3.25, the illustration 34.41 → 22.40, the noisy photo 20.48 → 21.16; two
cores: 5.63 → 4.65, 3.17 → 1.91, 19.71 → 17.15, 17.04 → 14.84.

`--batch` of 48 mascot documents: -2.2 % on one core, -5.1 % on two, -8.7 % on four; of 21
documents with seven kinds of PNG, -10.5 % on one core and within the run-to-run spread of
about 4 % on two and four.

## The inflater

It accepts exactly what zlib's `uncompress()` accepts for an output of known size. Against
zlib 1.3, 1,080 valid streams (zlib levels 0 to 9, its five strategies, windows of 8 to 15 bits,
flushes half way, and RayoMD's own encoder, up to 1.5 MB) and 2 million mutated streams gave
the same answer and bytes, under ASan and UBSan. The core tests compare it with libdeflate on
6,000 mutated streams; libdeflate agreed with zlib on 100,000. The 1,279 hostile PNGs of the
4.1 work decode as before. Speed against libdeflate 1.26, in process, one core, a row at a time
against the whole image, best of 15:

| Image | libdeflate | RayoMD |
|---|---:|---:|
| 2048x2048 illustration | 2.67 ms | 1.65 ms (-38 %) |
| 1024x1024 mascot | 1.14 ms | 1.15 ms (+1 %) |
| opaque photo as RGBA | 6.25 ms | 7.58 ms (+21 %) |
| noisy photo | 9.06 ms | 9.74 ms (+8 %) |
| screenshot | 1.43 ms | 0.94 ms (-34 %) |
| soft shadows | 0.99 ms | 1.21 ms (+22 %) |
| sparse sprites | 0.43 ms | 0.29 ms (-32 %) |

## Memory

Peak RSS of a one-shot export:

| Export | 4.1.0, 1 core | 4.2.0, 1 core | 4.1.0, 4 cores | 4.2.0, 4 cores |
|---|---:|---:|---:|---:|
| short ASCII note | 2.7 MiB | 2.8 MiB | | |
| 1024x1024 mascot | 11.2 MiB | 8.8 MiB | 11.9 MiB | 12.6 MiB |
| `tester.md` with local images | 11.8 MiB | 9.4 MiB | 12.6 MiB | 13.0 MiB |
| 1086x753 screenshot | 8.2 MiB | 5.9 MiB | 8.3 MiB | 9.0 MiB |
| 2048x2048 illustration | 27.8 MiB | 8.4 MiB | 28.1 MiB | 11.7 MiB |
| 1024x1024 noisy photo | 22.3 MiB | 19.9 MiB | 23.0 MiB | 21.1 MiB |

On four cores the helper threads and their buffers cost up to 3.8 MiB. At the size limit an
image no longer needs 120 MiB of decode buffers: a window, a few rows and at most six 1 MiB
segment buffers. A `--batch` of 48 mascot documents, six workers: 58.5 MiB in 4.1.0, 60.3 MiB
in 4.2.0; a batch keeps every document's streams, which dominate.

## In the cross-tool container

In the Debian 12 container of [[Markdown to PDF Speed Comparison 2026-10-12]], unpinned, with the
release binaries, `tester.md` with its PNG and without the fallback lines, `--no-image-cache`,
median of 20: 4.1.0 9.5 ms, 4.2.0 7.5 ms, and 2.8 ms with the image in the cache. Without
images 4.1.0 1.61 ms, 4.2.0 1.62 ms. The release assets: `linux-x64` 642,635 bytes (4.1.0:
634,949), `linux-x64-static` 1,039,080 (1,027,344), `windows-x64.zip` 1,479,691 (1,473,694).

## Caveats

- The images are synthetic test PNGs and one mascot; real photos stored as PNG behave like the
  noisy photo, where 4.2.0 gains only from more cores.
- Times are warm-cache one-shot processes on `/tmp`; a cold disk adds its own time.
- The helper threads help one export at a time; a batch already uses the cores for documents.
