# Security

This page summarizes the security posture; `docs/SECURITY.md` in the repo is the full reference (last audited 2026-10-08, v1.8.1).

## Scope and threat model

navette is a **single-user, loopback-only** automation server: it drives the OS WebView so that one local agent (or one local human) can read and act on the web. Threats in scope:

1. **Hostile web content** — pages run JS inside the system WebView sandbox, never in the host process. navette's API is not reachable from page JS (no bridge from web content to the HTTP server).
2. **Other local processes** — anything on the machine can talk to 127.0.0.1. Mitigation: `--token`. The default no-token mode is a trust-the-machine model, stated plainly.
3. **Cross-site/cross-session contamination** — logins from one agent session must not leak into another; nothing hits disk unasked.
4. **DNS rebinding** — a public site rebinds to 127.0.0.1 and fetches the API from the browser.

Out of scope: multi-user machines without `--token`, remote exposure (the server cannot bind a non-loopback interface), and defense against the local user themselves.

## Guarantees, and where they are enforced

| Guarantee | Enforcement | Verified by |
|---|---|---|
| Loopback only | `TcpListener::bind(("127.0.0.1", port))` at both listener sites; no flag or env changes it | code review |
| Optional bearer auth | every route except `/health` requires `Authorization: Bearer` or `X-Navette-Token`; comparison is constant-time (byte-fold XOR, no early exit) | live test: no-token 401 / good 200 / bad 401 |
| DNS-rebinding guard | non-local `Host` headers (anything but `127.0.0.1`, `localhost`, `[::1]`) → 403 on everything except `/health`; `--allow-host NAME` (repeatable) extends the list for containers/tunnels, paired with `--token` | live test: `Host: evil.com` → 403 |
| Cross-session cookie isolation | macOS: non-persistent `WKWebsiteDataStore` per session · Windows: one WebView2 profile per session + InPrivate · Linux: fresh WebContext per webview, no cookie DB on disk | **CI assertion on all three OSes**: a cross-session cookie leak fails the build |
| Cross-run state is explicit | nothing persists cookies across restarts on any engine; state moves only through `state_export`/`state_import` (token-gated) | audit + CI |
| Secrets never logged | `--proxy` URLs credential-redacted (`scheme://***@host`) before any log line; tokens never printed | code review |
| Request size bounded | HTTP bodies capped at 10 MB; larger requests dropped | code review |
| Injection-safe JS templating | every string interpolated into page JS goes through serde_json string escaping (`jstr`) | code review |
| Uploads stay page-side | `/upload` builds a page-side `DataTransfer` — the server never writes the visitor's filesystem | code review |
| Passwords never exposed | keychain storage, origin-bound fill, no read-back API — see [[Secrets and Logins]] | design + live tests |

## Known residuals, stated honestly

- **Linux disk footprint**: WebKitGTK writes HTTP cache and HSTS state to `~/.cache/navette` and `~/.local/share/navette`. No cookies, no logins — a fingerprint/disk surface only. Needs a wry ephemeral-context lifetime fix (wry 0.57 current, no upgrade path today). Tracked in [#6](https://github.com/slabbdev/navette/issues/6).
- **[#7](https://github.com/slabbdev/navette/issues/7)**: on WebKitGTK, `/evaluate` scripts that *write* `document.cookie` time out (reads work). Workaround: `/sessions/load`. No security impact; a correctness bug.
- **Session-create failures are slow**: callers wait out the command timeout (20–45 s) instead of a fast 500 with the cause (`GetOrCreate` should carry `Result` — refactor note in `backend_wry.rs`).
- **`state_export` returns live session cookies** — the product (portability) and the risk (jar exfiltration by any local process when `--token` is unset). The loopback trust model covers this; `--token` closes it.
- **macOS keychain / credential managers inside sessions** are whatever the WebView allows — navette adds no credential storage of its own beyond its own keystore.
- **Passkey sheet vs signing**: the WebAuthn ceremony plumbing ships, but Apple's `AuthenticationServicesAgent` refuses the sheet to builds without a real Team ID (measured; see [[Secrets and Logins]]).

## Reporting

Open an issue, or a security advisory for non-public disclosure: https://github.com/slabbdev/navette/security/advisories. The bar is the one the doc holds itself to: measured evidence, not assumptions — the way every guarantee above was earned.
