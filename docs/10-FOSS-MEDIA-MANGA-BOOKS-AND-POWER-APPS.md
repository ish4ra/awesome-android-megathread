<div align="center">

[← 09 Emulation & Gaming](09-EMULATION-GAMING-AND-PC-PORTS.md) · [Home](../README.md) · **10 FOSS Daily Apps** · [11 Ad-Blocking & Privacy →](11-ADBLOCKING-DNS-PRIVACY-AND-NETWORKING.md)

</div>

# Chapter 10 — Best Daily-Driver FOSS Media, Manga, Books & Power-User Apps

You can replace virtually every ad-bloated, tracking-heavy stock or Play Store utility on Android with faster, cleaner, zero-telemetry **Free and Open-Source Software (FOSS)** apps. All recommendations below run smoothly on **unrooted stock Android** (and pair seamlessly with **Obtainium** or **Droid-ify**).

> [!TIP]
> **Companion Repositories (`ish4ra`):**
> - **[`ish4ra/android-foss-starter-kit`](https://github.com/ish4ra/android-foss-starter-kit)** — Curated starter pack for setting up a clean FOSS Android phone from scratch.
> - **[`ish4ra/open-source-alternatives`](https://github.com/ish4ra/open-source-alternatives)** — Cross-platform open-source replacements for mainstream proprietary apps & services.

---

## Table of Contents

- [Manga, Comics & Anime Readers](#manga-comics--anime-readers)
- [Video Players, Streaming & Media Servers](#video-players-streaming--media-servers)
- [Torrents, Podcasts & E-Book Readers](#torrents-podcasts--e-book-readers)
- [Terminal & Linux Environment (`Termux`)](#terminal--linux-environment-termux)
- [File Managers, Security, Password Managers & 2FA](#file-managers-security-password-managers--2fa)
- [File Sharing, Sync & Desktop Integration](#file-sharing-sync--desktop-integration)
- [Keyboards, Launchers, Weather & Messaging](#keyboards-launchers-weather--messaging)
- [The Fossify Suite (Complete Core App Replacements)](#the-fossify-suite-complete-core-app-replacements)

---

## Manga, Comics & Anime Readers

| App | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| <img src="../assets/icons/mihon.png" width="18" height="18" valign="middle" /> &nbsp;**Mihon** | Stock Android | The flagship open-source successor to Tachiyomi — clean local CBZ/CBR + modular extension manga reader with AniList/MAL tracking and automated backups. | [mihon.app](https://mihon.app/) · [mihonapp/mihon](https://github.com/mihonapp/mihon) |
| **Komikku** | Stock Android | Feature-rich Mihon fork adding automatic theme colors per cover, dual-page spread cropping, enhanced recommendations, and custom extension repo conveniences. | [komikku-app/komikku](https://github.com/komikku-app/komikku) |
| **Anikku & Animetail** | Stock Android | Active open-source anime + manga forks continuing development after upstream **`aniyomiorg/aniyomi`** was archived (`7.9k+` stars). | [komikku-app/anikku](https://github.com/komikku-app/anikku) · [Animetailapp/Animetail](https://github.com/Animetailapp/Animetail) |
| **Kotatsu** *(archived)* | Stock Android | Beloved native Kotlin manga reader with built-in catalog search (`9k+` stars, archived); migrate to **Mihon** or **Komikku** for ongoing updates. | [KotatsuApp/Kotatsu](https://github.com/KotatsuApp/Kotatsu) |

---

## Video Players, Streaming & Media Servers

| App | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| **CloudStream** | Stock Android / TV | Open-source, zero-ad media streaming hub with modular user-installed repositories, AniList/MAL sync, ExoPlayer subtitle styling, and Android TV support. | [recloudstream/cloudstream](https://github.com/recloudstream/cloudstream) |
| **Stremio** | Stock Android / TV | Polished cross-platform media center organizing movies, shows, and community add-ons with instant cross-device library sync. | [stremio.com](https://www.stremio.com/) · [Stremio/stremio-web](https://github.com/Stremio/stremio-web) |
| <img src="../assets/icons/jellyfin.png" width="18" height="18" valign="middle" /> &nbsp;**Jellyfin Android** | Stock Android | Official 100% open-source client for your self-hosted **Jellyfin** media server with hardware decoding, downloads, and zero subscription paywalls. | [jellyfin.org](https://jellyfin.org/) · [jellyfin/jellyfin-android](https://github.com/jellyfin/jellyfin-android) |
| **Findroid** | Stock Android | Ultra-snappy native Kotlin third-party Jellyfin client featuring offline downloads, `mpv` playback engine, and gorgeous Material 3 UX. | [jarnedemeulemeester/findroid](https://github.com/jarnedemeulemeester/findroid) |
| **mpv-android** | Stock Android | Mobile port of desktop `mpv` — unmatched subtitle rendering (`ASS/SSA` anime typography), hardware decoding, and scriptable `mpv.conf` video playback. | [mpv-android/mpv-android](https://github.com/mpv-android/mpv-android) |
| **Nova Video Player** | Stock Android / TV | Open-source video player automatically scraping movie/TV posters, playing SMB/SFTP/WebDAV NAS shares directly, and downloading subtitles on the fly. | [nova-video-player/aos-AVP](https://github.com/nova-video-player/aos-AVP) |
| **VLC for Android** | Stock Android / TV | Universal battle-tested open-source media player handling virtually every video/audio codec, DVD ISO, and network stream ever made. | [videolan.org](https://www.videolan.org/vlc/download-android.html) · [videolan/vlc-android](https://github.com/videolan/vlc-android) |

---

## Torrents, Podcasts & E-Book Readers

| App | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| **LibreTorrent** | Stock Android | Clean, ad-free open-source BitTorrent client supporting DHT, PeX, magnet links, sequential streaming downloads, RSS feeds, and proxy/VPN binding. | [proninyaroslav/libretorrent](https://github.com/proninyaroslav/libretorrent) |
| **AntennaPod** | Stock Android | The gold-standard open-source podcast manager with variable playback speed, silence trimming, chapter markers, OPML export, and zero tracking. | [antennapod.org](https://antennapod.org/) · [AntennaPod/AntennaPod](https://github.com/AntennaPod/AntennaPod) |
| **KOReader** | Stock Android / E-Ink | Power-user open-source reader for EPUB, PDF (with smart column reflow & margin auto-crop), DjVu, and CBZ — unmatched on Boox/Bigme E-Ink tablets too. | [koreader.rocks](https://koreader.rocks/) · [koreader/koreader](https://github.com/koreader/koreader) |
| **Librera Reader** | Stock Android | Feature-packed FOSS e-book & PDF reader with hands-free musician auto-scroll mode, TTS read-aloud, and OPDS library support. | [foobnix/LibreraReader](https://github.com/foobnix/LibreraReader) |

---

## Terminal & Linux Environment (`Termux`)

| Tool | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| <img src="../assets/icons/termux.png" width="18" height="18" valign="middle" /> &nbsp;**Termux** | Stock Android *(install from GitHub/F-Droid, NOT deprecated Play Store)* | Full native Linux terminal & `apt`/`pkg` package manager on Android — run Python, Node.js, Git, FFmpeg, OpenSSH, Neovim, and `yt-dlp` without root. | [termux/termux-app](https://github.com/termux/termux-app) |
| **proot-distro** | Termux Package | Installs full isolated Debian, Ubuntu, Arch Linux, Alpine, or Fedora userspaces inside Termux with one command (`proot-distro install debian`). | [termux/proot-distro](https://github.com/termux/proot-distro) |
| **Termux:X11** | Termux Companion | Ultra-fast hardware-accelerated X11 display server for running full desktop XFCE/KDE Linux apps (VS Code, GIMP, LibreOffice) natively on your phone or external monitor. | [termux/termux-x11](https://github.com/termux/termux-x11) |

---

## File Managers, Security, Password Managers & 2FA

| App | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| **Material Files** | Stock / Root | Gorgeous, ultra-clean open-source Material Design file manager supporting SFTP, SMB, WebDAV, FTP server mode, archive browsing, and root access. | [zhanghai/MaterialFiles](https://github.com/zhanghai/MaterialFiles) |
| **MiXplorer** | Stock / Shizuku / Root | Legendary XDA power-user file manager (free on XDA, paid Silver on Play) supporting dual panes, tabs, cloud drives, archive inspection, SQLite/APK editing, and root. | [XDA MiXplorer Thread](https://xdaforums.com/t/app-2-2-mixplorer-v6-x-released-fully-featured-file-manager.1523691/) |
| <img src="../assets/icons/bitwarden.png" width="18" height="18" valign="middle" /> &nbsp;**Bitwarden** | Stock Android | Audited open-source cross-platform password & passkey manager with seamless Android autofill and optional self-hosting (`Vaultwarden`). | [bitwarden.com](https://bitwarden.com/) · [bitwarden/android](https://github.com/bitwarden/android) |
| **KeePassDX** | Stock Android | Best-in-class offline open-source `.kdbx` KeePass password vault supporting YubiKey hardware keys, passkeys, biometrics, and Syncthing sync. | [Kunzisoft/KeePassDX](https://github.com/Kunzisoft/KeePassDX) |
| **Ente Auth** | Stock Android / Desktop | Open-source end-to-end encrypted 2FA TOTP authenticator with cross-device cloud sync, offline mode, and zero lock-in exports. | [ente.io/auth](https://ente.io/auth/) · [ente/ente](https://github.com/ente/ente) |
| **Aegis Authenticator** | Stock Android | Audited, offline-first open-source 2FA vault supporting automatic encrypted local backups, custom icon packs, and biometric unlock. | [beemdevelopment/Aegis](https://github.com/beemdevelopment/Aegis) |

---

## File Sharing, Sync & Desktop Integration

| App | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| <img src="../assets/icons/localsend.png" width="18" height="18" valign="middle" /> &nbsp;**LocalSend** | Stock Android / TV / PC / iOS / macOS | **The universal open-source AirDrop replacement.** Instant encrypted LAN file & text transfers between Android, Windows, macOS, Linux, iOS, and Android TV with zero cloud or accounts. | [localsend.org](https://localsend.org/) · [localsend/localsend](https://github.com/localsend/localsend) |
| <img src="../assets/icons/syncthing.png" width="18" height="18" valign="middle" /> &nbsp;**Syncthing-Fork** | Stock Android | Actively maintained Android wrapper for peer-to-peer continuous folder sync (photos, Obsidian notes, KeePass vaults, retro emulator saves) directly across your own devices. | [researchxxl/syncthing-android](https://github.com/researchxxl/syncthing-android) |
| **KDE Connect** | Stock Android / Linux / Windows / macOS | Deep phone-to-PC integration: shared clipboard, notification mirroring, SMS reply from PC, wireless touchpad/media remote, and file transfer. | [kdeconnect.kde.org](https://kdeconnect.kde.org/) · [KDE/kdeconnect-android](https://github.com/KDE/kdeconnect-android) |

---

## Keyboards, Launchers, Weather & Messaging

| App | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| **FUTO Keyboard** | Stock Android | Privacy-first offline open-source keyboard with built-in offline neural voice typing (Whisper), glide typing, and zero internet permission. | [keyboard.futo.org](https://keyboard.futo.org/) · [futo-org/android-keyboard](https://github.com/futo-org/android-keyboard) |
| **HeliBoard** | Stock Android | Highly customizable open-source AOSP keyboard fork (`6.9k+` stars) with clipboard history, custom layouts, Material You themes, and optional offline glide library. | [HeliBorg/HeliBoard](https://github.com/HeliBorg/HeliBoard) |
| **Lawnchair** | Stock / QuickSwitch (Root) | Clean, open-source Pixel-style home screen launcher with icon packs, custom grids, and Material You polish. | [lawnchair.app](https://lawnchair.app/) · [LawnchairLauncher/lawnchair](https://github.com/LawnchairLauncher/lawnchair) |
| **Kvaesitso** | Stock Android | Search-first open-source launcher integrating instant local file search, contacts, Wikipedia, calendar, and sleek vertical widgets. | [MM2-0/Kvaesitso](https://github.com/MM2-0/Kvaesitso) |
| **Niagara Launcher** | Stock Android *(freemium)* | Ultra-ergonomic one-handed minimalist alphabetical launcher designed for large modern displays and clean focus. | [niagaralauncher.app](https://niagaralauncher.app/) · [Issue Tracker](https://github.com/NiagaraLauncher/Niagara-Issues) |
| **Breezy Weather** | Stock Android | Beautiful Material You open-source weather app supporting Open-Meteo, AccuWeather, MET Norway, air quality, pollen, and animated widgets. | [breezy-weather/breezy-weather](https://github.com/breezy-weather/breezy-weather) |
| **Thunderbird for Android & FairEmail** | Stock Android | Top-tier open-source IMAP/POP3/JMAP email clients (`Thunderbird` succeeded `K-9 Mail`; `FairEmail` offers maximum privacy stripping). | [thunderbird/thunderbird-android](https://github.com/thunderbird/thunderbird-android) · [M66B/FairEmail](https://github.com/M66B/FairEmail) |
| **Signal / Molly / Element X** | Stock Android | End-to-end encrypted open-source messaging (`Molly` is a hardened Signal fork with database encryption & Tor support; `Element X` is ultra-fast Matrix). | [signalapp/Signal-Android](https://github.com/signalapp/Signal-Android) · [mollyim/mollyim-android](https://github.com/mollyim/mollyim-android) · [element-hq/element-x-android](https://github.com/element-hq/element-x-android) |
| **CoMaps / Organic Maps** | Stock Android | Fast, zero-tracking offline OpenStreetMap turn-by-turn navigation (`CoMaps` is the community-governed fork of `Organic Maps`). | [CoMaps/comaps](https://github.com/CoMaps/comaps) · [organicmaps/organicmaps](https://github.com/organicmaps/organicmaps) |
| **Markor & Joplin** | Stock Android | Offline-first open-source Markdown note-taking (`Markor` edits plain local `.md`/`.txt` files; `Joplin` offers E2EE multi-device notebook sync). | [gsantner/markor](https://github.com/gsantner/markor) · [laurent22/joplin](https://github.com/laurent22/joplin) |

---

## The Fossify Suite (Complete Core App Replacements)

Created as a clean, ad-free, open-source community fork after Simple Mobile Tools was acquired by an adtech firm, the **[Fossify Suite](https://github.com/FossifyOrg/General-Discussion)** replaces every basic OEM system app with Material You design and zero internet permissions:

| Fossify App | Replaces | Verified Upstream Link |
|---|---|---|
| **Fossify Gallery** | Google Photos / OEM Gallery (with photo editor & hidden folders) | [FossifyOrg/Gallery](https://github.com/FossifyOrg/Gallery) |
| **Fossify File Manager** | OEM Files app | [FossifyOrg/File-Manager](https://github.com/FossifyOrg/File-Manager) |
| **Fossify Contacts & Phone** | Google Contacts & Dialer | [FossifyOrg/Contacts](https://github.com/FossifyOrg/Contacts) · [FossifyOrg/Phone](https://github.com/FossifyOrg/Phone) |
| **Fossify Messages (or QUIK)** | Google Messages (clean offline SMS/MMS) | [FossifyOrg/Messages](https://github.com/FossifyOrg/Messages) · [quik-sms/quik](https://github.com/quik-sms/quik) |
| **Fossify Calendar & Notes** | Google Calendar & Keep | [FossifyOrg/Calendar](https://github.com/FossifyOrg/Calendar) · [FossifyOrg/Notes](https://github.com/FossifyOrg/Notes) |
| **Fossify Music Player, Clock, Calculator & Camera** | OEM Media & Utilities | [Music-Player](https://github.com/FossifyOrg/Music-Player) · [Clock](https://github.com/FossifyOrg/Clock) · [Calculator](https://github.com/FossifyOrg/Calculator) · [Camera](https://github.com/FossifyOrg/Camera) |

---

<div align="center">

[← 09 Emulation & Gaming](09-EMULATION-GAMING-AND-PC-PORTS.md) · [Home](../README.md) · [Next: 11 Ad-Blocking, DNS, Privacy & Networking →](11-ADBLOCKING-DNS-PRIVACY-AND-NETWORKING.md)

</div>
