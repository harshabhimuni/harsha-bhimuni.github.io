# Bhimuni Harsha Vardhan – Portfolio

Single-page portfolio (`harsha_portfolio.html`). `index.html` redirects to it so the site root works on GitHub Pages.

## View locally

Open `harsha_portfolio.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # http://localhost:8000
```

## Deployment

`.github/workflows/deploy-pages.yml` validates the HTML on every push and pull request and deploys `main` to GitHub Pages.
One-time setup: **Settings → Pages → Source: GitHub Actions**. The site is then live at `https://harshabhimuni.github.io/harsha-bhimuni.github.io/`.
