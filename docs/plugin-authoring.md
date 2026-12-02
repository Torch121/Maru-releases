# Maru JS Plugin Authoring Guide

This document describes everything required to build, manifest, package, and test a Maru JavaScript plugin from scratch. Complete working examples live in [`samples/demo-plugin/`](../samples/demo-plugin/) and [`samples/reference-plugin/`](../samples/reference-plugin/).

---

## 1. Package Layout

A plugin package is a `.zip` archive (or single `.js` file for quick local testing) containing:

```text
my.author.source/
  manifest.json   (required)
  plugin.js       (required — or whatever path "entry" declares)
  icon.png        (optional)
  CHANGELOG.md    (optional)
```

Zip safety rules enforced on install:
- Uncompressed package total size max: **10 MB**, max **128** entries, download cap **5 MB**.
- `manifest.json` must live at archive root (`manifest.json`) or inside a single top-level directory (`my-plugin/manifest.json`).
- Entry paths containing `..`, leading `/` or `\`, or NUL bytes are rejected.

---

## 2. `manifest.json` Specification

Schema: [`docs/schemas/manifest.schema.json`](schemas/manifest.schema.json)

```json
{
  "id": "com.example.source",
  "name": "Example Source",
  "version": 1,
  "versionName": "1.0.0",
  "pluginApi": ">=1.0 <2.0",
  "minHostApi": 1,
  "entry": "plugin.js",
  "permissions": ["network", "storage", "settings.read", "crypto"],
  "allowedHosts": ["example.com", "cdn.example.com"],
  "allowCleartext": false,
  "sha256": "<64-char lowercase hex sha256 of plugin.js>",
  "lang": "en",
  "description": "Short summary shown in Plugins Manager"
}
```

### Field rules
- `id`: reverse-domain lowercase identifier (`^[a-z0-9]+(\.[a-z0-9_-]+)+$`).
- `name`: non-empty display name.
- `version`: strictly increasing integer (`>= 1`).
- `pluginApi`: semver range string (e.g. `">=1.0 <2.0"`, `"^1.0"`, `"~1.2"`). Must overlap Maru's supported range (`>=1.0 <2.0`).
- `minHostApi`: minimum integer Host API version required (current Host API is `1`).
- `entry`: relative path inside package to the JS file (default `"plugin.js"`).
- `sha256`: 64-character lowercase hexadecimal SHA-256 digest of the `entry` file bytes (`sha256sum plugin.js`).
- `permissions`: zero or more unique strings from:
  - `"network"` — enables `host.http.*`, restricted to `allowedHosts`.
  - `"storage"` — enables persistent per-plugin key-value store `host.storage.*` (256 KB cap).
  - `"settings.read"` / `"settings.write"` — read/write plugin-scoped user settings via `host.settings.*`.
  - `"crypto"` — enables `host.crypto.*` (SHA-256, MD5, HMAC-SHA256, Base64).
- `allowedHosts`: domain allowlist (`"example.com"` or wildcard `"*.example.com"`). Must contain hostnames only (no scheme, slashes, or spaces). If `permissions` includes `"network"` and `allowedHosts` is empty, all HTTP requests fail with `PermissionDenied`.
- `allowCleartext`: `false` (HTTPS only, recommended) or `true` (allows `http://`, flagged on review screen).

**No permission, no API:** Any capability not granted in `manifest.json` is omitted from `globalThis.host` inside the QuickJS context.

---

## 3. JavaScript Contract (`plugin.js`)

Maru executes each plugin method inside a **fresh isolated QuickJS context** with a global `const plugin = { ... };` object. Both synchronous functions and `async` functions returning Promises are supported.

Do **not** rely on in-memory JS globals surviving across calls (`search` -> `details` -> `episodes` -> `servers` -> `stream`); persist state in `host.storage` if permitted, or pass IDs through your data models.

### Required methods

