# CodePath

**An easy, simple learning app for coding.**
Bite-sized lessons, quizzes, typing practice, daily streaks and badges, in a bold game-like design that feels great on a phone.

### 👉 [Open the app: codepaths.pages.dev](https://codepaths.pages.dev)

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

<table>
  <tr>
    <td><img src="screenshots/home.jpg" width="200" alt="CodePath home screen with daily streak and course cards"></td>
    <td><img src="screenshots/roadmap.jpg" width="200" alt="A course roadmap with units and lesson nodes"></td>
    <td><img src="screenshots/quiz.jpg" width="200" alt="A quiz question answered correctly"></td>
  </tr>
  <tr>
    <td><img src="screenshots/typing.jpg" width="200" alt="A code typing exercise"></td>
    <td><img src="screenshots/profile.jpg" width="200" alt="Profile screen in dark mode with achievement badges"></td>
    <td><img src="screenshots/settings.jpg" width="200" alt="Settings screen in dark mode"></td>
  </tr>
</table>

## Courses

| Course | Level | Units | Lessons |
| --- | --- | --- | --- |
| **HTML**: from zero to advanced | Beginner → Advanced | 10 | 30 |
| **Python**: from zero to advanced | Beginner → Advanced | 12 | 40 |
| **All of Coding**: start from zero | Beginner | 3 | 10 |

All of Coding is recommended to, and shown only to, players who pick **Beginner** when they first open the app.

**Coming soon:** Java, C, C++, Rust, Kotlin, Swift, SQL and Git. A special **Chess** course is in development.

## How learning works

- **Short lessons:** each lesson takes about 4 to 7 minutes: a few reading screens, then quiz questions, then (from the second HTML unit onward) typing exercises where you write the code yourself.
- **Instant feedback:** the answer bar turns green or red, and a wrong answer shows the right one.
- **Unit quizzes:** an optional quiz at the end of every unit, with up to 10 random questions.
- **Review mistakes:** a second chance at the questions you missed.
- **XP:** a first-time lesson earns 10 XP plus 5 for every correct answer. Replays and review rounds earn 5.

## Features

- Daily **streaks** with a weekly tracker
- **18 achievements**, including a badge for finishing each course
- A **profile** with your name, stats and badge collection
- **Light and dark** themes
- **Accessibility settings:** four text sizes (A-, A, A+, A++) and a reduced-motion switch that follows your phone's setting by default
- **Sound and haptics** with an on/off switch
- **Daily reminder** with a time picker
- Works as an **installable app** (PWA) with a home-screen icon
- No account, no sign-up, no ads, no tracking

## Install it on your phone

- **Android (Chrome):** open the app, tap the ⋮ menu, then **Install app** or **Add to Home screen**.
- **iPhone (Safari):** tap the **Share** button, then **Add to Home Screen**.

Note: web pages can't vibrate on iPhone, so haptics only work on Android.

## Run it locally

No build step and no dependencies. Serve the folder with any static server:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. (Opening `index.html` directly also works for basic testing, but the service worker and install prompt need `localhost` or HTTPS.)

## Deploy

CodePath is published with **Cloudflare Pages**, straight from this repository.

1. In Cloudflare, go to **Workers & Pages → Create → Pages → Connect to Git** and choose this repo.
2. Framework preset: **None**. Build command: leave empty. Output directory: leave empty (the repo root).
3. Production branch: **`main`**. Save and deploy.

After that, every commit to `main` redeploys the site automatically, usually within a minute. Commits to other branches create separate preview sites.

### Updating the live app

Edit `index.html` and commit to `main`. If `service-worker.js` uses a versioned cache name, change the version with every release so people with the installed app get the new version.

Learners' progress is stored in their own browser, so updates never erase it, as long as the site address and the storage keys below stay the same.

## Repository structure

```
.
├── index.html            # the whole app (HTML, CSS and JavaScript)
├── manifest.webmanifest  # PWA manifest
├── service-worker.js     # app-shell caching
├── icons/                # home-screen icons
├── screenshots/          # images used in this README
├── README.md
├── CHANGELOG.md
├── ROADMAP.md
├── CONTRIBUTING.md
├── LICENSE
└── .github/
    └── ISSUE_TEMPLATE/   # bug report and feature request templates
```

Keep `manifest.webmanifest`, `service-worker.js` and `icons/` next to `index.html`. If you move them, update their paths.

## Notes for developers

**Storage.** Everything is saved in `localStorage`. Please never rename these keys, or players lose their progress:

| Key | What it holds |
| --- | --- |
| `codepath2` | progress, XP, streak days, badges, reminder settings |
| `codepath2m` | theme (light or dark) |
| `codepath2s` | sound and haptics on/off |
| `codepath2a` | text size and reduced motion |

New fields get default values when an older save is loaded, so adding progress fields is safe. Adding lessons is safest at the **end** of a course, because progress is stored as "how many lessons are done".

**Lesson data** lives in plain JavaScript arrays, one step per entry:

```js
['r', 'Title', 'Reading text', 'optional code']                  // reading screen
['m', 'Question', 'optional code', [correct, wrong, wrong]]       // quiz (first option is correct, shuffled when shown)
['t', 'Prompt', ['accepted answer', 'another spelling'], 'hint']  // typing exercise
```

Typing answers are compared after lowercasing, collapsing spaces and swapping single quotes for double quotes. Python exercises are case-sensitive and keep indentation.

**Design.** Neobrutalism: 3px borders, hard offset shadows with no blur, square corners and a press effect on buttons. Colours: red `#FF3030`, yellow `#FFFF00`, blue `#0066FF`, green `#00C800`, purple `#C400C4`. Light mode uses `#FEFFFC` with black borders; dark mode is black with white borders. Fonts: DM Sans and Space Mono.

## Known limitations

- Progress stays on one browser and one device. There's no cloud sync yet.
- Progress belongs to the site address, so a preview site or a different address starts fresh. Clearing browser data also erases progress.
- The daily reminder only fires while the app is open or installed. It isn't a guaranteed background notification.
- Fonts load from Google Fonts. If they're unavailable, the browser uses fallback fonts.
- The service worker caches the app shell, but it can't promise that every browser feature works offline.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for what's planned, and [CHANGELOG.md](CHANGELOG.md) for what has shipped.

## Contributing

Bug reports and ideas are welcome. Open an issue using one of the templates, and read [CONTRIBUTING.md](CONTRIBUTING.md) before sending changes.

## License

Released under the [MIT License](LICENSE).

## Credits

Built with plain HTML, CSS and JavaScript. Fonts: [DM Sans](https://fonts.google.com/specimen/DM+Sans) and [Space Mono](https://fonts.google.com/specimen/Space+Mono), served by Google Fonts under the SIL Open Font License.
