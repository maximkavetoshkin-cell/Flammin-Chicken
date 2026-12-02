# Flamin' Chicken

A static restaurant website with a home page, menu, and about page.

## Pages

- `index.html` — home page
- `menu.html` — restaurant menu
- `about.html` — about the restaurant

The site uses the images in `assets/` and does not require a build step. Open
`index.html` in a browser to view it locally.

## Deployment

GitHub Pages is configured to publish the `main` branch from the repository
root. The site is available at
https://maximkavetoshkin-cell.github.io/Flammin-Chicken/.

Pushing to `main` also runs the InfinityFree deployment workflow. It uploads
the site to `/htdocs/` using the `FTP_USERNAME` and `FTP_PASSWORD` repository
secrets.
