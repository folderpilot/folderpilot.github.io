# FolderPilot beta landing page

Two static pages for the beta: `index.html` (landing) and `download.html` (install steps), sharing `style.css`, plus `assets/`. No build step and no dependencies besides the Inter font from Google Fonts.

## Preview locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publishing

GitHub Pages publishes the `main` branch of this repository at https://folderpilot.github.io/ after every push. The app lives in [folderpilot/FolderPilot](https://github.com/folderpilot/FolderPilot).

- For each new release, update the version, the file size and the direct `.dmg` link in `download.html`, and the version in `index.html`. Check that the link downloads the file.
- `assets/preview.png` is a resized copy of `docs/organization-preview.png` in the app repository. Update both together if the main window changes.

## Logo files

- `assets/logo.svg`: favicon and source of the icon.
- `assets/favicon-32.png`: PNG favicon for browsers without SVG icons.
- `assets/apple-touch-icon.png`: 180 × 180, full square (iOS rounds the corners).
- `assets/social-card.png`: 1200 × 630 image for link previews. The `og:image` tags use the full address; change them if the site moves.
