# CHESS ARENA – GitHub Pages

Public static browser build for CHESS ARENA. The main development archive is kept separately in the private `chess-arena-source` repository.

## Security release

The security-hardened client build is distributed as `CHESS_ARENA_GITHUB_PAGES_SECURITY_1_7.zip`. The GitHub Actions workflow prioritizes this archive, then falls back to the prior Winter Cabin archive or the original public build.

The client hardens browser-side input handling, local storage, saved-game validation, rating-history rendering, backup import/export, the service-worker cache allowlist and the Stockfish download process. The workflow pins its third-party GitHub Actions by commit SHA, uses least-privilege permissions and checks the secure build before publishing.

## Architecture and limitations

This is a static GitHub Pages site. It has no accounts, login, database, backend API or authoritative multiplayer service. Browser storage and local ELO values can be modified by the device owner; they are not server-verified. There are no server endpoints on which to enforce login/session protections, CSRF controls, server-side rate limits, request-size limits or authoritative ELO validation.

GitHub Pages serves `github.io` sites over HTTPS and supports enforcing HTTPS, but this repository cannot configure arbitrary HTTP response headers. A CSP meta policy is included as browser-side defence in depth; it is not equivalent to a server response header and cannot set every header-level control. No HSTS or `X-Frame-Options` response header is configured by this project.

Stockfish 19.0.2 is restricted to fixed HTTPS CDN origins, redirects are rejected, and downloaded files are size- and format-checked. A local cryptographic digest pin is not yet included, so the upstream CDN/package remains a supply-chain dependency.

## Backup

Use Settings → Local Backup to export/import a JSON backup. Keep exported files in a private location. A local export is not a server backup or cloud-synced backup.

## Verification

A local Node.js test suite is included with the security release source package. GitHub Actions also performs JavaScript syntax checks and security smoke checks when the security archive is present.

See the supplied security report for the test results and residual risks.
