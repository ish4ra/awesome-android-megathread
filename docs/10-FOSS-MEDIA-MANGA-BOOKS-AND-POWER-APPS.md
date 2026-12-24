<div align="center">

[← 09 Emulation & Gaming](09-EMULATION-GAMING-AND-PC-PORTS.md) · [Home](../README.md) · **10 FOSS, Media & Hidden Gems** · [11 Browsers, DNS & Privacy →](11-ADBLOCKING-DNS-PRIVACY-AND-NETWORKING.md)

</div>

# Chapter 10 — Daily-Driver FOSS, Streaming Clients, Security Vaults & Reddit's Hidden Gems

You can replace virtually every ad-bloated, tracking-heavy stock or Play Store utility on Android with faster, cleaner, zero-telemetry **Free and Open-Source Software (FOSS)** and Reddit-vetted power-user gems. Every app below works smoothly on **unrooted stock Android** (and pairs cleanly with **Obtainium** or **Droid-ify**).

> [!TIP]
> **Companion Repositories (`ish4ra`):**
> - **[`ish4ra/Orvix`](https://github.com/ish4ra/Orvix)** — Cross-platform open-source cinematic media hub for Android, Android TV, Windows, macOS & iOS.
> - **[`ish4ra/android-foss-starter-kit`](https://github.com/ish4ra/android-foss-starter-kit)** — Curated starter pack for setting up a clean FOSS Android phone from scratch.
> - **[`ish4ra/open-source-alternatives`](https://github.com/ish4ra/open-source-alternatives)** — Cross-platform open-source replacements for mainstream proprietary apps & services.

---

## Table of Contents

- [Cinematic Streaming Clients, Media Hubs & Self-Hosted Players (`Orvix`, `Nuvio`, `Stremio`, `CloudStream`)](#cinematic-streaming-clients-media-hubs--self-hosted-players-orvix-nuvio-stremio-cloudstream)
- [Manga, Anime, Comics & Light Novel Readers](#manga-anime-comics--light-novel-readers)
- [E-Books, Audiobooks, Podcasts, Debrid & Torrents](#e-books-audiobooks-podcasts-debrid--torrents)
- [Password Managers & 2FA Authenticators (Complete 2026 Matrix)](#password-managers--2fa-authenticators-complete-2026-matrix)
- [Terminal (`Termux`), File Managers, Sync & Self-Hosted Cloud](#terminal-termux-file-managers-sync--self-hosted-cloud)
- [Reddit's Best Underrated & Hidden-Gem Android Apps](#reddits-best-underrated--hidden-gem-android-apps)
- [Keyboards, Launchers, RSS Readers, Notes, Maps & Messaging](#keyboards-launchers-rss-readers-notes-maps--messaging)
- [The Fossify Suite (Complete Core App Replacements)](#the-fossify-suite-complete-core-app-replacements)

---

## Cinematic Streaming Clients, Media Hubs & Self-Hosted Players (`Orvix`, `Nuvio`, `Stremio`, `CloudStream`)

| App | Scope | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|
| <img src="../assets/icons/orvix.png" width="18" height="18" valign="middle" /> &nbsp;**Orvix** | Stock Android / Android TV / Desktop / iOS (AGPL-3.0) | Cross-platform Flutter cinematic media hub (`ish4ra/Orvix`) combining movie & TV discovery, user-configured multi-provider sources, cloud/debrid integration, built-in Free P2P streaming, native `libmpv` playback, smart subtitle matching, and experimental AI Sinhala translation. | [ish4ra/Orvix](https://github.com/ish4ra/Orvix) |
| <img src="../assets/icons/nuvio.png" width="18" height="18" valign="middle" /> &nbsp;**Nuvio (Mobile & TV)** | Stock Android / Android TV / iOS (FOSS) | **2026 FMHY & Reddit Star (`9k+` combined ★).** Clean open-source "bring your own sources" media app supporting Stremio plugins & community scrapers with artwork, ratings, subtitles, and cross-screen progress sync. | [NuvioMedia/NuvioMobile](https://github.com/NuvioMedia/NuvioMobile) · [NuvioTV](https://github.com/NuvioMedia/NuvioTV) |
| <img src="../assets/icons/stremio.png" width="18" height="18" valign="middle" /> &nbsp;**Stremio** | Stock Android / Android TV / Desktop | Polished cross-platform media center organizing movies, shows, and modular community/debrid add-ons with instant cloud watch-progress sync. | [stremio.com](https://www.stremio.com/) · [Stremio/stremio-web](https://github.com/Stremio/stremio-web) |
| <img src="../assets/icons/cloudstream.png" width="18" height="18" valign="middle" /> &nbsp;**CloudStream** | Stock Android / Android TV (FOSS) | Zero-ad open-source media streaming client supporting user-installed extension repositories, ExoPlayer subtitle styling, downloads, and AniList/MAL sync. | [recloudstream/cloudstream](https://github.com/recloudstream/cloudstream) |
| <img src="../assets/icons/jellyfin.png" width="18" height="18" valign="middle" /> &nbsp;**Jellyfin Android** | Stock Android (FOSS) | Official 100% free open-source client for your self-hosted Jellyfin media server with hardware decoding and zero subscription paywalls. | [jellyfin.org](https://jellyfin.org/) · [jellyfin/jellyfin-android](https://github.com/jellyfin/jellyfin-android) |
| **Streamyfin** | Stock Android / iOS (FOSS) | Modern Flutter Jellyfin client (`5.4k+`★) praised on Reddit for offline transcode downloads, Trickplay thumbnails, Jellyseerr requests, and buttery performance. | [streamyfin/streamyfin](https://github.com/streamyfin/streamyfin) |
| **Findroid** | Stock Android (FOSS) | Snappy native Kotlin third-party Jellyfin client featuring offline downloads, `mpv` playback engine, and crisp Material 3 UX. | [jarnedemeulemeester/findroid](https://github.com/jarnedemeulemeester/findroid) |
| **Seanime** | Self-Hosted Server + Web/Mobile | Open-source anime & manga media server (`4.4k+`★) bridging local libraries, torrent streaming, and AniList/MAL tracking cleanly. | [5rahim/seanime](https://github.com/5rahim/seanime) |
| **mpv-android** | Stock Android (FOSS) | Mobile port of desktop `mpv` — unmatched `ASS/SSA` anime subtitle typography, hardware decoding, and scriptable `mpv.conf` tuning. | [mpv-android/mpv-android](https://github.com/mpv-android/mpv-android) |
| **Nova Video Player** | Stock Android / TV (FOSS) | Open-source video player automatically scraping movie/TV posters, playing SMB/SFTP/WebDAV NAS shares directly, and downloading subtitles on the fly. | [nova-video-player/aos-AVP](https://github.com/nova-video-player/aos-AVP) |
| **VLC for Android** | Stock Android / TV (FOSS) | Universal battle-tested open-source media player handling virtually every video/audio codec, DVD ISO, and network stream ever made. | [videolan.org](https://www.videolan.org/vlc/download-android.html) · [videolan/vlc-android](https://github.com/videolan/vlc-android) |

---

## Manga, Anime, Comics & Light Novel Readers

| App | Category | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|
| <img src="../assets/icons/mihon.png" width="18" height="18" valign="middle" /> &nbsp;**Mihon** | Manga / Comics | The flagship open-source successor to Tachiyomi — clean local CBZ/CBR + modular extension manga reader with AniList/MAL tracking and automated backups. | [mihon.app](https://mihon.app/) · [mihonapp/mihon](https://github.com/mihonapp/mihon) |
| **Komikku** | Manga / Comics | Feature-rich Mihon fork adding dynamic cover themes, smart dual-page spread cropping, enhanced recommendations, and custom repo tools. | [komikku-app/komikku](https://github.com/komikku-app/komikku) |
| **TachiyomiSY & TachiyomiJ2K** | Manga / Comics | Power-user Tachiyomi/Mihon forks (`SY` for metadata/tags/library merging; `J2K` for signature clean UI & double-page reader). | [jobobby04/TachiyomiSY](https://github.com/jobobby04/TachiyomiSY) · [tachiyomiJ2K](https://github.com/Jays2Kings/tachiyomiJ2K) |
| **Neko** | Manga (MangaDex) | Dedicated open-source MangaDex-focused Tachiyomi derivative with tailored tags, seasonal lists, and clean sync. | [nekomangaorg/Neko](https://github.com/nekomangaorg/Neko) |
| **Anikku & Animetail** | Anime + Manga | Active open-source forks continuing development after upstream **`aniyomiorg/aniyomi`** archived (`7.9k+`★). | [komikku-app/anikku](https://github.com/komikku-app/anikku) · [Animetailapp/Animetail](https://github.com/Animetailapp/Animetail) |
| **AnymeX** | Anime + Manga + Novels | Rising 2026 open-source cross-platform AniList/MAL/Simkl tracker & extension client inspired by the Dantotsu/Saikou lineage. | [RyanYuuki/AnymeX](https://github.com/RyanYuuki/AnymeX) |
| **Shiru** | Anime (Torrent Streaming) | Open-source cross-platform anime torrent streamer (community continuation of Miru) with instant AniList sync and zero buffering. | [RockinChaos/Shiru](https://github.com/RockinChaos/Shiru) |
| **LNReader & QuickNovel** | Light Novels | Top open-source Android light-novel & web-novel readers supporting user-installed extension plugins, TTS read-aloud, and EPUB export. | [LNReader/lnreader](https://github.com/LNReader/lnreader) · [LagradOst/QuickNovel](https://github.com/LagradOst/QuickNovel) |
| **Kotatsu** *(archived)* | Manga | Beloved native Kotlin manga reader (`9k+`★, archived); migrate to **Mihon** or **Komikku** for active updates. | [KotatsuApp/Kotatsu](https://github.com/KotatsuApp/Kotatsu) |

---

## E-Books, Audiobooks, Podcasts, Debrid & Torrents

| App | Category | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|
| **KOReader** | E-Books & PDFs | Power-user open-source reader for EPUB, PDF (with smart column reflow & margin auto-crop), DjVu, and CBZ — unmatched on E-Ink tablets too. | [koreader.rocks](https://koreader.rocks/) · [koreader/koreader](https://github.com/koreader/koreader) |
| **Readest** | E-Books & Sync (`27k+`★) | Modern cross-platform open-source e-book reader featuring cloud progress/annotation sync, split-screen parallel reading, and gorgeous typography. | [readest/readest](https://github.com/readest/readest) |
| **Koodo Reader & Librera Reader** | E-Books & PDFs | Cross-platform open-source library reader (`Koodo`, `29k+`★) and hands-free auto-scroll / OPDS Android reader (`Librera`). | [koodo-reader/koodo-reader](https://github.com/koodo-reader/koodo-reader) · [LibreraReader](https://github.com/foobnix/LibreraReader) |
| **Audiobookshelf** | Self-Hosted Audiobooks | Official open-source Android app for your self-hosted Audiobookshelf server with chapter bookmarks, offline sync, and Android Auto. | [advplyr/audiobookshelf-app](https://github.com/advplyr/audiobookshelf-app) |
| **AntennaPod** | Podcasts | The gold-standard open-source podcast manager with silence trimming, variable speed, chapter markers, OPML export, and zero tracking. | [antennapod.org](https://antennapod.org/) · [AntennaPod/AntennaPod](https://github.com/AntennaPod/AntennaPod) |
| **Unchained** | Debrid Manager (FOSS) | Open-source Android client for managing Real-Debrid downloads, instant magnet caching, media streaming, and Kodi/VLC playback cleanly. | [LivingWithHippos/unchained-android](https://github.com/LivingWithHippos/unchained-android) |
| **LibreTorrent** | BitTorrent Client (FOSS) | Clean, ad-free open-source BitTorrent client supporting DHT, PeX, magnet links, sequential streaming, RSS feeds, and VPN/proxy binding. | [proninyaroslav/libretorrent](https://github.com/proninyaroslav/libretorrent) |
| **qBitController** | Remote qBittorrent (FOSS) | Sleek Material 3 open-source remote controller for managing your home server / NAS qBittorrent instance over Tailscale or LAN. | [Bartuzen/qBitController](https://github.com/Bartuzen/qBitController) |

---

## Password Managers & 2FA Authenticators (Complete 2026 Matrix)

### Password Managers

| Password Manager | Model / Sync | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|
| <img src="../assets/icons/protonpass.png" width="18" height="18" valign="middle" /> &nbsp;**Proton Pass** | Open-Source / E2EE Cloud | Swiss-privacy audited password & passkey manager with built-in **Hide-My-Email aliases** (SimpleLogin), crisp Android autofill, and generous free tier. | [proton.me/pass](https://proton.me/pass) · [protonpass/android-pass](https://github.com/protonpass/android-pass) |
| <img src="../assets/icons/bitwarden.png" width="18" height="18" valign="middle" /> &nbsp;**Bitwarden** | Open-Source / Cloud or Self-Hosted | Reddit's #1 universal open-source password & passkey manager — audited, unlimited free devices, and compatible with self-hosted **Vaultwarden**. | [bitwarden.com](https://bitwarden.com/) · [bitwarden/android](https://github.com/bitwarden/android) |
| **Vaultwarden** | Open-Source Self-Hosted Server (`73k+`★) | Lightweight Rust re-implementation of the Bitwarden server API — runs on a Raspberry Pi or home NAS with all premium Bitwarden features unlocked. | [dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden) |
| **KeePassDX** | Open-Source / 100% Offline `.kdbx` | Best-in-class offline KeePass vault for Android supporting YubiKey hardware keys, passkeys, Material You UI, and Syncthing/Nextcloud sync. | [Kunzisoft/KeePassDX](https://github.com/Kunzisoft/KeePassDX) |
| **KeePass2Android** | Open-Source / Offline + Cloud Plugins | Long-standing power-user KeePass client featuring native WebDAV, SFTP, Google Drive, and Nextcloud `.kdbx` direct sync. | [PhilippC/keepass2android](https://github.com/PhilippC/keepass2android) |
| **1Password** | Closed-Source *(proprietary benchmark)* | Commercial gold standard for families/teams if you prefer polished commercial UX over FOSS (mentioning honestly for completeness). | [1password.com](https://1password.com/) |

### 2FA Authenticators (Keep Separate from Your Password Manager!)

| 2FA Authenticator | Sync & Backup | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|
| <img src="../assets/icons/ente.png" width="18" height="18" valign="middle" /> &nbsp;**Ente Auth** | Open-Source / E2EE Cross-Device Cloud + Offline | **2026 Cross-Platform Gold Standard.** Audited end-to-end encrypted 2FA app syncing seamlessly across Android, iOS, Windows, macOS, Linux, and Web — works offline too. | [ente.io/auth](https://ente.io/auth/) · [ente/ente](https://github.com/ente/ente) |
| **Proton Authenticator** | Open-Source / Offline or E2EE Proton Sync | Standalone open-source 2FA app launched by Proton (July 2025) — free, zero telemetry, automatic backups, easy imports/exports, **no Proton account required**. | [proton.me/authenticator](https://proton.me/authenticator) · [protonpass/android-authenticator](https://github.com/protonpass/android-authenticator) |
| <img src="../assets/icons/aegis.png" width="18" height="18" valign="middle" /> &nbsp;**Aegis Authenticator** | Open-Source / 100% Offline Local Vault | Audited Android-native gold standard for local-only 2FA with automatic encrypted vault backups, custom icon packs, and biometric unlock. | [beemdevelopment/Aegis](https://github.com/beemdevelopment/Aegis) |
| <img src="../assets/icons/stratum.png" width="18" height="18" valign="middle" /> &nbsp;**Stratum** *(formerly Authenticator Pro)* | Open-Source / Offline + Wear OS | Polished Material 3 open-source 2FA app (`4.6k+`★) with custom icons, categories, encrypted backups, and native Wear OS watch companion. | [stratumauth/app](https://github.com/stratumauth/app) |
| **2FAS Auth** | Open-Source / Google Drive Sync + Browser Ext | Clean, widely audited open-source 2FA app featuring one-click desktop browser autofill extension and cross-platform Android/iOS backup compatibility. | [2fas.com](https://2fas.com/) · [twofas/2fas-android](https://github.com/twofas/2fas-android) |

### Email Aliasing & Privacy Cloud Companions

| Tool | Role | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|
| **SimpleLogin & Addy.io** | Email Aliasing (FOSS) | Generate unique disposable/forwarding email aliases for every website so spam and data breaches can be killed with one toggle. | [simple-login/app](https://github.com/simple-login/app) · [anonaddy/addy-android](https://github.com/anonaddy/addy-android) |
| **Proton Mail & Proton Drive** | E2EE Email & Cloud (FOSS) | Zero-access encrypted email and cloud photo/file storage under Swiss privacy laws. | [ProtonMail/android-mail](https://github.com/ProtonMail/android-mail) · [ProtonDriveApps/android-drive](https://github.com/ProtonDriveApps/android-drive) |

---

## Terminal (`Termux`), File Managers, Sync & Self-Hosted Cloud

| App | Scope | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|
| <img src="../assets/icons/termux.png" width="18" height="18" valign="middle" /> &nbsp;**Termux + proot-distro + Termux:X11** | Stock Android *(GitHub / F-Droid only!)* | Full native Linux terminal (`pkg`/`apt`), Python/Node/Git/SSH, isolated Debian/Ubuntu distros, and hardware-accelerated X11 desktops without root. | [termux/termux-app](https://github.com/termux/termux-app) · [proot-distro](https://github.com/termux/proot-distro) · [termux-x11](https://github.com/termux/termux-x11) |
| **Material Files** | Stock / Root (FOSS) | Gorgeous open-source Material file manager supporting SFTP, SMB, WebDAV, FTP server mode, archive browsing, and root access. | [zhanghai/MaterialFiles](https://github.com/zhanghai/MaterialFiles) |
| **MiXplorer** | Stock / Shizuku / Root | Legendary XDA dual-pane power file manager supporting cloud drives, SQLite/APK editing, archive inspection, and root. | [XDA MiXplorer](https://xdaforums.com/t/app-2-2-mixplorer-v6-x-released-fully-featured-file-manager.1523691/) |
| <img src="../assets/icons/localsend.png" width="18" height="18" valign="middle" /> &nbsp;**LocalSend & PairDrop** | Stock Android / TV / PC / iOS (FOSS) | Universal open-source AirDrop replacements (`LocalSend` native app; `PairDrop` instant zero-install browser LAN transfer). | [localsend/localsend](https://github.com/localsend/localsend) · [schlagmichdoch/PairDrop](https://github.com/schlagmichdoch/PairDrop) |
| <img src="../assets/icons/syncthing.png" width="18" height="18" valign="middle" /> &nbsp;**Syncthing-Fork** | Stock Android (FOSS) | Continuous peer-to-peer folder sync across your own devices (photos, Obsidian vaults, KeePass `.kdbx`, retro emulator saves). | [researchxxl/syncthing-android](https://github.com/researchxxl/syncthing-android) |
| **Round Sync** | Stock Android (FOSS) | Full open-source `rclone` Android GUI syncing 40+ cloud & SFTP/SMB/WebDAV backends cleanly on schedule. | [newhinton/Round-Sync](https://github.com/newhinton/Round-Sync) |
| **KDE Connect** | Stock Android / Desktop (FOSS) | Deep phone-to-PC integration: shared clipboard, notification mirroring, SMS reply from PC, wireless touchpad, and file transfer. | [KDE/kdeconnect-android](https://github.com/KDE/kdeconnect-android) |
| <img src="../assets/icons/immich.png" width="18" height="18" valign="middle" /> &nbsp;**Immich** | Self-Hosted Photos (`123k+`★) | The undisputed open-source self-hosted Google Photos replacement with local AI face/object search, timeline scrubbing, and automatic background backup. | [immich.app](https://immich.app/) · [immich-app/immich](https://github.com/immich-app/immich) |
| **Nextcloud & Home Assistant** | Self-Hosted Cloud & Smart Home (FOSS) | Official Android clients for self-hosted personal cloud (`Nextcloud`) and local-first smart home automation (`Home Assistant`). | [nextcloud/android](https://github.com/nextcloud/android) · [home-assistant/android](https://github.com/home-assistant/android) |

---

## Reddit's Best Underrated & Hidden-Gem Android Apps

These are the genuinely indispensable power-user gems repeatedly upvoted across `r/androidapps`, `r/fossdroid`, and `r/degoogle` that most mainstream "top 10" lists completely miss:

| Hidden Gem | Scope / License | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|
| <img src="../assets/icons/imagetoolbox.png" width="18" height="18" valign="middle" /> &nbsp;**Image Toolbox** | Stock Android (FOSS, `16k+`★) | **Ultimate All-in-One Image Swiss-Army Knife:** batch resize/compress, format conversion (`AVIF`/`WEBP`/`JXL`/`PDF`), EXIF scrubber, OCR text extraction, background removal, and 100+ filters offline. | [T8RIN/ImageToolbox](https://github.com/T8RIN/ImageToolbox) |
| **URLCheck** | Stock Android (FOSS) | Intercepts every link you tap to automatically strip UTM/tracking parameters, unshorten redirects, scan suspicious URLs on VirusTotal, and pick which browser opens it. | [TrianguloY/URLCheck](https://github.com/TrianguloY/URLCheck) |
| **LinkSheet** | Stock Android (FOSS) | Replaces Android 12–17's broken link-opening picker with an intelligent, customizable bottom sheet supporting URL sanitization, app-link routing, and incognito opens. | [LinkSheet/LinkSheet](https://github.com/LinkSheet/LinkSheet) |
| **OSS Document Scanner** | Stock Android (FOSS) | Crisp, offline, zero-ad open-source PDF document scanner with automatic edge detection, perspective crop, and local OCR — kills CamScanner bloat forever. | [ossappscollective/OSS-DocumentScanner](https://github.com/ossappscollective/OSS-DocumentScanner) |
| **Permission Pilot** | Stock Android (FOSS) | Audits every installed app's exact permissions, hidden special access, and changes over time in a clean dashboard (by `d4rken`, creator of SD Maid SE). | [d4rken-org/permission-pilot](https://github.com/d4rken-org/permission-pilot) |
| **Inure App Manager** | Stock / Shizuku / Root (FOSS) | Stunning power-user package explorer featuring tracker analytics, battery/usage graphs, APK split extraction, batch operations, and deep manifest inspection. | [Hamza417/Inure](https://github.com/Hamza417/Inure) |
| **Amarok Hider** | Stock / Shizuku / Dhizuku / Root (FOSS) | One-tap privacy panic switch that instantly hides and obfuscates sensitive apps and private file folders cleanly. | [Deltazefiro/Amarok-Hider](https://github.com/Deltazefiro/Amarok-Hider) |
| **Key Mapper** | Stock Android (FOSS) | Remaps physical hardware keys (volume buttons, fingerprint gestures, Bluetooth remotes, gamepads) to custom shortcuts, flashlight, media controls, or intents. | [keymapperorg/KeyMapper](https://github.com/keymapperorg/KeyMapper) |
| **Pixel IMS (`pixel-volte-patch` / `carrier-ims-for-pixel`)** | Shizuku (Zero Root!) | Unlocks carrier-restricted VoLTE, VoWiFi, and 5G on Google Pixel phones in unsupported countries without root (`3.1k+`★). | [kyujin-cho/pixel-volte-patch](https://github.com/kyujin-cho/pixel-volte-patch) · [ryfineZ/carrier-ims-for-pixel](https://github.com/ryfineZ/carrier-ims-for-pixel) |
| **Tasker & MacroDroid** | Stock / Shizuku / Root *(paid/freemium)* | Android's legendary automation powerhouses (`Tasker` for limitless pro scripting; `MacroDroid` for beginner-friendly trigger/action/constraint macros). | [tasker.joaoapps.com](https://tasker.joaoapps.com/) · [macrodroid.com](https://www.macrodroid.com/) |
| **BuzzKill** | Stock Android *(paid, offline, zero internet)* | Smart notification manager adding cooldowns (stop spammy group chats from buzzing 20 times in a row), auto-dismiss rules, custom vibrations, and notification history. | [Google Play / BuzzKill](https://play.google.com/store/apps/details?id=com.samruston.buzzkill) |
| **Quick Cursor** | Stock Android *(freemium)* | One-handed screen cursor triggered from the edge of large phones so your thumb can effortlessly reach the top corner without shifting grip. | [Google Play / Quick Cursor](https://play.google.com/store/apps/details?id=com.quickcursor) |
| **Samsung Good Lock & Fine Lock** | Samsung One UI | Official Samsung modular customization suite (`One Hand Operation+`, `Sound Assistant`, `Keys Cafe`, `Theme Park`, `RegiStar`); use `Fine Lock` in unsupported regions. | [finelock.app](https://finelock.app/) |
| **Kiwix** | Stock Android (FOSS) | Carry the **entire English Wikipedia**, StackOverflow, Project Gutenberg, or medical wikis completely offline in compressed `.zim` archives. | [kiwix/kiwix-android](https://github.com/kiwix/kiwix-android) |
| **AnkiDroid** | Stock Android (FOSS, `12.5k+`★) | The gold-standard spaced-repetition flashcard app syncing seamlessly with desktop Anki for languages, coding, and exams. | [ankidroid/Anki-Android](https://github.com/ankidroid/Anki-Android) |
| **RadioDroid** | Stock Android (FOSS) | Zero-ad open-source directory streaming 30,000+ worldwide internet radio stations with sleep timer and Android Auto. | [segler-alex/RadioDroid](https://github.com/segler-alex/RadioDroid) |
| **Muzei & WallYou** | Stock Android (FOSS) | Live rotating wallpaper engines (`Muzei` for fine-art/custom plugin wallpapers; `WallYou` for curated Material You wallpaper feeds). | [muzei/muzei](https://github.com/muzei/muzei) · [you-apps/WallYou](https://github.com/you-apps/WallYou) |

---

## Keyboards, Launchers, RSS Readers, Notes, Maps & Messaging

| App | Category | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|
| **FUTO Keyboard** | Keyboard (Source-Available) | Zero-internet-permission keyboard with built-in offline neural voice typing (Whisper) and glide typing. | [keyboard.futo.org](https://keyboard.futo.org/) · [futo-org/android-keyboard](https://github.com/futo-org/android-keyboard) |
| **HeliBoard** | Keyboard (FOSS, `6.9k+`★) | Highly customizable AOSP keyboard fork featuring clipboard history, custom layouts, Material You themes, and optional offline glide library. | [HeliBorg/HeliBoard](https://github.com/HeliBorg/HeliBoard) |
| **FlorisBoard / Unexpected Keyboard / Thumb-Key** | Specialist Keyboards (FOSS) | Power-user keyboards (`FlorisBoard` modern themes, `Unexpected Keyboard` programmer swipe symbols/Ctrl/Alt/Esc for Termux!, `Thumb-Key` 3×3 swipe grid). | [florisboard](https://github.com/florisboard/florisboard) · [Unexpected-Keyboard](https://github.com/Julow/Unexpected-Keyboard) · [thumb-key](https://github.com/dessalines/thumb-key) |
| **Lawnchair / Kvaesitso / KISS / Olauncher / Niagara** | Launchers | Pixel-style FOSS (`Lawnchair`), search-first (`Kvaesitso`), ultra-lightweight (`KISS`), minimalist text (`Olauncher`), and one-handed ergonomic (`Niagara`). | [Lawnchair](https://github.com/LawnchairLauncher/lawnchair) · [Kvaesitso](https://github.com/MM2-0/Kvaesitso) · [KISS](https://github.com/Neamar/KISS) · [Olauncher](https://github.com/tanujnotes/Olauncher) · [Niagara](https://niagaralauncher.app/) |
| **ReadYou / Capy Reader / Feeder / FeedFlow** | RSS Readers (FOSS) | Gorgeous modern Material 3 RSS/Atom readers (`ReadYou`, `Capy Reader` with FreshRSS/Feedbin sync, offline `Feeder`, cross-platform `FeedFlow`). | [ReadYou](https://github.com/ReadYouApp/ReadYou) · [capyreader](https://github.com/jocmp/capyreader) · [Feeder](https://github.com/spacecowboy/Feeder) · [feed-flow](https://github.com/prof18/feed-flow) |
| **Notesnook / Anytype / Standard Notes / Joplin / Markor** | Notes & PKM (FOSS) | Zero-knowledge E2EE notebooks (`Notesnook`, `Standard Notes`, `Joplin`), local-first Notion alternative (`Anytype`), and plain `.md` editor (`Markor`). | [notesnook](https://github.com/streetwriters/notesnook) · [anytype](https://github.com/anyproto/anytype-kotlin) · [standardnotes](https://github.com/standardnotes/app) · [joplin](https://github.com/laurent22/joplin) · [markor](https://github.com/gsantner/markor) |
| **Breezy Weather** | Weather (FOSS) | Material You weather powerhouse supporting Open-Meteo, MET Norway, air quality, pollen, and animated widgets. | [breezy-weather/breezy-weather](https://github.com/breezy-weather/breezy-weather) |
| **Thunderbird for Android & FairEmail** | Email (FOSS) | Top open-source IMAP/POP3/JMAP email clients (`Thunderbird` succeeded `K-9 Mail`; `FairEmail` strips every tracking pixel). | [thunderbird-android](https://github.com/thunderbird/thunderbird-android) · [M66B/FairEmail](https://github.com/M66B/FairEmail) |
| **Signal / Molly / Element X** | Encrypted Messaging (FOSS) | Audited E2EE messaging (`Molly` is a hardened Signal fork with passphrase database encryption & Tor; `Element X` is ultra-fast Rust Matrix). | [Signal-Android](https://github.com/signalapp/Signal-Android) · [mollyim](https://github.com/mollyim/mollyim-android) · [element-x](https://github.com/element-hq/element-x-android) |
| **CoMaps / Organic Maps / OsmAnd** | Offline Maps (FOSS) | Zero-tracking offline OpenStreetMap turn-by-turn navigation (`CoMaps` community fork of `Organic Maps`; `OsmAnd` for hardcore hiking/GPX). | [CoMaps/comaps](https://github.com/CoMaps/comaps) · [organicmaps](https://github.com/organicmaps/organicmaps) · [OsmAnd](https://github.com/osmandapp/OsmAnd) |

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

[← 09 Emulation & Gaming](09-EMULATION-GAMING-AND-PC-PORTS.md) · [Home](../README.md) · [Next: 11 Browsers, Ad-Blocking, DNS, Privacy & Networking →](11-ADBLOCKING-DNS-PRIVACY-AND-NETWORKING.md)

</div>
