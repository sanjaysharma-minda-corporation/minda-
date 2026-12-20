# Spark Minda MCL Noida Presentation

Interactive 21-slide static slideshow for GitHub Pages featuring the `11:55` Hinglish voiceover, **unique non-repeating slide-wise photo folders** (including dedicated `pantnagar/`), Chairman Ashok Minda Ji's **Cat & Lion** inspiration slide, Slide 4 closed-loop recovery chart, non-repeating animated mosaic galleries, eager preloading, and Android landscape lock.

## Add or Delete Photos (Zero Code, Zero Backend!)

Just upload or delete images directly inside any folder on GitHub:
- `assets/images/slide-01/` through `assets/images/slide-21/`
- `assets/images/pantnagar/` (dedicated Pantnagar plant photos for Slide 9)
- Brand logo & artwork live in `assets/images/brand/`

When opened on GitHub Pages, `index.html` automatically detects any newly added or deleted photos inside those folders using a single lightweight GitHub Tree request (cached for 5 minutes) and re-adapts the slide layout, photo count, and overview thumbnails automatically. No Python, Node.js, or build step is required.

## Folder structure

- `index.html` — complete webpage, styling, dynamic gallery engine, preloader, auto-folder sync, and Android landscape lock
- `manifest.webmanifest` — fullscreen landscape PWA config for Android
- `assets/images/slide-01/` … `slide-20/` — slide-wise photo folders
- `assets/images/brand/` — Spark Minda logo and *Agni* poetry background
- `assets/audio/narration.mp3` — compressed narration audio (`11:55`)
- `data/slides.json` — slide timings, text, roster/timeline data, and default photo manifest

## Publish on GitHub Pages

1. Commit/push or upload the contents to `main` keeping the folder structure unchanged.
2. Open **Settings → Pages** → Deploy from branch `main`, `/ (root)`.
3. Always open through GitHub Pages or a local HTTP server (since `index.html` fetches `data/slides.json`).
