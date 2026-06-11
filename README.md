# Vezper

VEZPER landing page for the founding kit reservation funnel.

## Files

- `index.html` — normal website version. Uses relative image paths like `assets/vezper-kit-clean.jpg`.
- `assets/` — all images required by `index.html`.
- `clickfunnels-inline.html` — ClickFunnels-friendly HTML with images embedded as `data:image/...;base64,...` so it does not depend on your local computer.
- `clickfunnels-customhtml-pml.xml` — ClickFunnels Custom HTML/PML version used for API publishing.

## Important image note

`index.html` does not pull images from Nathan's local computer once it is on GitHub or a web host. It references `assets/...`, meaning the browser looks for an `assets` folder next to the HTML file on the same web server.

For ClickFunnels, plain `src="assets/..."` images usually will not work unless those image files are also uploaded to ClickFunnels or hosted publicly and the `src` values are changed to full URLs.

Use one of these approaches:

1. Recommended for quick ClickFunnels custom HTML: paste/use `clickfunnels-inline.html`, where images are embedded directly in the HTML.
2. Recommended for production: upload images to ClickFunnels assets/CDN, then replace every `assets/...` src in `index.html` with the ClickFunnels-hosted image URL.
3. For GitHub Pages: keep `index.html` and `assets/` together in this repo; the relative paths will work.
