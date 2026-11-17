# CLI Quality Review 2026-11-17

Small gaps in the `rayomd` and `rayomd.exe` command lines, each judged against a published CLI
convention and backed by RayoMD's own code or by a run of the binary. The same spirit as PR #40
(commit 7303bca: help by topic in 79 columns, `--help` on stdout with exit 0, one error line and a
pointer to `--help`): small things, no new subsystems. Rendering, speed and new features are out
of scope here; they are in [[Markdown-to-PDF Market Needs 2026-10-17]] and the speed comparisons.

All sources were read on **2026-11-17**.

## Scope and method

**Conventions.** Command Line Interface Guidelines ([clig.dev](https://clig.dev/)); GNU Coding
Standards §4.2 [Writing Robust Programs](https://www.gnu.org/prep/standards/html_node/Semantics.html),
§4.4 [Formatting Error Messages](https://www.gnu.org/prep/standards/html_node/Errors.html), §4.8
[Command Line Interfaces](https://www.gnu.org/prep/standards/html_node/Command_002dLine-Interfaces.html),
§4.8.1 [--version](https://www.gnu.org/prep/standards/html_node/_002d_002dversion.html), §4.8.2
[--help](https://www.gnu.org/prep/standards/html_node/_002d_002dhelp.html) and the
[Option Table](https://www.gnu.org/prep/standards/html_node/Option-Table.html); POSIX.1-2024 XBD
[12.2 Utility Syntax Guidelines](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html);
FreeBSD [sysexits(3)](https://man.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3), as context only.

**Comparable converters**, for what their users expect: the pandoc
[User's Guide](https://pandoc.org/MANUAL.html); typst's CLI
([crates/typst-cli/src/args.rs](https://github.com/typst/typst/blob/main/crates/typst-cli/src/args.rs) and
[compile.rs](https://github.com/typst/typst/blob/main/crates/typst-cli/src/compile.rs), `main`); the
md-to-pdf [README](https://github.com/simonhaenisch/md-to-pdf#readme).

**RayoMD.** Source at master `4ff413c` (5.3.0 and the merged PRs after it): `src/cli/main_cli.cpp`,
`src/cli/help.h`, `src/win32/main_windows_cli.cpp`, `src/common/batch_report.cpp`,
`src/common/file_io.*`, `src/common/path.cpp`, `tests/verify_cli.py`, `README.md`,
`packaging/arch/rayomd/PKGBUILD` and [[CLI Reference]]. `file:line` refers to that commit.

**Runs.** A Release build of that commit (`build/linux/rayomd`) on the Linux host, in a scratch
folder. The host has no DejaVu or Noto font (`rayomd --doctor` says `unicode_font=unavailable`,
exit 1), so some runs below also print the missing-glyph warning; that warning is not the point of
those runs. The Windows CLI was **not run**: every Windows statement is read from the source, and
what it means at run time is marked [INFERENCE] where it goes beyond the code.

Sizes are changed lines in both command lines together, and are estimates [INFERENCE]. "PDF bytes"
is unchanged for every item: none touches the engine.

## Summary

Ranked by value to someone who uses a small converter, divided by the size of the change; changes
that stay in `src/cli`, `src/win32` and the help text rank higher.

| # | Item | Convention (source) | Now (evidence) | Proposed change | Size | Risk |
|---:|---|---|---|---|---:|---|
| 1 | `--help`/`-h` after other arguments | Help "should be ignored once this is seen" of other options ([GNU §4.8.2](https://www.gnu.org/prep/standards/html_node/_002d_002dhelp.html)); "add `-h` to the end of anything" ([clig, Help](https://clig.dev/#help)) | `rayomd --export a.md out.pdf --help` → `Error: unrecognized export option '--help'` + "Run 'rayomd --help'…", exit 2 (observed; `main_cli.cpp:422`) | Scan argv for `--help`/`-h` before dispatch; print the help on stdout, exit 0 | 8 | None; a file literally named `-h` as an operand would show the help |
| 2 | An option or style word taken as the output file | "Validate user input. Check early and bail out before anything bad happens" ([clig, Robustness](https://clig.dev/#robustness-guidelines)) | `--export a.md --toc` writes `--toc.pdf`, `--stdin --page-numbers` writes `--page-numbers.pdf`, `--export a.md modern` writes `modern.pdf`, all exit 0 (observed; `main_cli.cpp:1090-1091,1146-1147`) | Refuse an output that starts with `-` (other than item 7's `-`) or parses as a style/margin word, exit 2, saying the output comes after the input | 12 | Compatibility: a PDF really named `--x.pdf` needs `./--x.pdf` |
| 3 | File errors without the OS reason | "Include the system error text … as well as the name of the file … Just 'cannot open foo.c' … is not sufficient" ([GNU §4.2](https://www.gnu.org/prep/standards/html_node/Semantics.html)) | Missing, unreadable and folder inputs all say `could not read input Markdown file: X`; missing folder, read-only folder and folder-as-output all say `could not write PDF file: X` (observed; `main_cli.cpp:545,556,576`) | Append `(No such file or directory)`, `(Permission denied)`, `(is a folder)`, `(larger than 128 MiB)` through the existing `Reason()`/`ErrorText()` | 30 | None; tests match the message prefix (`verify_cli.py:810,822`) |
| 4 | Windows: errors on stdout, silent failures | "Log messages, errors, and so on should all be sent to stderr" ([clig, The Basics](https://clig.dev/#the-basics)) | ~25 `WriteStdoutLine("Error…")` calls; 13 exits with no message; `--serve` ends with `10 + last build error`, not the last error's code (`main_windows_cli.cpp:515-1418`, list below). rayomd-mcp reads errors from stderr (`rayomd-mcp/src/server.ts:389`) and ships `win32-x64` | One `WriteError` to stderr for every error, the `--help` hint after argument errors, a message for each silent exit, `--serve` returning the last code | 60 | Windows scripts that parsed errors from stdout; none known. `verify_cli.py` merges both streams (`:22-28`), so CI keeps passing |
| 5 | Failed images are silent; Windows prints no glyph warning | "Catch errors and rewrite them for humans" ([clig, Errors](https://clig.dev/#errors)); "If you change state, tell the user" ([clig, Output](https://clig.dev/#output)) | `--export img.md img.pdf` with a missing PNG and an http image: no output, exit 0; the batch report of the same file says `"failed_images":2` (observed). Windows has no `WarnMissingCharacters` at all (grep) | A `Warning:` line like the glyph warning, naming the count and the two flags; port both warnings to Windows | 25 | New stderr text; exit codes unchanged |
| 6 | Help names no environment variable, exit status or project URL | "Provide a support path … A website or GitHub link in the top-level help text" ([clig, Help](https://clig.dev/#help)); bug/home-page lines near the end of `--help` ([GNU §4.8.2](https://www.gnu.org/prep/standards/html_node/_002d_002dhelp.html)) | `help.h:49-161` mentions `XDG_CACHE_HOME` only; `RAYOMD_FONT`/`RAYOMD_FALLBACK_FONT` appear only in a warning (`main_cli.cpp:444`); exit codes only in the wiki, which lacks `1` (`--doctor`, `main_cli.cpp:1030`) | Three short help blocks (text below); a wiki row for `1` | 7 help lines | Help width (checked by `verify_cli.py:616`); about 300 bytes of `.rodata` |
| 7 | `-` is a file named `-` | "`-` … to mean only standard input (or standard output …)" ([POSIX 12.2, Guideline 13](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html)); "support `-` to read from stdin or write to stdout" ([clig, Arguments and flags](https://clig.dev/#arguments-and-flags)); pandoc `-o -`, typst `-`, md-to-pdf `> out.pdf` | `--stdin - < a.md` writes a file `-.pdf`, nothing on stdout; `--export a.md /dev/stdout` → `could not write PDF file: /dev/stdout.pdf`, exit 12 (observed) | `-` as the output of `--export`/`--stdin` writes the PDF to stdout, refused when stdout is a terminal (as pandoc) | 25 | A file that was named `-.pdf` before; none expected |
| 8 | No "did you mean" | "If the user did something wrong and you can guess what they meant, suggest it" ([clig, Help](https://clig.dev/#help)) | `--exprot`, `--page-number`, `--theme t.theme`, `--toc-depth 2`, `--toc --export …`, `rayomd notes.md` each get a bare "unknown/unrecognized" line (observed) | One function in `help.h` that finds the nearest flag in the help text itself; hints for `--flag VALUE`, options before the command and a Markdown file as the command | 40 | Error path only; ~1 KB binary [INFERENCE] |
| 9 | `--stdin` waits silently at a terminal; empty input passes | "If … stdin is an interactive terminal, display help immediately and quit … Alternatively, … print a log message to stderr" ([clig, Help](https://clig.dev/#help)) | `rayomd --stdin tty.pdf` under a pty: no output after 3 s, still running (observed); `--stdin empty.pdf </dev/null` writes a 1,032-byte blank PDF, exit 0 (observed) | One stderr line when stdin is a terminal (`--stdin`, `--stdin-batch`, `--serve`); a warning on empty standard input | 12 | None |
| 10 | The output must always be named | typst: output "inferred" from the input, `input.with_extension("pdf")` (`compile.rs:132-144`); md-to-pdf: "the same filename (with `.pdf` extension) by default" | `--export a.md` → `--export requires <input.md> <output.pdf>.`, exit 2 (observed) | `--export in.md` (no output, or an option next) writes `in.pdf`; refused when that is the input | 12 | Overwrites `in.pdf` without asking, as typst and md-to-pdf do |
| 11 | A PDF read as Markdown | "Consider whether there are non-obvious ways to accidentally destroy things" ([clig, Arguments and flags](https://clig.dev/#arguments-and-flags)) | `--export report.pdf report.pdf` replaced the PDF (1,324 → 3,264 bytes) with a PDF of its own bytes, exit 0; swapped arguments `--export report.pdf report.md` write `report.md.pdf`, exit 0 (observed) | Input starting with `%PDF-` → `Error: report.pdf is a PDF, not Markdown (input and output swapped?)`, exit 3 | 8 | None |
| 12 | `.PDF` gets `.pdf` appended on Linux only | Linux/Windows consistency (this project's rule: [[CLI Reference]] "Windows uses `rayomd.exe`"; README "the same CLI as on Linux") | `--export a.md OUT.PDF` writes `OUT.PDF.pdf` (observed; exact compare `main_cli.cpp:1091,1147`); Windows compares case-blind (`main_windows_cli.cpp:1294,1407`); Linux `--book` too (`main_cli.cpp:1161`) | Compare the lowered extension | 2 | None |
| 13 | An unusable `RAYOMD_FONT` is ignored silently | "Validate user input" ([clig, Robustness](https://clig.dev/#robustness-guidelines)) | `RAYOMD_FONT=/nonexistent rayomd --export cjk.md cjk2.pdf` prints the same warning as without it, which tells the user to set `RAYOMD_FONT` (observed; `tiny_pdf.cpp:620`) | When the variable is set but names no readable file, say so in the glyph warning and the PDF/A error | 15 | Cold path only |
| 14 | Batch takes `*.md` only, quietly | "Display output on success, but keep it brief" ([clig, Output](https://clig.dev/#output)) | `--batch in out` with `a.md`, `b.markdown`, `D.MD`, `c.txt` converts `a.md` only; an empty folder: no output, exit 0 (observed; `batch_report.cpp:229-232`) | `.md` and `.markdown` in any letter case; a warning when nothing matched; Linux's missing duplicate-output check (Windows has it, `main_windows_cli.cpp:789-799`) | 15 | Compatibility: batches convert more files; touches `src/common` |
| 15 | No man page | "Consider providing man pages" ([clig, Documentation](https://clig.dev/#documentation)) | The Arch package installs the binary, LICENSE, NOTICE and README only (`packaging/arch/rayomd/PKGBUILD:30-35`) | `help2man` at package time, from `--help` and `--version` | 3 | Packaging only; zero binary bytes |
| 16 | `--` refused; `--bench` count unchecked | POSIX [Guideline 10](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html) (`--` ends options) | `--export a.md out.pdf --` → `unrecognized export option '--'`; `--bench a.md bout abc` runs 1 iteration, exit 0 (observed) | Accept a trailing `--`; refuse a non-number count | 6 | None; low value |

## What was done

Seven pull requests the same day, each on both command lines, each checked by a test of its own in
`tests/verify_cli.py` (Linux, Windows in CI and under Wine for the MinGW build), PDFs unchanged:

| # | Item | Pull request |
|---:|---|---|
| 4 | Windows: errors on stderr, a message for every failure, the glyph warning | [#48](https://github.com/Butterski/rayomd/pull/48) |
| 3, 11 | The OS reason in file errors; a PDF given as the Markdown refused (exit 3) | [#49](https://github.com/Butterski/rayomd/pull/49) |
| 2, 7, 10, 12 | The output beside the input when not named, an option never taken for it, a folder, `-` for standard output (never a terminal), `.PDF` kept; an output that would be the input refused (exit 2) | [#50](https://github.com/Butterski/rayomd/pull/50) |
| 1, 8, 16 | `--help`, `-h`, `--version` anywhere; options before the command; `--name VALUE`; the nearest flag for a typo; `--bench`'s count checked | [#51](https://github.com/Butterski/rayomd/pull/51) |
| 5, 9, 13 | Warnings: images not shown, an unreadable `RAYOMD_FONT`, empty standard input; a note at a terminal | [#52](https://github.com/Butterski/rayomd/pull/52) |
| 6 | The help names the font variables, the exit status and the project page | [#53](https://github.com/Butterski/rayomd/pull/53) |
| 14 | Batch: `.markdown` and any letter case, two inputs of one PDF refused, an empty folder said | [#54](https://github.com/Butterski/rayomd/pull/54) |

Not done: item 15, the man page, a change to the Arch packages that only the release's `arch` job
exercises; and item 16's `--`, since operands already take names that start with `-` and the
options come after them.

## 1. `--help` and `-h` anywhere

**Convention.** GNU §4.8.2: "Other options and arguments should be ignored once this is seen, and the
program should not perform its normal function." clig *Help*: "Ignore any other flags and arguments
that are passed—you should be able to add `-h` to the end of anything and it should show help."

**Now.** Only `argv[1]` is checked (`main_cli.cpp:1069-1072`; Windows `main_windows_cli.cpp:1222-1226`).

```text
$ rayomd --export a.md out.pdf --help
Error: unrecognized export option '--help'
Run 'rayomd --help' for the commands and options.
exit=2
$ rayomd --batch in out -h
Error: unrecognized export option '-h'
Run 'rayomd --help' for the commands and options.
exit=2
$ rayomd --export --help
Error: --export requires <input.md> <output.pdf>.
Run 'rayomd --help' for the commands and options.
exit=2
```

The error tells the user to run what they just typed.

**Change.** Before the command dispatch in both `main`s, a loop over `argv[1..]` for `--help`/`-h`
(case-blind, as the commands are: `Lower`, `lstrcmpiW`) that prints the help on stdout and returns 0.
`--version` anywhere could follow the same rule (GNU §4.8.1 says the same of it); `-v` is better left
first-only, since clig notes `-v` "can often mean either verbose or version".

**Windows.** The same three lines with `lstrcmpiW`.

## 2. An option or a style word where the output belongs

**Convention.** clig *Robustness*: "Validate user input … Check early and bail out before anything bad
happens, and make the errors understandable."

**Now.** `--export` and `--stdin` take `argv[3]`/`argv[2]` as the output whatever it is and append
`.pdf` (`main_cli.cpp:1090-1091,1146-1147`; Windows `main_windows_cli.cpp:1293-1296,1405-1409`).

```text
$ rayomd --export a.md --toc          → exit 0, writes ./--toc.pdf
$ rayomd --export a.md modern         → exit 0, writes ./modern.pdf
$ rayomd --stdin --page-numbers < a.md → exit 0, writes ./--page-numbers.pdf
```

Each leaves a file that is awkward to delete (`rm -- --toc.pdf`) and silently drops the option the
user asked for.

**Change.** In both commands, before the `.pdf` suffix: an output that starts with `-` and is not
exactly `-` (item 7), or that has no extension and is accepted by `ParsePdfStyle`/`ParsePdfMargin`,
is an argument error:
`Error: '--toc' is an option; the output PDF comes first: --export <in.md> <out.pdf> [options].`
If item 10 is taken too, the `-…` case derives the output instead of failing; the style-word case
stays an error.

**Risk.** A PDF deliberately named `--x.pdf` or `modern` needs `./--x.pdf` or `modern.pdf`.

## 3. The OS reason in every file error

**Convention.** GNU §4.2: "Include the system error text (from `strerror`, or equivalent) in every
error message resulting from a failing system call, as well as the name of the file if any … Just
'cannot open foo.c' or 'stat failed' is not sufficient." clig *Errors* gives the same example:
"Can't write to file.txt. You might need to make it writable by running 'chmod +w file.txt'."

**Now.** Linux names the file but never the reason:

```text
$ rayomd --export missing.md out.pdf    → Error: could not read input Markdown file: missing.md     exit=3
$ rayomd --export unreadable.md out.pdf → Error: could not read input Markdown file: unreadable.md  exit=3   (mode 000)
$ rayomd --export somedir out.pdf       → Error: could not read input Markdown file: somedir        exit=3
$ rayomd --export a.md nodir/out.pdf    → Error: could not write PDF file: nodir/out.pdf            exit=12
$ rayomd --export a.md ro/out.pdf       → Error: could not write PDF file: ro/out.pdf               exit=12  (mode 555)
$ rayomd --export a.md isdir.pdf        → Error: could not write PDF file: isdir.pdf                exit=12  (a folder)
```

Messages at `main_cli.cpp:545,556,576` (and `923`, `RunBookExport` through `book.cpp`). The
pattern to copy is already there: `--batch` says
`Error: input folder is not a readable directory: nosuch (does not exist)` (observed), through
`Reason()` (`main_cli.cpp:64-67`), `IsDirectoryPortable` (`:231-244`) and `RayoMd::File::ErrorText`
(`path.cpp:754-773`, `strerror` with Win32 codes mapped).

**Change.** A helper in each CLI, called only on failure:

```cpp
// Why `path` could not be read: what stat says, else the failed read's errno.
std::string ReadFailure(const Path& path, int readError) {
    RayoMd::File::FileStatus status;
    int code = 0;
    if (!RayoMd::File::StatusOf(path, status, &code)) return RayoMd::File::ErrorText(code);
    if (status.type == RayoMd::File::FileType::Directory) return "is a folder";
    if (status.size > (uint64_t)kMaxMarkdownInputBytes) return "larger than 128 MiB";
    return RayoMd::File::ErrorText(readError);
}
```

For writes, `errno` right after `WriteAll` fails is `open(2)`'s (`ENOENT` for a missing folder,
`EACCES`, `EISDIR`; `file_io.cpp:254-256`), so `Reason(ErrorText(errno))` is enough. On Windows
`GetLastError()` after `CreateFileW` (`main_windows_cli.cpp:110,129`) through the same `ErrorText`.
Result: `Error: could not write PDF file: nodir/out.pdf (No such file or directory)`.

**Risk.** None for PDFs or speed (error path). `strerror` is already linked by `ErrorText`. The tests
match the prefix (`verify_cli.py:810,822`); rayomd-mcp shows the first paragraph of stderr
(`rayomd-mcp/src/server.ts:180-183`), so it gains the reason too.

## 4. Windows: errors on stderr, no silent failures

**Convention.** clig *The Basics*: "Send messaging to stderr. Log messages, errors, and so on should
all be sent to stderr. This means that when commands are piped together, these messages are displayed
to the user and not fed into the next command." "Return zero exit code on success, non-zero on
failure … Map the non-zero exit codes to the most important failure modes."

**Now** (read from `main_windows_cli.cpp`; not run):

- **Errors on stdout.** `WriteStdoutLine` (`:833-839`) carries the argument errors (`:1235,1245,1269,
  1273,1277,1285,1359,1362,1387`), the read error of `--export` (`:1418`), book and linked-note errors
  (`:515,519,531,545`), batch errors and summaries (`:725,758,766-771,783`), `--stdin` (`:865`) and
  `--inspect-source`/`--recover-source` errors (`:1145,1150,1166,1171,1176`). Linux sends all of these
  to stderr (`PrintError`, `main_cli.cpp:59-62`). Only "unknown command" and `--serve --json` errors
  use `WriteStderr` on Windows (`:1258,1322-1331`).
- **No `--help` hint** after argument errors except "unknown command" (`:1258`); Linux adds it to every
  one (`main_cli.cpp:1041-1044`).
- **Exits with no message at all:** wrong arity of `--stdin-batch` (`:1303-1306`), `--serve`
  (`:1336-1339`) and `--bench` (`:1372-1375`); an output folder that cannot be made (`:778,842,874,1052`);
  unreadable stdin (`:844,877`); an unreadable `--bench` input (`:1055`); a failed build or write in
  `--export` and `--stdin` (`:1422-1425,870`, where Linux prints `ExportFailure`, `main_cli.cpp:511-529`,
  with the theme's font paths for exit 17).
- **`--serve` exit code.** `return failures == 0 ? 0 : 10 + GetNativePdfLastError();` (`:923,930`).
  `g_nativePdfLastError` is set by builds only (`:317`), so a session whose failure was an unreadable
  input (3) or an unwritable PDF (12) ends with **10**, a code the [[CLI Reference]] does not list,
  which says at line 212 that Windows "ends with the last error's code, as on Linux" (Linux:
  `main_cli.cpp:797-812`). [INFERENCE] from the code.
- `--batch` makes the output folder before it checks the input folder (`:778` before `:781`); Linux
  checks the input first (`main_cli.cpp:708-715`).

**Who it hurts.** rayomd-mcp, which runs `rayomd.exe` on `win32-x64`
(`rayomd-mcp/src/client/releases.ts:7`), builds its error from `result.stderr`
(`rayomd-mcp/src/server.ts:389,434`): on Windows a failed `--book` or `--recover-source` reports
"rayomd failed (exit code 3)" without the reason [INFERENCE]. Any `rayomd.exe … > list.txt` script
gets errors in its data.

**Change.** In `main_windows_cli.cpp` only: one `WriteError(text)` (stderr, with the newline) used for
every `Error:` line; `kHelpHint` after each argument error, as Linux; a message at each silent exit
mirroring Linux's text; `--serve` keeping `lastResult` as Linux does; `RunBatchExport` checking the
input folder first.

**Risk.** Mechanical, `src/win32` only. CI runs `verify_cli.py` on `rayomd.exe` (`ci.yml:97`), whose
`run()` merges stderr into stdout (`verify_cli.py:22-28`), so its checks still see the messages.

## 5. Warnings for failed images, and both warnings on Windows

**Convention.** clig *Output*: "If you change state, tell the user … particularly if the result
doesn't directly map to what the user requested." clig *Errors*: "Catch errors and rewrite them for
humans."

**Now.**

```text
$ cat img.md
# Img

![alt](missing.png)

![u](http://example.com/x.png)
$ rayomd --export img.md img2.pdf
exit=0                                   (nothing printed)
$ rayomd --batch . rep2 --report=-
… {"input":"./img.md",…,"missing_characters":0,"failed_images":2}
```

The engine counts them (`BuildResult::failedImages`, `include/rayomd/tiny_pdf.h:117-118`: standalone
images only), and only the batch/serve report shows it (`main_cli.cpp:660,865`). The README promises
"Missing or unsupported images … degrade to readable fallbacks instead of failing the export"
(`README.md:639-640`); the exit code should stay 0, but the user is never told. The skill for agents
has to send them to the report to find out (`skills/rayomd/SKILL.md:199`).

On Windows neither warning exists: there is no `WarnMissingCharacters` in `main_windows_cli.cpp`, and
its book path drops the count (`:511-523`). rayomd-mcp parses the glyph count from stderr
(`rayomd-mcp/src/server.ts:391`), so on Windows it always reads 0 [INFERENCE]. README line 148 says
"Every feature below works the same from both command lines".

**Change.** Next to `WarnMissingCharacters` (`main_cli.cpp:437-447`), called where it is (`:542,574`):

```text
Warning: img.md: 2 image(s) could not be loaded and show their alt text (a missing or unreadable file,
a local image outside the input's folder without --allow-unsafe-local-images, or an http(s) image
without --allow-url-images).
```

One `fwrite`, as the existing warning, so batch workers do not mix lines. Port both warnings to
`main_windows_cli.cpp` (`ExportNativePdf`, `ExportNativeFileWithBufferResult`, `WriteBookPdf`).

**Risk.** New stderr text; the MCP's glyph regex is unaffected. Inline images (inside a paragraph) are
not counted by the engine, so the warning undercounts them; say "image(s)" only for what is counted.

## 6. Help: environment, exit status, where to go

**Convention.** clig *Help*: "Provide a support path for feedback and issues. A website or GitHub link
in the top-level help text is common." and "In help text, link to the web version of the
documentation." GNU §4.8.2: "Near the end of the `--help` option's output, please place lines giving
the email address for bug reports, the package's home page". clig *Environment variables*: they are
part of the interface ("Subcommands, arguments, flags, configuration files, environment variables:
these are all interfaces", [clig, Future-proofing](https://clig.dev/#future-proofing)).

**Now.** `help.h:49-161` names `$XDG_CACHE_HOME` (image cache, `:153-155`) but not the variables a user
is told to set when text is missing: `RAYOMD_FONT` and `RAYOMD_FALLBACK_FONT` (read at
`tiny_pdf.cpp:609-620,14322-14330`) appear only inside the warning (`main_cli.cpp:444`) and the PDF/A
error (`:526`). No exit codes and no URL in the help; the README points to the wiki for exit codes
(`README.md:616-617`). The wiki's table (`CLI-Reference.md:198-217`) lacks `1`, which `--doctor`
returns when a check fails (`main_cli.cpp:1029-1030`; observed `status=failed`, exit 1).
(`RAYOMD_PROFILE` is read only by `-DRAYOMD_ENABLE_PROFILING=ON` builds, `CMakeLists.txt:26`; it stays
out of the help.)

**Change.** Before "Examples:" in `help.h`, laid out by `LayOutHelp` (widths checked: 74, 58, 74, 69,
76 and 52 columns):

```text
Environment:
  RAYOMD_FONT=FILE               The font embedded for Unicode text (.ttf,
                                 .otf, .ttc); also --pdfa's
  RAYOMD_FALLBACK_FONT=FILE      A font for the characters the first lacks

Exit status: 0 done, 2 bad arguments, 3 input not read, 12 output not
  written, 10-18 export errors, 30-34 --recover-source (wiki: CLI Reference)
Docs and issues: https://github.com/Butterski/rayomd
```

And a row `1` (`--doctor`: a check failed) in [[CLI Reference]].

**Risk.** About 300 bytes of strings in each binary [INFERENCE]. `verify_cli.py:616` keeps the width.

## 7. `-` for standard output

**Convention.** POSIX 12.2 Guideline 13: "For utilities that use operands to represent files to be
opened for either reading or writing, the '-' operand should be used to mean only standard input (or
standard output when it is clear from context that an output file is being specified) or a file named
-." clig *Arguments and flags*: "If input or output is a file, support `-` to read from stdin or write
to stdout. This lets the output of another command be the input of your command and vice versa,
without using a temporary file." Converters: pandoc "pdf output will not be directed to stdout unless
forced with `-o -`" ([MANUAL, --to](https://pandoc.org/MANUAL.html#option--to)) and "If FILE is `-`,
output will go to stdout" ([--output](https://pandoc.org/MANUAL.html#option--output)); typst "Use `-`
to write output to stdout" (`args.rs:352-353`); md-to-pdf `cat file.md | md-to-pdf > path/to/output.pdf`.

**Now.**

```text
$ rayomd --stdin - < a.md            → exit 0, writes a file named "-.pdf", nothing on stdout
$ rayomd --stdin - < a.md | head -c 8 → (empty), exit 0
$ rayomd --export a.md /dev/stdout    → Error: could not write PDF file: /dev/stdout.pdf   exit=12
$ rayomd --export - out.pdf           → Error: could not read input Markdown file: -       exit=3
```

So the container image (`README.md:604-611`) needs a volume even for `--stdin`; with `-` it would not:
`docker run --rm -i ghcr.io/butterski/rayomd --stdin - < in.md > out.pdf` [INFERENCE].

**Change.** In `--export` and `--stdin`, an output of exactly `-` skips the `.pdf` suffix and writes the
buffer to file descriptor 1 (Linux `write(STDOUT_FILENO, …)` loop; Windows `WriteFile` on
`GetStdHandle(STD_OUTPUT_HANDLE)`, which is byte-exact), after `fflush(stdout)`. When stdout is a
terminal (`isatty(1)`; Windows `GetFileType == FILE_TYPE_CHAR`), refuse as pandoc does:
`Error: a PDF is not written to a terminal; redirect it (> out.pdf).`, exit 2. Relative images still
resolve from the input's folder. `--export -` as *input* can point to `--stdin` in its error message
rather than add a second way to read stdin.

**Risk.** Warnings stay on stderr, so the PDF stream stays clean. Not for `--book`, which finds its
output by the `.pdf` extension (`main_cli.cpp:1159-1161`).

## 8. Suggest the nearest flag

**Convention.** clig *Help*: "If the user did something wrong and you can guess what they meant,
suggest it." and, against doing it silently: "if you change what the user typed, they won't learn the
correct syntax." clig *Arguments and flags* allows values both ways ("`--file foo.txt`, or
`--file=foo.txt`"), so the space form is a natural slip.

**Now** (all exit 2, observed):

```text
$ rayomd --exprot a.md out.pdf          → Error: unknown command '--exprot'.
$ rayomd --export a.md out.pdf --page-number → Error: unrecognized export option '--page-number'
$ rayomd --export a.md out.pdf --theme t.theme → Error: unrecognized export option '--theme'
$ rayomd --export a.md out.pdf --toc-depth 2   → Error: unrecognized export option '--toc-depth'
$ rayomd --export a.md out.pdf elegent  → Error: unrecognized export option 'elegent'
$ rayomd --toc --export a.md out.pdf    → Error: unknown command '--toc'.
$ rayomd a.md out.pdf                   → Error: unknown command 'a.md'.
```

(each followed by the `--help` hint).

**Change.** One inline function in `help.h`, shared by both command lines, that reads the flag names
out of `HelpText()` itself (every `"--flag"` literal of `main_cli.cpp` is guaranteed to be in it by
`verify_cli.py:600-614`, so there is no second list to keep in step), plus the style and margin words:

- `--theme` matches `--theme=FILE` up to `=` → "`--theme` takes its value after '=': `--theme=FILE`".
- Within edit distance 2 of one name → "Did you mean `--page-numbers`?" (`--exprot` → `--export`,
  `elegent` → `elegant`).
- An unknown *command* that is an export option → "options follow the command and its files:
  `rayomd --export in.md out.pdf --toc`".
- An unknown command ending in `.md`/`.markdown` → "to export it: `rayomd --export a.md a.pdf`".

Called from the three error sites (`main_cli.cpp:422,1172`; `main_windows_cli.cpp:480,1258`). It
never runs the guess, as clig advises.

**Risk.** Error path only; about 1 KB of code [INFERENCE]. Windows builds the same text from `wchar_t`
arguments through `WideToUtf8`.

## 9. Standard input at a terminal, and empty input

**Convention.** clig *Help*: "If your command is expecting to have something piped to it and stdin is
an interactive terminal, display help immediately and quit. This means it doesn't just hang, like
`cat`. Alternatively, you could print a log message to stderr." clig *Robustness*: "Print something to
the user in <100ms."

**Now.** Run under a real pty (Python `pty.fork`):

```text
$ rayomd --stdin tty.pdf      (stdin a terminal) → no output after 3 s, still running
$ rayomd --serve srv          (stdin a terminal) → no output after 3 s, still running
$ rayomd --stdin empty.pdf < /dev/null           → exit 0, a 1,032-byte PDF with no text
```

So `cat missing.md | rayomd --stdin out.pdf` gives a blank PDF and exit 0 (without `pipefail`) after
`cat`'s own error.

**Change.** When stdin is a terminal (`isatty(0)`; Windows `GetFileType(GetStdHandle(STD_INPUT_HANDLE))
== FILE_TYPE_CHAR`): one stderr line, `Reading Markdown from standard input; end it with Ctrl-D.`
(Windows: "Ctrl-Z, then Enter"), and for `--serve`/`--stdin-batch` "one path a line; quit ends it".
Typing a note by hand keeps working. Empty `--stdin` input: `Warning: standard input was empty; the PDF
has no text.`, exit 0.

**Risk.** None for pipes (no line printed).

## 10. A default output name

**Convention.** typst makes the output optional and derives it: `Output::Path(path.with_extension("pdf"))`
(`compile.rs:132-144`; `pub output: Option<Output>`, `args.rs:365`). md-to-pdf: "The pdf is generated
into the same directory as the source file and uses the same filename (with `.pdf` extension) by
default." GNU §4.8 prefers operands as inputs only: "any output files would be specified using
options".

**Now.** `--export a.md` → `Error: --export requires <input.md> <output.pdf>.`, exit 2 (observed;
`main_cli.cpp:1143`).

**Change.** `--export in.md` with nothing after it, or with an option next (`--export in.md --toc`,
after item 2), writes `in.pdf` beside the input (`ReplaceExtension`, as `PdfNameForMarkdown` does,
`main_cli.cpp:448-452`). Refused when the derived path is the input (an input already named `.pdf`).
Help: `--export <in.md> [out.pdf]`. A bare `rayomd notes.md` is *not* proposed: see Out of scope.

**Risk.** Overwrites `in.pdf` without asking, as typst and md-to-pdf do; `--export` already overwrites
an explicit output.

## 11. A PDF given as the Markdown input

**Convention.** clig *Arguments and flags*: "Consider whether there are non-obvious ways to
accidentally destroy things."

**Now.** The `.pdf` suffix already protects Markdown (`--export a.md a.md` writes `a.md.pdf`,
observed), but not a PDF:

```text
$ rayomd --export report.pdf report.pdf   → exit 0; report.pdf replaced: 1324 -> 3264 bytes
$ rayomd --export report.pdf report.md    → exit 0; writes report.md.pdf (arguments swapped)
```

Both read the PDF's bytes as Markdown (the only sign on this host was the glyph warning about its
binary bytes).

**Change.** After the read (`main_cli.cpp:555`, `main_windows_cli.cpp:679,1417`) and for `--stdin`:
input that starts with `%PDF-` → `Error: report.pdf is a PDF, not Markdown (input and output
swapped?)`, exit 3. No Markdown document starts with those bytes in practice.

**Risk.** One 5-byte compare per export.

## 12. `.PDF` on Linux

**Now.** `rayomd --export a.md OUT.PDF` writes `OUT.PDF.pdf` (observed): `ExtensionOf(outputPath) !=
".pdf"` is case-sensitive (`main_cli.cpp:1091,1147`; `ExtensionOfPath` returns the bytes,
`path.cpp:130-134`), while Linux `--book` lowers it (`:1161`) and Windows compares with `_wcsicmp`
(`main_windows_cli.cpp:1294,1407`).

**Change.** `Lower(std::string(ExtensionOf(...)))` at both sites.

## 13. Say when `RAYOMD_FONT` cannot be used

**Now.** `RayoMD` tries the variable and falls back silently (`tiny_pdf.cpp:620-622`):

```text
$ RAYOMD_FONT=/nonexistent rayomd --export cjk.md cjk2.pdf
Warning: cjk.md: 4 character(s) have no glyph in the fonts found … or set RAYOMD_FONT or
RAYOMD_FALLBACK_FONT to a .ttf, .otf or .ttc file.
exit=0
```

The user who set it is told to set it.

**Change.** In the glyph warning and in the exit-18 PDF/A message (`main_cli.cpp:437-447,525-527`), when
`RAYOMD_FONT` or `RAYOMD_FALLBACK_FONT` is set and `StatusOf` finds no regular file there, add
"RAYOMD_FONT=/nonexistent: No such file or directory". Cold path only. Both CLIs.

## 14. Batch: which files, and saying when there were none

**Convention.** clig *Output*: "Display output on success, but keep it brief … It's rare that printing
nothing at all is the best default behavior."

**Now.** `CollectMarkdown` takes a name whose extension is exactly `.md` (`batch_report.cpp:229-232`):

```text
$ ls in        → a.md  b.markdown  c.txt  D.MD
$ rayomd --batch in out ; ls out   → exit 0, a.pdf only
$ rayomd --batch empty out3        → exit 0, nothing printed, out3 empty
```

On Windows `README.MD` is a common spelling and is skipped too [INFERENCE] (same `CollectMarkdown`).
Linux's `RunBatchExport` has no duplicate-output check (`main_cli.cpp:722-741`), which Windows has
(`main_windows_cli.cpp:789-799`); it is not needed today, but is once two extensions map to one PDF.

**Change.** Accept `.md` and `.markdown` in any letter case (`.txt` stays out: not Markdown by name);
add Linux's duplicate check; when no file matched, `Warning: no Markdown files (.md, .markdown) in
empty`, exit 0.

**Risk.** Compatibility: an existing batch converts more files. Touches `src/common`.

## 15. A man page from the help

**Convention.** clig *Documentation*: "Consider providing man pages … many users will reflexively check
`man mycmd` as a first step".

**Now.** `packaging/arch/rayomd/PKGBUILD:30-35` installs `/usr/bin/rayomd`, LICENSE, NOTICE and the
README; `man rayomd` finds nothing.

**Change.** `help2man --no-info --name="Markdown to PDF" ./build/rayomd > rayomd.1` in `build()`,
installed to `/usr/share/man/man1`, `help2man` in `makedepends`. It needs `--help` and `--version` on
stdout with exit 0, which RayoMD does (`verify_cli.py:605-608`). Zero bytes in the binary; the page
follows the help, so it cannot drift. [INFERENCE] that help2man turns the "Commands:"/"Output:"
headings into sections.

## 16. Trifles

- `--` (POSIX Guideline 10): `--export a.md out.pdf --` → `unrecognized export option '--'`, and
  `--export -- a.md out.pdf` reads a file named `--` (observed). Since operands are positional,
  names starting with `-` already work (`--export -dash.md dash.pdf`, exit 0, observed), so `--` is
  only needed as a no-op: accept it in `ParseExportOptions`.
- `--bench a.md bout abc` runs one iteration, exit 0 (`std::atoi`, `main_cli.cpp:1131`;
  `_wtoi`, `main_windows_cli.cpp:1380`); refuse a count that is not a positive number.

## Already good

- **Help and usage.** `--help`/`-h` print on stdout, exit 0; no arguments prints it on stderr, exit 2
  (`main_cli.cpp:1057-1072`; tested by `verify_cli.py:604-616`). GNU §4.8.2 and clig *Help* met. The
  help leads with commands and ends with examples (`help.h:157-161`).
- **Argument errors** are one line and a pointer to `--help` on stderr, exit 2 (`main_cli.cpp:1041-1044`;
  observed for every case in item 8), as clig's "Signal-to-noise ratio is crucial" asks.
- **Value errors** say what is allowed: `--toc-depth=9` → `--toc-depth must be 1 to 6` (observed);
  `--page-size` lists every form (`main_cli.cpp:392-393`).
- **`--version`** prints `rayomd 5.3.0` on stdout, exit 0 (`main_cli.cpp:1066`): GNU §4.8.1's first line
  ("the version number proper starts after the last space"). GNU's copyright and licence lines are best
  left out: `verify_cli.py:568,761` read the version as the last word of the whole output.
- **Streams on Linux.** Errors and warnings on stderr; data on stdout (`--report=-`, the `--serve`
  OK/ERR lines, `--inspect-source`), as clig *The Basics* asks (`main_cli.cpp:59-62,805-806`;
  observed `--report=-` JSON on stdout).
- **Exit codes** are distinct per failure mode and documented ([[CLI Reference]] *Exit codes*), as clig
  asks. Renumbering to sysexits would break callers for no gain: FreeBSD itself says the interface "has
  been deprecated and is retained only for compatibility. Its use is discouraged."
- **Error format.** `Error: …` lines rather than GNU §4.4's `program: message`; rayomd-mcp strips
  `Error: ` (`server.ts:181`), so this stays.
- **The input is safe from `--export`.** The output always ends in `.pdf` (`main_cli.cpp:1147`), so
  `--export a.md a.md` writes `a.md.pdf` (observed); a failed build leaves the old PDF, since the file
  is written only after a successful build (`main_cli.cpp:537-547`).
- **`--recover-source` never overwrites**: `--recover-source emb.pdf a.md` → `Error: destination already
  exists: a.md`, exit 34 (observed); exclusive create and link (`main_cli.cpp:118-175`).
- **Batch into its own folder** (`--batch in in`) is safe: only `.md` files are read, PDFs written beside
  them (observed). `--stdin-batch` refuses two inputs with one output (`main_cli.cpp:761-766`).
- **Warnings for humans.** The glyph warning names the file, the count, fonts to install and the
  variables to set (observed), clig's "Catch errors and rewrite them for humans".
- **XDG.** The image cache follows `$XDG_CACHE_HOME`, else `~/.cache` (`main_cli.cpp:462-475`), and the
  help says so (`help.h:153-155`).
- **Silence on success** for `--export` and `--batch`, the Unix tradition clig describes ("when nothing
  is wrong, UNIX commands display no output"); a one-shot export takes about a millisecond, so no
  progress output is needed.

## Out of scope

- **A bare `rayomd notes.md`.** GNU §4.8 favours operands as inputs, but RayoMD's grammar is
  command-first with positional style and margin words (`help.h:51`): `rayomd notes.md modern` next
  to `rayomd --export …` would be a second syntax, which clig says to adopt only intentionally and to
  "document both syntaxes". Item 8's hint teaches the existing one; item 10 gives the short form inside
  it.
- **`-o/--output`** (GNU §4.8: "try to provide an option as another way"). clig accepts two positional
  arguments for "a common, primary action … For example, `cp <source> <destination>`"; a second way to
  name the output adds surface without a new capability.
- **Options before the command, short flags and grouping** (POSIX Guidelines 3-5, 9, GNU's getopt
  permutation). A rewrite of the parser for both CLIs; item 8 points the user to the right order
  instead.
- **`--quiet`/`--verbose`** ([GNU Option Table](https://www.gnu.org/prep/standards/html_node/Option-Table.html),
  pandoc [--quiet](https://pandoc.org/MANUAL.html#option--quiet)). On success RayoMD prints nothing, so
  `--quiet` could only hide warnings, which `2>/dev/null` does; there is nothing to make verbose.
- **`--fail-if-warnings`** (pandoc [--fail-if-warnings](https://pandoc.org/MANUAL.html#option--fail-if-warnings)).
  Useful in CI, but the `--report` JSON already gives `missing_characters` and `failed_images` per
  document; a new flag and exit code for it can wait for a request.
- **Shell completions.** A bash, zsh, fish and PowerShell list of flags kept beside the parser; a second
  source of truth for a tool whose help fits one screen. A man page (item 15) has no such cost.
- **Prompts before overwriting the output PDF.** clig: "Never require a prompt", and `cp`-like tools
  overwrite their destination; the input is already protected (item 11 closes the one hole).
- **Atomic output on Linux.** `WriteAll` overwrites in place to save about 0.1 ms per export
  (`file_io.cpp:250-253`); Windows writes a temporary file and renames it (`main_windows_cli.cpp:233-243`).
  A Ctrl-C in the microseconds of the write could leave a mixed file; a documented trade-off, not a CLI
  change.
- **Config files, `.env`, colour, `NO_COLOR`, pagers, spinners, a watch mode, network services,
  plugins.** Either RayoMD has nothing for them to act on (no colour, no long runs), or they drift from
  a one-binary converter (the GUI and the MCP server live in their own repositories).
- **Extra `--version` lines** (GNU §4.8.1 copyright and licence): see *Already good*.

## Sources

**Conventions**

- <https://clig.dev/> (sections The Basics, Help, Documentation, Output, Errors, Arguments and flags,
  Robustness, Future-proofing, Environment variables)
- <https://www.gnu.org/prep/standards/html_node/Semantics.html> (§4.2)
- <https://www.gnu.org/prep/standards/html_node/Errors.html> (§4.4)
- <https://www.gnu.org/prep/standards/html_node/Command_002dLine-Interfaces.html> (§4.8)
- <https://www.gnu.org/prep/standards/html_node/_002d_002dversion.html> (§4.8.1)
- <https://www.gnu.org/prep/standards/html_node/_002d_002dhelp.html> (§4.8.2)
- <https://www.gnu.org/prep/standards/html_node/Option-Table.html>
- <https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html> (12.2, Guidelines 10 and 13)
- <https://man.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3>

**Converters**

- <https://pandoc.org/MANUAL.html#using-pandoc>, [#option--output](https://pandoc.org/MANUAL.html#option--output),
  [#option--to](https://pandoc.org/MANUAL.html#option--to), [#exit-codes](https://pandoc.org/MANUAL.html#exit-codes)
- <https://github.com/typst/typst/blob/main/crates/typst-cli/src/args.rs> (lines 348-365, 863-887)
- <https://github.com/typst/typst/blob/main/crates/typst-cli/src/compile.rs> (lines 132-144)
- <https://github.com/simonhaenisch/md-to-pdf#readme>

**RayoMD and its callers**

- `Butterski/rayomd` at `4ff413c`: `src/cli/main_cli.cpp`, `src/cli/help.h`,
  `src/win32/main_windows_cli.cpp`, `src/common/batch_report.cpp`, `src/common/file_io.cpp`,
  `src/common/path.cpp`, `src/core/tiny_pdf.cpp`, `tests/verify_cli.py`, `.github/workflows/ci.yml`,
  `packaging/arch/rayomd/PKGBUILD`, `README.md`
- `Butterski/rayomd-mcp` at `61370a3`: `src/server.ts`, `src/client/run.ts`, `src/client/releases.ts`
- [[CLI Reference]]
