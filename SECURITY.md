# Security Policy

## Supported Versions

Security fixes are applied to the latest release on the `main` branch.

| Version | Supported |
| --- | --- |
| Latest (`main` / latest `v*` tag) | Yes |
| Older releases | No |

---

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, report them privately using GitHub Security Advisories:

- Open a private draft advisory at [Torch121/Maru-releases Security Advisories](https://github.com/Torch121/Maru-releases/security/advisories/new).

Please include:
- Affected module or component (e.g., `:plugin-runtime`, `:plugin-manager`, OAuth/storage, player/reader)
- Steps to reproduce or a minimal proof of concept
- Potential impact (e.g., SSRF bypass, signature bypass, path traversal, token leakage)

We aim to acknowledge reports within 72 hours and coordinate a fix before public disclosure.

---

## Security Architecture Highlights

Maru runs third-party JavaScript plugins inside an isolated sandbox (`:plugin-runtime`) and verifies remote packages via `:plugin-manager`:

- **QuickJS Sandbox Limits (`Limits.kt`)**: Per-call timeouts (20s; 25s for `stream`), 60s/min CPU token bucket, 32 MB JS heap, 1 MB stack, 2 MB JSON output cap, 256 KB per-plugin key-value storage, and a 5-failure circuit breaker.
- **NetGuard SSRF & Host Enforcement**: HTTPS-only by default (`allowCleartext = false`), strict `allowedHosts` matching on initial requests and every redirect hop, cross-origin `Authorization`/`Cookie` header stripping, literal/obfuscated IP blocking, and post-DNS resolution checks blocking loopback, private, link-local, CGNAT, ULA, and NAT64 IP ranges.
- **Signed Repositories & TOFU Pinning**: Repository indexes require valid Ed25519 signatures over canonicalized JSON (`CanonicalJson`) verified via Google Tink, Trust-On-First-Use (TOFU) fingerprint approval, key-rotation signature chaining, SHA-256 verification for both `.zip` archives and `plugin.js` entries, and Zip Slip / entry-count / size guards.
- **Secrets Hygiene**: OAuth client IDs and signing keystores are read from git-ignored `local.properties`, `keystore.properties`, or CI environment variables—never committed to source control.
