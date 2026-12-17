# GT-RR-IASIS website

Website of the working group on reproducible research in signal and image processing (GdR IASIS, CNRS), published at <https://gt-rr-iasis.github.io>.

Built with [Quarto](https://quarto.org/).

## Editing content

| What | Where |
| --- | --- |
| Home page text | `index.qmd` |
| News (the latest one under the home page header, all of them on `/allnews.html`) | `news.yml` |
| Site name, navbar, footer, links, themes | `_quarto.yml` |
| Styles (home page header, news dates, logo background in dark mode) | `styles.scss`, `styles-dark.scss` |
| Images | `images/` |

Each news item in `news.yml` needs a `title` and a `date` (`YYYY-MM-DD`). An optional `link` (a page of the site as `.html`, or a full URL) makes the title a link.

To add a page, create `<name>.qmd` with a `title` in its front matter, then add it under `website: navbar: left:` in `_quarto.yml` to show it in the navbar.

## Pages with code

Pages that run code use `freeze: auto` (set in `_quarto.yml`): their results are stored in `_freeze/` and only recomputed when the page changes. After adding or editing such a page, run `quarto render` locally and commit `_freeze/` together with the page. GitHub Actions does not run Python, so a page whose results are not in `_freeze/` makes the deployment fail.

## Local preview

Install [Quarto](https://quarto.org/docs/get-started/) (deployment uses version 1.8.25), then run:

```bash
quarto preview
```

## Deployment

Pushing to the `source` branch triggers `.github/workflows/deploy.yml`, which renders the site with Quarto and publishes it with GitHub Pages.
