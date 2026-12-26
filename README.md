# Electrical machines and meters: animated lessons

23 classroom animations: the synchronous motor, motor starters and electrical meters.

- `index.html` is the contents page. Every card opens one animation.
- `synchronous-motor.html` holds 9 animations (open a single one with `#s0` to `#s8`).
- `circuit-diagrams.html` holds 13 animations (open a single one with `#s0` to `#s12`).
- `thumb-` holds the preview pictures used on the contents page.

Everything is plain HTML, CSS and JavaScript with relative links, so it works on GitHub Pages
without a build step. Fonts load from Google Fonts, so the viewer needs an internet connection.

## Publish with GitHub Pages
1. Create a public repository, for example `electrical-animations`.
2. Upload all the files to the main branch (there are no folders, so select all and drag them in).
3. Settings > Pages > Deploy from a branch > `main` and `/ (root)` > Save.
4. After about a minute the site is at `https://<your-username>.github.io/<repository-name>/`.

## HOPES Academy branding
- The logo is `hopes-logo.svg`. To use the real logo, replace that file (or save a PNG as
  `hopes-logo.png` and change the three `hopes-logo.svg` names in the HTML files).
- Footer styling is in `hopes.css`. Contact details and the course list are in the
  `<footer class="hopes">` block at the bottom of each HTML file.