1. `async search(query, page)` -> [`docs/schemas/paged-shows.schema.json`](schemas/paged-shows.schema.json)
   - `query`: string (may be `""` when browsing default/featured items)
   - `page`: 1-based integer (`>= 1`)
   - Returns:
     ```json
     {
       "items": [
         {
           "id": "show-123",
           "title": "Example Title",
           "posterUrl": "https://cdn.example.com/poster.jpg",
           "bannerUrl": "https://cdn.example.com/banner.jpg",
           "year": 2025,
           "format": "TV",
           "rating": 8.4,
           "summary": "Optional short synopsis"
         }
       ],
       "page": 1,
       "hasNextPage": false
     }
     ```
2. `async details(showId)` -> [`docs/schemas/show-details.schema.json`](schemas/show-details.schema.json)
   - Returns `ShowDetails` (`id`, `title`, optional `alternativeTitles`, `posterUrl`, `bannerUrl`, `synopsis`, `genres`, `status`, `year`, `format`, `studio`, `score`, `totalEpisodes`).
3. `async episodes(showId)` -> [`docs/schemas/episodes.schema.json`](schemas/episodes.schema.json)
   - Returns JSON array of `Episode` objects (`id`, integer `number >= 0`, `title`, optional `thumbnailUrl`, `durationSec`, `isFiller`, `airedAt`).
4. `async servers(episodeId)` -> [`docs/schemas/servers.schema.json`](schemas/servers.schema.json)
   - Returns JSON array of `Server` objects (`id`, `name`, `episodeId`, optional `url`, `extra` string map).
5. `async stream(server)` -> [`docs/schemas/stream-result.schema.json`](schemas/stream-result.schema.json)
   - `server` is one of the objects returned from `servers(episodeId)`.
   - Returns:
     ```json
     {
       "sources": [
         {
           "url": "https://cdn.example.com/master.m3u8",
           "type": "HLS",
           "quality": "Auto",
           "label": "Main HLS",
           "headers": { "Referer": "https://example.com/" }
         }
       ],
       "subtitles": [
         {
           "url": "https://cdn.example.com/en.vtt",
           "lang": "en",
           "label": "English",
           "format": "VTT"
         }
       ],
       "headers": { "User-Agent": "CustomAgent/1.0" },
       "intro": { "startMs": 15000, "endMs": 100000 },
       "outro": { "startMs": 1260000, "endMs": 1350000 },
       "expiresAtEpochMs": 1796050000000
     }
     ```
   - `type`: `"HLS"`, `"DASH"`, or `"MP4"`.
   - `quality`: `"360p"`/`"P360"`, `"480p"`/`"P480"`, `"720p"`/`"P720"`, `"1080p"`/`"P1080"`, `"1440p"`/`"P1440"`, `"2160p"`/`"P2160"`, `"Auto"`, `"Unknown"`.
   - `subtitles[].format`: `"VTT"` or `"SRT"` (`"ASS"` is accepted by schema/validator and currently ignored cleanly by the player).
   - `headers`: applied by Media3's `OkHttpDataSource.Factory` to the manifest, every media segment, and external subtitles (`source.headers` overrides `headers` per header key).
   - `expiresAtEpochMs`: epoch milliseconds after which the player silently re-calls `plugin.stream(server)` instead of failing playback.

### Strict output rules
All URLs must use `http://` or `https://` (`file://`, `javascript:`, `ftp://`, `data:` fail validation). All required IDs/titles must be non-blank. Max list size is `500` items; max search page size is `100` items. Violations produce `PluginError.BadOutput(field, reason)` with the exact failing JSON path.

---

## 4. Host API Reference (`host` v1)

