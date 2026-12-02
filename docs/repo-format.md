# Maru Signed Plugin Repository Format

Maru only downloads plugin updates and catalogs from **user-added HTTPS repositories**. Every repository index and plugin archive is verified with Ed25519 signatures, Trust-On-First-Use (TOFU) key pinning, and SHA-256 digests before anything is staged.

---

## 1. Index Document (`index.json` / repo URL)

Example payload served over HTTPS:

```json
{
  "name": "Example Source List",
  "version": 12,
  "publicKey": "<32-byte raw or 44-byte SPKI DER Ed25519 public key in Base64>",
  "publicKeyHint": "key-2026-01",
  "signature": "<64-byte Ed25519 signature in Base64 over canonical JSON of 'plugins'>",
  "plugins": [
    {
      "id": "demo.bigbuck",
      "version": 3,
      "name": "Big Buck Demo",
      "description": "Legal test source",
      "url": "https://sources.example.com/packages/demo.bigbuck-v3.zip",
      "sha256": "<64-char lowercase hex sha256 of the .zip file>"
    }
  ]
}
```

### Field rules
- `name`: non-blank repository title.
- `version`: positive integer (`>= 1`).
- `plugins`: JSON array of plugin entries:
  - `id`: matching `manifest.json`'s `id`.
  - `version`: integer plugin version (`>= 1`).
  - `url`: `https://` download URL for the `.zip` plugin package (no embedded userinfo/cleartext).
  - `sha256`: 64-char lowercase hex SHA-256 digest of the `.zip` archive bytes.
  - `name` / `description` (optional display metadata).
- `publicKey`: Base64-encoded Ed25519 public key (standard or URL-safe Base64, raw 32 bytes or ASN.1 SPKI 44 bytes). Required on first trust; optional if unchanged after pinning.
- `publicKeyHint` (optional): human-readable key identifier.
- `signature`: Base64-encoded 64-byte Ed25519 signature computed over the exact UTF-8 bytes of the **canonicalized `plugins` JSON array**.
- `rotationSignature` (only during key rotation): Base64-encoded 64-byte Ed25519 signature created by the **previously pinned private key** over `{"newPublicKey":"<standard-base64-of-new-raw-32B-key>"}`.

---

## 2. Canonical JSON Signing Rules

To prevent cross-language whitespace or key-ordering differences from breaking signature verification:

1. Extract the `plugins` JSON array value from the index document.
2. Serialize recursively with `CanonicalJson` rules:
   - Object keys sorted lexicographically (`UTF-16` / ASCII code-unit order).
   - Zero extra spaces or newlines between tokens (`{"a":1,"b":[2,3]}`).
   - Standard JSON string escaping; arrays preserve element order.
3. Encode the resulting string as UTF-8 bytes and sign with Ed25519.

See [`CanonicalJson.kt`](../plugin-manager/src/main/kotlin/com/maru/plugin/manager/CanonicalJson.kt) and [`SignatureVerifier.kt`](../plugin-manager/src/main/kotlin/com/maru/plugin/manager/SignatureVerifier.kt).

---

## 3. Verification Order in Maru

1. Fetch index JSON over HTTPS (max `2 MB`).
2. Verify `signature` over canonical UTF-8 `plugins` bytes using Tink `Ed25519Verify`.
3. Key trust check:
   - **First add (TOFU):** Display SHA-256 key fingerprint (`XXXX:XXXX:...`) to the user for explicit approval before persisting the pinned public key.
   - **Subsequent fetches (same key):** Verify against the pinned public key in Room.
   - **Key rotation (`publicKey` changed):** Require valid `rotationSignature` signed by the old pinned key over `{"newPublicKey":"<base64>"}`, verify index `signature` against the new key, update the pinned key, and surface a `KeyRotationNotice`.
4. Download plugin `.zip` (max `5 MB`) and verify archive SHA-256 matches `plugins[].sha256`.
5. Unpack zip safely (path-traversal check, `<= 10 MB` uncompressed, `<= 128` entries), validate `manifest.json`, verify `plugin.js` SHA-256 matches `manifest.sha256`, and check `pluginApi` / `minHostApi`.
6. Any verification failure aborts staging, logs the reason, and leaves already-installed versions intact (if a repo vanishes or fails later, existing plugins keep running with a repository warning banner and are never auto-removed).

---

## 4. Generating Keys & Signing in Kotlin / CI

Using Maru's `SignatureVerifier` utilities:
```kotlin
val keys = SignatureVerifier.generateKeyPair()
val canonicalPlugins = CanonicalJson.canonicalize(pluginsArrayJson).toByteArray(Charsets.UTF_8)
val signature = SignatureVerifier.signBase64(keys.privateKeyBytes, canonicalPlugins)

// During a planned key rotation:
val rotationSig = SignatureVerifier.signKeyRotation(oldPrivateKeyBytes, newKeyPair.publicKeyBytes)
```
