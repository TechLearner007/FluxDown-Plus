# FluxDown Plus

## New: Update 4 — UI Preview (30 December 2026)

**[Download Update 4 APK (ARM64)](https://github.com/TechLearner007/FluxDown-Plus/releases/download/v0.6.14-plus.4/FluxDown-Plus-0.6.14-update4-arm64.apk)** · [Complete Update 4 source ZIP](https://github.com/TechLearner007/FluxDown-Plus/releases/download/v0.6.14-plus.4/FluxDown-Plus-0.6.14-update4-public-source.zip) · [Release notes and checksums](https://github.com/TechLearner007/FluxDown-Plus/releases/tag/v0.6.14-plus.4)

Bento browser settings, integrated browser, and a circular selection highlight in the glass navigation dock. Same signing certificate as Update 3; build and offline checks passed, handset UI validation pending. Use the complete source ZIP for Update 4 build instructions (the documentation below describes Update 3).

### Previous release: Update 3


[![Download APK](https://img.shields.io/badge/Download-APK-brightgreen?style=for-the-badge&logo=android)](https://github.com/TechLearner007/FluxDown-Plus/releases/download/v0.6.14-plus.3/FluxDown-Plus-0.6.14-update3-arm64.apk)

**[Download APK (ARM64)](https://github.com/TechLearner007/FluxDown-Plus/releases/download/v0.6.14-plus.3/FluxDown-Plus-0.6.14-update3-arm64.apk)** · [Complete source ZIP](https://github.com/TechLearner007/FluxDown-Plus/releases/download/v0.6.14-plus.3/FluxDown-Plus-0.6.14-update3-public-source.zip) · [Release notes](https://github.com/TechLearner007/FluxDown-Plus/releases/tag/v0.6.14-plus.3)

**Unofficial, independently modified Android edition of [FluxDown](https://github.com/zerx-lab/FluxDown).**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)

FluxDown Plus extends the original download manager with browser and privacy features. It is not an official zerx-lab release and is not endorsed, maintained or supported by the upstream project. All original project credit belongs to zerx-lab and the upstream contributors. This fork is based on FluxDown 0.6.14 (upstream tag `v0.6.14`, commit `66fb030eeb7bc819a00c0f6ac1a049365d6f1e86`).

## Download

Use the APK in this repository's **Releases** section. Update 3 targets ARM64 Android devices (Android 8.0 / API 26 or later). The origin APK's Rust engine, compiled resources and original four native libraries are retained.

- Package: `com.tharan.fluxplus`
- Version: `0.6.14-plus.3` (61403)
- APK signing uses a separate fork certificate; it is not the upstream developer's certificate. Back up important downloads and app data before replacing an incompatible older APK, since Android may require uninstalling it first.

## Features

- Browser with URL filtering, domain lists, standard cosmetic CSS hiding, per-site controls and manual filter-list refresh.
- Bundled EasyList, EasyPrivacy, AdGuard DNS, optional Fanboy Annoyances, and StevenBlack hosts; custom rules and HTTPS subscriptions.
- Full-screen browser with an explicit exit control and a movable browser shortcut.
- Browser in the original download-manager navigation dock/rail and a single launcher entry.
- Built-in WireGuard userspace tunnel with a configuration import screen. A trusted provider's WireGuard `.conf` and Android VPN consent are required; no server or VPN subscription is supplied.
- Software-update control removed from About and automatic upstream update checking disabled for this unofficial build.
- Browser renderer-crash recovery and tab restoration.

## Limitations and safety

The integrated browser uses Android WebView. It does not support all advanced ad-filter syntax, cannot observe every network request and does not guarantee a particular ad-block test score. A VPN interface being established is not proof of a successful server handshake. The WireGuard configuration remains in process memory so it must be re-imported after process restart. No VPN endpoint, private configuration or signing key is shipped.

This is an experimental community build. The APK and filter rules passed build and offline checks, and a user verified that the browser runs on their device; comprehensive Android-device and VPN testing is still pending. No official developer endorsement is implied. Report Plus-specific issues here rather than in the original FluxDown issue tracker unless independently reproducible in upstream.

## Source and building

Download the complete corresponding source bundle, `FluxDown-Plus-0.6.14-update3-public-source.zip`, from the [Releases](https://github.com/TechLearner007/FluxDown-Plus/releases) page. Extract it to browse the complete source tree: the original AGPL-licensed upstream source snapshot is in `upstream/`, the Java add-on is in `src/`, Android manifest and compiled Compose patches are in `patches/`, bundled filter files are in `assets/`, and third-party source/notices and the official WireGuard library input are in `vendor/`.

See [BUILDING.md](BUILDING.md) for the packaging procedure using the pinned official ARM64 APK, and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for component origins and license information. You can build and sign a copy with your own Android signing key. The private key used for the distributed APK is deliberately not included.

## License and attribution

- Original project: [zerx-lab/FluxDown](https://github.com/zerx-lab/FluxDown) and its contributors.
- Original release: [v0.6.14](https://github.com/zerx-lab/FluxDown/releases/tag/v0.6.14).
- Fork modifications: FluxDown Plus, made 29 December 2026; see [CHANGELOG.md](CHANGELOG.md).
- This modified work is distributed under [GNU AGPL version 3](LICENSE), preserving upstream copyright and license notices and the respective licenses of separate third-party components.

This repository is an unofficial fork/add-on. The FluxDown name refers to the upstream software on which it is based; no claim to the original name, logo or project ownership is made. Logos and other names belong to their respective owners.
