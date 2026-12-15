# Approach Log

A lightweight, privacy-first cold-approach practice tracker. Log sessions, review a calendar, reflect on confidence, and track your own progress.

## Features
- Monthly calendar with daily log indicators
- Session metrics: approaches, conversations, positive interactions, mutual contact exchanges, follow-ups
- Context, general location, confidence, energy, opener and reflection fields
- All-time summary and simple conversion rates
- Edit and delete entries
- JSON backup and restore
- Browser `localStorage` persistence; no account, backend, analytics or external dependencies
- Responsive layout for desktop and mobile

## Run locally
No build tools are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local development server, run `python3 -m http.server 8000` from the project directory and visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a new GitHub repository, for example `approach-log`.
2. Add `index.html`, `README.md`, and `LICENSE` to the repository root.
3. Push the files to the `main` branch.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
6. Wait for the Pages deployment and open the published URL shown in Settings → Pages.

## Data and privacy
Entries are stored in the browser's local storage on the device and browser where they were created. They are not automatically synced across devices. Use **Export data** regularly to save a JSON backup. Clearing browser site data can remove local entries. Do not record names, contact details, or other identifying information about people you approach.

## Responsible use
This tool is for tracking your own confidence and communication practice. Be respectful, pay attention to context, accept disinterest immediately, and do not treat people as targets or score them. A polite interaction—or choosing not to approach—is valid practice.

## License
MIT. See `LICENSE`.

## Install on iPhone (no App Store required)

This project is a Progressive Web App (PWA). Once published over HTTPS with GitHub Pages:

1. Open the published GitHub Pages URL in **Safari** on your iPhone.
2. Tap the **Share** button (the square with the upward arrow).
3. Scroll down and tap **Add to Home Screen**.
4. Keep the suggested name, **Approach Log**, or edit it.
5. If shown, enable **Open as Web App**, then tap **Add**.
6. Launch Approach Log from the new Home Screen icon.

The app opens in a standalone, app-like window and its core files are cached for offline loading after the first successful visit. Your logs remain in that iPhone's Safari website storage; they do not automatically sync with another device. Export JSON backups regularly.

If the site was already added to the Home Screen before an update, close the app completely and reopen it while online. If the old version remains, remove the Home Screen icon and add it again from Safari.
