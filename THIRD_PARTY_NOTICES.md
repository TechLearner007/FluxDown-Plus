# Third-party notices

This modified build retains the original FluxDown notices and licenses. Source and binaries from other projects remain subject to their respective notices. The original upstream project is not affiliated with or responsible for this fork.

| Component | Source / upstream | License / notice in this repository |
|---|---|---|
| FluxDown 0.6.14 | https://github.com/zerx-lab/FluxDown/tree/v0.6.14 | AGPL-3.0; `LICENSE`, upstream source archive; original dependency inventory under assets |
| StevenBlack hosts | https://github.com/StevenBlack/hosts | MIT and upstream entries; `assets/fluxplus/hosts-license.txt` and original hosts comments |
| EasyList / EasyPrivacy / Fanboy Annoyances | https://github.com/easylist/easylist and https://easylist.to/pages/licence.html | GPL-3.0-or-later / CC BY-SA 3.0 as applicable; original list headers and `vendor/easylist-licence.html` |
| AdGuard DNS filter | https://github.com/AdguardTeam/AdGuardSDNSFilter | GPL-3.0; original list headers and `vendor/adguard-dns-LICENSE` |
| WireGuard Android tunnel library 1.0.20260102 | https://github.com/WireGuard/wireguard-android/tree/1.0.20260102; https://www.wireguard.com/embedding/ | Apache-2.0; `vendor/wireguard/LICENSE`, pinned upstream sources, vendor notes and original Java headers |
| wireguard-go and dependencies | Pinned versions in upstream `go.mod` / `go.sum` | Original license files in native source archives; additional WireGuard Go license text included |
| AndroidX annotation-jvm 1.9.1 and jsr305 3.0.2 | Compiler-only Java annotation dependencies | Original license metadata retained in the JARs; not separately embedded as runtime JARs |

Bundled filter snapshots retain their original source attribution. The app also retains the upstream offline legal notice viewer, dependency inventory and bundled license texts.

The modified WireGuard Java sources substitute a standard Java HashSet for AndroidX ArraySet, use an Android-compatible list construction, and replace the record with a Java-compatible data class. The native ARM64 userspace library is taken unmodified from the pinned official Maven AAR. The source archive and native source files are provided in `vendor/wireguard/`.
