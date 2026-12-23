# Room 404

<p align="center"><img src="assets/cover.png" alt="Room 404 — 404 kambarys" width="760"></p>

**"Room 404"** (*404 kambarys* in Lithuanian) is an anime-style light novel by **Vakaris Jonas Jankauskas** — academy action and horror set in Japan. This repository is the reader app for the book.

The book is available in **English**, **Lithuanian** and **Russian**. The app opens in your device language (Lithuanian, Russian, otherwise English). You can switch at any time with the **LT / EN / RU** button. *(Knygą galima skaityti ir lietuviškai.)*

## Download

Get the latest version from **[Releases](../../releases/latest)**:

| Device | File |
|---|---|
| Windows 10 / 11 (installer) | `Room-404-Setup-x.y.z.exe` |
| Windows (portable, no install) | `Room-404-x.y.z-portable.exe` |
| Mac with Apple chip (M1–M4) | `Room-404-x.y.z-mac-arm64.dmg` |
| Mac with Intel chip | `Room-404-x.y.z-mac-x64.dmg` |
| Android | [Room-404.apk](../../releases/latest/download/Room-404.apk) |
| iPhone (sideload with AltStore or Sideloadly) | [Room-404.ipa](../../releases/latest/download/Room-404.ipa) |
| Any computer or phone (open in a browser) | [Room-404.html](../../releases/latest/download/Room-404.html) |

**Windows:** if you see "Windows protected your PC", choose **More info → Run anyway**.
**Mac:** the first time, right-click the app → **Open** (the app is not signed by Apple).
**Android:** allow **Install unknown apps** for your browser or file manager.

## Features

- The whole book, volume by volume and chapter by chapter.
- English, Lithuanian and Russian, switch with one tap.
- Remembers where you stopped, with bookmarks and reading progress.
- Light, dark and sepia themes; adjustable text size and line spacing.

## How it is made

The app is a single web page (`index.html`). [Nova Studio](https://github.com/Vakajank-cy/nova-studio) and GitHub Actions turn it into apps for every system ([`.github/workflows/release.yml`](.github/workflows/release.yml)).


## Windows installer

The Windows installer is made with [Nova Setup](https://github.com/Vakajank-cy/nova-setup). It needs no administrator rights, replaces an older Room 404 installation, and adds Room 404 to **Settings → Apps** with an uninstaller. If Windows SmartScreen warns you, choose **More info → Run anyway**. See the [code signing policy](CODE_SIGNING.md).

## License

The story, characters and all text of "Room 404" are © 2026 Vakaris Jonas Jankauskas. **All rights reserved.** See [LICENSE](LICENSE).
