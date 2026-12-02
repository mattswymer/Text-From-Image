# Text From Image

A free, browser-based OCR tool for extracting editable text from images and PDFs.

**Files are processed locally in your browser.** The application does not upload document contents to an application server.

## Features

- Upload, drag and drop, or paste images from the clipboard
- Extract selectable text from PDFs with PDF.js
- OCR images and scanned PDF pages with Tesseract.js
- Process up to five files in one batch
- Edit results, copy them, or download as TXT / Markdown
- Light and dark themes
- Responsive layout for desktop and mobile

## Limits

- 20 MB per file
- Up to 5 files per batch
- Up to 30 pages per PDF
- English OCR language in the initial release

## Run locally

This is a static site. Serve the repository root with any static HTTP server.

For example, with Python:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)`.
4. Save. GitHub Pages will publish `index.html`.

No build step, account system, or server-side API is required.

## Technology

- [Tesseract.js](https://github.com/naptha/tesseract.js) — in-browser OCR
- [PDF.js](https://github.com/mozilla/pdf.js) — PDF text extraction and page rendering
- Google Fonts — DM Sans and Manrope

The first OCR run downloads the OCR engine and English language data from public CDNs. An internet connection is required for those assets. File contents are processed locally in the browser.

## Formatting notes

Selectable PDF text is extracted directly, with line breaks and reading order approximated from its text positions. Scanned PDF pages and images use OCR. Markdown exports include headings for source files and PDF pages.

OCR is best-effort. Complex tables, multi-column layouts, handwriting, and decorative typography may need manual correction. The editor is provided so users can correct the result before copying or downloading.

## License

MIT
