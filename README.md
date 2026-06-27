# AirLock+ — Project Website

Source for the WACV 2026 paper page:
**AirLock+: Scaling UAV-to-Satellite Image Registration for Target Geolocalization and Geospatial Augmented Reality.**

Static site (plain HTML/CSS) styled after clean, minimal research pages.

## Add your content

Drop files into `assets/` (filenames matter — the page looks for these exactly):

| File | Purpose |
|------|---------|
| `assets/poster.png` | Poster image shown on the page |
| `assets/poster.pdf` | Full-resolution poster (opens when poster is clicked) |
| `assets/teaser.png`  | Optional hero/teaser image |
| `assets/video.mp4`   | Optional self-hosted video |

If an image is missing, a dashed placeholder appears in its place — so the page still works before you add assets.

## Edit the text

All content lives in `index.html`:

- **Abstract** — replace the placeholder paragraph in the `#abstract` section.
- **Links** — update the `href="#"` on the Paper / arXiv / Code buttons in the hero.
- **Video** — replace `VIDEO_ID` in the YouTube embed URL, **or** swap the iframe for the self-hosted `<video>` block (commented out just below it).
- **Author links** — point each author name to their homepage.
- **BibTeX** — already filled in; adjust if needed.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Publish on GitHub Pages

1. Push this repo to GitHub. For a URL of `https://airlock-wacv2026.github.io`, the repo must be named `airlock-wacv2026.github.io` under that user/org.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch.**
3. Branch: `main`, folder: `/ (root)`. Save.
4. The site goes live at `https://<owner>.github.io/` within a minute or two.
