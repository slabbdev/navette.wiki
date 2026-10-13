# Chat Plugin

`plugins/` in the repo carries a **local chat plugin** that lets an agent chat session drive the navette daemon directly — say `@navette vas sur …` or `/navette <instruction>` and the agent browses with your logged-in sessions.

> Status: **local only** — created for the author's machine, not published to any plugin marketplace. The marketplace manifest exists for local install (`plugins/marketplace.json`, marketplace id `dev-navette-local`).

## Layout

```
plugins/
  marketplace.json                    # local marketplace manifest (dev-navette-local)
  navette/                            # v0.1.0 — one skill + one command
    skills/navette/SKILL.md           # the skill (French, locale-intentional)
    commands/navette.md               # the /navette command → forwards $ARGUMENTS to the skill
```

## What the skill encodes

The skill (`plugins/navette/skills/navette/SKILL.md`) is the operating manual the chat agent follows. Written in French on purpose (it is a chat-facing artifact; repo artifacts are otherwise 100% English). Its rules:

1. **Find the daemon first, always** — probe `$NAVETTE_URL` or known ports with `GET /health`, and require `{"name":"navette","ok":true}`. Never assume a port serves navette (a Python process or another app may own it). If the daemon is down: tell the user and propose `navette serve --port <port>` — don't start it unprompted.
2. **The golden rule** — when the user asks for a web pass with navette, **100% of web actions go through the daemon**: never a web search or an API key as a shortcut.
3. **Sessions** — optional `"session"` field; dedicated names for isolated work (`<task>`-scoped); **never close a session you didn't create**.
4. **Secrets policy (strict)** — never ask for or handle a password in chat; use `GET /states` + `/sessions/load` for logged-in jars, `/login` for origin-bound credential fills; **2FA/captcha → `/sessions/show`, the human does it, never the machine**.
5. **Recipes** — before any pass on domain D: if `sites/D/recipe.md` exists, read it first and run its flows verbatim (selectors, throttle, extraction JS); never go under the recipe's throttle. **After a pass — hard close-of-pass rule**: the pass is not done until the recipe is updated and committed (executed-with-success flows go in; assumptions stay out; acquired content → `pages/` with frontmatter + grep dedup).

## Installation (local)

From the repo root, point the chat client at the local marketplace and install the `navette` plugin (v0.1.0, category developer-tools). The plugin is smoke-tested against a scratch daemon (port 8790 on the author's machine — 8766 is shared with the n8n Docker workflows; 8765 is squatted by an unrelated process there). Your machine's port map may differ — the skill's probe loop handles it.

## Why a plugin and not just curl

The skill is the carrier of the **policies**: golden rule (everything through the daemon), secrets (never in chat), captcha (human moments only), recipes (memory + close-of-pass). The HTTP API does the moving; the skill does the discipline. See [[Site Recipes]] for the memory system and [[Secrets and Logins]] for the credential flow.
