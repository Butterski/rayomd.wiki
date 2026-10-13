# Getting Started

Download a packaged binary from the
[RayoMD releases](https://github.com/Butterski/rayomd/releases), or build it
from source.

## Windows app

1. Run `rayomd.exe`.
2. Write or paste Markdown, or drag a `.md` file into the window.
3. Choose the native engine or optional Pandoc mode.
4. Choose a style and margin.
5. Export with the button or `Ctrl+E`.
6. Enable URL images only when the document should fetch remote resources.

## Windows build

Requirements: MinGW-w64 with C++17 support, CMake, and the Windows SDK/DirectX
11 libraries.

```sh
cmake -S . -B build/windows -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build/windows --config Release
```

The output is `build/windows/rayomd.exe`.

## Linux and WSL build

Requirements: a C and C++17 compiler, CMake, and a system TrueType font such as
DejaVu Sans. PNG transparency needs nothing else *(since 4.2 RayoMD inflates PNGs itself; 4.1
vendored libdeflate's decompressor; 4.0.0 and earlier used zlib's headers, `zlib1g-dev`)*.

```sh
sudo apt-get update
sudo apt-get install -y g++ cmake fonts-dejavu-core
cmake -S . -B build/linux -DCMAKE_BUILD_TYPE=Release
cmake --build build/linux --config Release
```

The output is `build/linux/rayomd`. A Release build links the C++ runtime (libstdc++,
libgcc) statically, so the binary needs only libc and libm (4.0.0: also libz); a fresh process starts
about 0.6 ms sooner than with `libstdc++.so`.

The default Linux build avoids a libcurl runtime dependency. To enable remote
HTTP/HTTPS images, install its development headers and build with:

```sh
cmake -S . -B build/linux-curl -DCMAKE_BUILD_TYPE=Release -DRAYOMD_USE_CURL=ON
cmake --build build/linux-curl --config Release
```

A fully static binary *(since 4.0)*, glibc included, needs glibc's static library (4.0.0 also
`libz.a` from `zlib1g-dev`) and cannot take curl:

```sh
cmake -S . -B build/linux-static -DCMAKE_BUILD_TYPE=Release -DRAYOMD_STATIC=ON
cmake --build build/linux-static --config Release
```

Verify a Linux build with:

```sh
python3 tests/verify_cli.py --binary build/linux/rayomd
```

## First CLI export

```sh
./rayomd --doctor
./rayomd --export input.md output.pdf
```

Windows uses the same syntax with `rayomd.exe`. Defaults are `native`,
`elegant`, and `normal`. See [[CLI Reference]] for the remaining modes, and
[[Batch Conversion]], [[Books]], [[Themes]] and [[Archival and Accessible PDFs]].
