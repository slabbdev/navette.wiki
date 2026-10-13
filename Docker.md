# Docker

navette ships a container image for container-native hosts — stdio MCP in, no Chromium attached.

## Image

```sh
docker run -i --rm ghcr.io/slabbdev/navette navette mcp     # stdio MCP, amd64 + arm64
docker run -d -p 8765:8765 ghcr.io/slabbdev/navette         # HTTP serve mode
```

`docker/Dockerfile` — the binary comes from the release pipeline (built natively per arch); the image only carries the WebKitGTK runtime stack on `ubuntu:24.04`:

- `libwebkit2gtk-4.1-0`, `libgtk-3-0`, `glib-networking`
- `xvfb` (headless rendering), `dbus` (so `gtk_init` doesn't block on a missing session bus — the CI lesson)
- `fonts-liberation`, `fonts-dejavu-core`, `ca-certificates`
- runs as non-root user `agent`; `ENV PORT=8765`, `EXPOSE 8765`, `CMD ["mcp"]`

## Entrypoint plumbing

`docker/docker-entrypoint.sh` sets up the headless engine:

```sh
export WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1   # the container IS the sandbox
export WEBKIT_DISABLE_DMABUF_RENDERER=1
export GDK_PLATFORM=x11
Xvfb :99 -screen 0 1280x800x24 &
export DISPLAY=:99
exec dbus-run-session -- /usr/local/bin/navette "$@"
```

## Sizing the boot window

`NAVETTE_SIZE=1920x1080` (wry backends) overrides the default ghost-window size at process start — set it in the container when captures need a specific viewport. Per-session viewport control still works over the API (`/sessions/viewport`).

## Reaching a host daemon from a container (n8n and friends)

When the *workflow* runs in Docker but the daemon should stay on the host (logged-in sessions, keychain), point the container at `http://host.docker.internal:8765` and teach the daemon that Host header:

```sh
navette serve --port 8765 --allow-host host.docker.internal
```

`--allow-host NAME` is repeatable (tunnels, container networks). **Pair it with `--token`** once anything beyond loopback can reach the daemon — the daemon warns and the docs require the pairing. Example compose file: `integrations/n8n-nodes-navette/docker-compose.yml`.

## HTTP cache on Linux containers

WebKitGTK writes HTTP cache and HSTS state inside the container filesystem (`~/.cache/navette`, `~/.local/share/navette`) — no cookies, no logins (session isolation holds; see [[Security]]). Ephemeral containers discard it naturally; persistent volumes will accumulate it until the wry ephemeral-context fix (issue #6).
