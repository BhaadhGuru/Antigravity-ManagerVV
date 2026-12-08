# Antigravity-Manager — Antigravity Prep Brief

Source: @hexnadeem reel, Dec 7, 2026 — https://www.instagram.com/reel/DgrN0j3lHas/
Upstream repo: https://github.com/lbjlaq/Antigravity-Manager

## What it is

A desktop app (Tauri + Rust backend + React frontend) for Antigravity, in two editions that share one data folder (`~/.antigravity_tools/`) and can run side by side. Current version **v5.0.6, released Dec 6, 2026** — actively maintained.

**Edition 1 — Antigravity Tools (Stable, `main` branch): the full relay gateway.**
Turns your own Google/Anthropic web sessions into standard APIs on your machine: OpenAI-style `/v1/chat/completions`, Anthropic-style `/v1/messages` (works with Claude Code CLI), and Gemini format. When a request hits a rate limit (429) or an expired token (401), it retries and silently rotates to another account in milliseconds. Includes a model router (map model names across providers, route by account tier Ultra/Pro/Free, quietly send background tasks to cheaper Flash models), plus image generation (Imagen 3) support. Runs on port 8045; Docker and headless-server options exist.

**Edition 2 — Antigravity Manager (Zero-Proxy, `antigravity-manager` branch): the lightweight one.**
No proxy at all. A desktop switcher for up to 4 hosts with a quota monitor (shows each account's remaining quota and last sync time), 403 detection that marks and skips problem accounts, and a small `am` CLI for switching accounts from the terminal. This is the edition the reel leads with.

## Why test it

This is the fourth option in the free-token gateway comparison from Dec 6 (OmniRoute, Free Claude Code, 9Router) — but a different approach. Those three stack third-party free tiers; this one routes **your own accounts' quotas** through a local gateway, or just watches them. For Brandon, the Manager edition is the more immediate fit: account switching and quota monitoring for Antigravity, his main workspace. The Tools edition is the bigger step — a local relay for Claude Code, OpenCode, and anything speaking OpenAI/Anthropic/Gemini APIs.

## Laptop fit (Windows 11)

- Desktop app with a Windows installer on the Releases page; also a PowerShell one-line installer and a headless server binary. Docker option exists but is not needed on the laptop.
- Local-first: the README states account data is encrypted in a local SQLite database and never leaves the device unless sync is turned on.
- Default port 8045 for the relay; the Manager edition needs no port at all.

## Safety and license flags — read before installing

- **Install commands are NOT in this brief on purpose.** The README's one-line installers pipe a remote script straight into a shell (`curl ... | bash`, `irm ... | iex`). Same rule as the Dec 6 gateway check: those scripts need a read-through before anyone runs them. The cautious route is the manual download from the Releases page.
- **License is CC BY-NC-SA 4.0 — strictly non-commercial.** Personal testing and learning fit; running client or agency work through it would cross the license line. Keep it to his own use unless that changes.
- **It holds session tokens for Google/Anthropic accounts.** That is the whole point of the tool, and also the risk: a bug or a bad build touches the accounts Antigravity runs on. Test with a spare account first if one exists; do not point it at the only account that matters on day one.
- **Account-flagging is a known concern in this space.** The README itself has a proxy-pool feature (one static IP per account) because accounts sharing one exit IP get linked and flagged more easily. Quota rotation is not invisible to Google.

## Test plan (when he says go)

1. Manager edition first: install from the Releases page, add one account via OAuth, confirm the quota display and a manual switch work.
2. Only then consider the Tools edition: start the relay, point a small Claude Code call at `http://127.0.0.1:8045`, confirm it answers, then stop.
3. Decide: Manager only, or Tools too. No install commands are handed over until the installer scripts have been read.

## GitHub status

- Upstream verified Dec 8, 2026 via the GitHub connector (public API was rate-limited that morning): repo exists, README v5.0.6, license CC BY-NC-SA 4.0, not archived.
- Local shallow clone: `~/workspace/antigravity-manager` (README, AGENTS.md, install scripts, src-tauri, docs).
- Fork: Brandon to fork on github.com (the Muse GitHub App cannot fork — established Dec 7). Suggested name following his pattern: `BhaadhGuru/Antigravity-ManagerVV`. Brief to be pushed into the fork once it exists.
- This brief also uploaded to Drive "AI stuff".
