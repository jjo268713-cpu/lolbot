# 67bot — Discord AI Video/Image Generation Bot

A Discord bot that automates AI video and image generation through Artlist.io and buzzy.now using Playwright browser automation.

## Run & Operate

- **Discord Bot** workflow — `cd discord-bot && uv run python bot.py` (console output)
- `cd discord-bot && uv run playwright install chromium` — reinstall Playwright Chromium if the binary is missing
- `cd discord-bot && uv sync` — reinstall Python dependencies

## Required Secrets

| Secret | Purpose |
|---|---|
| `DISCORD_BOT_TOKEN` | Discord bot token (discord.com/developers/applications) |
| `ARTLIST_EMAIL` | Artlist.io account email |
| `ARTLIST_PASSWORD` | Artlist.io account password |
| `GEMINI_API_KEY` | (optional) Gemini AI features |
| `STREAMABLE_EMAIL` | (optional) Streamable video upload |
| `STREAMABLE_PASSWORD` | (optional) Streamable video upload |

## Stack

- Python 3.13, discord.py 2.7, Playwright 1.60, camoufox 0.5
- uv for dependency management (`discord-bot/pyproject.toml`)
- Browser automation: headless Chromium via Playwright

## Where things live

- `discord-bot/` — all Python source files (entry point: `bot.py`)
- `discord-bot/pyproject.toml` — Python dependencies
- `sessions/` — persistent session/cookie data for Artlist.io and buzzy.now (at workspace root, hardcoded path)
- `.cache/ms-playwright/` — Playwright browser binaries

## Architecture decisions

- Sessions directory is hardcoded to `/home/runner/workspace/sessions/` in bot.py and artlist_bot.py — do not move it.
- Playwright Chromium is installed to `.cache/ms-playwright/` and resolved dynamically by `browser_utils.py`.
- The bot starts a keep-alive HTTP server on ports 8082–8085 for UptimeRobot pings.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- After adding new Python dependencies to `discord-bot/pyproject.toml`, run `cd discord-bot && uv sync` then restart the **Discord Bot** workflow.
- Playwright Chromium must be installed before the bot can run. Run `cd discord-bot && uv run playwright install chromium` if it's missing.
- The `sessions/` dir at workspace root must exist — the bot creates it on startup via `mkdir(exist_ok=True)`.
