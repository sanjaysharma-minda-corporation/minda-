# Spark Minda MCL Noida Presentation

Interactive 20-slide static slideshow for GitHub Pages featuring the `11:10` Hinglish voiceover, **slide-wise photo folders**, animated varying-size mosaic scrolling galleries, eager preloading, and Android landscape lock.

## Add or Delete Photos (Zero Code, Zero Backend!)

Just upload or delete images directly inside any folder on GitHub:
- `assets/images/slide-01/` through `assets/images/slide-20/`
- Brand logo & background live in `assets/images/brand/`

When opened on GitHub Pages, `index.html` automatically detects any newly added or deleted photos inside those folders using a single lightweight GitHub Tree request (cached for 5 minutes) and re-adapts the slide layout, photo count, and overview thumbnails automatically. No Python, Node.js, or build step is required.

## Folder structure

- `index.html` — complete webpage, styling, dynamic gallery engine, preloader, auto-folder sync, and Android landscape lock
- `manifest.webmanifest` — fullscreen landscape PWA config for Android
- `assets/images/slide-01/` … `slide-20/` — slide-wise photo folders
- `assets/images/brand/` — Spark Minda logo and *Agni* poetry background
- `assets/audio/narration.mp3` — compressed narration audio (`11:10`)
- `data/slides.json` — slide timings, text, roster/timeline data, and default photo manifest

## Publish on GitHub Pages

1. Commit/push or upload the contents to `main` keeping the folder structure unchanged.
2. Open **Settings → Pages** → Deploy from branch `main`, `/ (root)`.
3. Always open through GitHub Pages or a local HTTP server (since `index.html` fetches `data/slides.json`).
