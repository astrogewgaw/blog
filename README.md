# astrogewgaw / blog

Source for my blog, built with [Quarto](https://quarto.org) and served from GitHub Pages at <https://astrogewgaw.com/blog>. The main site lives in [astrogewgaw.github.io](https://github.com/astrogewgaw/astrogewgaw.github.io).

## Writing a post

Create `posts/<slug>/index.qmd`, with images in `posts/<slug>/pix/`. Each post needs `title`, `subtitle`, `date`, `categories` and `image` in its front matter. Then run `quarto preview`.

Posts use `freeze: true` (set in `posts/_metadata.yml`). Code cells are executed only when a post is rendered locally, and the results are committed under `_freeze/`, so CI never needs Python. `posts/shivering_universe` uses `numpy` and `proplot`.

## Deployment

Pushing to `main` runs `.github/workflows/publish.yml`, which renders the site and pushes it to the `gh-pages` branch. The custom domain is inherited from the user site, so don't add a `CNAME` here.
