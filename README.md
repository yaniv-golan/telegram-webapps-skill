# Telegram Mini Apps

[![Install in Claude Desktop](https://img.shields.io/badge/Install_in_Claude_Desktop-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://yaniv-golan.github.io/telegram-webapps-skill/static/install-claude-desktop.html)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Agent Skills Compatible](https://img.shields.io/badge/Agent_Skills-compatible-4A90D9)](https://agentskills.io)
[![Claude Code Plugin](https://img.shields.io/badge/Claude_Code-plugin-F97316)](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/plugins)
[![Cursor Plugin](https://img.shields.io/badge/Cursor-plugin-00D886)](https://cursor.com/docs/plugins)
[![Created with Skill Creator Plus](https://img.shields.io/badge/Created_with-Skill_Creator_Plus-8B5CF6?style=flat-square)](https://github.com/yaniv-golan/skill-creator-plus)
[![Packaged with Skill Packager](https://img.shields.io/badge/Packaged_with-Skill_Packager-8B5CF6?style=flat-square)](https://github.com/yaniv-golan/skill-packager-skill)

An [Agent Skills](https://agentskills.io) skill that gives Claude accurate [Telegram Mini Apps](https://core.telegram.org/bots/webapps) knowledge — correct Bot API 9.0 patterns, working boilerplate, and production-ready validation scripts, loaded into your AI tool automatically.

Works with **Claude Desktop, Claude Code, Cursor, Windsurf, Codex CLI, Manus, ChatGPT**, and any other [Agent Skills](https://agentskills.io)-compatible tool.

---

**Why this skill exists.** General AI knowledge of the Telegram Mini Apps SDK is incomplete and often wrong. Without it, Claude generates code that looks right but fails inside Telegram — wrong CSS variables, broken BackButton handlers, `auth_date` checks that reject real users, a mock that fires inside the real app. This skill loads an accurate, up-to-date reference into Claude automatically, so you get working code from the first prompt.

---

## What are Telegram Mini Apps?

[Telegram Mini Apps](https://core.telegram.org/bots/webapps) are interactive web applications that run inside Telegram, launched from a bot. They use a JavaScript SDK (`window.Telegram.WebApp`) to integrate with Telegram's native UI, access the current user's identity, process payments via Telegram Stars, and communicate back to your bot backend.

## Prerequisites

- A Telegram account and a bot created via [BotFather](https://t.me/BotFather)
- An AI coding tool that supports Agent Skills (see [Installation](#installation))
- Basic web development experience (HTML/JavaScript or a frontend framework)

## Quickstart

Install the skill (one command below), then just ask Claude naturally — no slash command needed:

```
Build me a Telegram Mini App for my e-commerce bot — product list, add-to-cart,
and a Checkout button that sends the cart to the bot.
```

Claude will scaffold a complete Mini App with correct HTML structure, SDK initialization, safe-area layout, and dark/light theme support — all working from the first try.

## What this skill covers

**SDK reference — Bot API 9.0**
- Core: `initData`, `initDataUnsafe`, `version`, `platform`, `colorScheme`, `themeParams`, `safeAreaInset`, `contentSafeAreaInset`
- UI components: `MainButton`, `SecondaryButton`, `BackButton`, `SettingsButton`, `HapticFeedback`
- Storage: `CloudStorage`, `DeviceStorage`, `SecureStorage`
- Advanced APIs: location, QR scanner, fullscreen, accelerometer, biometrics, `openLink`, `shareToStory`

**Patterns that general AI gets wrong**
- `BackButton.offClick` stacking — call `offClick` before `onClick` when re-registering, or you get double-firing and memory leaks
- `viewportStableHeight` vs `100vh` — use `viewportStableHeight` to avoid layout jumps when the keyboard opens
- `--tg-safe-area-inset-*` CSS variables — Telegram's own variables, distinct from the standard `env(safe-area-inset-*)`
- `themeChanged` event — required for live dark/light adaptation; reading `colorScheme` once at startup is not enough
- `initData` HMAC check string — `hash` is excluded; `signature` is included (Ed25519 third-party validation excludes both)
- `tgWebAppData` URL detection — appears in both `location.search` and `location.hash`

**Bundled files**
- `miniapp-boilerplate.html` — complete HTML starting point with correct structure, safe-area layout, and theme handling
- `miniapp-mock.js` — browser dev mock so you can iterate locally without opening Telegram

**initData validation scripts** (Node.js, Python, Go)
- HMAC-SHA256 with constant-time comparison
- `auth_date` freshness check
- Drop-in ready for your backend

**Full-stack coverage**
- BotFather setup and bot handler examples (Python PTB, Go)
- SPA navigation with BackButton and slide transitions
- Telegram Stars payment flow — frontend, FastAPI backend, and bot handlers
- Local development with Telegram Test Server and ngrok/cloudflared
- Production deployment to static hosts (Vercel, Netlify, Cloudflare Pages) and full-stack hosts (Railway, Render, Fly.io)

## Installation

### Universal — any tool, one line

Works with Claude Code, Cursor, Copilot, Windsurf, and [40+ other tools](https://github.com/vercel-labs/skills):

```bash
npx skills add yaniv-golan/telegram-webapps-skill
```

### Claude Desktop

[![Install in Claude Desktop](https://img.shields.io/badge/Install_in_Claude_Desktop-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://yaniv-golan.github.io/telegram-webapps-skill/static/install-claude-desktop.html)

*— or install manually —*

1. Click **Customize** in the sidebar → **Browse Plugins**
2. Go to the **Personal** tab → **+** → **Add marketplace**
3. Type `yaniv-golan/telegram-webapps-skill` and click **Sync**

### Claude Code (CLI)

```bash
claude plugin marketplace add https://github.com/yaniv-golan/telegram-webapps-skill
claude plugin install telegram-webapps@telegram-webapps-marketplace
```

Or from within a Claude Code session:

```
/plugin marketplace add yaniv-golan/telegram-webapps-skill
/plugin install telegram-webapps@telegram-webapps-marketplace
```

### Cursor

1. Open **Cursor Settings**
2. Paste `https://github.com/yaniv-golan/telegram-webapps-skill` into the **Search or Paste Link** box

<details>
<summary>Other platforms — Claude.ai, Manus, ChatGPT, Codex CLI, Windsurf</summary>

Download [`telegram-webapps.zip`](https://github.com/yaniv-golan/telegram-webapps-skill/releases/latest/download/telegram-webapps.zip) from the latest release, then:

| Platform | Steps |
|----------|-------|
| **Claude.ai (web)** | Customize → Skills → + → Upload a skill |
| **Manus** | Settings → Skills → + Add → Upload |
| **ChatGPT** | Upload at [chatgpt.com/skills](https://chatgpt.com/skills) ¹ |
| **Codex CLI** | `$skill-installer https://github.com/yaniv-golan/telegram-webapps-skill` |
| **Windsurf / other** | Extract `telegram-webapps/` to `.agents/skills/` in your project, or `~/.agents/skills/` for user-wide access |

> ¹ ChatGPT Skills are in beta, available on Business, Enterprise, Edu, Teachers, and Healthcare plans only. The bundled validation scripts require a runtime environment and may need manual setup in ChatGPT's sandbox.

</details>

## Usage

The skill activates automatically when you ask about Telegram Mini Apps — no slash command needed. Some example prompts:

```
Build me a Telegram Mini App for my e-commerce bot — product list, add-to-cart,
and a Checkout button that sends the cart to the bot.
```

```
I need Node.js backend code to validate initData from my Mini App.
My bot token is in process.env.BOT_TOKEN.
```

```
My Mini App needs multi-page navigation (list → detail → checkout)
with the Telegram back button and slide transitions.
```

```
Add Telegram Stars payment to my Mini App — 100 Stars for Premium Access.
I need the full flow: frontend, FastAPI backend, and bot handlers.
```

```
How do I develop a Telegram Mini App locally without opening Telegram every time?
```

## Official documentation

| Resource | Link |
|----------|------|
| Mini Apps overview | [core.telegram.org/bots/webapps](https://core.telegram.org/bots/webapps) |
| Bot API reference | [core.telegram.org/bots/api](https://core.telegram.org/bots/api) |
| Telegram Stars / Payments | [core.telegram.org/bots/payments](https://core.telegram.org/bots/payments) |
| BotFather | [t.me/BotFather](https://t.me/BotFather) |

## Contributing

Issues and PRs welcome. If you find an API mistake, a pattern the skill gets wrong, or a missing Bot API feature, please open an issue with a specific example and the incorrect output you received.

## License

MIT © [Yaniv Golan](https://github.com/yaniv-golan)