Always present (no extra permission needed):
- `host.apiVersion` (`number`): returns `1`.
- `host.html.select(html, cssQuery)` -> JSON string array of `[{ text, html, outerHtml, attrs }]`
- `host.html.selectFirst(html, cssQuery)` -> JSON string of `{ text, html, outerHtml, attrs }` or `"null"`
- `host.html.text(html)` -> stripped plain text string
- `host.html.attr(html, cssQuery, attrName)` -> attribute string or `null`
- `host.json.parse(raw)` -> canonicalized JSON string (throws `Script` error on invalid JSON)
- `host.json.stringify(val)` -> JSON string
- `host.log.debug(...)`, `host.log.info(...)`, `host.log.warn(...)`, `host.log.error(...)`

Permission-gated namespaces:
- `"network"` -> `host.http`:
  - `await host.http.get(url, headersJson?)` -> JSON string `{ status, finalUrl, headers, body, byteCount }`
  - `await host.http.post(url, body?, headersJson?, contentType?)` -> same response JSON string
  - `await host.http.request(optionsJson)` -> `optionsJson` has `{ url, method?, headers?, body?, contentType? }`
- `"crypto"` -> `host.crypto`:
  - `sha256(input)`, `md5(input)`, `hmacSha256(key, data)`, `base64Encode(input)`, `base64Decode(input)`
- `"storage"` -> `host.storage`:
  - `get(key)`, `set(key, value)`, `remove(key)`, `keys()` (JSON string array), `clear()`
- `"settings.read"` / `"settings.write"` -> `host.settings`:
  - `get(key)` / `getAll()` (JSON map string) require `"settings.read"`; `set(key, value)` requires `"settings.write"`.

---

## 5. Sandbox Limits & NetGuard Security

| Resource | Limit (`Limits.kt`) | Error on violation |
|---|---|---|
| Call timeout | `20 s` (`stream`: `25 s`) | `Timeout` |
| CPU budget per plugin | `60 s / minute` token bucket | `LimitExceeded(CPU_BUDGET)` |
| JS heap / stack | `32 MB` / `1 MB` | `LimitExceeded(HEAP / STACK)` |
| Returned JSON | `2 MB` | `LimitExceeded(OUTPUT_JSON)` |
| HTTP requests / body | `20` calls / `5 MB` response | `LimitExceeded(HTTP_REQUESTS / HTTP_BODY)` |
| HTTP redirects | `5` hops | `Network` |
| Key-value storage | `256 KB` per plugin | `LimitExceeded(STORAGE)` |
| Circuit breaker | `5` consecutive failures pauses plugin | User notice + Pause |

NetGuard checks `allowedHosts` and scheme on the initial URL, every redirect hop (stripping `Authorization` and `Cookie` across origins), literal IPs (including obfuscated hex/octal/decimal forms), URL userinfo credentials, and **every DNS-resolved IP address** (blocking private/loopback/link-local/CGNAT/ULA/NAT64/IPv6-special ranges against DNS-rebind SSRF).

---

## 6. Testing Your Plugin Locally

1. Package `manifest.json` + `plugin.js` into a `.zip` (after recomputing `sha256` of `plugin.js`), or test raw `plugin.js` directly.
2. In Maru: open **Settings -> Plugins -> Install** (or **Pick File**), approve the permission review sheet, and open **Developer Tools**:
   - **Runner**: runs the 5-step contract suite (`search` -> `details` -> `episodes` -> `servers` -> `stream`) and shows raw JSON plus the highlighted failing field path if schema validation fails.
   - **Logs**: live stream of `host.log.*` and slow-call/limit warnings with text export.
   - **HTTP**: trace of every `host.http.*` call including NetGuard block reasons.
   - **REPL**: run arbitrary JS expressions (`plugin.search("test", 1)`) and hot-reload edited `plugin.js` files from storage.
3. For CI/JVM contract verification from source, model your test on `samples/reference-plugin/` and [`PluginToolsTest.kt`](../plugin-tools/src/test/kotlin/com/maru/plugin/tools/PluginToolsTest.kt) (`PluginTestRunner` + `MockWebServer`).
