# Right-to-Left Text Research 2026-12-23

What it takes to set Persian, Arabic, Hebrew and Urdu in a PDF without a browser or a shaping library, for
[issue #67](https://github.com/Butterski/rayomd/issues/67): the order of letters in a line, how letters join, what fonts hold,
how a PDF should store such a line so that it can still be searched and copied, and how a page is laid out from the right. Rules
come from the standards, numbers were measured. What RayoMD does with it is in
[`native_rtl.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_rtl.md).

![The same Markdown in 6.2.1, letters unjoined and from the left, and now, from the right](images/right-to-left-before-and-after.png)

## The short answer

1. **Order**: the Unicode Bidirectional Algorithm, all of it, isolates included [UAX9]. Inline code, formulas, notes and links need
   an isolate or a sign's class, or `--toc` reads `toc--` in a Persian sentence.
2. **Letters**: the font's own OpenType tables (GSUB, GPOS, GDEF) [OT]. Unicode's old presentation forms are enough for DejaVu
   Sans, but 16 to 18 % of Persian words come out different in today's Noto fonts and 35 % in Vazirmatn.
3. **The PDF**: each line in the order it is seen, one code for each character, each mapped to that one letter as it was written,
   letters with their marks drawn as one glyph. No ActualText, no `/Direction`. Of 20 ways tried it is the one most readers copy right.
4. **The page**: what a browser does with `dir="auto"`, with three differences that paper asks for ([The page](#the-page)).

## The order of a line

The algorithm gives each character a level: even ones run from the left, odd ones from the right. Lines are broken in the order
the text is read, then each line is put in the order it is seen [UAX9, 3.4]. The current revision is 52 (Unicode 18.0.0,
2026-09-01); the order it asks for has not changed since isolates came with Unicode 6.3 and the bracket rules of 8.0. RayoMD's
code gives the results of all 770,241 cases of `BidiTest.txt` and all 91,707 of `BidiCharacterTest.txt` [UCD].

What a right-to-left paragraph does to small things, measured in Chromium 156. The last column is the same text set apart (an
isolate, HTML's `<bdi>` or `dir="ltr"`):

| Written | Seen in a right-to-left paragraph | Set apart |
|---|---|---|
| `10/20`, `2026-12-23`, `12-15` | unchanged | |
| `3 / 10` | `10 / 3` | |
| `-5`, `10%`, `$20` | `5-`, `%10`, `20$` | |
| `` `a.b()` `` | `()a.b` | `a.b()` |
| `` `--toc` `` | `toc--` | `--toc` |
| `C++` | `++C` | `C++` |
| `[Hello world!](x)` | `!Hello world` | `Hello world!` |

So RayoMD sets inline code and links without a letter from the right apart, and keeps the signs of `C++`, `C#` and `.NET` at their
word, which the algorithm's rules for higher protocols allow [UAX9, HL3]. Numbers with `%`, `-` and `$` stay as every browser shows them.

Persian digits (U+06F0 to U+06F9) and Arabic-Indic ones (U+0660 to U+0669) are different classes, so the signs beside them move
differently; a phone number `+98 21 1234-5678` behind an Arabic letter is seen as `5678-1234 21 98+`. That is the algorithm's answer, not
a fault. `&lrm;` before the number keeps it together.

## Letters

Arabic letters join by their neighbours: a letter has up to four forms, a zero-width non-joiner (U+200C, `&zwnj;`) keeps two apart, and
marks do not count [TUS, 9.2]. The forms are only the start. What fonts do with them, by the share of distinct words that come
out wrong when a kind of table is left out:

| Left out | DejaVu Sans | Noto Naskh Arabic 2.021 | Vazirmatn 33 | Noto Nastaliq Urdu 4 | What one sees |
|---|---:|---:|---:|---:|---|
| Single substitutions | 95 % | 49 % | 95 % | 88 % | letters do not join |
| One glyph into several | – | 97 % | – | 95 % | no dots |
| Ligatures | 3 %, vocalised 29 % | vocalised 7 % | 4 %, 29 % | 0.1 % | no lam-alef |
| Chained contexts | – | 42 % | 12 % | 86 % | wrong widths, Nastaliq unusable |
| Marks to letters | 3 %, vocalised 100 % | 88 % | 1 %, 100 % | 83 % | dots and vowel signs in the wrong place |
| Cursive attachment | – | – | – | 91 % | Nastaliq falls apart |

("Vocalised": the Quran's text with its vowel signs. The others: words of the Universal Declaration of Human Rights in Persian, in Urdu for
Nastaliq.) Newer Noto fonts take letters apart into a body and its dots, so an engine that stops after joining forms and ligatures
draws them without dots.

The rest of the rules:

- **Stages**: composition first, then the forms one after another, then required ligatures, contexts, ligatures; positions last, and
  marks lose their width after that. This is HarfBuzz's order [HB, `hb-ot-shaper-arabic.cc`]; Microsoft's description [MS] differs in two features.
- **Order of marks**: shadda goes before the vowel sign, whichever was typed first. Sorting by Unicode's plain combining classes
  puts it after, and 23 % of the words of a vocalised text go wrong. UAX #53 says the same [UAX53].
- **Fonts without tables** (Arial of 2000): Unicode's presentation forms, and marks placed by the letters' boxes.
- **Words can be shaped alone.** In DejaVu, Noto Naskh, Noto Sans Arabic, Vazirmatn, FreeSerif, Noto Sans Hebrew and Liberation nothing
  changes; Amiri and Noto Nastaliq kern across blanks (at most 2.3 % of a line's width).

RayoMD's own engine does the lookups these fonts have (GSUB 1 to 7, GPOS 1 to 9 but for what variable fonts add) and is held to
HarfBuzz 15.2.0, glyph by glyph and to the font unit, on ten fonts.

### Which fonts have the letters

| Font | Persian and Arabic | Urdu | Hebrew | Latin |
|---|---|---|---|---|
| DejaVu Sans 2.37 | yes | without U+06C1, U+06D2, U+06D4 | with points | yes |
| Liberation Sans 2.1 | no | no | with points | yes |
| Noto Naskh Arabic, Noto Sans Arabic | yes | yes | no | no |
| Noto Nastaliq Urdu | yes | yes | no | no |
| Noto Sans Hebrew | no | no | with points | no |
| Vazirmatn, Amiri | yes | yes | no | yes |
| Arial, Times New Roman, Tahoma, Segoe UI (Windows 11) | yes [MSF] | yes [MSF] | yes | yes |

Debian and Ubuntu desktops have DejaVu and `fonts-noto-core`, Fedora Noto Sans Arabic and Vazirmatn as variable fonts, Arch what the user
installs, a container often nothing. Most Arabic fonts have no Latin letters, so a mixed line needs two fonts.

## In the PDF

A PDF stores codes at places; which text they stand for is a table beside the font (ToUnicode). For text from the right the standard
offers `/ReversedChars` and `/ActualText` [ISO, 14.8.2.3.3 and 14.9.4]. What readers make of them was measured with the issue's line, a
Persian line with brackets and numbers, Arabic with English, vocalised Arabic, Hebrew with and without points and a line of
lam-alefs, each in two fonts. Cell: lines copied exactly, of 14, and the share of their words found anywhere:

| How the line is stored | poppler 26.10 | PDFium 161 (Chrome) | pdf.js 6.5 (Firefox) | MuPDF 2.3 | PDFBox 3.0.5 |
|---|---:|---:|---:|---:|---:|
| As seen, **one code a character** (RayoMD) | 6, 93 % | 8, 99 % | 10, 83 % | 4, 83 % | 8, 96 % |
| As seen, one code a glyph, marks at places of their own | 1, 54 % | 3, 70 % | 6, 69 % | 3, 60 % | 4, 68 % |
| As seen, one code a cluster of letters | 1, 52 % | 3, 60 % | 6, 58 % | 1, 48 % | 10, 100 % |
| ActualText for each word | 0, 18 % | 0, 36 % | 2, 83 % | 0, 17 % | 10, 100 % |
| ActualText for each line | 0, 12 % | 2, 33 % | 10, 83 % | 0, 17 % | 6, 76 % |
| In reading order, each code at its place | 6, 93 % | 0, 24 % | 0, 57 % | 8, 100 % | 6, 71 % |

- poppler, PDFium and MuPDF look at where characters stand and turn stretches of right-to-left letters around themselves. An
  ActualText in reading order is turned with them and comes out backwards ([Chromium 582704055](https://issues.chromium.org/issues/582704055),
  assigned). The ToUnicode text of a ligature is, too ([575985355](https://issues.chromium.org/issues/575985355)).
- Files of Chromium, LibreOffice and Typst with the same lines came out at 0 or 1 lines right in poppler and PDFium: they place
  marks and dots one by one, and readers take those for new words.
- `/ViewerPreferences << /Direction /R2L >>` makes PDFium read *every* line from the right, English ones too. It is meant for the side
  of facing pages.
- Searching for a word works where copying does: `سلام`, `کلاس`, `لاله`, `می‌خواهم` are found in PDFium and MuPDF with one code a
  character, and mostly not with ActualText.
- What stays wrong whatever is stored: PDFium swaps two English words in an Arabic line and turns its brackets, pdf.js loses the
  zero-width non-joiner, poppler moves a blank at some changes of direction.

One code a character also makes the smallest file: 754 bytes of page content for 149 characters of Nastaliq, where a code a glyph with its place
takes 4,678 and ActualText 8,102.

**Tagged files** (`--pdfua`): the structure tree lists the pieces of a line as they are read, codes from the right stand in
`/ReversedChars`, and `/WritingMode /RlTb` tells the way of the document. veraPDF has no rule for any of the three; it passes PDF/UA-1 and PDF/A-3b.

## The page

Text from the right starts at the right [ALREQ, 7.2], tables "progress from right to left" [R12A], and lists, quotes and tables of contents turn
as a whole. Markdown programs decide the way of a block from its first letter:

| Program | Rule |
|---|---|
| GitHub | `dir="auto"` on headings, paragraphs and lists; not on items, quotes, tables and cells |
| VS Code | `dir="auto"` on every block |
| Obsidian | the first letter of each block, else the block before it |
| Pandoc | `dir: rtl` in the metadata; nothing is found by itself |

RayoMD takes `dir` or `lang` of the front matter, else the first letter. Inside a right-to-left document the first letter is
not enough: `HTTP (Hypertext Transfer Protocol) یک پروتکل است` is a Persian sentence, `This line mixes English with فارسی and العربية` an
English one. There the words of a block that begins with a Latin one are counted, a capitalized one half, as names are; the block runs
from the left only if more of them are Latin. EPUB, HTML, PDF, PNG and slides ask the same function. Paper differs from a browser in three things:

1. All markers of a list stand on one side. A browser hangs the number of an English item in a Persian list outside the text.
2. Lines move apart where letters need it. A browser's line grows by itself; a PDF's pitch is fixed. Noto Nastaliq needs 2.1 to 2.7 em,
   vocalised Arabic up to 1.6, plain Persian 1.1 to 1.2.
3. Underlines keep clear of letters that go below the line [ALGAP, 223].

Digits stay as they are written, and bold and slanted letters are what a browser shows. Lines are not justified, so nothing is stretched
(kashida).

## Checked against Chromium

The same Markdown as a PDF by RayoMD and as an HTML page in Chromium 156, both in DejaVu Sans: the order of the characters is the same
in thousands of random paragraphs of Persian, Arabic, Hebrew and English with code, links, numbers and brackets, also where they touch without a
blank, on pages and on slides. The one kind that differs does so on purpose: a link in Latin letters stands apart, which a browser's does not. Letters of
single words in six fonts at 96 pixels an em stand within 2 pixels of where Chromium puts them.

Not checked, for want of the programs: Adobe Acrobat, Apple Preview and screen readers.

## Sources

| Key | Source |
|---|---|
| UAX9 | [Unicode Standard Annex #9, revision 52](https://www.unicode.org/reports/tr9/tr9-52.html), the bidirectional algorithm |
| UAX53 | [Unicode Standard Annex #53](https://www.unicode.org/reports/tr53/), the order of Arabic marks |
| UCD | [Unicode Character Database 18.0.0](https://www.unicode.org/Public/18.0.0/ucd/) with its test files |
| TUS | [The Unicode Standard 18.0, chapter 9](https://www.unicode.org/versions/Unicode18.0.0/core-spec/chapter-9/), Middle East-I |
| OT | [OpenType specification](https://learn.microsoft.com/en-us/typography/opentype/spec/): GSUB, GPOS, GDEF, feature tags |
| MS | [Developing OpenType fonts for Arabic](https://learn.microsoft.com/en-us/typography/script-development/arabic) and [Hebrew](https://learn.microsoft.com/en-us/typography/script-development/hebrew) |
| MSF | [Font support in Windows](https://learn.microsoft.com/en-us/globalization/fonts-layout/font-support) |
| HB | [HarfBuzz 15.2.0](https://github.com/harfbuzz/harfbuzz/tree/ed51d202cfd0c29372d3ee056eb0dc715688a410/src) |
| ISO | [ISO 32000-1:2008](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/PDF32000_2008.pdf) |
| ALREQ, ALGAP | [Text layout requirements for the Arabic script](https://www.w3.org/TR/alreq/) and [its gap analysis](https://www.w3.org/TR/alreq-gap/), W3C |
| R12A | [Arabic](https://r12a.github.io/scripts/arab/arb.html) and [Hebrew](https://r12a.github.io/scripts/hebr/he.html) orthography notes, Richard Ishida |
| Readers | poppler [`TextOutputDev.cc`](https://gitlab.freedesktop.org/poppler/poppler), PDFium [`cpdf_textpage.cpp`](https://pdfium.googlesource.com/pdfium/+/refs/heads/main/core/fpdftext/cpdf_textpage.cpp), pdf.js [`bidi.js`](https://github.com/mozilla/pdf.js/blob/master/src/core/bidi.js) |
| Writers | Skia [`SkClusterator.cpp`](https://github.com/google/skia/blob/main/src/pdf/SkClusterator.cpp), LibreOffice [`pdfwriter_impl.cxx`](https://github.com/LibreOffice/core/blob/master/vcl/source/pdf/pdfwriter_impl.cxx), Typst's [krilla](https://github.com/LaurenzV/krilla) |
