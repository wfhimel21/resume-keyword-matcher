# Resume Keyword Matcher

A static, browser-based resume keyword matcher designed for GitHub Pages.

## Features
- Upload a PDF resume.
- Paste a job description.
- Compare keywords and show matched/missing terms.
- Detect email addresses, Indian-style 10-digit phone numbers (optionally +91), and common date formats.
- PDF text is processed in the browser; the site does not upload the resume to a server.

## Run locally
Open `index.html` in a browser with internet access. The PDF.js library is loaded from cdnjs, so an internet connection is needed. If your browser blocks module loading from a local file, use VS Code Live Server or run `python -m http.server 8000` in this folder and open `http://localhost:8000`.

## Publish with GitHub Pages
1. Sign in to GitHub and create a **new public repository**, for example `resume-keyword-matcher`.
2. Extract this ZIP on your computer.
3. In the repository, choose **Add file → Upload files** and upload `index.html` and `README.md` (not the ZIP itself).
4. Commit the files to the `main` branch.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main** and folder **/(root)**, then click **Save**.
8. Wait for GitHub Pages to publish. Your site URL will usually be:
   `https://YOUR-USERNAME.github.io/resume-keyword-matcher/`
9. If you update the site, commit the changed files; Pages will redeploy automatically.

## Important technical note
GitHub Pages hosts static files. It cannot run your Python script, install spaCy, or execute `spacy-layout` on the server. This version implements the PDF text extraction and matching in JavaScript using PDF.js, so it can run as a static site. It does not use spaCy's layout-aware extraction. Scanned PDFs that contain only images need OCR, which is not included in this version.

## Customization
- Edit the title, colors, and layout in the `<style>` section of `index.html`.
- The keyword extraction is intentionally simple: it selects frequent non-stopwords from the job description and combines them with optional custom keywords. For a stronger matcher, add curated skills/phrases or use a backend API.
