# Spark Minda MCL Noida Presentation

Static slideshow package for GitHub Pages. The HTML, CSS and JavaScript stay together in `index.html`; images, narration audio and slide data are external files.

## Folder structure

- `index.html` — webpage, styling and slideshow code
- `assets/images/` — original photos and Spark Minda logo
- `assets/audio/narration.wav` — narration audio
- `data/slides.json` — slide text/timings, image paths and image metadata
- `.nojekyll` — GitHub Pages marker

## Publish on GitHub Pages

1. Create a GitHub repository.
2. Extract this ZIP on your computer.
3. Upload the **contents inside** `spark-minda-mcl-noida-github` to the repository root. Keep the directory structure unchanged.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Open the GitHub Pages URL when deployment completes.

Do not upload only the ZIP file to the repository. Upload the extracted files and folders. The presentation uses `fetch()` to load `data/slides.json`, so open it through GitHub Pages or a local HTTP server—not by double-clicking `index.html`.
