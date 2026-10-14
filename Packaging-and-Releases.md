# Packaging and Releases

RayoMD's default packages keep the native path dependency-light.

| Artifact | Size (4.5.0) | Contents |
|---|---:|---|
| `rayomd-<version>-windows-x64.zip` | 1,549 KB | Windows Dear ImGui app and CLI modes in `rayomd.exe` |
| `rayomd-<version>-linux-x64.tar.gz` | 739 KB | Portable Linux CLI without a libcurl runtime dependency |
| `rayomd-<version>-linux-x64-curl.tar.gz` | 741 KB | Linux CLI with HTTP/HTTPS image fetching through libcurl |
| `rayomd-<version>-linux-x64-static.tar.gz` *(since 4.0)* | 1,140 KB | Fully static Linux CLI: no runtime dependency, starts about 0.3 ms sooner |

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
