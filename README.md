# B4MK1.github.io

Personal homepage for SWE2021 (Week 13 assignment), hosted with GitHub Pages.

Live site: https://B4MK1.github.io

## Structure
- `index.html`: page content (About, Education, Projects, Contact)
- `style.css`: styling (responsive, light/dark mode)
- `.github/workflows/pages.yml`: GitHub Actions workflow that deploys the site on every push to `main`

## Credits
Written from scratch with plain HTML and CSS; no template used. Layout inspired by a screenshot of an academic homepage design.

## Contributing
Issues and pull requests about the site's layout, accessibility, or bugs are welcome.

## Run locally

Clone the repository and open `index.html` in a browser, or run a local server:

```bash
python3 -m http.server
```

Then visit http://localhost:8000.

## Edit

- Page content is in `index.html` (one `<section>` per part).
- Styles are in `style.css`.
- Pushing to `main` redeploys the site automatically through `.github/workflows/pages.yml`.
