<div align="center">

[← 11 Ad-Blocking & Privacy](11-ADBLOCKING-DNS-PRIVACY-AND-NETWORKING.md) · [Home](../README.md) · **12 Android TV & Tablets** · [13 Unbricking & Safety →](13-TROUBLESHOOTING-UNBRICKING-AND-SAFETY.md)

</div>

# Chapter 12 — Android TV, Google TV, Tablets & Samsung DeX Power-User Guide

Out of the box, modern **Google TV** and **Android TV** devices (TCL Google TV, Sony Bravia, NVIDIA Shield TV, Google TV Streamer, Chromecast with Google TV, Onn 4K Pro/Plus, Xiaomi Mi Box) ship plastered with sponsored billboard ads, sluggish bloatware, and locked remote buttons. In 10 minutes — with **zero root** — you can turn any Android TV into a blazing-fast, completely ad-free home theater.

---

## Table of Contents

- [Essential Android TV / Google TV Power Apps](#essential-android-tv--google-tv-power-apps)
- [10-Minute Google TV Cleanup & Ad-Free Home Screen Setup](#10-minute-google-tv-cleanup--ad-free-home-screen-setup)
- [Sideloading & Managing Your TV From Your Phone](#sideloading--managing-your-tv-from-your-phone)
- [Private DNS & Ad-Blocking on Android TV](#private-dns--ad-blocking-on-android-tv)
- [Living-Room Game Streaming (`Artemis` / `Moonlight` on TV)](#living-room-game-streaming-artemis--moonlight-on-tv)
- [Android Tablets & Samsung DeX Power Workflows](#android-tablets--samsung-dex-power-workflows)

---

## Essential Android TV / Google TV Power Apps

| App | Category | Plain-English Explanation | Official Link |
|---|---|---|---|
| **Projectivy Launcher** | Ad-Free Home Screen | **The #1 Android TV essential.** Replaces Google TV's ad-filled billboard home screen with a silky-smooth, minimalist, wallpaper-driven dashboard featuring per-app HDR/frame-rate rules and built-in Accessibility override (no ADB required!). | [spocky/miproja1](https://github.com/spocky/miproja1) · [Google Play](https://play.google.com/store/apps/details?id=com.spocky.projengmenu) |
| **Orbita Launcher** | Android TV / Google TV Home | Free, closed-source launcher with music controls on Home and remote-controlled in-app updates. Home button remapping on compatible TVs uses a separate accessibility service installed via ADB. | [1Antonio1l/Orbita-Launcher](https://github.com/1Antonio1l/Orbita-Launcher) |
| <img src="../assets/icons/smarttube.png" width="18" height="18" valign="middle" /> &nbsp;**SmartTube** | Ad-Free YouTube TV | Legendary open-source YouTube client built natively for TV remotes — zero ads, **SponsorBlock**, **Return YouTube Dislike**, true 4K60 HDR/AV1, Auto Frame-Rate (AFR) switching, and playback speed controls. | [yuliskov/SmartTube](https://github.com/yuliskov/SmartTube) |
| <img src="../assets/icons/orvix.png" width="18" height="18" valign="middle" /> &nbsp;**Orvix (Android TV)** | Cinematic Media Hub (FOSS) | Open-source cross-platform media hub (`ish4ra/Orvix`) with a dedicated Leanback TV UI, multi-provider source resolution, cloud/debrid + Free P2P playback, `libmpv` engine, and smart/AI Sinhala subtitles. | [ish4ra/Orvix](https://github.com/ish4ra/Orvix) |
| <img src="../assets/icons/nuvio.png" width="18" height="18" valign="middle" /> &nbsp;**Nuvio TV** | Modular Media Hub (FOSS) | Official Android TV client for **Nuvio** (`3.9k+`★) supporting Stremio plugins & custom scrapers with rich poster UI, Trakt/account sync, and smooth D-pad navigation. | [NuvioMedia/NuvioTV](https://github.com/NuvioMedia/NuvioTV) |
| **TiviMate** | IPTV Player | Best-in-class, cable-box-grade IPTV player for your own legal M3U/Xtream playlists with multi-view, catch-up, EPG guide, and lightning-fast channel zapping. | [tivimate.com](https://tivimate.com/) |
| <img src="../assets/icons/kodi.png" width="18" height="18" valign="middle" /> &nbsp;**Kodi** | Home Theater Media Center | Open-source powerhouse supporting Dolby Vision/Atmos passthrough, NFS/SMB NAS libraries, customizable skins (Arctic Fuse / Nimbus), and modular Python add-ons. | [kodi.tv](https://kodi.tv/) · [xbmc/xbmc](https://github.com/xbmc/xbmc) |
| <img src="../assets/icons/stremio.png" width="18" height="18" valign="middle" /> &nbsp;**Stremio** | Cross-Device Media Hub | Native Android TV interface syncing your movies, shows, watch progress, and community add-ons effortlessly across phone, PC, and TV. | [stremio.com](https://www.stremio.com/) · [Stremio/stremio-web](https://github.com/Stremio/stremio-web) |
| <img src="../assets/icons/cloudstream.png" width="18" height="18" valign="middle" /> &nbsp;**CloudStream (TV Layout)** | Modular Streaming (FOSS) | Open-source TV-friendly streaming hub with user-installed extension repos and custom ExoPlayer subtitle rendering. | [recloudstream/cloudstream](https://github.com/recloudstream/cloudstream) |
| <img src="../assets/icons/jellyfin.png" width="18" height="18" valign="middle" /> &nbsp;**Jellyfin for Android TV** | Self-Hosted Media Server | Official open-source TV client for your self-hosted Jellyfin server with direct-play HDR, subtitle customization, and zero subscription fees. | [jellyfin/jellyfin-androidtv](https://github.com/jellyfin/jellyfin-androidtv) |
| **Nova Video Player** | Local / NAS Video Player | Open-source TV-optimized video player that automatically fetches movie posters, scans SMB/SFTP/UPnP NAS shares, and downloads OpenSubtitles cleanly. | [nova-video-player/aos-AVP](https://github.com/nova-video-player/aos-AVP) |
| **VLC for Android TV** | Universal Player | Bulletproof open-source fallback player for local USB drives, obscure codecs, and network streams. | [videolan/vlc-android](https://github.com/videolan/vlc-android) |
| **Downloader by AFTVnews** | TV Sideloading Utility | The standard remote-friendly TV browser & short-code APK downloader (enter numeric short-codes like SmartTube's official release code directly with a D-pad). | [aftvnews.com/downloader](https://www.aftvnews.com/downloader/) |
| <img src="../assets/icons/localsend.png" width="18" height="18" valign="middle" /> &nbsp;**LocalSend / Send Files to TV** | Wireless File & APK Transfer | Instantly beam APKs, wallpapers, `.m3u` lists, or videos from your phone/PC to your Android TV over local Wi-Fi with zero cloud or USB sticks. | [localsend/localsend](https://github.com/localsend/localsend) |
| **tvQuickActions Pro** | Remote Remapper & Automation | Ultimate Android TV remote customizer: remap useless Netflix/Prime buttons (single/double/long press), build custom radial menus, toggle Auto Frame Rate, and launch mouse cursor mode. | [tvdevinfo.com/tvquickactions](https://tvdevinfo.com/tvquickactions/) |
| **Button Mapper** | Remote Key Remapper | Clean, simple alternative for remapping physical TV remote buttons to launch SmartTube, Projectivy, or Kodi. | [Google Play / Button Mapper](https://play.google.com/store/apps/details?id=flar2.homebutton) |
| **ADB TV & atvTools** | TV Debloater & Phone Control | Manage, debloat, sideload APKs, paste long URLs/passwords, take screenshots, and run ADB shell commands on your Android TV directly from your Android/iOS phone over Wi-Fi! | [adbtv.app](https://adbtv.app/) · [atvTools on Play](https://play.google.com/store/apps/details?id=dev.vodik7.atvtools) |
| **Aerial Views** | 4K HDR Screensaver | Open-source screensaver bringing Apple TV's stunning 4K Dolby Vision/HDR aerial drone flyovers (plus custom clock/weather overlays) natively to Android TV. | [theothernt/AerialViews](https://github.com/theothernt/AerialViews) |
| **Artemis / Moonlight** | 4K 120Hz PC Game Streaming | Stream your gaming PC directly to your living room 4K TV over Ethernet/Wi-Fi 6 with Xbox/DualSense Bluetooth controllers. | [ClassicOldSong/moonlight-android](https://github.com/ClassicOldSong/moonlight-android) · [Guide](https://github.com/ish4ra/apollo-artemis-game-streaming-guide) |

---

## 10-Minute Google TV Cleanup & Ad-Free Home Screen Setup

1. **Install Projectivy Launcher** from Google Play on your TV.
2. Open **Projectivy → Settings → General → Override current launcher** (enable Accessibility service for Projectivy when prompted).
3. *(Optional, for maximum speed & RAM savings)* Connect over ADB from your phone (`atvTools`) or PC and disable the stock Google TV launcher safely (only **after** Projectivy is set as default!):
   ```bash
   adb connect <TV_IP>:5555
   # Disable stock Google TV launcher (reversible anytime!)
   adb shell pm disable-user --user 0 com.google.android.apps.tv.launcherx
   adb shell pm disable-user --user 0 com.google.android.tungsten.setupwraith
   # Speed up UI animations to feel twice as snappy
   adb shell settings put global window_animation_scale 0.5
   adb shell settings put global transition_animation_scale 0.5
   adb shell settings put global animator_duration_scale 0.5
   ```
   *(To restore stock launcher anytime: `adb shell pm enable com.google.android.apps.tv.launcherx`.)*
4. Install **SmartTube** from **[yuliskov/SmartTube Releases](https://github.com/yuliskov/SmartTube/releases)** (sideload via `LocalSend`, `atvTools`, or `Downloader`), sign in, enable **SponsorBlock** + **Auto Frame Rate**, and disable the stock YouTube app.
5. Install **Aerial Views** and set it as the system screensaver via `atvTools` / ADB if your TV hides the screensaver picker:
   ```bash
   adb shell settings put secure screensaver_components com.neilturner.aerialviews/.ui.screensaver.DreamActivity
   ```

---

## Sideloading & Managing Your TV From Your Phone

Typing URLs or passwords with a TV D-pad is painful. Use these two zero-friction methods instead:

- **Best for APKs + Clipboard + Debloating:** Enable **Developer Options → Network/USB Debugging** on your TV (`Settings → System → About → tap Android TV OS build 7 times`), then connect with **`atvTools`** (on your phone) or **`adb connect <TV_IP>:5555`** (on PC). You can drag-and-drop APKs, paste text directly into TV login boxes, and uninstall OEM bloat in seconds.
- **Best for Quick Media/APK Transfer (No ADB needed):** Install **LocalSend** on both your phone/PC and your TV.

---

## Private DNS & Ad-Blocking on Android TV

Most Android TV / Google TV menus hide Android's built-in **Private DNS (DoT)** setting — even though the underlying Android OS fully supports it! Enable it in one ADB command:

```bash
adb connect <TV_IP>:5555
adb shell settings put global private_dns_mode hostname
adb shell settings put global private_dns_specifier dns.adguard-dns.com
# Or use your custom NextDNS / Mullvad DoT hostname!
```

*(To turn off later: `adb shell settings put global private_dns_mode off`.)*

---

## Living-Room Game Streaming (`Artemis` / `Moonlight` on TV)

Pair an **Xbox Wireless Controller** or **PlayStation DualSense** via Bluetooth to your Android TV (or USB 2.4 GHz dongle on Shield/TCL TVs), install **Apollo** on your Windows/Linux gaming PC, and run **Artemis** or **Moonlight** on the TV.
- Always enable **Game Mode / ALLM** on your TV HDMI/picture preset to cut display input lag from `80 ms+` down to `< 12 ms`.
- Use **Ethernet** (or 5 GHz / 6 GHz Wi-Fi) and match the TV's native resolution (`1080p120` or `4K60 HDR`).
- Full tuning walkthrough: **[`ish4ra/apollo-artemis-game-streaming-guide`](https://github.com/ish4ra/apollo-artemis-game-streaming-guide)**.

---

## Android Tablets & Samsung DeX Power Workflows

Modern large-screen Android tablets (**Galaxy Tab S9/S10/S11**, **OnePlus Pad 2/3**, **Lenovo Legion Tab / Xiaoxin Pad**, **Xiaomi Pad 6/7**, **Pixel Tablet**) double as portable Linux workstations, emulation powerhouses, and secondary monitors:

| Workflow | Recommended Stack | Why It Shines |
|---|---|---|
| **Desktop Multi-Window Productivity** | **Samsung DeX** (wired HDMI/USB-C or on-tablet) or Android 15–17 **Desktop Windowing** | True resizable overlapping windows, taskbar, mouse right-click, and external 4K monitor support. |
| **Native Linux Desktop on Tablet** | **Termux** + **`proot-distro` (Debian/Ubuntu)** + **Termux:X11** | Run desktop VS Code, Firefox, GIMP, LibreOffice, and full dev toolchains locally with hardware acceleration. |
| **Wireless Second Monitor for PC/Mac** | **Apollo Virtual Display + Artemis** or **SuperDisplay** (USB-C) | Ultra-low-latency 120 Hz pen-and-touch secondary monitor for Windows/macOS laptops. |
| **Comic / Manga / PDF / E-Book Workstation** | **Mihon / Komikku** (dual-page landscape spread) + **KOReader** | Crisp large-format reading with zero ads and automatic Syncthing library sync. |
| **Handheld / Tabletop Console** | **ES-DE / Daijishō** + **Dolphin / NetherSX2 / Azahar / Winlator** | Large OLED displays + high thermal headroom make tablets dramatically faster than phones for sustained emulation. |

---

<div align="center">

[← 11 Ad-Blocking & Privacy](11-ADBLOCKING-DNS-PRIVACY-AND-NETWORKING.md) · [Home](../README.md) · [Next: 13 Troubleshooting, Unbricking & Safety →](13-TROUBLESHOOTING-UNBRICKING-AND-SAFETY.md)

</div>
