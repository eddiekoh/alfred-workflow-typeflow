# Typeflow

A typing speed test for Alfred 6, inspired by Monkeytype. Keyword: `typing` (change it in Configure Workflow).

Version 1.0.1. Alfred UI workflow (needs the Powerpack); the test runs in a web view.

- Modes: time (15/30/60/120s), words (10/25/50/100) and quote (short to extra long)
- Punctuation and numbers switches for time and words
- Score card: WPM, accuracy, time, correct and incorrect keypresses

| Key | Action |
|---|---|
| Tab | New test |
| ⌘P | List all modes |
| ⌘M | Switch time / words / quote |
| ⌘K | Actions |
| ⌘R / ⌘N | Restart / new test |
| ⌘C | Copy score card |

Quotes are downloaded once, saved on your Mac and refreshed weekly, from [Monkeytype](https://github.com/monkeytypegame/monkeytype); a few public-domain quotes are built in for offline use.

## Development

`./dev.sh` builds `dist/Typeflow.alfredworkflow` and opens it. `./dev.sh --sync` updates the installed copy. `./dev.sh --build` only builds.
