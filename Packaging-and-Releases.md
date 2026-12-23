# Packaging and Releases

RayoMD's default packages keep the native path dependency-light.

| Artifact | Size (6.2.0) | Contents |
|---|---:|---|
| `rayomd-<version>-windows-x64.zip` | 1,460 KB | Windows CLI, `rayomd.exe` (up to 4.7.0 with a desktop app, now [RayoMD GUI](https://github.com/Butterski/rayomd-gui)) |
| `rayomd-<version>-linux-x64.tar.gz` | 1,345 KB | Portable Linux CLI without a libcurl runtime dependency |
| `rayomd-<version>-linux-x64-curl.tar.gz` | 1,347 KB | Linux CLI with HTTP/HTTPS image fetching through libcurl |
| `rayomd-<version>-linux-x64-static.tar.gz` *(since 4.0)* | 1,731 KB | Fully static Linux CLI: no runtime dependency, starts about 0.3 ms sooner |

6.1.1 was 1,151 KB on Linux and 1,269 KB on Windows, 6.0.0 944 KB and 1,062 KB. Most of what 6.2 adds is
the faster drawing and encoding of PNG pages, the layout of slides, the parts of EPUB, DOCX, PPTX and ODT
files that are kept ready in the binary, and the columns of tables.

The release workflow publishes packages when `VERSION` changes on `master`, for
a matching `v<VERSION>` tag, or through manual dispatch. Manual reruns replace
the release files for that version.

## Lightweight-package boundary

- Do not bundle a browser, Node.js, LaTeX, or Pandoc into the native package.
- The optional Windows Pandoc mode, with its separate GPL licensing and
  deployment considerations, was removed in 4.4.0.
- The default Linux artifact avoids libcurl ABI and distro-baseline problems.
- Linux artifacts link libstdc++ and libgcc statically (unused sections dropped, about
  180 KB), as Windows already does: the default one depends only on libc (4.0.0 also on
  libz, 4.0.0 to 4.3.1 on libm), the curl one on libcurl too. The GCC Runtime Library Exception allows this
  for Apache-2.0 code.
- PNG transparency needs no library: since 4.2 RayoMD inflates PNGs with its own decoder.
  4.1 packages carried libdeflate's decompressor (MIT, about 20 KB of code) instead of zlib;
  libdeflate now stays only in the source, as the tests' reference, and `NOTICE` keeps its
  licence.
- The curl build is separate so URL-image support remains an explicit choice.
- The static edition (`-DRAYOMD_STATIC=ON`) links glibc in as well (4.0.0 also zlib), for
  systems without it or where every process start counts. It cannot take libcurl; the default
  edition stays dynamically linked against glibc to keep the download small. glibc is
  LGPL-2.1: `NOTICE` names its source, and RayoMD's public source lets anyone relink the
  edition with a modified C library.
- `-DRAYOMD_SERVE_JSON=OFF` *(since 5.3)* builds without `--serve --json`, the protocol of the
  MCP server and editor plugins: 12 KB smaller on Linux (1,272,472 instead of 1,284,832 bytes),
  11 KB on Windows, the same PDFs. `--serve --json` then fails with exit code 2, and `--doctor`
  prints `serve_json=disabled`. The release artifacts keep it. The MCP server itself is a separate
  package (`rayomd-mcp`) and never part of the binary.
- `-DRAYOMD_FORMATS=…` *(since 6.0; since 6.1 any list of `pdf;epub;docx;pptx;odt;html;png`, the
  default)* compiles only the formats named: a binary of one format refuses the others (exit code 2)
  and `--doctor` lists what it has. Releases have every format. A program that embeds the engine
  (`rayomd::engine`) keeps its size by naming the formats it uses.
- Built with GCC 13 or newer, the static edition skips libgcc's registration of `.eh_frame` at
  startup (it sorts every FDE then, about 0.4 M instructions a process): it links with
  `--eh-frame-hdr` and wraps the two calls into no-ops, so exceptions unwind through
  `PT_GNU_EH_FRAME` as in the dynamic build. The release runner (ubuntu-22.04, GCC 11)
  registers frames lazily and is not affected.
- The Arch Linux binary package `rayomd-bin` installs the static edition *(since 4.7.0)*: no
  dependency, `Apache-2.0 LGPL-2.1-or-later`. The source package `rayomd` stays dynamic, as it
  builds with libcurl.
- Reversible PDFs add no mandatory runtime dependency.
- Formula fonts are TeX Gyre Termes and TeX Gyre Termes Math outlines *(since 4.5)*, bundled
  in `third_party/tex-gyre` under the GUST Font License and named in `NOTICE`.

Release contents, versioning rules, and verification commands are maintained in
[`CONTRIBUTING.md`](https://github.com/Butterski/rayomd/blob/master/CONTRIBUTING.md),
[`VERSION`](https://github.com/Butterski/rayomd/blob/master/VERSION), and the
[release workflow](https://github.com/Butterski/rayomd/blob/master/.github/workflows/release.yml).

RayoMD's own code is Apache-2.0. Dear ImGui retains its license. Do not create a
larger compatibility package without reviewing every bundled dependency and its
redistribution terms.
