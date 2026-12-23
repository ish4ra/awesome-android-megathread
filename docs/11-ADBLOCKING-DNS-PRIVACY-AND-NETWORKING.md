<div align="center">

[← 10 FOSS Daily Apps](10-FOSS-MEDIA-MANGA-BOOKS-AND-POWER-APPS.md) · [Home](../README.md) · **11 Ad-Blocking & Privacy** · [12 Android TV & Tablets →](12-ANDROID-TV-GOOGLE-TV-AND-TABLETS.md)

</div>

# Chapter 11 — System-Wide Ad-Blocking, Private DNS, Privacy & Networking

Android gives you the cleanest, zero-root system-wide ad-blocking and network firewall options of any mobile OS. You can block 90%+ of in-app ads and trackers in **15 seconds with zero apps installed** using native **Private DNS (DoT)** — or layer full per-app firewalls, WireGuard tunnels, and packet inspection on top.

---

## Table of Contents

- [15-Second Zero-App System-Wide Ad-Blocking (Native Private DNS)](#15-second-zero-app-system-wide-ad-blocking-native-private-dns)
- [Curated Encrypted DNS Providers & Blocklists (`HaGeZi` / `OISD`)](#curated-encrypted-dns-providers--blocklists-hagezi--oisd)
- [On-Device Ad-Blockers & Local Firewalls (Root & Non-Root)](#on-device-ad-blockers--local-firewalls-root--non-root)
- [VPNs, Mesh Networking & Tor (`Tailscale`, `WireGuard`, `Orbot`)](#vpns-mesh-networking--tor-tailscale-wireguard-orbot)
- [Hardened & Privacy-First Android Browsers](#hardened--privacy-first-android-browsers)
- [Traffic Inspection, Debugging & MITM Proxies (`ProxyPin`, `PCAPdroid`)](#traffic-inspection-debugging--mitm-proxies-proxypin-pcapdroid)

---

## 15-Second Zero-App System-Wide Ad-Blocking (Native Private DNS)

Available natively on every **Android 9 – Android 17** phone (no root, no battery drain, leaves your VPN slot completely free!):

1. Open **Settings → Network & internet → Private DNS** *(Samsung: Settings → Connections → More connection settings → Private DNS)*.
2. Select **Private DNS provider hostname**.
3. Enter a verified DNS-over-TLS (DoT) hostname from the table below and tap **Save**.

> [!NOTE]
> **What DNS blocking can and cannot block:** Private DNS blocks in-app banner ads, third-party ad SDKs, telemetry, phishing domains, and mobile game ads across every app on your phone. It **cannot** block first-party ads served from the same domain as the content (like YouTube or Instagram feeds) — use **ReVanced**, **NewPipe**, **SmartTube**, or **Firefox/IronFox + uBlock Origin** for those.

---

## Curated Encrypted DNS Providers & Blocklists (`HaGeZi` / `OISD`)

| Provider / Blocklist | Private DNS Hostname (DoT) | Best For | Official Link |
|---|---|---|---|
| **AdGuard DNS (Default)** | `dns.adguard-dns.com` | Zero-account, instant plug-and-play ad & tracker blocking (optional free dashboard account for custom lists). | [adguard-dns.io](https://adguard-dns.io/) · [AdguardTeam/AdGuardDNS](https://github.com/AdguardTeam/AdGuardDNS) |
| **Mullvad DNS (Base / Adblock)** | `base.dns.mullvad.net` *(or `adblock.dns.mullvad.net`)* | Zero-logging Swedish privacy DNS blocking ads, trackers, and malware with zero account required. | [mullvad.net/dns](https://mullvad.net/en/help/dns-over-https-and-dns-over-tls) · [mullvad/dns-blocklists](https://github.com/mullvad/dns-blocklists) |
| **NextDNS** | `<your-id>.dns.nextdns.io` | **Power-user favorite** (300k free queries/month): full query logs, per-device profiles, native **HaGeZi** & **OISD** toggles, and instant allowlisting. | [nextdns.io](https://nextdns.io/) · [NextDNS/nextdns](https://github.com/NextDNS/nextdns) |
| **Control D** | Custom DoT hostname (or free `p2.freedns.controld.com`) | Modern customizable DNS with built-in HaGeZi/OISD filters, per-app service rules, and optional geo-routing. | [controld.com](https://controld.com/) · [Control-D-Inc/ctrld](https://github.com/Control-D-Inc/ctrld) |
| **HaGeZi Multi DNS Blocklists** | *(Select inside NextDNS, Control D, AdGuard Home, or RethinkDNS)* | **2026 Blocklist Gold Standard:** Tiered (`Light`, `Normal`, `Pro`, `Pro++`, `Ultimate`) plus dedicated Threat Intelligence Feeds (`TIF`) with near-zero false positives. | [hagezi/dns-blocklists](https://github.com/hagezi/dns-blocklists) |
| **OISD Blocklist** | *(Select inside NextDNS, Control D, AdAway, or RethinkDNS)* | Ultra-curated "set it and forget it" blocklist prioritized to never break legitimate apps or shopping links. | [oisd.nl](https://oisd.nl/) · [sjhgvr/oisd](https://github.com/sjhgvr/oisd) |

---

## On-Device Ad-Blockers & Local Firewalls (Root & Non-Root)

| App | Requirement | Plain-English Explanation | Official Link |
|---|---|---|---|
| <img src="../assets/icons/rethinkdns.png" width="18" height="18" valign="middle" /> &nbsp;**RethinkDNS** | Stock Android (Local VPN) | **All-in-one non-root networking Swiss-army knife:** combines a per-app firewall, on-device/DoH DNS ad-blocking, **built-in WireGuard VPN chaining** (so you don't lose your VPN slot!), Tor routing, and real-time connection logs. | [rethinkdns.com](https://rethinkdns.com/) · [celzero/rethink-app](https://github.com/celzero/rethink-app) |
| <img src="../assets/icons/adaway.png" width="18" height="18" valign="middle" /> &nbsp;**AdAway** | Root (Hosts) or Stock (Local VPN) | Classic open-source system-wide ad-blocker. In **Root mode** (`/system/etc/hosts` + `BindHosts`), uses zero battery and keeps your VPN slot completely free. | [adaway.org](https://adaway.org/) · [AdAway/AdAway](https://github.com/AdAway/AdAway) |
| **BindHosts** | Root (KernelSU / APatch / Magisk) | Ultra-lightweight WebUI systemless hosts module designed specifically for KernelSU/APatch stealth unmounting. | [bindhosts/bindhosts](https://github.com/bindhosts/bindhosts) |
| **NetGuard** | Stock Android (Local VPN) | Rock-solid open-source no-root firewall by `M66B` letting you revoke Wi-Fi or mobile data per app (supports custom hosts filtering in the GitHub release). | [netguard.me](https://netguard.me/) · [M66B/NetGuard](https://github.com/M66B/NetGuard) |
| **TrackerControl** | Stock Android (Local VPN) | Visualizes and selectively blocks hidden third-party analytics and ad trackers inside every individual app using Disconnect/Exodus rules. | [TrackerControl](https://github.com/TrackerControl/tracker-control-android) |
| **AdGuard for Android** | Stock Android *(paid / open core)* | Full local HTTPS cosmetic filtering (removes empty white ad boxes inside apps and browsers) plus firewall and DNS rules. | [adguard.com](https://adguard.com/en/adguard-android/overview.html) · [AdguardTeam/AdguardForAndroid](https://github.com/AdguardTeam/AdguardForAndroid) |

---

## VPNs, Mesh Networking & Tor (`Tailscale`, `WireGuard`, `Orbot`)

| Tool | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| <img src="../assets/icons/tailscale.png" width="18" height="18" valign="middle" /> &nbsp;**Tailscale** | Stock Android / TV / Desktop | Zero-config WireGuard mesh VPN letting your phone securely reach your home NAS, Jellyfin server, Sunshine/Apollo gaming PC, or Pi-hole/AdGuard Home from anywhere on earth. | [tailscale.com](https://tailscale.com/) · [tailscale/tailscale-android](https://github.com/tailscale/tailscale-android) |
| <img src="../assets/icons/wireguard.png" width="18" height="18" valign="middle" /> &nbsp;**WireGuard** | Stock Android / Root (Kernel module) | Fast, minimal, cryptographically modern official WireGuard VPN client supporting per-app split tunneling and direct kernel acceleration on rooted devices. | [wireguard.com](https://www.wireguard.com/) · [WireGuard/wireguard-android](https://github.com/WireGuard/wireguard-android) |
| **Orbot** | Stock Android | Official Guardian Project Tor proxy app routing selected apps (or the entire device) through the Tor anonymity network with Snowflake/obfs4 bridges. | [orbot.app](https://orbot.app/) · [guardianproject/orbot-android](https://github.com/guardianproject/orbot-android) |
| **v2rayNG / sing-box / FlClash** | Stock Android | Advanced open-source multi-protocol proxy clients (`VLESS`, `Reality`, `Hysteria2`, `Trojan`, `WireGuard`) for censorship circumvention and custom rule-based routing. | [2dust/v2rayNG](https://github.com/2dust/v2rayNG) · [SagerNet/sing-box](https://github.com/SagerNet/sing-box) · [concord-net/FlClash](https://github.com/concord-net/FlClash) |

---

## Hardened & Privacy-First Android Browsers

| Browser | Engine | Ad-Blocking & Extensions | Plain-English Explanation | Official Link |
|---|---|---|---|---|
| <img src="../assets/icons/ironfox.png" width="18" height="18" valign="middle" /> &nbsp;**IronFox** | Gecko (Firefox) | **Full `uBlock Origin` + Firefox Add-ons** | **2026 Hardened Firefox Gold Standard** (spiritual successor to Mull): strips Mozilla telemetry, enables strict privacy/security defaults, and supports full `uBlock Origin` + extensions. | [ironfox-oss/IronFox](https://github.com/ironfox-oss/IronFox) |
| **Firefox for Android** | Gecko | **Full `uBlock Origin` + full AMO extension catalog** | Official open-source Mozilla browser — the only mainstream mobile browser supporting full desktop-grade **`uBlock Origin`**, **SponsorBlock**, and **Dark Reader**. | [mozilla.org/firefox/browsers/mobile/android](https://www.mozilla.org/en-US/firefox/browsers/mobile/android/) |
| **Cromite** | Chromium | Built-in `AdBlock Plus` filter engine + UserScripts | Actively maintained open-source hardened Chromium fork (successor to Bromite) with strict anti-fingerprinting, zero Google sync bloat, and strong process sandboxing. | [uazo/cromite](https://github.com/uazo/cromite) |
| **Brave Browser** | Chromium | Built-in **Brave Shields** (uBO-compatible filter lists + cosmetic blocking) | Fast, plug-and-play Chromium browser with top-tier built-in ad/tracker blocking, background YouTube audio playback, and playlist offline caching (disable Rewards/Crypto/Leo toggles in Settings). | [brave.com](https://brave.com/) · [brave/brave-browser](https://github.com/brave/brave-browser) |
| **Vanadium** | Chromium | Built-in content blocker | GrapheneOS's memory-hardened, exploit-mitigated Chromium browser (built specifically for GrapheneOS). | [GrapheneOS/Vanadium](https://github.com/GrapheneOS/Vanadium) |

---

## Traffic Inspection, Debugging & MITM Proxies (`ProxyPin`, `PCAPdroid`)

| Tool | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| **ProxyPin** | Stock Android (Local VPN) / Desktop | Free, open-source cross-platform HTTP/HTTPS MITM traffic capture & request rewriter (Android equivalent to Charles/Proxyman) with QR-code phone-to-PC pairing and scriptable breakpoints. | [wanghongenpin/proxypin](https://github.com/wanghongenpin/proxypin) |
| **PCAPdroid** | Stock Android (Local VPN) / Root | Open-source live packet sniffer & network monitor showing every IP, SNI, DNS query, and payload leaving every app — with Wireshark `.pcap` export and optional TLS decryption. | [emanuele-f/PCAPdroid](https://github.com/emanuele-f/PCAPdroid) |

---

<div align="center">

[← 10 FOSS Daily Apps](10-FOSS-MEDIA-MANGA-BOOKS-AND-POWER-APPS.md) · [Home](../README.md) · [Next: 12 Android TV, Google TV & Tablets →](12-ANDROID-TV-GOOGLE-TV-AND-TABLETS.md)

</div>
