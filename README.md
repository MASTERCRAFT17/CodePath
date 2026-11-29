[![OpenRepos](https://img.shields.io/endpoint?url=https://openrepos.org/status/codepath.sourcepage.io.json&style=flat-square)](https://codepath.sourcepage.io/)
# CodePath

CodePath is a mobile-first coding-learning app built as a single-page HTML application. It presents guided lessons and practice in a compact, game-like learning path.

## Current contents

- HTML learning course
- Introductory coding concepts
- Python learning course
- Reading lessons, multiple-choice quizzes and code-typing exercises
- Learning progress, XP, streaks and achievements
- Light/dark themes, text-size controls and reduced-motion setting
- Local browser storage for progress and preferences
- Installable PWA setup with home-screen icons and an app-style display
- Basic app-shell caching for repeat/offline launches

> Progress is stored in the visitor's browser using `localStorage`. There is no account system or cloud synchronisation in this version. Clearing browser site data can erase locally stored progress.

## Run locally

Open `index.html` in a browser for basic testing. For PWA installation and service-worker testing, serve the folder from `localhost` using a local static server, or publish it over HTTPS.

## Publish with GitHub Pages

1. Create a GitHub repository for CodePath.
2. Upload the complete contents of this project folder (not just `index.html`).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site.
7. Open the published HTTPS URL on a phone. In Chrome, use **Add to Home screen** or **Install app** if offered.

Keep `manifest.webmanifest`, `service-worker.js`, and the `icons/` folder beside `index.html`. Do not rename or move them without updating their paths.

## Repository structure

```text
.
├── index.html
├── manifest.webmanifest
├── service-worker.js
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-512.png
│   └── apple-touch-icon.png
├── README.md
├── CHANGELOG.md
├── ROADMAP.md
├── CONTRIBUTING.md
├── LICENSE
└── .github/
    └── ISSUE_TEMPLATE/
        ├── bug_report.md
        └── feature_request.md
```

## Known limitations

- Learning progress is local to one browser/device; it is not synced between devices.
- The daily reminder is checked while the app is open. It is not a guaranteed background scheduled notification.
- The app uses Google Fonts from an external host; the browser may use fallback fonts if they are unavailable.
- The service worker caches the app shell. It does not guarantee that every external resource or browser feature works offline.

## License

No license has been selected for this project yet. Until a license is added, default copyright rules apply. Review `LICENSE` before choosing and publishing a license.
