# Getting Started

navette is one Rust binary, three modes. This page takes you from zero to an agent reading a real page.

## Install

Pick one:

```sh
# macOS arm64 — Homebrew
brew install slabbdev/tap/navette

# Any platform, from source (crates.io)
cargo install navette-browser

# Container — stdio MCP for container-native hosts (amd64 + arm64)
docker run -i --rm ghcr.io/slabbdev/navette navette mcp

# From this repository
git clone https://github.com/slabbdev/navette && cd navette
cargo build --release          # rustup; macOS fully shipped, Windows/Linux backends aboard
./target/release/navette --version
```

Install size: **725 KB** on macOS (release binaries track it; the OS-keychain store for logged-in states costs ~100 KB). Windows-x64 / linux-x64 ride the wry backends — no engine download on any platform, because the engine is the OS.

## Run it

### Mode 1 — HTTP server (the default reflex)

```sh
navette serve --port 8765      # HTTP JSON API on 127.0.0.1 — never a non-loopback interface
```

Then drive it with curl from anything:

```sh
# navigate + read in one round-trip (the default reflex)
curl -s -X POST http://127.0.0.1:8765/navigate -H 'Content-Type: application/json' \
     -d '{"url":"https://example.com","with_content":true,"format":"markdown"}'

# screenshot (raw PNG bytes, not JSON)
curl -s -X POST http://127.0.0.1:8765/screenshot -o page.png

# list sessions
curl -s http://127.0.0.1:8765/sessions
```

Full route list: [[HTTP API Reference]].

### Mode 2 — MCP stdio for agent hosts

```sh
navette mcp
```

Register it once in your MCP host config:

```json
{ "mcp": { "servers": { "navette": {
    "command": "/abs/path/to/navette",
    "args": ["mcp"]
} } } }
```

`mcp` mode **auto-starts `serve`** if nothing is listening (it idles politely if the port is already served by another navette). The host gets 19 tools — see [[MCP Integration]].

### Mode 3 — resident daemon (the warm one)

```sh
navette install-daemon         # LaunchAgent (macOS) / systemd user unit (Linux) / schtasks (Windows)
navette uninstall-daemon
```

The daemon is a KeepAlive service: the cold start an agent feels drops to **24–37 ms**, sessions are warm from login, first page in **24 ms**. Pair it with `serve --idle-release MIN` (see [[CLI Reference]]): idle WebKit sessions drop, the daemon itself never exits, and the first request after an idle window re-warms through the pre-warm path in **~100 ms**.

## First session walkthrough

Sessions are created lazily — you never "open" one, you just name it:

```sh
# 1. Navigate (session "demo" is created on first use)
curl -s -X POST http://127.0.0.1:8765/navigate -H 'Content-Type: application/json' \
     -d '{"url":"https://news.ycombinator.com","session":"demo"}'

# 2. Read the page as markdown
curl -s -X POST http://127.0.0.1:8765/read -H 'Content-Type: application/json' \
     -d '{"session":"demo","format":"markdown"}'

# 3. Act — real pointer events, React-safe typing
curl -s -X POST http://127.0.0.1:8765/click -H 'Content-Type: application/json' \
     -d '{"selector":"a.storylink","session":"demo"}'

# 4. Verify visually
curl -s -X POST http://127.0.0.1:8765/screenshot -d '{"session":"demo"}' -H 'Content-Type: application/json' -o shot.png
```

A human-in-the-loop login (OAuth, 2FA, captcha):

```sh
curl -s -X POST http://127.0.0.1:8765/sessions/show -H 'Content-Type: application/json' -d '{"session":"demo"}'
# … the human logs in on the now-visible window …
curl -s -X POST http://127.0.0.1:8765/sessions/hide -H 'Content-Type: application/json' -d '{"session":"demo"}'
# the state stays in the session; park it permanently with navette state save NAME
```

Details: [[Sessions and State]] · credentials without exposure: [[Secrets and Logins]].

## Where to next

- [[CLI Reference]] — every subcommand, flag and env var.
- [[HTTP API Reference]] — every route, body and return.
- [[Site Recipes]] — per-site memory that makes repeated passes 60× lighter.
- [[Benchmarks]] — why 725 KB beats 218 MB on every measured metric.
