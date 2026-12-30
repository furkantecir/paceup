# Changelog

All notable changes to **PaceUp** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-30

### Added
- **Precision Playback Speed (`0.25x` – `50x`):** Presets (`0.5x`–`16x`), `±0.25x` stepping, `1x` reset, custom decimal input, and real `playbackRate` verification.
- **Per-Site Speed & Auto-Apply Isolation:** Preferences are stored independently per website so speeds set on one platform never affect YouTube or other tabs.
- **Native Tab Mute:** Zero-extra-permission tab muting that stays silent across next-video transitions and page reloads.
- **Turkish & English Interface (`TR` / `EN`):** Automatic browser language detection plus one-click `TR / EN` switcher.
- **Dynamic, Open Shadow DOM & Multi-Iframe Support:** Detects embedded players automatically with an active-video selector.
- **Live Toolbar Badge & Keyboard Shortcuts:** Displays active playback speed on the toolbar icon; supports `Alt+Shift+Up`, `Alt+Shift+Down`, and `Alt+Shift+R` with input-field protection.
- **Zero Data Collection:** Strictly local browser storage with Mozilla MV3 `data_collection_permissions: ["none"]`.
