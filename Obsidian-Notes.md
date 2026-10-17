# Obsidian Notes

*(since 5.1)* `--dialect=obsidian` (`PdfOptions::dialect = MarkdownDialect::Obsidian`; in the
desktop app, *Markdown: Obsidian* in the options) reads a note as Obsidian shows it. The default,
`--dialect=github`, reads none of this, as GitHub shows all of it as text.

```sh
rayomd --export note.md note.pdf --dialect=obsidian
rayomd --book vault-folder vault.pdf --dialect=obsidian --toc
```

| Obsidian syntax | In the PDF |
|---|---|
| `> [!tip] Title` | A callout: a coloured bar and the title in bold in that colour. All of Obsidian's types and aliases: note, info, todo (blue); abstract, summary, tldr, tip, hint, important (cyan); success, check, done (green); question, help, faq, warning, caution, attention (orange); failure, fail, missing, danger, error, bug (red); example (purple); quote, cite (grey). A type Obsidian does not know is a note. |
| `> [!faq]` without a title | The type's name as the title: "Faq". |
| `> [!tip]-` and `> [!tip]+` | Folded or not: both are printed unfolded. |
| `> [!quote] Title` alone | A callout of only its title. |
| `> > [!bug]` inside a callout | Nested callouts, each in its own colour. |
| `==text==` | Highlighted, as `<mark>`. |
| `%%comment%%`, also over lines | Left out. |
| `[[Note]]`, `[[Note\|text]]` | A link to `Note.md` showing "Note" or "text". |
| `[[Note#Heading]]` | A link to the heading in `Note.md`, showing "Note > Heading". |
| `[[#Heading]]` | A link to the heading in this note. |
| `[[#^block]]` | Its text: block references have no target in a PDF. |
| `![[image.png]]` | The image (PNG, JPEG, SVG). |
| `![[image.png\|300]]`, `![[image.png\|300x200]]` | The image 300 pixels wide (and 200 high) when the embed has a line of its own; elsewhere at its size. |
| `![[image.png\|a cat]]` | The image with "a cat" as its alt text. |
| `![[Note]]` | A link to the note: notes are not copied in. |

In a table, `[[Note\|text]]` works as in Obsidian (the `\|` does not split the cell).

## Links between notes

In a single PDF a wiki link to another note is a link to its file (`Note.md`), as a Markdown
link `[Note](Note.md)` would be. In a book (`--book` with a folder, files or a `SUMMARY.md`),
a wiki link goes to the note's first page in the PDF, or to the heading it names: the note is
found where the link says, and otherwise by its name anywhere in the book, in any case
(`[[Setup]]` finds `guides/setup.md`), as Obsidian finds notes in a vault.

## Where the syntax is left as written

Fenced code blocks, code spans, formulas (`$…$`, `$$…$$`), the YAML front matter and the table
of contents marker `[[_TOC_]]` are left alone. Inside indented code (four spaces) the syntax is
still read: put such examples in fenced code.

## How it works

The syntax is turned into Markdown and HTML that RayoMD reads before the note is parsed, in one
pass and line for line (so the desktop app's editor and preview stay together); callouts are
read by the parser itself. Wiki links therefore follow the same URL rules as other links, and
embedded images the same local-image rules as other images. Text with thousands of unclosed
`[[`, `==` or `%%` stays linear in time. Details: `src/core/dialect.cpp` and `AGENTS.md`.
