# Sefu (MDM Mobile) — a download manager for Android

A native Kotlin download manager: multi-connection downloads, resume, a built-in browser that
captures downloads (with the page's cookies), link sharing and "open with" support,
clipboard watching, and protection from broken files.

- Android 6.0 or newer (minSdk 23). Android 6 to 9 support is new and has not been tested on real devices.
- One universal APK for armv7, arm64 and x86: there is no native code.
- Signing: the debug and release builds are signed with a fixed key stored in `app/debug.keystore`,
  so every build installs directly and updates the previous one.

## Features

- **Fast downloads:** each file is cut into segments, one connection per segment. When a connection
  becomes free, the largest remaining part of a running segment is split in half. Connections per
  download and simultaneous downloads can be set to "unlimited" (connections are capped at 64).
- **Resume:** survives dropped connections, app restarts and phone reboots.
- **Built-in browser:** every download goes to the app's own manager, with the page's cookies, user
  agent and referer, so logged-in downloads work. `blob:` and `data:` downloads (pages that build
  the file in JavaScript) are supported. Ads and trackers are blocked (EasyList / EasyPrivacy, update
  from Settings). Search with Google or Brave Search. You can also open pages in Brave or Chrome.
- **Broken or expired links:** when a download fails for a definite reason (expired link, 404, login
  needed, a web page instead of a file), a dialog explains it and asks whether to keep the part that
  was already downloaded. A kept part can be continued later with a new link; the new link is
  refused if it points to a file of a different size. Saved parts are managed in
  Settings > Storage management. If you download a file with the same name, the app offers to
  continue the saved part.
- **Interface:** Material 3 design, dark / light / system theme, floating bottom navigation (Home, My
  files, Statistics, More), a side menu (the three-lines button), a details screen with a speed chart,
  and a list filter. The app bundles its own fonts (Inter, and DejaVu Sans for Arabic) so the look
  does not depend on the phone's system font.
- **Languages:** Arabic, English, French, Spanish, German (Settings > Language).
- **Save location:** a default folder in Settings, or per download (a "Save to" button in the add and
  confirm dialogs). Internal storage only (an Android 10 limitation).

## Build

1. Install Android Studio (Hedgehog or newer) and open this folder. Wait for the Gradle sync
   (internet is needed the first time).
2. Build > Build Bundle(s) / APK(s) > Build APK(s).
   Output: `app/build/outputs/apk/debug/app-debug.apk`

From the command line (run `gradle wrapper --gradle-version 8.7` once to create `gradlew`):

```
./gradlew assembleDebug      # or assembleRelease
```

### Build with GitHub Actions (no computer needed)

1. Upload `MDMMobile.zip` to a GitHub repository.
2. Add `.github/workflows/build.yml` that unzips it and runs `gradle assembleDebug`
   (the workflow in this repository's history does this and writes any compile errors to
   `build-error.txt` in the repository).
3. Download the `MDMMobile-apk` artifact from the Actions tab.

## Usage

- Tap **Add link**, paste a link, or open the browser; any download there goes to the manager.
- Long-press a link in the browser: **Download link**.
- From another browser: share the link to the app, or choose it from "Open with". Select a link's
  text in any app and pick the app from the selection menu.
- Tap a card for its details. Long-press a card to delete it. The round button pauses, resumes or
  opens the file.
- Files are saved in `Download/MDM`. Allow the storage permission on first launch.

## Testing expired links

`tools/expiring_server.py` is a small test server (Python 3.9+, no packages, e.g. in Termux). It
serves a large test file through links that expire after 180 seconds and cuts running transfers when
a link expires, like a real expiring link.

```
python3 tools/expiring_server.py                 # press Enter for a new link
python3 tools/expiring_server.py verify FILE     # check that a finished file is intact
```

Options: `--ttl 180 --size-mb 400 --rate-mb 1.5 --port 8080 --no-cut`.

## Downloaders (version 0.5)

Open the side menu (the three-lines button) and pick a downloader. Links shared to the app, pasted in
"Add link" or copied are sent to the right one automatically.

- **Torrent and Magnet** (libtorrent): magnet links, links to `.torrent` files, or a `.torrent` file
  from the phone. It stops when the files are complete (no seeding) and downloads all files.
- **FTP:** `ftp://user:password@host/path/file` (user and password optional), with resume.
  FTPS and SFTP are not supported.
- **HLS (M3U8):** quality list, AES-128 encrypted streams, fragmented MP4 and TS streams. Segments are
  downloaded in parallel, then joined (and converted to MP4 when the phone can). Live streams and
  DRM / SAMPLE-AES streams are not supported.
- **MPEG-DASH (MPD):** quality list, video and audio are downloaded and combined. First period only.
  Protected (DRM) and live streams are not supported.
- **YouTube** (up to 4K, quality picker) and **YouTube Music** (audio): through NewPipeExtractor.
  Video and audio are downloaded as two files by the multi-connection engine and joined with
  Android's own muxer (MP4 for up to 1080p, WebM for VP9 above that). If the phone cannot join them,
  both files are kept.
- **Bilibili:** through the site's public API (including the WBI signature). Higher qualities need an
  account: sign in to Bilibili in the built-in browser first, the app shares that session.

Notes:

- YouTube changes its system often. When extraction stops working, raise the NewPipeExtractor
  version in `app/build.gradle.kts` (and rebuild). Downloading from YouTube goes against its terms and
  Google Play does not allow such apps, so releases are distributed outside the Play Store.
- DRM-protected content (for example offline downloads inside the YouTube Music app) is not supported.
- Downloads of the other kinds are not resumable from a new link: only plain HTTP downloads can keep
  a partial file.

## Gallery

Downloads stay out of the gallery and music apps: a `.nomedia` file is added to the download folder
and the media scanner is not asked to index the files (Settings > Hide downloads from the gallery).
Standard shared folders (Download, Pictures, Movies, Music, DCIM, Documents) never get a `.nomedia`
file, because it would hide other apps' files too. Files saved by older versions may stay in the
gallery until the phone rescans its media.

## Known limits

- The project has not been compiled or run by its author's tooling (no Android SDK there): a build can
  show small compile errors the first time. Report them with the error text.
- A server without byte-range support gives one connection and no resume.
- The app cannot intercept downloads from Chrome automatically (an Android restriction): use the
  built-in browser or the share menu.
- The ad blocker is domain-based, not Brave Shields. For Shields, open Brave itself and share the link
  to the app.
- External SD cards cannot be used as a save folder on Android 10.
- Keep the app out of battery optimization if downloads should continue with the screen off.
- Notifications follow the system language, not the in-app language.
- Android 6 and 7 do not trust Let's Encrypt's current root certificate: the app bundles it
  (`res/raw`) for those versions.

## Third-party licenses

- Inter font (SIL OFL 1.1) and DejaVu Sans (Bitstream Vera / DejaVu license): see `licenses/`.
- OkHttp, AndroidX and Material Components (Apache 2.0).
- NewPipeExtractor (GPL-3.0-or-later), jlibtorrent and libtorrent (MIT / BSD).

## License

GNU GPL v3 or later (see `LICENSE`). The download engine design follows Mister Download Manager
(https://github.com/anefzaoui/misterdownloadmanager, GPL-3.0-or-later); see `NOTICE.md`.
If you share the APK, you must also share this source code.
