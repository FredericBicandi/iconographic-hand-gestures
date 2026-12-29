# Iconographic Hand Gestures

A small static website that explains the symbolic hand gestures found in Christian iconography. Each card puts a detail from an icon next to a drawing of the gesture and a short note on what it means.

## Gestures covered

| Gesture | Meaning |
| --- | --- |
| Hand placed on the heart | The saint succeeded in prayer of the heart throughout their life. |
| Crossed arms | The saint carried their life's cross through moments of trial; faithfulness to Christ. |
| Open palm | Trust and sincerity; the saint is righteous, free of evil, with graceful thoughts. |
| Blessing hand | Fingers of the right hand form the sign IC XC: blessing in Jesus' name. |
| Speaker hand | In the ancient world, this gesture marked a speaker. |
| Raised index finger | Criticism or pointing something out; simply, "pay attention". |
| Pointing to text | Used by ancient speakers to point to a passage; on icons of Jesus, an open book with a specific text. |
| Start of speech | The beginning of a speech, usually shown with a closed book: the sermon of Christ. |
| Two raised open hands (*oranta*) | One of the earliest gestures, symbolizing prayer. |

## Project structure

```
.
├── index.html          # Gallery page: responsive grid of gesture cards
├── 404.html            # Custom "Page not found" page for GitHub Pages
└── assets/
    ├── css/
    │   └── styles.css  # All styles for index.html
    ├── logo/
    │   └── logo.svg    # Site logo and favicon (the blessing hand in a gold halo)
    ├── icons/          # Details cropped from icons (PNG)
    └── gestures/       # Line drawings of each gesture (SVG)
```

The site is plain HTML and CSS, with no dependencies or build step. Fonts (Cormorant Garamond and Inter) load from Google Fonts.

The card grid shows 3 columns on desktop, 2 on tablets and 1 on phones (`repeat(auto-fill, minmax(320px, 1fr))`, plus a phone layout below 600px).

The gesture drawings were traced from the original raster images into SVG, so they stay sharp at any size.

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## CI and deployment

The workflow in `.github/workflows/ci.yml` runs on every push and pull request to `main`:

1. Validates the HTML with [html-validate](https://html-validate.org/) (style rules relaxed in `.htmlvalidate.json`).
2. Checks that every local link and image exists with [lychee](https://lychee.cli.rs/).
3. On pushes to `main`, deploys the site to GitHub Pages.

This repository uses SHA-256 object hashes, which `actions/checkout` does not support, so the workflow checks the code out with plain `git` commands.

To enable deployment, set **Settings → Pages → Source** to **GitHub Actions**.
