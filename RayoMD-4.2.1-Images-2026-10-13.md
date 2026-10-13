# RayoMD 4.2.1 Images, 2026-10-13

4.2.1 converts new PNG images faster than 4.2.0, most of all those whose rows use the Paeth
filter, with byte-for-byte the same PDFs. Images that 4.2.0 kept in its cache stay valid. This
page has the release's numbers; how each was taken, and the designs that were measured and lost,
are in [`performance.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/performance.md),
section *Image re-encoding, October 2026*. The design of the 4.2 image path is in
[[RayoMD 4.2.0 Images 2026-10-13]].

Setup: AMD Ryzen 5 PRO 4650GE, Linux x86-64 in Docker, g++ 13.3, files on the host's `/tmp`,
one, two or four pinned CPU cores. A one-shot export is a fresh `rayomd --export` process,
start to exit, median of 40 runs, against the 4.1.0 and 4.2.0 release binaries; images
converted anew (`--no-image-cache`) unless kept.

## What changed

- **Paeth rows unfiltered in pairs.** Unfiltering Paeth is one chain of dependent pixels, so
  its latency, not its width, bounded it. Two Paeth rows now run side by side in one AVX2
  register: row A's pixel k next to row B's pixel k-1, whose upper neighbour is A's pixel k-1.
  After a Paeth row the decoder takes the next row too and gives it back when it is not Paeth.
- **Sub on RGBA rows in SSE2**: a prefix sum over sixteen bytes.
- **Paeth on bytes when re-encoding.** Choosing each row's filter and applying it compute Paeth
  on 32 bytes without widening to 16-bit lanes; the result equals the scalar predictor on all
  2^24 inputs.
- **The inflater's fast loop** keeps the output position before its window in a register and
  tests end-of-block and invalid codes in one branch.

On 2048 RGBA rows of 2048 pixels, Paeth unfiltering took 12.83 ms one pixel at a time in SSE2,
9.05 with an AVX2 blend and 6.67 in pairs; Sub 1.41 → 1.02 ms per 8 MiB.

## One-shot export

| Document | 4.1.0 | 4.2.0 | 4.2.1 | 4.2.1 against 4.2.0 | 4.2.1, image seen before |
|---|---:|---:|---:|---:|---:|
| 1024×1024 RGBA PNG | 12.22 ms | 11.36 ms | **11.00 ms** | -3.2 % | 2.17 ms |
| `tester.md` with that PNG | 13.11 ms | 12.22 ms | **11.89 ms** | -2.7 % | 3.00 ms |
| 2048×2048 RGBA illustration | 27.68 ms | 24.60 ms | **20.38 ms** | -17.2 % | 1.66 ms |
| noisy 1024×1024 RGBA photo | 32.68 ms | 33.13 ms | **31.88 ms** | -3.8 % | 14.10 ms |
| screenshot, rows unfiltered | 6.48 ms | 5.36 ms | 5.48 ms | +2.2 % | 1.24 ms |
| short ASCII note, no image | 0.85 ms | 0.85 ms | 0.85 ms | same | |

Two cores:

| Document | 4.1.0 | 4.2.0 | 4.2.1 | 4.2.1 against 4.2.0 |
|---|---:|---:|---:|---:|
| 1024×1024 RGBA PNG | 8.71 ms | 7.62 ms | **7.15 ms** | -6.2 % |
| `tester.md` with that PNG | 9.46 ms | 8.47 ms | **8.00 ms** | -5.5 % |
| 2048×2048 RGBA illustration | 23.09 ms | 20.11 ms | **14.26 ms** | -29.1 % |
| noisy 1024×1024 RGBA photo | 29.12 ms | 26.05 ms | **24.53 ms** | -5.8 % |
| screenshot, rows unfiltered | 5.23 ms | 3.82 ms | 3.95 ms | +3.4 % |

Four cores:

| Document | 4.1.0 | 4.2.0 | 4.2.1 | 4.2.1 against 4.2.0 |
|---|---:|---:|---:|---:|
| 1024×1024 RGBA PNG | 8.87 ms | 7.12 ms | **6.91 ms** | -2.9 % |
| `tester.md` with that PNG | 9.77 ms | 8.00 ms | **7.83 ms** | -2.1 % |
| 2048×2048 RGBA illustration | 23.09 ms | 19.01 ms | **14.14 ms** | -25.6 % |
| noisy 1024×1024 RGBA photo | 29.29 ms | 25.98 ms | **24.71 ms** | -4.9 % |
| screenshot, rows unfiltered | 5.39 ms | 4.39 ms | 4.44 ms | +1.1 % |

`--batch` without the image cache, against 4.2.0 (median of 9): 48 documents with the
1024×1024 PNG -6.2, -5.4 and -5.1 % on one, two and four cores; 21 mixed documents -7.2, -6.5
and -6.2 %.

## The screenshot, and memory on four cores

The screenshot's rows use no filter, so it runs the same code as in 4.2.0; its loss on two
cores is a race. Its first colour segment is a full 1 MiB. When the decoder finishes it before
the helper thread has compressed its end, the next segment needs a third buffer, which lies in
a second 2 MB page that the kernel zeroes whole. The faster 4.2.1 decoder wins that race more
often: 1.8 huge-page faults per export against 1.0. Waiting for the helper instead would stall
the decoder on images that compress slowly; on 4 KiB pages the same buffer would take about
175 faults instead (an estimate, not measured).

On four cores the same race makes peak memory two-valued: about 10.2 or 12.7 MiB for the
1024×1024 PNG. 4.2.0 landed at the lower value in 7 of 21 runs, 4.2.1 in none; the highest
values, and the limit on segment buffers, are the same. On one core peak memory is unchanged
(8.8 MiB for that PNG).

## The inflater against libdeflate

The same streams inflated in process, best of 30, `-O2` as RayoMD builds it:

| Image | libdeflate | RayoMD 4.2.1 | Difference |
|---|---:|---:|---:|
| 2048×2048 illustration | 2.66 ms | 1.61 ms | -39.6 % |
| 1024×1024 PNG | 1.12 ms | 1.13 ms | +1.3 % |
| opaque photo | 6.21 ms | 7.51 ms | +21.0 % |
| noisy photo | 8.99 ms | 9.78 ms | +8.8 % |
| screenshot | 1.43 ms | 0.94 ms | -34.1 % |
| soft shadows | 0.98 ms | 1.18 ms | +20.6 % |
| sparse sprites | 0.42 ms | 0.29 ms | -31.8 % |
| total | 21.80 ms | 22.44 ms | +2.9 % |

4.2.0's inflater was 4.0 % behind in total. Streams of mostly literals or short matches are
still where libdeflate leads.

## Measured and not taken

- libdeflate's `bitsleft` with garbage above its low byte, which subtracts whole table entries:
  the same total, the illustration 2 to 6 % slower.
- A BMI2 build of the inflater: no gain.
- Two filters' sums in one accumulator while scoring rows, which removes a spill to the stack:
  within 0.6 %.
- Pairing every row, not only Paeth ones: the screenshot slower.
- AVX2 Sub and Average one pixel at a time: slower than SSE2.
- 512 KiB segments: other bytes, mixed times.
- Encoder tweaks (three literals a flush, prefetching the next bucket, 16-byte match comparison,
  rejecting the second probe early): each within 0.4 %.

## Checks

The core tests and CLI verification; 1,279 hostile PNGs under ASan and UBSan; 400,000 mutated
compressed streams compared with libdeflate under ASan and UBSan; ThreadSanitizer on the core
tests, single exports and batches with two, four and six workers; the Windows build; and a
108-document corpus whose PDFs are byte-identical to 4.2.0's.

## Release assets

| Asset | 4.2.0 | 4.2.1 |
|---|---:|---:|
| `rayomd-<version>-linux-x64.tar.gz` | 642,635 B | 644,556 B |
| `rayomd-<version>-linux-x64-static.tar.gz` | 1,039,080 B | 1,041,605 B |
| `rayomd-<version>-linux-x64-curl.tar.gz` | 644,904 B | 647,134 B |
| `rayomd-<version>-windows-x64.zip` (GUI and CLI) | 1,479,691 B | 1,482,064 B |

The default edition passed the CLI verification on Debian 12, where the curl edition runs once
libcurl is installed; on Alpine the static edition runs and its image cache works. The default
edition's PDFs of the six test documents are byte-identical to 4.2.0's.
