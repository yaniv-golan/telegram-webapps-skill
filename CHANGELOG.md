# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-04-27

Initial public release.

### Added
- Scaffold complete Telegram Mini Apps from a single prompt — HTML boilerplate, SDK wiring, safe-area layout, dark/light theme support
- Server-side `initData` validation scripts for Node.js, Python, and Go (HMAC-SHA256 with constant-time comparison and `auth_date` freshness checks)
- Browser dev mock (`miniapp-mock.js`) for local iteration without opening Telegram
- Full Bot API 9.0 JavaScript SDK reference (`js-api.md`) — MainButton, SecondaryButton, BackButton, HapticFeedback, CloudStorage, DeviceStorage, SecureStorage, and more
- BotFather setup guide and bot handler examples (Python PTB, Go)
- SPA navigation patterns with BackButton and slide transitions
- Telegram Stars payment flow — frontend, FastAPI backend, and bot handlers
- Advanced APIs: location, QR scanner, fullscreen, accelerometer, biometrics
- Developer setup guide: local development with Telegram Test Server, `ngrok`/`cloudflared` tunnel setup, and production deployment to static and full-stack hosts
