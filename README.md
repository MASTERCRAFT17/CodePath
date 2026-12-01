# CodePath

**An easy, simple learning app for coding.**
Bite-sized lessons, quizzes, typing practice, daily streaks and badges, in a bold game-like design that works well on a phone.

### 👉 [Open the app: codepaths.pages.dev](https://codepaths.pages.dev)

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

## Courses

| Course | Level | Units | Lessons |
| --- | --- | --- | --- |
| **HTML**: from zero to advanced | Beginner → Advanced | 10 | 30 |
| **Python**: from zero to advanced | Beginner → Advanced | 12 | 40 |
| **All of Coding**: start from zero | Beginner | 3 | 10 |

All of Coding is recommended to, and shown only to, players who choose **Beginner** when they first open the app.

**Coming soon:** Java, C, C++, Rust, Kotlin, Swift, SQL and Git.

## How learning works

- **Short lessons:** each takes about 4 to 7 minutes. You read a few screens, answer quiz questions, and from the second HTML unit onward type code yourself.
- **Instant feedback:** the answer bar turns green or red, and a wrong answer shows the right one.
- **Unit quizzes:** an optional quiz at the end of every unit, with up to 10 random questions.
- **Review mistakes:** a second chance at the questions you missed.
- **XP:** a first-time lesson earns 10 XP plus 5 for each correct answer. Replays and reviews earn 5.

## Features

- Daily **streaks** with a weekly tracker
- **18 achievements**, including a badge for finishing each course
- A **profile** with your name, stats and badges
- **Light and dark** themes
- **Accessibility:** four text sizes (A-, A, A+, A++) and a reduced-motion switch that follows your phone's setting by default
- **Sound and haptics** with an on/off switch
- **Daily reminder** with a time picker
- Can be added to your **home screen** like an app
- No account or sign-up. Progress is saved only in your browser.

## Add it to your phone

- **Android (Chrome):** open the app, tap the ⋮ menu, then **Install app** or **Add to Home screen**.
- **iPhone (Safari):** tap the **Share** button, then **Add to Home Screen**.

Haptic vibration doesn't work on iPhone, because iPhone web pages can't vibrate.

## Run it on your computer

There's no build step and no dependencies. From the project folder, run:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Repository files

```
.
├── index.html            # the whole app (HTML, CSS and JavaScript)
├── manifest.webmanifest  # home-screen app settings
├── icons/                # app icons used by the manifest and the browser
├── README.md
└── LICENSE
```

## Contributing

Bug reports and ideas are welcome. Open an issue on this repository and describe what happened, on which phone and browser.

## License

Released under the [MIT License](LICENSE).

## Credits

Fonts: [DM Sans](https://fonts.google.com/specimen/DM+Sans) and [Space Mono](https://fonts.google.com/specimen/Space+Mono), served by Google Fonts under the SIL Open Font License.
