# Atuka — Portfolio (handoff)

A static website. There is no build step, framework or backend.
Desktop and mobile are the same `index.html`. The layout switches through CSS media queries at the **861px** breakpoint.

## Contents
- `index.html` — the whole site: HTML, CSS and JS in one file
- `img/` — every image (69 webp files)
- `drive/` — the Drive case interactive prototypes, which load in an iframe inside the case

## How to launch
1. Upload the whole folder to the hosting as it is (Netlify, Vercel, GitHub Pages, cPanel, etc.).
   Do not change the folder structure or the file names.
2. `index.html` is the root page.
3. For a local check, run `python3 -m http.server` inside the folder. Opening the file directly with `file://` will not load the drive prototypes.

## Important
- **Do not rewrite the code and do not change the CSS values.** The design was fine-tuned to the pixel on both desktop and mobile.
- Case pages open through the hash: `/#drive`, `/#betflowx`, `/#orbital`, `/#ryx`.
- External dependencies: Google Fonts, plus React from cdn.jsdelivr.net for the drive prototypes. Both need internet access.
- Contact links (Gmail, phone, Behance, Instagram, LinkedIn) are already set up in `index.html`.
- Optional additions: favicon, OG image/meta tags, analytics.

## Where to check
Widths of 390, 768, 1024, 1280 and 1440px.
The live reference version is the claude.ai artifact the owner shared with you. Compare against it 1:1.
