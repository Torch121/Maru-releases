# Maru Plugin System Overview

Maru ships with **no built-in third-party content sources**. Instead, users install standalone JavaScript plugins (`.zip` packages or `.js` files) or subscribe to signed HTTPS plugin repositories (`index.json`).

Plugins run inside an isolated **QuickJS** sandbox (`:plugin-runtime`) with capability-based permissions, strict SSRF/network guards, and Ed25519 signature verification (`:plugin-manager`).

> **Detailed References:**
> - Full JS Contract & Host API Reference: [docs/plugin-authoring.md](plugin-authoring.md)
> - Signed Repository Format (`index.json` + Ed25519 + TOFU): [docs/repo-format.md](repo-format.md)
> - JSON Schemas: [docs/schemas/](schemas/)
> - Working Sample Plugins: [samples/reference-plugin/](../samples/reference-plugin/), [samples/hianime-plugin/](../samples/hianime-plugin/), [samples/witanime-plugin/](../samples/witanime-plugin/), [samples/comix-plugin/](../samples/comix-plugin/), [samples/mangaball-plugin/](../samples/mangaball-plugin/)

---

## Minimal Plugin Example

A plugin package contains `manifest.json` and an entry JavaScript file (default `plugin.js`):

### `manifest.json`

```json
{
  "id": "com.example.source",
  "name": "Example Anime Source",
  "version": 1,
  "versionName": "1.0.0",
  "pluginApi": ">=1.0 <2.0",
  "minHostApi": 1,
  "entry": "plugin.js",
  "mediaType": "anime",
  "permissions": ["network", "settings.read"],
  "allowedHosts": ["example.com", "*.example.com"],
  "allowCleartext": false,
  "sha256": "<64-char-lowercase-hex-sha256-of-plugin.js>",
  "lang": "en",
  "description": "Minimal example source"
}
```

### `plugin.js`

```javascript
const plugin = {
  async search(query, page) {
    const res = JSON.parse(
      await host.http.get(`https://example.com/search?q=${encodeURIComponent(query)}&page=${page}`)
    );
    return { items: [], page, hasNextPage: false };
  },

  async details(showId) {
    return { id: showId, title: "Example Show" };
  },

  // Anime contract: episodes -> servers -> stream
  // Manga contract (when mediaType is "manga"): chapters -> pages
  async episodes(showId) { return []; },
  async servers(episodeId) { return []; },
  async stream(server) { return { sources: [], subtitles: [] }; }
};
```

---

## Manifest Fields

| Field | Required | Description |
| --- | --- | --- |
| `id` | Yes | Reverse-domain lowercase ID (`^[a-z0-9]+(\.[a-z0-9_-]+)+$`) |
| `name` | Yes | Display name shown in Plugins Manager |
| `version` | Yes | Strictly increasing integer (`>= 1`) |
| `versionName` | No | Human-readable version string (e.g., `"1.0.0"`) |
| `pluginApi` | Yes | Semver range overlapping Maru's supported range (`>=1.0 <2.0`) |
| `minHostApi` | Yes | Minimum Host API integer (current Host API is `1`) |
| `entry` | Yes | Relative JS entry path inside the `.zip` (e.g., `"plugin.js"`) |
| `mediaType` | No | `"anime"` (default) or `"manga"` (also accepts `manhwa`, `manhua`, `webtoon`) |
| `permissions` | Yes | Array of granted capabilities (`network`, `storage`, `settings.read`, `settings.write`, `crypto`) |
| `allowedHosts` | Yes | Hostname allowlist (`"example.com"` or `"*.example.com"`) for `network` requests |
| `allowCleartext` | No | `false` (HTTPS only, default) or `true` (flagged during install review) |
| `sha256` | Yes | Lowercase hex SHA-256 digest of the entry `.js` file |
| `lang`, `description`, `icon`, `author` | No | Optional metadata for display in Plugins Manager |

---

## Permission & Security Model

- **No permission, no API:** Undeclared namespaces are omitted from `globalThis.host`.
  - `network`: enables `host.http.*`, restricted strictly to `allowedHosts`.
  - `storage`: enables isolated per-plugin KV store `host.storage.*` (256 KB cap).
  - `settings.read` / `settings.write`: enables plugin-scoped `host.settings.*`.
  - `crypto`: enables `host.crypto.*` (`sha256`, `md5`, `hmacSha256`, `base64Encode`, `base64Decode`).
  - Always available without extra permissions: `host.html` (CSS selector parsing via Jsoup), `host.json`, and `host.log`.
- **NetGuard SSRF Defense**: Validates `allowedHosts` and HTTPS scheme on initial URLs and every redirect hop, strips `Authorization`/`Cookie` cross-origin, rejects obfuscated literal IPs, and blocks private/loopback/link-local/CGNAT/ULA/NAT64 addresses after DNS resolution.
- **Sandbox Resource Limits**: 20s call timeout (25s for `stream`), 60s/min CPU bucket, 32 MB JS heap, 1 MB stack, 2 MB JSON output cap, max 20 HTTP calls / 5 MB response per call, and a 5-failure circuit breaker.
- **Verified vs. Unverified**: Standalone local installs are clearly labeled `UNVERIFIED` and present a plain-language permission review sheet before installation. Signed repositories use Ed25519 verification + TOFU key pinning.

---

## In-App Developer Tools

Open **Settings → Plugins → Developer Tools** (or **Plugins** screen tools) to debug plugins directly on-device:
- **Test Runner**: Executes the full contract (`search` → `details` → `episodes`/`chapters` → `servers`/`pages` → `stream`) with schema field diffing.
- **Logs & HTTP Inspector**: Inspect `host.log.*` output, slow-call warnings, and every `host.http.*` request including NetGuard block reasons.
- **Live JS REPL**: Evaluate expressions against your loaded plugin and hot-reload modified scripts.
