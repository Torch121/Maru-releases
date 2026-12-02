# Maru Rust Torrent Engine Design (`TorrentSource`)

Status: **Planned (Design & Kotlin slot ready; pure Kotlin only for now)**  
Feature flag: `Settings > Downloads > Torrent engine (Preview slot)` (`AppSettingsManager.torrentEnabled`, default `false`)

## 1. Architecture Overview

When torrent downloads are enabled in a later phase, all BitTorrent protocol logic will live in a self-contained Rust native library bridged into Maru's Kotlin `DownloadSource` contract via **UniFFI**. Neither `MaruDownloadManager`, `MaruDownloadWorker`, Room `downloads`, nor Compose UI screens need architectural changes because they already communicate exclusively through `DownloadSource` and `TorrentMetadata`.

```
Downloads UI (File list, Seeders/Peers, Select-files sheet)
        │
        ▼
MaruDownloadManager (Room queue, WorkManager, speed/network/battery policies)
        │  dispatches DownloadRequest(sourceKind = TORRENT)
        ▼
Kotlin TorrentSource : DownloadSource   <-- Currently stubbed ("not available yet")
        │  UniFFI Kotlin bindings (maru_torrent.kt)
        ▼
libmaru_torrent.so (Rust + tokio + librqbit + uniffi)
```

## 2. Cargo Workspace & Crate Layout

Create a Cargo workspace at `rust/`:

```
rust/
├── Cargo.toml                  # workspace members = ["maru-torrent"]
└── maru-torrent/
    ├── Cargo.toml              # crate-type = ["cdylib"], librqbit, tokio, uniffi
    ├── src/
    │   ├── lib.rs              # UniFFI exports & runtime lifecycle
    │   ├── engine.rs           # librqbit Session wrapper, storage dir, DHT/trackers
    │   └── progress.rs         # Periodic TorrentProgress callback / channel bridge
    └── maru_torrent.udl        # (or proc-macro #[uniffi::export] definitions)
```

### Key Dependencies (`maru-torrent/Cargo.toml`)
- `librqbit` — pure-Rust BitTorrent v1/DHT/magnet session engine with selective file download bitmasks, sequential streaming support, and built-in rate limiting.
- `tokio` (`rt-multi-thread`, `sync`, `time`) — owned inside a lazily initialized `OnceLock<tokio::runtime::Runtime>` so Android UI/IO threads never block on engine startup.
- `uniffi` — generates memory-safe Kotlin bindings + `JNA` / `System.loadLibrary("maru_torrent")` glue matching `TorrentMetadata`, `TorrentFileEntry`, and `DownloadProgressEvent`.

## 3. Android Cross-Compilation (`cargo-ndk`)

Build native shared libraries for all supported Android ABIs using [`cargo-ndk`](https://github.com/bbqsrc/cargo-ndk) targeting Maru's `minSdk`:

```bash
cargo ndk \
  -t arm64-v8a \
  -t armeabi-v7a \
  -t x86_64 \
  -p 26 \
  -o ../app/src/main/jniLibs \
  build --release
```

Expected Gradle integration (later):
- Place compiled `libmaru_torrent.so` files under `app/src/main/jniLibs/<abi>/`.
- Generate `maru_torrent.kt` with `uniffi-bindgen generate --library ... --language kotlin --out-dir app/src/main/kotlin`.
- Optional Gradle task `buildRustTorrentEngine` gated cleanly when NDK + `cargo-ndk` are present.

## 4. UniFFI Contract Mapped to `TorrentSource`

| Kotlin `DownloadModels` / `DownloadSource` | Rust UniFFI Interface |
| --- | --- |
| `TorrentSource.inspect(magnetOrUri)` | `suspend fn inspect_torrent(uri: String) -> TorrentMetadataSnapshot` |
| `TorrentSource.start(request)` | `fn start_torrent(download_id: String, uri: String, output_dir: String, selected_file_indices: Vec<u32>, max_kbps: u32)` |
| `TorrentSource.pause(download_id)` | `fn pause_torrent(download_id: String)` |
| `TorrentSource.resume(download_id)` | `fn resume_torrent(download_id: String)` |
| `TorrentSource.cancel(download_id)` | `fn cancel_torrent(download_id: String, delete_files: bool)` |
| `TorrentSource.progress: Flow` | `TorrentProgressListener` callback interface emitting `(bytes_done, bytes_total, seeders, peers, download_bps, state)` every ~500 ms |

### Storage & SAF Considerations
- `librqbit` writes chunks randomly across selected files, which requires POSIX random-access (`pread`/`pwrite`) file descriptors.
- When the user selects an app-private directory, pass `DownloadStorageManager.defaultRootDir/torrents/<id>` directly as `output_dir`.
- When the user selects an external **SAF tree URI**, either pass `/proc/self/fd/<fd>` descriptors opened via `ContentResolver` or download to app-private staging and copy finished files sequentially to SAF `DocumentFile` on completion.

### Policy Enforcement
- `MaruDownloadManager` handles **Wi-Fi only**, **cellular prompt**, **battery saver / low battery**, and **max parallel downloads**, calling `pause()` / `resume()` on `TorrentSource` identically to `HttpSource` and `HlsSource`.
- Speed limits (`AppSettingsManager.downloadSpeedLimitKbps`) map directly into `librqbit` session rate-limiters.
