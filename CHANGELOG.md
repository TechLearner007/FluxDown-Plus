# Changelog

## 0.6.14-plus.3 — 2026-12-29

Unofficial modifications relative to the original FluxDown 0.6.14 release:

- Upgraded domain-only blocking to a bounded common ABP-style filter engine, with domain exceptions, URL matching, standard cosmetic hiding, and configurable subscription refresh.
- Added a true browser fullscreen mode with exit control.
- Replaced the extra launcher entry with an actual Browser destination in the original bottom navigation dock and rail.
- Made the optional browser shortcut draggable and remembered its position.
- Integrated the open-source WireGuard Android userspace backend; config import and Android VPN permission are user-controlled.
- Removed the upstream app update section in this modified build and switched off automatic upstream update checks.
- Added renderer-loss recovery and improved tab restoration.

Original application resources and native download-engine libraries remain byte-identical to the official release.

## Historical updates (2026-12-29)

Initial Plus builds introduced the browser Activity, download handoff, browser configuration, an offline open-source notice screen, and hosts-based ad blocking. The older README is retained for provenance; the current build instructions supersede the older build script.
