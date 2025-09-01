Idlewild Track Notes (PWA)
=========================

This is an installable web app (Progressive Web App) for iPhone to capture quick RC handling notes.

Features
- Big, tappable checkbox options for each section
- Add small notes per section + freeform notes
- Saves runs locally on device (offline)
- Export all saved runs to CSV
- Share a single run summary via the Share Sheet
- Install to Home Screen (standalone app look)

How to Deploy (GitHub Pages — easiest)
1) Create a new GitHub repo (public).
2) Upload the contents of this folder (index.html, manifest.webmanifest, service-worker.js, icons).
3) In the repo settings, enable GitHub Pages → Deploy from branch → main → root.
4) Visit the published site on your iPhone in Safari.
5) Tap the Share icon → “Add to Home Screen” to install.

Other Hosting Options
- Netlify / Vercel / Cloudflare Pages: drag-and-drop the folder; use the assigned URL.
- Any static web host works — just serve the files as-is over HTTPS.

Notes for iPhone
- Install: Open in Safari → Share → Add to Home Screen.
- Offline: The service worker will cache files automatically after first load.
- Data: Saved runs are kept in localStorage on the device (per browser/profile).