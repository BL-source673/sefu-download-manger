# Sefu — Android Download Manager & File Tools

Sefu (package `com.mdm.mobile`) is a free, open-source download manager for Android written in
Kotlin. It downloads files over HTTP/HTTPS, BitTorrent and FTP, saves HLS/DASH streams, extracts
media links from YouTube and Bilibili, and ships a built-in ad-blocking browser plus a file
explorer with archive and APK tools.

> **A note from the author**
>
> This is my first open-source project. I built it because I wanted a download manager that does
> everything in one place, and I am publishing it so other people can use it and improve it. It
> works, but it has not been battle-tested on every phone and every Android version, so **you
> should expect bugs**. If something breaks, please open an issue with your device model, Android
> version and the steps that led to the problem. Pull requests are very welcome.

---

## Features

### Downloads

- **Multi-connection engine.** Every file is split into segments, one connection each. When a
  connection becomes free, the largest remaining part of a running segment is split in half.
  Connections per download and simultaneous downloads can be set to unlimited (capped at 64).
- **Resume.** Survives dropped connections, app restarts and phone reboots.
- **Broken or expired links.** When a download fails for a definite reason (expired link, 404,
  login needed, an HTML page instead of a file) the app explains it and asks whether to keep the
  part that was already downloaded. A kept part can be continued later with a fresh link, and a
  link pointing to a file of a different size is refused.
- **Queue control.** Pause, resume, retry, reorder, per-download speed limits and a global limit.
- **Statistics.** Total size, file count, active and failed downloads, broken down by file type.

### Built-in browser

- Every download goes to Sefu's own manager with the page's cookies, user agent and referer, so
  logged-in downloads work.
- `blob:` and `data:` downloads (pages that build the file in JavaScript) are supported.
- Ads and trackers are blocked with EasyList / EasyPrivacy, updatable from Settings.
- Search with Google or Brave Search, and hand any page over to another installed browser.
- Choose which browser opens links: the built-in one, or any browser installed on the phone.

### Tools

| Tool | What it does |
| --- | --- |
| BitTorrent | Magnet links, `.torrent` files, sequential download, seeding control (libtorrent4j) |
| FTP | Download from FTP servers |
| HLS / DASH | Save a stream as a single MP4 |
| YouTube / YouTube Music | Pick a video or audio stream and download it (NewPipeExtractor) |
| Bilibili | Same, for Bilibili |

### Files

- **File explorer.** Browse the whole device, show or hide dot-files, create folders, rename,
  copy, move, delete, share, and open any file with the app that handles it.
- **Archives.** Create and extract ZIP, 7Z, TAR and TAR.GZ; extract RAR, GZ, BZ2 and XZ. Browse the
  contents of an archive without extracting it, and rename or delete entries inside ZIP, 7Z and TAR
  archives.
- **Disc images.** Browse and extract ISO 9660 images, including Joliet long file names.
- **APK installer.** Inspect an APK before installing it (name, package, version, SDK range,
  signing fingerprint, permissions), install it through the system installer, and see the real
  installer error code next to a plain-language explanation of what went wrong.
- **Integrity.** MD5 and SHA-256 of any file, and APK signature verification (v1 / v2 / v3).
- **Signing.** Re-sign an APK with your own keystore (JKS, PKCS#12 or BKS).

### Interface

- Material 3 design with dark, light and system themes.
- Bottom navigation (Home, My files, Statistics, More), a side menu, a details screen with a live
  speed chart.
- Ten languages: Arabic, English, German, Spanish, French, Hindi, Italian, Portuguese, Russian and
  Turkish. Every language is a plain `strings.xml` file, so adding another one is easy.
- Bundled fonts (Inter, DejaVu Sans for Arabic), so the layout does not depend on system fonts.

---

## Requirements

- Android 6.0 (API 23) or newer.
- Android 6 to 9 support is new and has not been tested on real devices.
- No native code of its own: one universal APK covers armeabi-v7a, arm64-v8a, x86 and x86_64.

## Install

Download the APK from the Releases page and open it on your phone. You will need to allow
installing apps from unknown sources for whichever app opens the file.

Every build is signed with the same key (`app/debug.keystore`), so a newer build installs over an
older one without uninstalling.

## Build from source

You need JDK 17 and the Android SDK with platform 34 and build-tools installed.

```bash
git clone <this repository>
cd MDMMobile

# point Gradle at your SDK (or set ANDROID_HOME instead)
echo "sdk.dir=/path/to/Android/sdk" > local.properties

./gradlew assembleDebug      # debug APK
./gradlew assembleRelease    # release APK (signed with the bundled debug key)
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

To build a smaller APK for one architecture only:

```bash
./gradlew assembleDebug -Parm64Only
```

## Project structure

```
app/src/main/java/com/mdm/mobile/
  MainActivity.kt           home, my files, statistics, side menu
  Manager.kt, Store.kt      download queue, persistence
  Engine.kt, Transfer.kt    the segmented HTTP engine
  TorrentJob.kt             BitTorrent (libtorrent4j)
  FtpJob.kt                 FTP
  Hls.kt, Dash.kt, Muxer.kt HLS / DASH streams and muxing
  YouTube.kt, Bilibili.kt   media extraction (NewPipeExtractor)
  BrowserActivity.kt        the built-in browser
  AdBlock.kt                EasyList / EasyPrivacy filtering
  FileBrowserActivity.kt    the file explorer
  Archive.kt, Iso.kt        archives and disc images
  ApkTool.kt                APK inspection, install, verify, sign
  ApkInstallActivity.kt     the standalone APK installer
  SettingsActivity.kt       settings, language picker, browser picker
  Prefs.kt, Util.kt         preferences and helpers
```

## Libraries

- NewPipeExtractor — YouTube and Bilibili extraction (GPL-3.0-or-later).
- libtorrent4j — BitTorrent (MIT / BSD).
- Apache Commons Compress — ZIP, 7Z, TAR, GZ, BZ2 and XZ (Apache-2.0).
- junrar — RAR extraction (UnRAR license).
- apksig — APK signature verification and signing (Apache-2.0).
- OkHttp — HTTP (Apache-2.0).
- AndroidX, Material Components, Kotlin coroutines.

Fonts bundled in the app: Inter (SIL OFL 1.1) and DejaVu Sans (Bitstream Vera / DejaVu license).
Their licence texts are in `licenses/`.

## Known limitations

- RAR and ISO images can be read but not modified. To change them, extract and repack.
- On Android 13 and newer, files inside another app's `Android/data` folder may be unreadable
  depending on the device.
- The download engine follows the architecture described in the notes of Mister Download Manager;
  see `NOTICE.md`.

## Contributing

Bug reports and pull requests are welcome. Please include the device model, the Android version and
a short description of what you did. If you are reporting a crash, the logcat output around the
crash helps a lot.

## License

Sefu is released under the **GNU General Public License v3.0 or later**. See `LICENSE`.
If you distribute a modified APK, you must also make the source available.
