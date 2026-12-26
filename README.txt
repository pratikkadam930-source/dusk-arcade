# Dusk Arcade — Android PWA

## Test locally
Open `index.html` in a desktop browser for a quick gameplay test. PWA installation and service-worker features require HTTPS (or localhost).

## Publish with GitHub Pages
1. Create a GitHub repository named `dusk-arcade`.
2. Upload all files and the `icons` folder, keeping the folder structure.
3. Open the repository's **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. Open the HTTPS address on Android Chrome.
7. In Chrome, use **⋮ → Install app** or **Add to Home screen**.

## Notes
- This package is a browser-installable PWA, not an APK.
- Keep `index.html`, `manifest.json`, `service-worker.js`, and `icons/` together.
- If you change cached files after publishing, update `CACHE_NAME` in `service-worker.js` (for example, `dusk-arcade-v2`) so devices fetch the new version.
- Test on your own phone before sharing publicly.
