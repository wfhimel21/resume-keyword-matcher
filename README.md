# Contact & Date Extractor

A static website for extracting **email addresses, phone numbers and dates** from PDF and plain-text (`.txt`) files.

## What it does

- Accepts PDF and TXT files.
- Reads selectable PDF text with Mozilla PDF.js.
- Uses Tesseract.js OCR for PDF pages that do not contain a usable text layer (for example, scanned pages).
- Extracts email addresses, phone numbers and common date formats.
- Displays unique results in a table, including the page or file location where each value was found.

## Run locally

The page loads PDF.js, Tesseract.js and the English OCR data from public CDNs, so an internet connection is required. Because the page uses JavaScript modules, run it through a local web server rather than opening `index.html` directly.

With Python installed, open a terminal in this folder and run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish on GitHub Pages

1. Create a **public** repository on GitHub, for example `contact-date-extractor`.
2. Upload `index.html` and `README.md` to the root of the repository.
3. Commit the files to the `main` branch.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select branch `main` and folder `/(root)`, then click **Save**.
7. After deployment, the site will be available at `https://YOUR-USERNAME.github.io/contact-date-extractor/`.

## Privacy and limitations

- The selected document is processed in the browser; this website does not upload the document to an application server.
- The browser downloads the PDF.js/Tesseract.js libraries and OCR language data from their CDNs. An internet connection is therefore needed.
- OCR is configured for English (`eng`). Poor-quality scans, unusual fonts, rotated pages or handwriting may reduce accuracy. Always verify extracted information against the original file.
- This is a static site. It does not run Python, spaCy or a server-side OCR process.
