# Nihongo Cards — GitHub Pages deployment

This folder is the static, phone-installable PWA site. Keep `index.html`, `manifest.webmanifest`, `sw.js`, `icons/`, and `themes/` together at the repository root.

## Publish on GitHub Pages

1. Create a **new public repository** named `nihongo-cards` (or use an existing repository you control).
2. Choose **Add file → Upload files**. Extract this ZIP on your computer first, then upload the *contents* of this folder (not the enclosing ZIP and not a nested `nihongo_phone` folder).
3. Commit the files to the `main` branch.
4. Open repository **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select branch **main** and folder **/(root)**, then Save.
5. Wait for the Pages deployment to finish. In **Settings → Pages**, use **Visit site** for the actual public HTTPS URL.
6. On Android, open that URL in Chrome and tap **Install app** if shown, or Chrome menu **⋮ → Install app** / **Add to Home screen**.

GitHub Pages URLs for a project repository have the form `https://YOUR-GITHUB-USERNAME.github.io/nihongo-cards/`. Use the exact URL shown by GitHub after deployment.

## Important data and privacy notes

- GitHub Pages serves this site publicly. Do not upload private exports, personal vocabulary backups, API keys, or other secrets to the repository.
- Browser IndexedDB/localStorage data is tied to the website origin. Data from a local file or another hosted origin does **not** automatically move to this GitHub Pages URL. Before switching, open the old app and export a backup; after opening the new URL, import that backup if the app's export/import flow supports it.
- This site is static hosting; it does not provide a private server or hide API credentials embedded in client-side JavaScript.
- The PWA service worker caches the app shell and bundled theme images. External services and speech/audio may still need an internet connection or browser support.
