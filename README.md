# pdf2md

Convert PDF files to Markdown.

Extracts text and images from a PDF using `poppler-utils` (`pdftotext`,
`pdfimages`) and converts the text to Markdown with `pandoc`. Writes
`<basename>.md` (and extracts media into `<basename>_media/`); the Markdown is
also echoed to stdout. Requires `poppler-utils` and `pandoc`.

## Usage

```bash
pdf2md file.pdf                   # Write file.md beside the input
pdf2md -o output.md file.pdf      # Choose the output file
pdf2md -m custom_media_dir file.pdf
pdf2md file.pdf > another_file.md
```

## Install

```bash
uv tool install --editable .
```

## License

Copyright (C) 2026 Paul Payne. Licensed under the GNU AGPLv3 — see [LICENSE](LICENSE).
