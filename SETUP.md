# CHROMA / 01 — setup

## Files
- `README.md` — profile README with all eight repository links.
- `assets/chroma-hero.svg` — original animated identity header.
- `assets/chroma-footer.svg` — animated footer signature.
- `.github/workflows/snake.yml` — contribution-snake generator.

## Install
1. Open the special profile repository: `RITOJAPODDAR/RITOJAPODDAR`.
2. Replace its `README.md` with this package's `README.md`.
3. Upload the `assets/` folder and `.github/workflows/snake.yml`, preserving folder paths.
4. In Settings → Actions → General, enable read/write workflow permissions for repository contents.
5. Open Actions → Generate contribution snake → Run workflow.
6. After a successful run, the `output` branch is created and the snake image should appear.

## Notes
- All eight project links supplied by you are included.
- Project descriptions are intentionally conservative and based on repository names / details already supplied; refine them if a repository's README describes a more specific outcome.
- The SVG hero/footer use SVG SMIL animation. GitHub may sanitize or not animate SVG SMIL in some contexts; if motion is not displayed, convert the artwork to GIF or host an animated asset. Static artwork remains visible.
- GitHub README cannot run arbitrary JavaScript. `<details>` elements are genuinely expandable; SVG/GIFs provide motion; links provide navigation.
