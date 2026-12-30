# FluxDown Plus

[![Download APK](https://img.shields.io/badge/Download-APK-brightgreen?style=for-the-badge&logo=android)](https://github.com/TechLearner007/FluxDown-Plus/releases/download/v0.6.14-plus.4/FluxDown-Plus-0.6.14-update4-arm64.apk)

## Latest release: Update 4 (30 December 2026)

**[Download APK (ARM64)](https://github.com/TechLearner007/FluxDown-Plus/releases/download/v0.6.14-plus.4/FluxDown-Plus-0.6.14-update4-arm64.apk)** · [Complete source ZIP](https://github.com/TechLearner007/FluxDown-Plus/releases/download/v0.6.14-plus.4/FluxDown-Plus-0.6.14-update4-public-source.zip) · [Release notes and checksums](https://github.com/TechLearner007/FluxDown-Plus/releases/latest)

**Unofficial, independently modified Android edition of [FluxDown](https://github.com/zerx-lab/FluxDown).**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)

FluxDown Plus extends the original download manager with browser and privacy features. It is not an official zerx-lab release and is not endorsed, maintained or supported by the upstream project. All original project credit belongs to zerx-lab and the upstream contributors. This fork is based on FluxDown 0.6.14 (upstream tag `v0.6.14`, commit `66fb030eeb7bc819a00c0f6ac1a049365d6f1e86`).

## Download

- Package: `com.tharan.fluxplus`
- Version: `0.6.14-plus.4` (61404)
- ARM64 Android 8.0 / API 26 or later.
- Update 4 uses the same fork signing certificate as Update 3. Back up important downloads and app data before updating. Older APKs signed with a different certificate may be incompatible.

Previous version: [Update 3 release (archive)](https://github.com/TechLearner007/FluxDown-Plus/releases/tag/v0.6.14-plus.3).

## Features

- Integrated browser in the app's main navigation, with persistent web tabs when switching app sections.
- Dark Bento-style browser settings and an animated circular selection in the floating glass dock.
- Focus mode hides browser controls while retaining main app navigation.
- URL filtering, domain lists, standard cosmetic CSS hiding, per-site controls, and manual filter-list refresh.
- Bundled EasyList, EasyPrivacy, AdGuard DNS, optional Fanboy Annoyances, and StevenBlack hosts; custom rules and HTTPS subscriptions.
- Built-in WireGuard userspace tunnel with configuration import. A trusted provider's WireGuard `.conf` and Android VPN consent are required; no server or VPN subscription is supplied.
- Software-update control removed from About and automatic upstream update checking disabled for this unofficial build.
- Browser renderer-crash recovery and tab restoration.
- Original FluxDown download engine and resources retained.

## Limitations and safety

The integrated browser uses Android WebView. It does not support all advanced ad-filter syntax, cannot observe every network request and does not guarantee a particular ad-block test score. A VPN interface being established is not proof of a successful server handshake. WireGuard configuration remains in process memory so it must be re-imported after process restart. No VPN endpoint, private configuration or signing key is shipped.

Update 4 passed build, signature, alignment and offline filter checks; the maintainer confirmed it works on their Android phone. Wider device and VPN testing is still pending. No official developer endorsement is implied. Report Plus-specific issues here rather than in the original FluxDown issue tracker unless independently reproducible in upstream.

## Source and building

Download the **[complete corresponding Update 4 source ZIP](https://github.com/TechLearner007/FluxDown-Plus/releases/download/v0.6.14-plus.4/FluxDown-Plus-0.6.14-update4-public-source.zip)** from Releases (not GitHub's automatically generated tag archive). Extract it to browse the complete source: AGPL-licensed upstream snapshot in `upstream/`, Java add-on in `src/`, manifest and compiled Compose patches in `patches/`, filter files in `assets/`, third-party source/notices and WireGuard input in `vendor/`. Follow BUILDING.md **inside the Update 4 source ZIP** for its build instructions; the standalone repository's older build guide describes Update 3. The private signing key is not included.

## License and attribution

- Original project: [zerx-lab/FluxDown](https://github.com/zerx-lab/FluxDown) and its contributors.
- Original release: [v0.6.14](https://github.com/zerx-lab/FluxDown/releases/tag/v0.6.14).
- Fork modifications: FluxDown Plus, made 29–30 December 2026; see the release notes.
- This modified work is distributed under [GNU AGPL version 3](LICENSE), preserving upstream copyright and license notices and respective licenses of separate third-party components.

This repository is an unofficial fork/add-on. The FluxDown name refers to the upstream software on which it is based; no claim to the original name, logo or project ownership is made. Logos and other names belong to their respective owners.
