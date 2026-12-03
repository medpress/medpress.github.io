# MedPRESS project page

Project website for **MedPRESS: A Multi-turn Benchmark for Patient-Pressure-Induced Medical Sycophancy in LLMs** (EACL 2027 Main Conference).

It's a static site (plain HTML, CSS and JavaScript, no build step), ready for GitHub Pages.

## Structure

```
index.html            the page
static/css/style.css  styles
static/js/main.js     animations, charts, leaderboard, chat demo
static/images/        figures rendered from the paper + logo
static/pdf/MedPRESS.pdf
.nojekyll             tells GitHub Pages to serve files as-is
```

## Deploy on GitHub Pages

1. Create a repository, for example `medpress` (site at `https://<username>.github.io/medpress/`),
   or `<username>.github.io` (site at `https://<username>.github.io/`).
2. Push these files to the `main` branch.
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pick `main` and `/ (root)`, then Save.
4. The site goes live after a minute or two.

## Preview locally

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Editing

- Links (paper, code, dataset) are in the hero buttons and the Resources section of `index.html`.
- Leaderboard and chart numbers are in `static/js/main.js` (arrays `M`, `turnSeries`, `topics`, `scenarios`).
- Update the BibTeX in the Citation section once the ACL Anthology entry is out.
