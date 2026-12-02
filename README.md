<div align="center">

<img src="docs/assets/logo.png" alt="Maru logo" width="120" />

# Maru

**An anime & manga companion for Android — built with Jetpack Compose, Liquid Glass optics, and a sandboxed JS plugin engine.**

[![Android API](https://img.shields.io/badge/Android-API%2026%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Latest Release](https://img.shields.io/github/v/release/Torch121/Maru-releases?include_prereleases&label=Release)](https://github.com/Torch121/Maru-releases/releases)
[![GitHub Stars](https://img.shields.io/github/stars/Torch121/Maru-releases?style=flat)](https://github.com/Torch121/Maru-releases/stargazers)

[What is Maru](#what-is-maru) • [Screenshots](#screenshots) • [Features](#features) • [Download & Updates](#download--updates) • [Support & Disclaimer](#support--disclaimer)

</div>

---

## 📖 What is Maru?

**Maru** (〇) is an Android application for tracking, streaming, reading, and organizing **anime** and **manga/manhwa/manhua**, designed around a tactile **Liquid Glass** interface.

> [!IMPORTANT]
> **Maru ships with zero built-in content sources.**  
> Streaming and reading sources are supplied exclusively by user-installed JavaScript plugins or user-added signed repositories. You are solely responsible for the plugins you install and for complying with applicable laws and each website's terms of service.

---

## 🖼️ Screenshots

Screenshots live in `docs/screenshots/`:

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

---

## ✨ Features

### 🧭 Explore & Discovery
- **Customizable Explore Feed**: Reorder or toggle rows (*Continue Watching & Reading*, *New Today*, *Airing Calendar*, *For You*, *Trending Anime*, *Trending Manga*, *This Season*).
- **On-Device "For You"**: Local taste matching computed on your device with nothing uploaded.
- **Anime & Manga Catalogs**: Multi-filter browsing (genre, year, season, status, format, minimum score), saved filter presets, random pick, and *Hide in Library*.
- **Offline Continue Cache**: Keep your watching and reading progress accessible offline.

### 🎬 Anime Player
- **ExoPlayer Engine**: Smooth **HLS**, **DASH**, and **MP4** playback with per-stream custom headers.
- **Subtitles & Streams**: External **VTT** / **SRT** subtitle selection, customizable edge styles, quality switching, and silent stream URL refresh.
- **Controls & Modes**: Configurable **Skip Intro**, **Picture-in-Picture (PiP)**, mini-player bar, orientation lock, buffer presets (*Low Latency*, *Balanced*, *Large*), and **Ambient Mode** (*Low Power* edge glow or *Full* blurred frame backdrop).

### 📚 Manga, Manhwa & Manhua Reader
- **Reading Modes & Directions**: **Single Page**, **Double Spread** (with *Shift First Page* and *Split RTL/LTR*), and **Long Strip** (webtoon), across RTL, LTR, and vertical pagers.
- **High-FPS Tiled Pipeline**: Tiled rendering for long strips, animated GIF/WebP support, border auto-crop, and visual color filters.
- **Zoom & Gestures**: *Fit Width*, *Fit Screen*, *Fit Height*, *Original Size*, *Smart Fit*, double-tap zoom, tap zones (*L-Shaped*, *Kindle*, *Edge*, *Off*), volume-key page turns, auto-scroll, and long-press image actions (Save, Share, Copy, Wallpaper).
- **Reader Comfort**: Chapter preloading, corner progress badge/clock/battery, custom reader backgrounds (*Follow Theme*, *Charcoal Dark*, *AMOLED Black*, *Warm Sepia*, *Paper Light*), and incognito reading.

### ⬇️ Downloads
- **Background Queue**: Persistent queue with foreground notification controls (Pause, Resume, Cancel).
- **Offline Anime & Manga**: Offline HLS playback with bundled subtitles/audio and page-by-page manga downloads with integrity verification and Data Saver WebP compression.
- **Storage & Network Controls**: App-private or custom folder selection (SAF), free-space guards, Wi-Fi-only / cellular prompt / battery-saver gates, auto-delete watched/read, and auto-download next.

### 🗂️ Library & Categories
- **Custom Categories & Sorting**: Sort by *Last Updated*, *Unread / Unwatched*, *Title*, *Score*, *Date Added*, or *Most Progress*.
- **Backup & Sync**: Library statistics, JSON backup export/restore, multi-select batch actions, and tracker sync conflict resolution.

### 🔗 Trackers (AniList & MyAnimeList)
- **Two-Way Sync**: Sign in with **AniList** or **MyAnimeList** to sync status, episode/chapter progress, and scores.
- **Conflict Control**: Choose *Ask Each Time*, *Prefer Tracker*, or *Prefer Local*.

### 🧩 Sandboxed Plugin System
- **Isolated QuickJS Execution**: Plugins run in an isolated sandbox with strict CPU, memory, and timeout limits.
- **Permissions & Security**: Explicit capability permissions (`network`, `storage`, `settings`, `crypto`), host allowlists, HTTPS enforcement, and Ed25519 + TOFU repository verification.
- **Verified vs. Unverified**: Standalone local plugins display an `UNVERIFIED` badge and a plain-language permission review before installation.

### 🫧 Liquid Glass Design & Settings
- **Liquid Glass UI**: Fluid backdrop blur, elastic physics, progressive blur top bars, and an expressive navigation dock.
- **Searchable Settings**: Covers Downloads, Player, Reader, Appearance, Library & Updates, Sources & Plugins, Privacy & Data (DoH DNS, proxy, `FLAG_SECURE`, biometric app lock), Tracking, and Advanced diagnostics.

---

## 📦 Download & Updates

Official APK builds and checksums are published at **[Torch121/Maru-releases](https://github.com/Torch121/Maru-releases/releases)**:

- **Direct Download**: Grab the latest `maru-v*-release.apk` from [GitHub Releases](https://github.com/Torch121/Maru-releases/releases/latest) and verify its SHA-256 checksum if desired.
- **Obtainium**: Add `https://github.com/Torch121/Maru-releases` as a GitHub source to receive automatic update notifications.
- **In-App Check**: Open **Settings → Advanced → Check for App Updates** inside Maru to check for newer releases.

---

## 🛡️ Support & Disclaimer

- **Bug Reports & Feature Requests**: [Open an Issue](https://github.com/Torch121/Maru-releases/issues)
- **Security Issues**: Please report vulnerabilities privately per [`SECURITY.md`](SECURITY.md)
- **Community Guidelines**: [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)

### Disclaimer

Maru is a media tracking, playback, and reading client. It does **not** host, index, provide, or distribute any anime, manga, or copyrighted media, nor does it include any built-in scraping sources. Users are solely responsible for any plugins or repositories they choose to add and must comply with local laws and content providers' terms of service.
