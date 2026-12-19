# omar65978.github.io/portfolio

The source of [omar65978.github.io/portfolio](https://omar65978.github.io/portfolio), a single-page
portfolio for Omar Ali, frontend developer (React.js, Next.js, Angular).

Hand-written HTML, CSS and a small amount of vanilla JavaScript. No framework and no build step: the
files in this repository are the files that are served.

## Structure

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: hero, about, skills, experience, projects, certificates, contact |
| `css/style.css` | All styling, including the responsive rules |
| `js/main.js` | Scroll reveals, mobile navigation, the copy-to-clipboard email button, the toast |
| `assets/images/` | Portrait, Open Graph card, certificate scans |
| `assets/*.pdf` | The CV, in a two-page and a one-page version |
| `.github/workflows/pages.yml` | Deploys the site to GitHub Pages on every push to `main` |

## Running it locally

Any static file server works, because every path is relative except the Open Graph URLs, which have
to be absolute for social networks to fetch them.

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

`RUN_LOCALLY.md` has the longer notes, including the checks worth doing before a change goes out.

## Editing notes

- The project cards use one of three shapes: `project-card--featured` (a platform with several apps),
  `project-card--wide` (one app with a stack rail) and the compact list items in `.project-list`.
- Keep the Open Graph and Twitter image URLs absolute. Relative paths silently produce no preview card.
- Both CV PDFs are committed here, so a CV edit means replacing both files.
