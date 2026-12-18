# StudySync
Offline-first education PWA for study planning, notes and study-session tracking.

## Run locally
From this folder run `python -m http.server 8000`, then open `http://localhost:8000` in Chrome. Do not open index.html directly. Wait for offline setup, reload, then test offline in DevTools. Install from the browser menu or Safari Add to Home Screen.

## Deploy
Create a public GitHub repository named StudySync-PWA, upload the contents of this folder (index.html at repository root), then Settings > Pages > Deploy from a branch > main > / (root). Use the actual published URL in your assignment.

## Technology
HTML, CSS and vanilla JavaScript provide the responsive interface without external dependencies. IndexedDB stores records locally. The manifest defines installation metadata; the service worker and Cache API cache the app shell. HTTPS (or localhost) enables service workers. No backend or cloud sync; backups are JSON files. Clearing browser data can erase records.

## Testing
Check task creation/completion/edit/delete, notes, session totals, reload persistence, backup restore, mobile layout, offline navigation and installation. Browser tests have not been performed in the creation environment.
