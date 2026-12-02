<div align="center">

<img src="docs/assets/logo.png" alt="Maru logo" width="120" />

# Maru

**A pure Kotlin anime & manga companion for Android — built with Jetpack Compose, Liquid Glass optics, and a sandboxed QuickJS plugin engine.**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.4.10-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Android API](https://img.shields.io/badge/Android-API%2026%2B%20(Target%2035)-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/Torch121/Maru-releases?include_prereleases&label=Release)](https://github.com/Torch121/Maru-releases/releases)
[![GitHub Stars](https://img.shields.io/github/stars/Torch121/Maru-releases?style=flat)](https://github.com/Torch121/Maru-releases/stargazers)

[What is Maru](#what-is-maru) • [Screenshots](#screenshots) • [Features](#features) • [Getting Started](#getting-started) • [Using `manage.sh`](#using-managesh) • [Plugins](#plugin-development) • [Architecture](#architecture-overview) • [Roadmap](#roadmap)

</div>

---

## 📖 What is Maru?

**Maru** (〇) is an open-source, pure Kotlin Android application for tracking, streaming, reading, and managing **anime** and **manga/manhwa/manhua**, wrapped in a tactile **Liquid Glass** interface.

> [!IMPORTANT]
> **Maru ships with zero built-in content sources.**  
> All streaming and reading sources are supplied solely by user-installed JavaScript plugins or user-added signed repositories. You are fully responsible for the plugins you install and for complying with applicable laws and each website's terms of service.

---

## 🖼️ Screenshots

Screenshots are stored in `docs/screenshots/`. The table below tracks the showcase screens and their capture status:

| Screen | File Path | Status |
| --- | --- | --- |
| **Explore** | `docs/screenshots/explore.png` | Pending capture |
| **Anime Catalog** | `docs/screenshots/anime.png` | Pending capture |
| **Manga Catalog** | `docs/screenshots/manga.png` | Pending capture |
| **Library** | `docs/screenshots/library.png` | Pending capture |
| **Anime Player** | `docs/screenshots/player.png` | Pending capture |
| **Manga Reader** | `docs/screenshots/reader.png` | Pending capture |
| **Settings** | `docs/screenshots/settings.png` | Pending capture |
| **Plugins & Sources** | `docs/screenshots/plugins.png` | Pending capture |

> [!TIP]
> Capture screenshots directly from a connected Android device with:
> `./manage.sh screenshot docs/screenshots/explore.png`

---

## ✨ Features

### 🧭 Explore & Discovery
- **Customizable Explore Feed**: Reorder or toggle rows (*Continue Watching & Reading*, *New Today*, *Airing Calendar*, *For You*, *Trending Anime*, *Trending Manga*, *This Season*).
- **On-Device "For You"**: Local taste matching computed on-device with nothing uploaded.
- **Anime & Manga Catalogs**: Multi-filter browsing (genre, year, season, status, format, minimum score), saved filter presets, random pick, and *Hide in Library*.
- **Offline Continue Cache**: Resume watching and reading progress even when offline.

### 🎬 Anime Player
- **Media3 ExoPlayer Engine**: Adaptive **HLS**, **DASH**, and **MP4** playback backed by `OkHttpDataSource` with per-source/per-stream custom headers.
- **Subtitles & Streams**: External **VTT** / **SRT** subtitle selection, customizable subtitle edge styles, quality switching, and silent signed-URL refresh before expiry.
- **Controls & Modes**: Configurable **Skip Intro** duration, **Picture-in-Picture (PiP)**, mini-player bar, orientation lock, buffer presets (*Low Latency*, *Balanced*, *Large*), and **Ambient Mode** (*Low Power* 4-edge glow or *Full* blurred frame backdrop).

### 📚 Manga, Manhwa & Manhua Reader
- **Reading Modes & Directions**: **Single Page**, **Double Spread** (with *Shift First Page* and *Split RTL/LTR*), and **Long Strip** (webtoon), across RTL, LTR, and vertical pagers.
- **60 fps Tiled Image Pipeline**: `BitmapRegionDecoder` tiling for tall strips, animated GIF/WebP support (API 28+), border auto-crop, and `ColorMatrix` visual filters.
- **Zoom & Gestures**: *Fit Width*, *Fit Screen*, *Fit Height*, *Original Size*, *Smart Fit*, configurable double-tap zoom, tap zones (*L-Shaped*, *Kindle*, *Edge*, *Off*), volume-key page turns, auto-scroll, and long-press image actions (Save, Share, Copy, Wallpaper).
- **Chapter Flow & Comfort**: Preloading, corner progress badge/clock/battery, custom reader backgrounds (*Follow Theme*, *Charcoal Dark*, *AMOLED Black*, *Warm Sepia*, *Paper Light*), and incognito reading.

### ⬇️ Downloads
- **Persistent Room + WorkManager Queue**: Foreground notification service with Pause, Resume, and Cancel actions.
- **Anime & Manga Offline Engines**: `HlsSource` (Media3 `DownloadManager` with bundled subtitles/audio) and `HttpSource` (page-by-page retry, SHA-256 manifest verification, Data Saver WebP compression).
- **Storage & Policies**: App-private storage or external SAF folder picker, free-space guards, Wi-Fi-only / cellular confirmation / battery-saver gates, auto-delete watched/read, and auto-download next.

### 🗂️ Library & Categories
- **Custom Categories & Sorting**: Sort by *Last Updated*, *Unread / Unwatched*, *Title*, *Score*, *Date Added*, or *Most Progress*.
- **Backup & Sync**: Library statistics, JSON backup export/restore, multi-select batch actions, and tracker sync conflict resolution.

### 🔗 Trackers (AniList & MyAnimeList)
- **AniList**: GraphQL API integration with OAuth 2.0 Implicit Grant (`maru://auth/anilist`).
- **MyAnimeList**: MAL API v2 integration with OAuth 2.0 PKCE (`maru://auth/mal`).
- **Two-Way Tracking**: Status, episode/chapter progress, score editing, and conflict policies (*Ask Each Time*, *Prefer Tracker*, *Prefer Local*).

### 🧩 Plugin System
- **Sandboxed QuickJS Runtime**: Each call runs in an isolated QuickJS context with strict CPU, heap, stack, timeout, and output caps.
- **Capability Permissions & NetGuard**: Explicit `network`, `storage`, `settings.read`, `settings.write`, and `crypto` permissions, plus `allowedHosts` + post-DNS SSRF protection.
- **Trust & Verification**: Ed25519 + TOFU key pinning for signed HTTPS repositories; standalone local plugins show an `UNVERIFIED` badge and plain-language permission review sheet.
- **In-App Developer Tools**: 5-step contract Test Runner, live Logs, HTTP Request Inspector, and interactive JS REPL with hot reload.

### 🫧 Liquid Glass Design & Settings
- **Liquid Glass UI**: Custom backdrop optics (`kyant0/backdrop`), elastic jelly physics, progressive blur top bars, and expressive navigation dock.
- **Unified Searchable Settings**: Backed by Jetpack DataStore Preferences across Downloads, Player, Manga Reader, Appearance, Library & Updates, Sources & Plugins, Privacy & Data (DoH Cloudflare/Google/Quad9, proxy, `FLAG_SECURE`, biometric lock), Tracking, and Advanced diagnostics (including in-app **Check for App Updates** against `Torch121/Maru-releases`).

---

## 📦 Download & Updates

Official APK builds, SHA-256 checksums, and update metadata (`version.json`) are published publicly at **[Torch121/Maru-releases](https://github.com/Torch121/Maru-releases/releases)**:

- **Direct download**: Grab the latest `maru-v*-release.apk` from [GitHub Releases](https://github.com/Torch121/Maru-releases/releases/latest).
- **Obtainium**: Add `https://github.com/Torch121/Maru-releases` as a GitHub source for automatic update tracking.
- **In-app check**: Open **Settings → Advanced → Check for App Updates** inside Maru to check `Torch121/Maru-releases` for newer releases.

<details>
<summary><strong>Maintainer setup: publishing from a private source repo</strong></summary>

1. Create and seed the public releases repository (docs, license, logo, and issue templates only—no source code):
   ```bash
   ./manage.sh github setup-releases-repo --repo Torch121/Maru-releases
   ```
2. In your private `Torch121/Maru` repository settings (**Settings → Secrets and variables → Actions**), add a fine-grained PAT (`MARU_PUBLIC_RELEASE_TOKEN`) with `Contents: Read & Write` scoped only to `Torch121/Maru-releases`.
3. Tag and release with `./manage.sh release --bump patch` followed by `./manage.sh github release` (or push a `v*` tag to trigger `.github/workflows/release.yml`).

</details>

---

## 🚀 Getting Started

### Requirements

- **JDK**: Java 17 (Temurin or OpenJDK 17)
- **Android SDK**: `compileSdk 37`, `targetSdk 35`, `minSdk 26` (Android 8.0+)
- **Device / Emulator**: Physical Android device with USB/Wireless Debugging or Android Emulator
- **Bash**: Standard Linux/macOS Bash environment (no extra CLI dependencies required; `fzf`, `gum`, and `gh` are optional)

### Clone & Configure

```bash
git clone https://github.com/Torch121/Maru.git
cd Maru

# Check Java, Android SDK, ADB, and tracker API reachability
./manage.sh doctor
```

### Configure OAuth Client IDs (No Secrets Committed)

`gradle.properties` intentionally keeps OAuth client IDs blank in version control. Set your own AniList / MyAnimeList Client IDs in git-ignored `local.properties` using the CLI:

```bash
./manage.sh oauth set <ANILIST_CLIENT_ID> <MAL_CLIENT_ID>
```

Redirect URIs to register in your OAuth app settings:
- **AniList**: `maru://auth/anilist`
- **MyAnimeList**: `maru://auth/mal`

You can also supply IDs via environment variables (`ANILIST_CLIENT_ID`, `MAL_CLIENT_ID`) or Gradle `-P` flags.

### Build & Run

```bash
# Build Debug APK and auto-install/launch on a connected device
./manage.sh build

# Or launch the interactive TUI menu
./manage.sh
```

---

## 🛠️ Using `manage.sh`

`manage.sh` (delegating to [`scripts/maru-cli.sh`](scripts/maru-cli.sh)) provides an interactive boxed menu with arrow-key navigation, number shortcuts, `fzf`/`gum`/built-in search, recent actions history, spinners, step timers, `build-logs/`, and non-interactive CI flags (`--yes`, `--dry-run`, `--quiet`, `--verbose`, `--no-color`).

<details>
<summary><strong>Command Reference & Examples</strong></summary>

| Command | Description | Example |
| --- | --- | --- |
| `./manage.sh` | Open interactive menu | `./manage.sh` |
| `status` | Version, OAuth (masked), APKs & devices | `./manage.sh status` |
| `build` | Build Debug/Release APK or AAB | `./manage.sh build --release --no-install` |
| `release` | Full signed release flow to `dist/` | `./manage.sh release --bump patch` |
| `test` | Multi-module unit tests & Android Lint | `./manage.sh test all` |
| `lint-fix` | Run formatting (if set) & Android Lint | `./manage.sh lint-fix` |
| `size` | Inspect APK breakdown (DEX, ABIs, res) | `./manage.sh size release` |
| `deps` | Inspect declared versions & dependency tree | `./manage.sh deps` |
| `doctor` | Check JDK, SDK, ADB & tracker endpoints | `./manage.sh doctor` |
| `oauth` | Configure/test AniList & MAL OAuth | `./manage.sh oauth test-api` |
| `version` | Show, set, or bump `version.properties` | `./manage.sh version bump minor` |
| `changelog` | Generate grouped Markdown changelog | `./manage.sh changelog` |
| `screenshot` | Capture device screenshot to `dist/media/` | `./manage.sh screenshot` |
| `record` | Record device screen to `dist/media/` | `./manage.sh record --time 20` |
| `adb-wifi` | Pair & connect ADB over Wi-Fi | `./manage.sh adb-wifi` |
| `info` | Masked system report for bug reports | `./manage.sh info` |
| `clean` | Clean Gradle outputs (`--all` deep purge) | `./manage.sh clean --all` |
| `github` | Status, setup, safe upload, public release & CI | `./manage.sh github setup-releases-repo` |
| `completion` | Generate bash, zsh, or fish completion | `./manage.sh completion bash` |
| `help` | Detailed command help & examples | `./manage.sh help release` |

</details>

---

## 🧩 Plugin Development

Documentation and working examples live in the repository:
- **Overview & Quickstart**: [`docs/PLUGINS.md`](docs/PLUGINS.md)
- **Full JS Contract & Host API v1**: [`docs/plugin-authoring.md`](docs/plugin-authoring.md)
- **Signed Repository Format (Ed25519 + TOFU)**: [`docs/repo-format.md`](docs/repo-format.md)
- **JSON Schemas**: [`docs/schemas/`](docs/schemas/)
- **Sample Plugins**: [`samples/reference-plugin/`](samples/reference-plugin/) (plus `hianime-plugin`, `witanime-plugin`, `comix-plugin`, `mangaball-plugin`)

### Minimal Manifest (`manifest.json`)

```json
{
  "id": "com.example.source",
  "name": "Example Source",
  "version": 1,
  "versionName": "1.0.0",
  "pluginApi": ">=1.0 <2.0",
  "minHostApi": 1,
  "entry": "plugin.js",
  "mediaType": "anime",
  "permissions": ["network", "settings.read"],
  "allowedHosts": ["example.com"],
  "allowCleartext": false,
  "sha256": "<64-char-lowercase-hex-sha256>"
}
```

### Permission Model

- **`network`**: Grants `host.http.*`, strictly confined to `allowedHosts` (HTTPS-only unless `allowCleartext: true`).
- **`storage`**: Grants `host.storage.*` (256 KB per-plugin key-value store).
- **`settings.read` / `settings.write`**: Grants plugin-scoped `host.settings.*`.
- **`crypto`**: Grants `host.crypto.*` (SHA-256, MD5, HMAC-SHA256, Base64).
- Always exposed without extra permissions: `host.html` (Jsoup CSS queries), `host.json`, and `host.log`.

---

## 🏗️ Project Structure & Tech Stack

<details>
<summary><strong>Repository Tree</strong></summary>

```text
Maru/
├── app/                 # Android Compose UI, ViewModels, Media3 Player, Manga Reader, Room, Downloads
├── core-model/          # Shared Kotlin domain models, Provider contract, Semver & JSON schemas
├── plugin-runtime/      # QuickJS sandbox, host bridges (http/html/crypto/storage), NetGuard, OutputValidator
├── plugin-manager/      # Plugin installer, Room store, Ed25519 + TOFU verifier, staged updates & rollback
├── plugin-tools/        # Contract TestRunner, SchemaFieldDiff, LogStore, HTTP inspector, live JS REPL
├── samples/             # Reference and example anime/manga plugins for testing
├── docs/                # Plugin authoring guide, repo format, torrent design, schemas & assets
├── scripts/             # Backing CLI implementation (maru-cli.sh)
├── manage.sh            # Top-level management script wrapper
├── version.properties   # Managed VERSION_NAME and VERSION_CODE
└── gradle/              # Gradle wrapper & libs.versions.toml version catalog
```

</details>

### Tech Stack

| Layer | Technology |
| --- | --- |
| **Language** | Kotlin `2.4.10` + Coroutines `1.9.0` |
| **UI & Optics** | Jetpack Compose (BOM `2024.11.00`), Material 3 `1.5.0`, [`backdrop`](https://github.com/kyant0/Backdrop) `2.0.1`, Tablar Icons |
| **Media Playback** | AndroidX Media3 `1.5.1` (ExoPlayer, HLS, DASH, OkHttp DataSource, MediaSession, Database) |
| **Persistence** | Room `2.7.0` (KSP), Jetpack DataStore Preferences `1.2.1`, AndroidX Security Crypto |
| **Background Work** | WorkManager `2.10.0` + Foreground Data Sync Service |
| **Images** | Coil `2.7.0` + custom `BitmapRegionDecoder` tiling & animated decoder |
| **Networking** | OkHttp `4.12.0` (with optional DoH & proxy), Gson, `kotlinx.serialization` |
| **Plugin Engine** | `quickjs-kt` `1.0.18`, Jsoup `1.24.1`, Google Tink `1.8.0` (Ed25519) |
| **DI Pattern** | Pure Kotlin manual singleton factories (`getInstance`) |

### Architecture Overview

```mermaid
flowchart TD
    UI["Compose UI (Explore, Catalogs, Library, Player, Reader, Settings)"] --> VM["Feature ViewModels (StateFlow)"]
    VM --> REPO["MaruRepository & Managers (Downloads, Settings, TrackerSession)"]
    REPO --> DB["Room Database & DataStore Preferences"]
    REPO --> API["AniList GraphQL & MyAnimeList v2 APIs"]
    REPO --> GW["PluginProviderGateway & CircuitBreaker"]
    GW --> PM["plugin-manager (Installer, Ed25519 + TOFU, Updater)"]
    GW --> PR["plugin-runtime (QuickJS Sandbox, NetGuard, OutputValidator)"]
    PR --> JS["User JS Plugins (Anime & Manga Sources)"]
```

---

## 🗺️ Roadmap

- [x] Pure Kotlin Room + WorkManager + Media3 Downloads Engine (Anime HLS & Manga HTTP)
- [x] Tiled Manga / Manhwa / Manhua Reader with offline manifest verification & Data Saver WebP
- [x] Ambient Mode video glow (`LOW_POWER` & `FULL`) and Picture-in-Picture playback
- [x] Sandboxed QuickJS Plugin Engine with NetGuard SSRF defense & Ed25519 TOFU repositories
- [ ] Rust BitTorrent engine (`librqbit` + UniFFI `libmaru_torrent.so` wired into `TorrentSource`; see [`docs/torrent-engine.md`](docs/torrent-engine.md))
- [ ] On-device instrumented smoke test (`:app:connectedDebugAndroidTest`) & R8 runtime verification
- [ ] ASS/SSA styled subtitle rendering in ExoPlayer
- [ ] Signed public release builds & reproducible F-Droid / GitHub Release packaging

---

## 🤝 Contributing

Contributions are welcome! Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) before opening a pull request.

- **Branches**: Branch off `main` (`feat/...`, `fix/...`, `docs/...`).
- **Commits**: Use Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`).
- **Checks**: Run `./manage.sh test all` (unit tests across all 5 Gradle modules + Android Lint) before pushing.
- **Security**: Report vulnerabilities privately per [`SECURITY.md`](SECURITY.md).

---

## 📄 License

Maru is licensed under the **GNU General Public License v3.0** — see [`LICENSE`](LICENSE) for full terms.

## 🙏 Credits & Acknowledgments

- [Jetpack Compose](https://developer.android.com/compose) & [AndroidX Media3](https://developer.android.com/media/media3)
- [`kyant0/backdrop`](https://github.com/kyant0/Backdrop) for Liquid Glass backdrop optics
- [`dokar3/quickjs-kt`](https://github.com/dokar3/quickjs-kt) for Kotlin Multiplatform / Android QuickJS bindings
- [Google Tink](https://developers.google.com/tink) for Ed25519 cryptographic verification
- [AniList](https://anilist.co/) and [MyAnimeList](https://myanimelist.net/) for tracker APIs

## ⚖️ Disclaimer

Maru is a media tracking, playback, and reading client. It does **not** host, index, provide, or distribute any anime, manga, or copyrighted media, nor does it include any built-in scraping sources. Users are solely responsible for any plugins or repositories they choose to add and must comply with local laws and content providers' terms of service.
