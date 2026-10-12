# Themes

*(after 3.1)* A theme lays a company look over a style: your font, your colours, a header and
footer with your logo, and a cover page. It is a small text file:

```ini
# acme.theme
font = fonts/AcmeSans.ttf
heading-color = #0B3D91
link-color = #0B6E4F
accent-color = #F2A900
header-left = {logo}
header-right = {title}
footer-left = {author}
footer-right = {date}
logo = acme-logo.svg
cover = yes
```

```sh
rayomd --export report.md report.pdf modern --theme=acme.theme --page-numbers
```

## Keys

| Key | Value |
|---|---|
| `font` | A TrueType font (`.ttf`, or the first face of a `.ttc`) for all text, embedded as a subset; bold and italic are drawn from it |
| `heading-color`, `link-color`, `accent-color` | `#RRGGBB` or `#RGB`; the accent colours rules and the bar beside block quotes |
| `header-left`, `header-center`, `header-right`, `footer-left`, `footer-center`, `footer-right` | Text in the top and bottom margin of every page, cut short with an ellipsis when it does not fit |
| `logo` | A PNG, JPEG or SVG image, for `{logo}` and the cover |
| `cover` | `yes` or `no`: a first page with the logo, title, subject, author and date |

Header and footer text can hold `{title}`, `{author}`, `{subject}`, `{date}` (from the YAML
front matter; the title falls back to the first heading), `{page}` and `{pages}`. A field that
is just `{logo}` shows the logo. With `--page-numbers` and no `footer-center`, the footer centre
shows `{page} / {pages}`. With a cover, `{page}` and `{pages}` count the pages after it.

Paths are relative to the theme file. Lines starting with `#` or `;` are comments, and values
may be quoted. An unknown key, a malformed colour or an unreadable theme file is an argument
error (exit code 2); a font that cannot be read is exit code 17.

Without a theme, PDFs keep their exact bytes. In the [[C++ API]] a theme is
`PdfOptions::theme` (`PdfTheme`); colours there are `0xRRGGBB`.
