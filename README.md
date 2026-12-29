# My Notes v1.1

Offline-first personal notes app.

## Deploy / upload
Upload **every file in this folder** to the same directory in your GitHub repository. The two app icons are deliberately kept in the project root (`icon-192.png` and `icon-512.png`) rather than inside a subfolder, making them easier to select in mobile GitHub upload flows. Do not omit either icon file.

Enable GitHub Pages (or deploy this folder to a static host) and open the HTTPS URL on your phone. Install from the browser menu. The service worker caches the app shell for offline use after the first successful online visit.

## Notes
- Notes and embedded media are stored locally in browser IndexedDB.
- Export backups periodically; available storage depends on the phone and browser.
- Collection cover width can be adjusted freely from 96 to 220 pixels and is remembered on this device.
- Custom wallpaper and theme are saved locally.
