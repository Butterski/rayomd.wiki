# RayoMD 4.4.0 Speed 2026-10-13

RayoMD 4.4.0 against 4.3.1: a one-shot export (what an editor or a script runs per document)
takes 17 to 28 % less CPU, and exports in a running process (`--serve`, `--batch`, the C++ API)
are 12 % faster on average, up to 23 % for Unicode text. Every PDF is byte for byte the same.

**One-shot export** (`rayomd --export`, CPU time, Linux, one pinned core, `perf stat` of 300 runs, release binaries, 2026-10-13)

| Document | 4.3.1 | 4.4.0 | 4.3.1 static | 4.4.0 static |
|---|---:|---:|---:|---:|
| short note, ASCII | 0.59 ms | 0.49 ms (-17 %) | 0.30 ms | 0.26 ms (-13 %) |
| short note, Polish | 0.76 ms | 0.57 ms (-25 %) | 0.47 ms | 0.34 ms (-28 %) |
| essay, 10,000 words | 1.22 ms | 0.99 ms (-19 %) | 0.91 ms | 0.74 ms (-19 %) |
| `tester.md` without images | 1.14 ms | 0.92 ms (-19 %) | 0.84 ms | 0.68 ms (-19 %) |
| this README (Unicode) | 1.68 ms | 1.32 ms (-21 %) | 1.36 ms | 1.06 ms (-22 %) |
| one 1024x1024 PNG | 10.43 ms | 10.10 ms (-3 %) | 10.01 ms | 9.83 ms (-2 %) |

Overwriting an existing PDF on ext4 gains the most:

| Document | 4.3.1 | 4.4.0 |
|---|---:|---:|
| short ASCII note | 696 µs | 495 µs (-29 %) |
| Polish note | 830 µs | 557 µs (-33 %) |
| README | 1,752 µs | 1,305 µs (-26 %) |

**Warm exports** (`--bench`, 11 rounds, A/A within 0.5 %): README -17.9 %, Polish note -23.0 %, essay -16.3 %, short ASCII note -11.5 %, `tester.md` -8.5 %, `native_math.md` -7.2 %, tables -5.1 %, code -3.7 %; geometric mean -11.9 %.

**What changed**

- **Fresh process**
  - The dynamic Linux binary no longer loads `libm.so`: rounding is done exactly in RayoMD's own code, and the trigonometry SVG transforms need is loaded only when a document has one.
  - The PDF is written in place over an existing file instead of truncating it first, so ext4 no longer forces a flush when the file is closed. A crash during the write can leave old and new bytes mixed, as with any in-place overwrite.
  - TrueType tables are read where the font is mapped, without copies. The font subset is written once, straight into the file.
  - The code every export runs is grouped together at link time (`src/hot.ld`), so fewer pages are loaded from the binary.
  - The input is read with `read()` instead of being mapped. `--export` and `--stdin` exit without freeing what the kernel reclaims anyway.
- **Text**
  - Runs of text are copied a line at a time instead of a word at a time.
  - Characters already seen in a Unicode document are written with one bit test.
  - A Unicode word is measured while its end is found.
  - UTF-8 is decoded in place, without a temporary string for each run.
  - Output buffers grow without zero-filling first.
  - A thread keeps its export buffers from one document to the next, at most 1 MiB each.
  - Markdown syntax is searched for 16 bytes at a time.
  - A paragraph without bytes to escape skips the escape scan.
- **Removed**
  - Pandoc mode is gone from the Windows app and both command lines. `pandoc` as the engine argument is now an error, and `native` is still accepted.
  - The simdutf experiment, the PGO build option and old benchmark scripts are gone too.
- **Arch Linux**: PKGBUILDs for `rayomd` and `rayomd-bin` are under `packaging/arch/`, and the release workflow updates and tests them. Publishing to the AUR waits on [issue #25](https://github.com/Butterski/rayomd/issues/25).

**Checked**
- **Same output:** 2,875 PDFs (359 documents under eight option sets, a book and two batches) are identical to 4.3.1's, for the dynamic and the static release binaries.
- **Fuzzing:** inline-text and Unicode-text fuzzers ran over 6,000 documents per round with no difference from the previous build, and 5,000 corrupted fonts produced no ASan or UBSan report.
- **Thread safety:** batch runs with six workers are clean under ThreadSanitizer.
- **Tests:** core tests and CLI verification pass on Linux and Windows.

Details: [performance.md](https://github.com/Butterski/rayomd/blob/master/docs/development/performance.md), sections *Phases 1 and 2 against 4.3.1*, *Fresh exports, Phase 1* and *Warm text, Phase 2*.



## Method

Release binaries of 4.3.1 and 4.4.0 (built by CI on Ubuntu 22.04 with GCC 11), Linux 7.0 on an
AMD Ryzen 5 PRO 4650GE, Docker, CPU 3 pinned, each binary re-read into the page cache first:
how the binary file sits in the page cache (large or 4 KB folios) moves a fresh export by
40 to 50 µs and would otherwise favour whichever binary was copied first. `perf stat -r 300` of
`--export doc out.pdf --no-image-cache` onto tmpfs for the first table; the ext4 table
interleaves both binaries onto an existing PDF. Warm figures come from `tools/benchmark.py ab`
with its A/A control. The byte check is `check.sh` of the lab harness: 359 documents (the
repository's and the wiki's Markdown, the comparison corpus, 304 generated documents that
stress inline text, eight SVGs) under eight option sets, plus a book and two batches.

## Where a fresh export went (4.3.1, dynamic)

For a short ASCII note, 58 of 97 page faults came from the dynamic loader and the shared
libraries (ld.so 12, libc 35, libm 9, TLS 2), 24 from RayoMD's own image and 11 from heap,
bss and stack. A program that only starts and exits costs 121 µs static, 253 µs with libc and
318 µs with libc and libm, so `libm.so` alone was about 65 µs per process. On the Polish
note about 30 faults came from the TrueType font: the `post` table copied whole to keep its
32 bytes, the `loca` and `hmtx` tables decoded into vectors, and the subset zero-filled before
it was written. Overwriting an existing PDF opened it with `O_TRUNC`; on ext4 that frees the
blocks and forces a flush on close (`auto_da_alloc`), 72 to 85 µs per export.

## Measured and not taken

- The two renderers in source files of their own, so each gets its own inlining budget: the
  same instructions, time between -0.9 % and +1 % depending on code placement, and 70 KB more
  code.
- `-no-pie`: 21 to 45 µs less per fresh export, at the cost of address randomisation for a
  program that reads untrusted Markdown, SVG and PNG input.
- Loading the font's character map lazily: a test and atomic loads on every painted character
  for fonts shared by batch workers.
- SIMD versions of the inline-syntax check (three variants) and of the word-width loop: more
  instructions than they save, or slower through code placement.
- Caching the repeated font size and baseline operands: fewer instructions, more mispredicted
  branches, slower.
- The static binary as the default Linux asset (0.26 against 0.49 ms for the short note) is a
  packaging decision left open.
