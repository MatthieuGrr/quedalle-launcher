![Quedalle — Nothing more.](fastlane/metadata/android/en-US/images/featureGraphic.png)

# Quedalle

A minimal, tile-based Android home screen launcher built with Jetpack Compose.

> *Quedalle* — French slang for "absolutely nothing". Because that's how much bloat this launcher has.

The home screen is intentionally finite: it holds exactly what fits the grid
you configured, nothing more. No pages, no app drawer, no widgets, no icons —
just text on tiles.

[<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png" alt="Get it on F-Droid" height="80">](https://f-droid.org/packages/dev.mlg.quedalle/)

[![F-Droid downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgithub.com%2Fkitswas%2Ffdroid-metrics-dashboard%2Fraw%2Frefs%2Fheads%2Fmain%2Fprocessed%2Ftotal%2Fdev.mlg.quedalle.json&query=%24.total_downloads&logo=fdroid&label=F-Droid%20downloads%20%28min.%29)](https://github.com/kitswas/fdroid-metrics-dashboard)
[![GitHub downloads](https://img.shields.io/github/downloads/MatthieuGrr/quedalle-launcher/total?logo=github&label=GitHub%20downloads)](https://github.com/MatthieuGrr/quedalle-launcher/releases)

<sub>To protect its users' privacy, F-Droid only reports a download once the file
has been fetched at least 100 times in a week from the same mirror, so the F-Droid
figure is a lower bound, not a true total.</sub>

## Screenshots

<p align="center">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1_home.png" alt="Default dark home screen" width="19%">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2_info.png" alt="Info tiles, shortcuts and textures" width="19%">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/3_paper.png" alt="Paper look: light, serif" width="19%">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/4_mosaic.png" alt="Mosaic look: edge to edge, capitals" width="19%">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/5_outline.png" alt="Outline look: thin strokes, monospace" width="19%">
</p>

The same launcher five times: only the settings differ.

## Features

### Tiles

- **App tiles** — your essential apps, text only, renameable
- **Shortcut tiles** — an app's shortcut (a conversation, a route), a contact or a web link
- **Info tiles** — time, date, battery level, next alarm, as plain text
- **Spacers and dividers** — colored blanks and thin lines to structure the grid
- **Layouts** — several grids (work, weekend…) you switch between by hand
- **Drag & drop** — long-press any tile to reorder

### Look

- **Colors and textures** — a global tile style plus per-tile overrides: background and text colors (presets or custom HSL), textures (outline, iridescent, gradient, glass), edited live from a single long-press sheet
- **Shape** — corner radius, spacing and outer margin, down to a square edge-to-edge mosaic
- **Text** — size, font (system, serif, monospace), letter case, position in the tile, weight
- **Theme** — light or dark, following the system or forced, with a choice of screen background
- **Ready-made looks** — Black, Paper, Outline, Mosaic: one tap sets it all

### Everyday

- **Search** — accent-insensitive inline search of installed apps
- **Hide apps** — keep apps out of search results
- **Gestures** — swipe down, swipe up and double tap, each bound to an action or an app
- **Work profile** — apps from all profiles, with badged labels
- **Private space** (Android 15+) — its apps show only while it is unlocked
- **Backup** — export/import the whole configuration as a JSON file

### Privacy

- No internet permission, no accounts, no analytics, no tracking
- Nothing leaves the device: the only way out is the backup file you export yourself

## Install

Get it on [F-Droid](https://f-droid.org/packages/dev.mlg.quedalle/): that is
the build to use every day, signed and updated by F-Droid.

The [releases page](https://github.com/MatthieuGrr/quedalle-launcher/releases)
carries CI builds for testing. Only `app-debug.apk` installs directly, and it
cannot be updated in place (each build is signed with a throwaway key);
`app-release-unsigned.apk` is the unsigned release build, for those who sign it
themselves.

Requires Android 8.0 (API 26) or higher.

## Permissions

| Permission | Why |
|---|---|
| `REQUEST_DELETE_PACKAGES` | Offer "Uninstall" in the app long-press menu |
| `EXPAND_STATUS_BAR` | Open the notification shade or quick settings from a gesture |
| `ACCESS_HIDDEN_PROFILES` | List the apps of the Android 15 private space while it is unlocked |

All three are `normal`-level permissions (auto-granted, read nothing). No internet
permission, no contacts permission, no notification access, no accessibility service.

**Contact tiles** use the system contact picker, which hands over the one
contact you choose — Quedalle cannot read your address book.

## Build from source

```bash
git clone https://github.com/MatthieuGrr/quedalle-launcher.git
cd quedalle-launcher
./gradlew assembleRelease
```

Output APK: `app/build/outputs/apk/release/app-release-unsigned.apk`

Run the unit tests with `./gradlew test`.

## Contributing

Issues and pull requests are welcome. Before opening a pull request:

- run `./gradlew testDebugUnitTest lintDebug` — CI runs the same checks;
- add every user-visible string in both `values/strings.xml` (English) and
  `values-fr/strings.xml` (French);
- keep to the spirit of the launcher: text on tiles, nothing that needs the
  network or a sensitive permission.

The store presentation lives in `fastlane/metadata/android/` (descriptions,
screenshots, changelogs, one folder per language):

- **Feature graphic** — rendered from `tools/feature-graphic/banner.html`, which
  uses the app's own palette: `node tools/feature-graphic/render.js` (needs
  Playwright).
- **Screenshots** — taken on a device from `tools/screenshots/demo-en.json` and
  `demo-fr.json`. Import one (Settings → Backup; it replaces the whole
  configuration, so export yours first), then show each layout with its look:
  *Home* and *Info* with Black, *Paper*, *Mosaic* and *Outline* with the look
  of the same name. The tiles are link tiles with generic labels, so the result
  does not depend on the apps installed. The status bar is blanked afterwards.

### Releasing

Bump `versionCode` and `versionName` in `app/build.gradle.kts`, add a
`changelogs/<versionCode>.txt` (500 characters at most) in each language, then
tag the commit (`v3.0`), or run the *Release* workflow with that tag. F-Droid
picks up new tags on its own and builds the version whose `versionCode` went up.
It reads the descriptions, screenshots and changelogs from that tagged commit,
so a change to the store presentation only shows once a new version is tagged.
Its build recipe lives in
[fdroiddata](https://gitlab.com/fdroid/fdroiddata/-/blob/master/metadata/dev.mlg.quedalle.yml).

## License

[GPL-3.0-only](LICENSE) — Copyright (C) 2024 Matthieu Georger
