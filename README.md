# SOL Studio (சொல்) — GitHub Pages & Play Store PWA Package

## 1. Host on GitHub Pages (and iPad/iPhone Home Screen)
1. Upload all files in this folder (including `.well-known/assetlinks.json`) to a GitHub repository.
2. Enable **Settings → Pages → Deploy from branch (`main` / `root`)**.
3. Open the GitHub Pages URL in Safari on iPad/iPhone and tap **Share → Add to Home Screen** for offline use.

## 2. Package for Google Play Store (.aab via PWABuilder)
1. Paste your live GitHub Pages HTTPS URL into **pwabuilder.com**.
2. Choose **Android → Package for Store** to download the signed `.aab` bundle and `assetlinks.json` SHA-256 fingerprint.
3. Replace `REPLACE_WITH_PLAY_CONSOLE_SHA256_FINGERPRINT` in `.well-known/assetlinks.json` with your fingerprint so the app opens full-screen without a browser bar.
