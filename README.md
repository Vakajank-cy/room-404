# 404 Kambarys (Room 404)

<p align="center"><img src="assets/cover.png" alt="Room 404 — 404 kambarys" width="760"></p>

**"404 kambarys"** (*Room 404*) is an anime-style light novel by **Vakaris Jonas Jankauskas** — academy action and horror set in Japan. This repository is the reader app for the book.

The book is available in **English**, **Lithuanian** and **Russian**. The app opens in your device language (Lithuanian, Russian, otherwise English). You can switch at any time with the **LT / EN / RU** button. *(Knygą galima skaityti ir lietuviškai.)*

## Download

Get the latest version from **[Releases](../../releases/latest)**:

| Device | File |
|---|---|
| Windows 10 / 11 (installer) | `404-kambarys-Setup-x.y.z.exe` |
| Windows (portable, no install) | `404-kambarys-x.y.z-portable.exe` |
| Mac with Apple chip (M1–M4) | `404-kambarys-x.y.z-mac-arm64.dmg` |
| Mac with Intel chip | `404-kambarys-x.y.z-mac-x64.dmg` |
| Android | [404-kambarys-app.apk](../../releases/latest/download/404-kambarys-app.apk) |
| iPhone (sideload with AltStore or Sideloadly) | [404-kambarys-app.ipa](../../releases/latest/download/404-kambarys-app.ipa) |
| Any computer or phone (open in a browser) | [404-kambarys.html](../../releases/latest/download/404-kambarys.html) |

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

The Windows installer is made with [Nova Setup](https://github.com/Vakajank-cy/nova-setup). It needs no administrator rights, replaces an older 404 kambarys installation, and adds 404 kambarys to **Settings → Apps** with an uninstaller. If Windows SmartScreen warns you, choose **More info → Run anyway**. See the [code signing policy](CODE_SIGNING.md).

## License

The story, characters and all text of "404 kambarys" are © 2026 Vakaris Jonas Jankauskas. **All rights reserved.** See [LICENSE](LICENSE).
