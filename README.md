# One-page Portfolio

Open `index.html` in a browser to view the site. Edit the content in `index.html`, `styles.css`, and `script.js` to customize the portfolio.

Files added:
- `index.html` — main page
- `styles.css` — styles
- `script.js` — small interactions
- `resume.html` — printable resume (use browser Print → Save as PDF)
- `.github/workflows/gh-pages.yml` — deploy workflow for GitHub Pages

Deploy to GitHub Pages:

1. Ensure your default branch is `main` and push this repository to GitHub.
2. GitHub Actions will run the `gh-pages.yml` workflow on pushes to `main` and publish the repository root to GitHub Pages.
3. In the repository Settings → Pages, set the source to the `gh-pages` branch if required (the action creates/updates it).

Notes:
- The `resume.html` page includes a "Download PDF" button that opens the browser print dialog so you can save it as a PDF.
- If you prefer an actual `resume.pdf` file, add it to the repo root and link from `index.html` or `resume.html`.



