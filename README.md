# My Notes

A local-first, installable notes/journal PWA. Notes and embedded media are stored in IndexedDB. The app shell is cached by a service worker for offline use after the first successful load.

## Run locally

A service worker (and install prompt) requires HTTPS or localhost. From this folder, run:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080` on the computer. For a phone, deploy the folder to an HTTPS static host such as Cloudflare Pages, open the URL, then use the browser's **Install app / Add to Home screen** option. Load it once while online so the shell is cached.

## Features

- Custom home wallpaper and adjustable shade
- Dark/light theme with a solid writing canvas
- Rich text basics, inline images, GIFs and playable videos
- Responsive book-cover collection based on the first inserted image
- Adjustable cover size, search and sort
- Local autosave and JSON backup/restore

## Storage note

The app does not impose a word-count or per-file upload limit. Actual storage is still subject to free space and browser/device quota. Large media may take time to save; keep backups of important notes.
