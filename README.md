# Spark Minda MCL Noida Presentation

Interactive 16-slide static slideshow for GitHub Pages featuring synced Hinglish voiceover, optimized photos, full-height scrolling photo rails, and Android landscape lock.

## Highlights

- **16 voiceover-synced slides** (`05:06` narration in `assets/audio/narration.mp3`)
- **Bespoke slides**: Chairman Ashok Minda Ji's Cat & Lion Shadow quote, Three Dedicated Teams continuity plan, *Agni* poetry with live synced line glow, and Spark Minda executive logo exit slide
- **Android landscape lock**: Web App Manifest (`manifest.webmanifest`), Fullscreen + Orientation Lock API, portrait rotate overlay, and 90° forced-landscape fallback
- **Fast loading on mobile**: Compressed progressive JPEGs, `2.3 MB` mono MP3, eager image preloader, and in-memory audio `Blob` cache with live progress bar
- **Interactive viewing**: Full-height smooth scrolling rails (with pause/resume toggle), fullscreen zoom lightbox, captions toggle (`CC`), slide overview grid (`▦`), and touch swipe support

## Folder structure

- `index.html` — webpage, styling, and slideshow code
- `manifest.webmanifest` — fullscreen landscape PWA config for Android
- `assets/images/` — optimized photos, Spark Minda logo, `cat-lion-shadow.jpg`, and `agni-transformation.jpg`
- `assets/audio/narration.mp3` — compressed narration audio (`05:06`)
- `data/slides.json` — slide text, timings, image paths, and metadata

## Publish on GitHub Pages

1. Upload the repository contents to the `main` branch keeping the directory structure unchanged.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Open the GitHub Pages URL when deployment completes.

The presentation uses `fetch()` to load `data/slides.json`, so open it through GitHub Pages or a local HTTP server—not by double-clicking `index.html`.
