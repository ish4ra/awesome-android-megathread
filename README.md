<div align="center">

<p>
  <img src="assets/icons/magisk.png" width="30" height="30" alt="Magisk" />&nbsp;&nbsp;<img src="assets/icons/kernelsu.png" width="30" height="30" alt="KernelSU" />&nbsp;&nbsp;<img src="assets/icons/shizuku.png" width="30" height="30" alt="Shizuku" />&nbsp;&nbsp;<img src="assets/icons/fdroid.png" width="30" height="30" alt="F-Droid" />&nbsp;&nbsp;<img src="assets/icons/obtainium.png" width="30" height="30" alt="Obtainium" />&nbsp;&nbsp;<img src="assets/icons/revanced.png" width="30" height="30" alt="ReVanced" />&nbsp;&nbsp;<img src="assets/icons/lineageos.png" width="30" height="30" alt="LineageOS" />&nbsp;&nbsp;<img src="assets/icons/grapheneos.png" width="30" height="30" alt="GrapheneOS" />&nbsp;&nbsp;<img src="assets/icons/retroarch.png" width="30" height="30" alt="RetroArch" />&nbsp;&nbsp;<img src="assets/icons/termux.png" width="30" height="30" alt="Termux" />
</p>

<h1>Awesome Android Megathread</h1>

<p><strong>The Complete A–Z Android Sideloading, FOSS Apps, Root, Custom ROMs, Shizuku, Magisk/KernelSU, Emulation, Ad-Blocking, Android TV, History &amp; Power-User Megathread Wiki</strong></p>

<p><sub>Android 1.0 – Android 17 &nbsp;·&nbsp; 16 Megathread Sections &nbsp;·&nbsp; 15 Deep-Dive Wiki Chapters &nbsp;·&nbsp; 250+ Verified Upstream Tools, Apps &amp; Modules &nbsp;·&nbsp; Verified December 2026</sub></p>

</div>

---

## Table of Contents

| Section | Jump Directly | Full Deep-Dive Chapter |
|---|---|---|
| **Quick Start** | [Which Path Should You Take?](#which-path-should-you-take) | [02 Bootloader & OEM Matrix](docs/02-BOOTLOADER-UNLOCKING-AND-OEM-MATRIX.md) |
| **01** | [Essential Databases, Official Resources & Companion Repos](#01--essential-databases-official-resources--companion-repos) | [15 Legacy & Communities](docs/15-LEGACY-ANDROID-AND-COMMUNITIES.md) |
| **02** | [Android Modding History & Platform Milestones (2008–2026)](#02--android-modding-history--platform-milestones-20082026) | [01 History & Timeline](docs/01-HISTORY-AND-TIMELINE.md) |
| **03** | [Bootloader Unlocking & OEM Modding Matrix (December 2026)](#03--bootloader-unlocking--oem-modding-matrix-december-2026) | [02 Bootloader & OEM Matrix](docs/02-BOOTLOADER-UNLOCKING-AND-OEM-MATRIX.md) |
| **04** | [Rooting Suites, Zygisk, LSPosed & Play Integrity](#04--rooting-suites-zygisk-lsposed--play-integrity) | [03 Rooting & Modules Guide](docs/03-ROOTING-AND-MODULES-GUIDE.md) |
| **05** | [Shizuku, ADB & Non-Root Power-User Toolkit](#05--shizuku-adb--non-root-power-user-toolkit) | [04 Shizuku & Non-Root Power](docs/04-SHIZUKU-ADB-AND-NON-ROOT-POWER.md) |
| **06** | [Sideloading, FOSS App Stores, APK Verification & MicroG](#06--sideloading-foss-app-stores-apk-verification--microg) | [05 Sideloading & APK Ecosystem](docs/05-SIDELOADING-STORES-AND-APK-ECOSYSTEM.md) |
| **07** | [Open-Source Patchers, YouTube/Music Clients & App Mods](#07--open-source-patchers-youtubemusic-clients--app-mods) | [06 Open-Source Patchers & Clients](docs/06-OPEN-SOURCE-PATCHES-AND-MODDED-CLIENTS.md) |
| **08** | [Custom ROMs, Project Treble GSIs & DeGoogling](#08--custom-roms-project-treble-gsis--degoogling) | [07 Custom ROMs & DeGoogling](docs/07-CUSTOM-ROMS-GSIS-AND-DEGOOGLING.md) |
| **09** | [Curated Magisk, KernelSU & LSPosed Modules Directory](#09--curated-magisk-kernelsu--lsposed-modules-directory) | [08 80+ Root & LSPosed Modules](docs/08-MAGISK-KERNELSU-AND-LSPOSED-MODULES.md) |
| **10** | [Emulation, Windows PC Gaming, Turnip Drivers & Streaming](#10--emulation-windows-pc-gaming-turnip-drivers--streaming) | [09 Emulation & Gaming Bible](docs/09-EMULATION-GAMING-AND-PC-PORTS.md) |
| **11** | [Daily-Driver FOSS Media, Manga, Books, Security & Power Apps](#11--daily-driver-foss-media-manga-books-security--power-apps) | [10 FOSS Daily-Driver Apps](docs/10-FOSS-MEDIA-MANGA-BOOKS-AND-POWER-APPS.md) |
| **12** | [System-Wide Ad-Blocking, Private DNS, Privacy & Networking](#12--system-wide-ad-blocking-private-dns-privacy--networking) | [11 Ad-Blocking & Networking](docs/11-ADBLOCKING-DNS-PRIVACY-AND-NETWORKING.md) |
| **13** | [Android TV, Google TV, Tablets & Samsung DeX](#13--android-tv-google-tv-tablets--samsung-dex) | [12 Android TV & Tablets](docs/12-ANDROID-TV-GOOGLE-TV-AND-TABLETS.md) |
| **14** | [Developer Tooling, Termux Linux & Security Research](#14--developer-tooling-termux-linux--security-research) | [14 Dev, Termux & RE](docs/14-DEVELOPER-TERMUX-AND-SECURITY-RESEARCH.md) |
| **15** | [Bootloop Rescue, Unbricking, Safety & Legacy Android (2.3–10)](#15--bootloop-rescue-unbricking-safety--legacy-android-2310) | [13 Unbricking & Safety](docs/13-TROUBLESHOOTING-UNBRICKING-AND-SAFETY.md) · [15 Legacy](docs/15-LEGACY-ANDROID-AND-COMMUNITIES.md) |
| **16** | [Communities, Subreddits, Wikis & Trackers](#16--communities-subreddits-wikis--trackers) | [15 Legacy & Communities](docs/15-LEGACY-ANDROID-AND-COMMUNITIES.md) |
| **A–Z** | [Technical Glossary](GLOSSARY.md) · [Contributing Guide](CONTRIBUTING.md) | [MIT License](LICENSE) |

---

## Which Path Should You Take?

Use this 10-second decision table before unlocking or flashing anything. **Golden rule:** never unlock a bootloader without backing up all data off-device first — and know that **non-root Shizuku + Private DNS + FOSS apps** already solves ~80% of power-user needs with zero Knox trip and zero Play Integrity headaches.

| Your Device & Goal | Best Path in December 2026 | Start Right Here |
|---|---|---|
| **Locked Phone (Samsung One UI 8+, OPPO/Vivo/Honor, US Carrier, or Daily Driver needing Banking/Wallet)** | **Zero-Root Stack:** `Private DNS` + `Shizuku` + `Canta` (debloat) + `Obtainium` + `Droid-ify` + `ReVanced Manager` + `RethinkDNS` | [Section 05](#05--shizuku-adb--non-root-power-user-toolkit) · [Section 06](#06--sideloading-foss-app-stores-apk-verification--microg) |
| **Factory-Unlocked Google Pixel (Maximum Privacy & Security)** | Flash **GrapheneOS** via WebUSB (re-locks bootloader cleanly with full Verified Boot + **Sandboxed Google Play**) | [Section 08](#08--custom-roms-project-treble-gsis--degoogling) · [Chapter 07](docs/07-CUSTOM-ROMS-GSIS-AND-DEGOOGLING.md) |
| **Unlocked Android 12–17 GKI Device (Pixel, Nothing, OnePlus, Fairphone, Motorola)** | Kernel-space root with **KernelSU** or **KernelSU-Next** (LKM mode) + **ReZygisk** / **Zygisk Next** + **LSPosed / Vector** + **BindHosts** | [Section 04](#04--rooting-suites-zygisk-lsposed--play-integrity) · [Chapter 03](docs/03-ROOTING-AND-MODULES-GUIDE.md) |
| **Older / Non-GKI Unlocked Device or Universal Root** | **Magisk** (ramdisk patch) or **APatch** (binary kernel patch), or revive with **LineageOS** / **crDroid** | [Section 04](#04--rooting-suites-zygisk-lsposed--play-integrity) · [Section 08](#08--custom-roms-project-treble-gsis--degoogling) |
| **Mobile Gaming, Retro Emulation & Windows PC Ports** | **RetroArch** + **Dolphin** + **Azahar** (3DS) + **NetherSX2** (PS2) + **Winlator** + **Mesa Turnip** (Snapdragon) + **Apollo/Artemis** | [Section 10](#10--emulation-windows-pc-gaming-turnip-drivers--streaming) · [Chapter 09](docs/09-EMULATION-GAMING-AND-PC-PORTS.md) |
| **Android TV / Google TV (TCL, Sony, Shield, Streamer, Onn)** | **Projectivy Launcher** (ad-free home) + **SmartTube** (ad-free YouTube) + **Kodi / Stremio / Jellyfin** + **atvTools** + **Private DNS via ADB** | [Section 13](#13--android-tv-google-tv-tablets--samsung-dex) · [Chapter 12](docs/12-ANDROID-TV-GOOGLE-TV-AND-TABLETS.md) |
| **Vintage Phone or Tablet (`Android 2.3 – 10`)** | Install `ISRG Root X1` SSL cert + **LineageOS Vanilla** or **F-Droid Archive / NewPipe / KOReader / RetroArch** | [Section 15](#15--bootloop-rescue-unbricking-safety--legacy-android-2310) · [Chapter 15](docs/15-LEGACY-ANDROID-AND-COMMUNITIES.md) |

---

## 01 · Essential Databases, Official Resources & Companion Repos

> Bookmark these authoritative references and companion repositories before touching firmware, checking 2026 developer-verification policies, or replacing proprietary stock apps.

| Resource | Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| **EverythingApplePro (`ish4ra`)** | Sister iOS Wiki | Sister **A–Z iOS, iPadOS & tvOS** Jailbreak, Sideloading, Tweaks, Emulation, Downgrading & Power-User Megathread Wiki. | [ish4ra/EverythingApplePro](https://github.com/ish4ra/EverythingApplePro) |
| **Android FOSS Starter Kit (`ish4ra`)** | Companion Repo | Practical starter kit for setting up a clean, privacy-friendly FOSS Android daily driver from scratch. | [ish4ra/android-foss-starter-kit](https://github.com/ish4ra/android-foss-starter-kit) |
| **Unofficial LineageOS Install Guide (`ish4ra`)** | Companion Repo | Real-world step-by-step unofficial LineageOS installation & troubleshooting walkthrough (Xiaomi POCO M3 / `citrus`). | [ish4ra/unofficial-lineageos-install-guide](https://github.com/ish4ra/unofficial-lineageos-install-guide) |
| **Apollo + Artemis Streaming Guide (`ish4ra`)** | Companion Repo | Complete setup, automatic virtual display matching, HDR tuning, and troubleshooting guide for PC-to-Android/TV game streaming. | [ish4ra/apollo-artemis-game-streaming-guide](https://github.com/ish4ra/apollo-artemis-game-streaming-guide) |
| **Open-Source Alternatives (`ish4ra`)** | Companion Repo | Curated cross-platform directory of open-source & self-hosted replacements for proprietary apps and cloud services. | [ish4ra/open-source-alternatives](https://github.com/ish4ra/open-source-alternatives) |
| **Android SDK Platform Tools** | Official Google CLI | Official `adb` and `fastboot` binaries for Windows, macOS, and Linux — never download outdated copies from third-party blogs. | [developer.android.com](https://developer.android.com/tools/releases/platform-tools) |
| **Google Pixel Factory Images** | Official Google | Official signed factory images and full OTA archives for restoring or unbricking every Google Pixel device. | [developers.google.com/android/images](https://developers.google.com/android/images) |
| **Android Flash Tool (WebUSB)** | Official Google | Browser-based Google Pixel flasher that restores stock firmware or relocks bootloaders with zero CLI setup. | [flash.android.com](https://flash.android.com/) |
| **Android Developer Verification Docs** | Official Policy | Official rollout timeline and technical specs for Google's 2026–2027 Developer Verification & Advanced Sideloading Flow. | [developer.android.com/developer-verification](https://developer.android.com/developer-verification) |
| **Keep Android Open** | Community Tracker | Independent advocacy coalition tracking sideloading restrictions and open-ecosystem developments worldwide. | [keepandroidopen.org](https://keepandroidopen.org/) |
| **Privacy Guides — Android** | Reference Wiki | Independent, peer-reviewed security and privacy recommendations for Android OSes, browsers, DNS, and apps. | [privacyguides.org](https://www.privacyguides.org/en/android/) |
| **XDA Forums** | Community Hub | The definitive device-by-device forum for Custom ROMs, kernels, bootloader guides, and unbrick files since 2003. | [xdaforums.com](https://xdaforums.com/) |

---

## 02 · Android Modding History & Platform Milestones (2008–2026)

> **Full Deep Dive:** [Chapter 01 — Complete 18-Year History, Security Arms Race, Sideloading Policy Timeline & XDA Hall of Fame](docs/01-HISTORY-AND-TIMELINE.md)

| Era | Android Versions | Landmark Tools & Architectural Shifts |
|---|---|---|
| **2008–2013: Wild West & Custom Recoveries** | `Android 1.0 – 4.3` | HTC Dream (`G1`) root shell, **CyanogenMod**, **ClockworkMod (CWM)**, **F-Droid**, **TWRP**, **SuperSU** (`Chainfire`), first **Xposed** preview. |
| **2013–2016: Xposed Golden Age & Exploits** | `Android 4.4 – 6.0` | **Xposed** (`GravityBox`, `Greenify`, `XPrivacy`), Dalvik → **ART**, `SELinux Enforcing`, `dm-verity`, **Towelroot** (`CVE-2014-3153`), **LineageOS** born Dec 2016. |
| **2016–2021: Magisk Systemless & Treble** | `Android 7.0 – 11` | **Magisk** (`topjohnwu`), A/B seamless slots, **Project Treble & GSIs** (`phhusson`), **AVB 2.0**, **GrapheneOS**, `Super` dynamic partitions, Scoped Storage, **Zygisk**. |
| **2021–2024: GKI, KernelSU & Shizuku Boom** | `Android 12 – 15` | **GKI 2.0**, `init_boot.img` split, **KernelSU** & **APatch**, **Shizuku** Wireless Debugging boom, **ReVanced**, **Mihon**, **Winlator** + Turnip drivers. |
| **2025–2026: Android 16–17 Arms Race** | `Android 16 – 17` | **Android 16** (June 2025) & **Android 17** (June 2026), Play Integrity Android 13+ hardware enforcement, **Samsung One UI 8 removes OEM Unlocking**, **KernelSU-Next / SukiSU-Nova / ReZygisk / Vector**, and **Android Developer Verification** Wave 1 (Sept 30, 2026). |

### Key Android Security & Architecture Milestones (`1.0 – 17`)

| Android Version | Year | Core Security / Modding Milestone |
|---|---|---|
| **Android 5.0 – 6.0** | `2014 – 2015` | **ART** replaces Dalvik; **SELinux Enforcing** & `dm-verity` force the shift to systemless root. |
| **Android 7.0 – 8.0** | `2016 – 2017` | **A/B seamless partitions** and **Project Treble** decouple `/vendor` from `/system`, birthing universal **GSIs**. |
| **Android 9 – 10** | `2018 – 2019` | **AVB 2.0**, native **Private DNS (DoT)**, **Dynamic (`super`) partitions**, and **DSU** launch. |
| **Android 11 – 12** | `2020 – 2021` | **Wireless Debugging** unlocks PC-free **Shizuku**; **GKI 2.0** standardizes Android kernels for **KernelSU**. |
| **Android 13 – 14** | `2022 – 2023` | **`init_boot.img`** split, **Restricted Settings** on sideloaded APKs, and `< SDK 23` install blocking. |
| **Android 15 – 17** | `2024 – 2026` | Hardware-backed **Play Integrity** on Android 13+, Private Space, and **Android Developer Verification** (2026–2027). |

---

## 03 · Bootloader Unlocking & OEM Modding Matrix (December 2026)

> **Full Deep Dive:** [Chapter 02 — Exhaustive OEM Matrix, Carrier Gotchas, Fastboot Unlock Procedure & Hardware Modes](docs/02-BOOTLOADER-UNLOCKING-AND-OEM-MATRIX.md)

| OEM / Brand | 2026 Rating | Unlock Method & Friction | Key Reality Check |
|---|---|---|---|
| **Google Pixel** *(Factory Unlocked)* | **S-Tier** | `fastboot flashing unlock` (instant, zero wait, no account) | Best ROM/kernel ecosystem + supports custom AVB re-locking (`GrapheneOS`, `avbroot`). Avoid Verizon/carrier SKUs. |
| **Fairphone** | **S-Tier** | Official code + `fastboot flashing unlock` (instant) | Explicit warranty-friendly modding support; official LineageOS, CalyxOS, and /e/OS builds. |
| **Nothing / CMF** | **A-Tier** | `fastboot flashing unlock` (instant, zero wait) | Pixel-like clean unlock flow with active LineageOS, AOSPA, crDroid, and KernelSU support. |
| **OnePlus** *(Global / EU / IN)* | **A-Tier** | `fastboot flashing unlock` (instant on Global) | Great community ROMs (LineageOS, YAAP, crDroid). Avoid T-Mobile carrier units; newer Qualcomm EDL unbricking is signed. |
| **Motorola** *(Unlocked)* | **B-Tier** | Official Motorola Portal token (`fastboot oem unlock <KEY>`) | Solid LineageOS coverage on unlocked models; US carrier-branded models are permanently ineligible. |
| **Sony Xperia** *(Global)* | **B-Tier** | Official Sony Developer Portal unlock code | Clean official Open Devices Program; avoid carrier-locked US/JP variants. |
| **Xiaomi / Redmi / POCO** *(HyperOS)* | **C-Tier** | Xiaomi Community App daily quota + Mi Unlock (30-day acct, 1/year) | Heavily restricted under HyperOS; China ROM unlocking effectively eliminated in 2025–2026. Never relock on cross-region ROMs. |
| **Realme** | **C-Tier** | Official Deep Testing APK (intermittent model windows) | Hit-or-miss server availability across regional SKUs. |
| **Samsung Galaxy** *(One UI 8.0+)* | **D-Tier** | **Removed globally in One UI 8.0 (July 2025+)** | US/Canada Snapdragon always locked; One UI 8 removed `OEM Unlocking` globally. Unlocking legacy One UI ≤ 7 permanently trips **Knox eFuse (`0x1`)**. |
| **ASUS** *(Zenfone / ROG)* | **D-Tier** | Official unlock server shut down in 2023 | Permanently locked on all modern units unless previously unlocked. |
| **OPPO / Vivo / iQOO / Honor / Huawei** | **F-Tier** | None (permanently locked) | No official unlock available — use the **Non-Root Shizuku & FOSS Stack** in Sections 05 & 06. |

### Partition Flashing & Hardware Recovery Tools

| Tool | Requirement / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| **Android SDK Platform Tools** | Universal (`fastboot` / `adb`) | Official Google CLI for unlocking bootloaders, switching A/B slots, and flashing `boot`, `init_boot`, `vbmeta`, and `recovery`. | [developer.android.com](https://developer.android.com/tools/releases/platform-tools) |
| **Odin3** | Windows (Samsung Galaxy) | Official Samsung Download Mode utility for flashing `.tar.md5` stock firmware and Magisk-patched `AP` archives. | [XDA Odin Thread](https://xdaforums.com/t/patched-odin-3-13-1.3762572/) |
| **Heimdall** | Linux / macOS / Windows (Samsung) | Open-source cross-platform alternative to Odin for flashing partitions over Samsung's Download Mode protocol. | [Benjamin-Dobell/Heimdall](https://github.com/Benjamin-Dobell/Heimdall) |
| **mtkclient** | MediaTek (`BROM`) | Open-source low-level MediaTek BROM tool for full flash dumps, partition edits, and rescuing hard-bricked MediaTek phones. | [bkerler/mtkclient](https://github.com/bkerler/mtkclient) |
| **bkerler/edl** | Qualcomm (`EDL 9008`) | Open-source Qualcomm Sahara/Firehose emergency unbrick client (requires a matching device Firehose loader). | [bkerler/edl](https://github.com/bkerler/edl) |
| **QFIL / QPST** | Windows (Qualcomm `EDL 9008`) | Official Qualcomm Flash Image Loader for flashing factory rawprogram XML firmware in emergency `9008` mode. | [qfiltool.com](https://qfiltool.com/) |
| **avbroot** | Pixel / AVB Devices | Patches official full OTAs with Magisk or KernelSU and re-signs them with custom AVB keys so you can **re-lock your bootloader while rooted**. | [chenxiaolong/avbroot](https://github.com/chenxiaolong/avbroot) |

---

## 04 · Rooting Suites, Zygisk, LSPosed & Play Integrity

> **Full Deep Dive:** [Chapter 03 — Step-by-Step Magisk, KernelSU, APatch, LSPosed, TWRP & Late-2026 Play Integrity Guide](docs/03-ROOTING-AND-MODULES-GUIDE.md)

> [!TIP]
> **Critical Partition Rule (`boot.img` vs. `init_boot.img`):** Devices that **launched on Android 13–17** store their ramdisk in **`init_boot.img`** (patch `init_boot.img` for Magisk & KernelSU LKM; patch **`boot.img`** for APatch). Devices that **launched on Android 12 or older** patch **`boot.img`** for all three.

### Root Solutions

| Tool | Requirement / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| <img src="assets/icons/magisk.png" width="18" height="18" valign="middle" /> &nbsp;**Magisk** | Unlocked Bootloader (`Android 6–17`) | Universal open-source systemless root suite patching `init_boot.img` or `boot.img` with built-in Zygisk, DenyList, and OTA survival. | [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk) |
| <img src="assets/icons/kernelsu.png" width="18" height="18" valign="middle" /> &nbsp;**KernelSU** | Unlocked Bootloader (`GKI 2.0 / Android 12–17`) | Official kernel-space root manager granting strict per-app `su` permissions and automatic kernel-level module unmounting for high stealth. | [tiann/KernelSU](https://github.com/tiann/KernelSU) |
| **KernelSU-Next** | Unlocked Bootloader (`GKI 2.0 + backports`) | Active KernelSU fork featuring broader non-GKI support, updated Magic Mount/OverlayFS, and first-class SUSFS stealth integration. | [KernelSU-Next/KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) |
| **SukiSU-Nova** | Unlocked Bootloader (`GKI 2.0 / Custom Kernel`) | KernelSU fork (formerly SukiSU-Ultra) combining native SUSFS kernel hiding with `.kpm` KernelPatch Module loading. | [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) |
| <img src="assets/icons/apatch.png" width="18" height="18" valign="middle" /> &nbsp;**APatch** | Unlocked Bootloader (`ARM64 Kernel 3.18–6.x`) | Binary kernel-patching root (`KernelPatch`) running on both GKI and non-GKI kernels without compiling kernel source code. | [bmax121/APatch](https://github.com/bmax121/APatch) |

### Zygisk, LSPosed, Play Integrity & Custom Recoveries

| Tool | Requirement / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| **Zygisk Next** | Root (`Magisk / KSU / APatch`) | Reference standalone Zygisk implementation (actively maintained at `Dr-TSNG/ZygiskNext` after `LSPosed/ZygiskNext` archived Nov 2026). | [Dr-TSNG/ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext) |
| **ReZygisk** | Root (`Magisk / KSU / APatch`) | Leading 100% open-source standalone Zygisk re-implementation focused on clean unmounting and transparent stealth. | [PerformanC/ReZygisk](https://github.com/PerformanC/ReZygisk) |
| **NeoZygisk** | Root (`Magisk / KSU / APatch`) | Open-source ptrace-based Zygisk injection with built-in trace cleanup designed to pair cleanly with `JingMatrix/Vector`. | [JingMatrix/NeoZygisk](https://github.com/JingMatrix/NeoZygisk) |
| <img src="assets/icons/lsposed.png" width="18" height="18" valign="middle" /> &nbsp;**LSPosed (v2.x)** | Root + Zygisk (`Android 9–18`) | Official upstream ART Xposed hooking framework supporting legacy Xposed and Modern `libxposed` API 102 with strict per-app scoping. | [LSPosed/LSPosed](https://github.com/LSPosed/LSPosed) |
| **Vector** *(formerly JingMatrix/LSPosed)* | Root + Zygisk (`Android 9–17+`) | High-velocity open-source LSPosed fork offering early Android 16/17 readiness, CLI support, and tight `NeoZygisk` pairing. | [JingMatrix/Vector](https://github.com/JingMatrix/Vector) |
| **PlayIntegrityFork** | Root + Zygisk | `osm0sis`'s clean Play Integrity spoofing module with automated Pixel Beta fingerprint updates (`autopif2.sh`). | [osm0sis/PlayIntegrityFork](https://github.com/osm0sis/PlayIntegrityFork) |
| **KOWX712/PlayIntegrityFix** | Root + Zygisk | Popular community continuation of PlayIntegrityFix with toggleable build/provider spoofing for pairing alongside TrickyStore. | [KOWX712/PlayIntegrityFix](https://github.com/KOWX712/PlayIntegrityFix) |
| **TrickyStore** | Root (`Android 13–17`) | Intercepts KeyMint hardware attestation calls to present clean bootloader lock state and attestation chains for target apps. | [5ec1cff/TrickyStore](https://github.com/5ec1cff/TrickyStore) |
| **Tricky-Addon** | Root (WebUI) | Graphical manager for TrickyStore's `target.txt` app list and security patch date configuration. | [KOWX712/Tricky-Addon-Update-Target-List](https://github.com/KOWX712/Tricky-Addon-Update-Target-List) |
| **Shamiko** | Root + Magisk / Zygisk Next | Closed-source stealth hiding module by the LSPosed team concealing Zygisk traces from DenyList apps. | [LSPosed/LSPosed.github.io](https://github.com/LSPosed/LSPosed.github.io/releases) |
| **Zygisk-Assistant** | Root (FOSS) | Open-source Zygisk root-hiding module designed to conceal root traces across Magisk, KernelSU, and APatch. | [snake-4/Zygisk-Assistant](https://github.com/snake-4/Zygisk-Assistant) |
| **SUSFS (`susfs4ksu-module`)** | Root (KernelSU / KSU-Next / SukiSU) | Userspace companion configuring kernel-level VFS mount, path, and `uname` hiding on SUSFS-patched kernels. | [sidex15/susfs4ksu-module](https://github.com/sidex15/susfs4ksu-module) |
| **Hide My Applist (HMA)** | Root + LSPosed | Prevents banking and anti-cheat apps from querying installed root/LSPosed manager package names via `PackageManager`. | [Dr-TSNG/Hide-My-Applist](https://github.com/Dr-TSNG/Hide-My-Applist) |
| **HMAL** | Root + LSPosed | Actively updated community fork of Hide My Applist addressing Android 15–17 package-query edge cases. | [pumPCin/HMAL](https://github.com/pumPCin/HMAL) |
| **Key Attestation** | Diagnostic App | Inspects your exact TEE/StrongBox hardware certificate chain and verified boot state when debugging Play Integrity. | [vvb2060/KeyAttestation](https://github.com/vvb2060/KeyAttestation) |
| <img src="assets/icons/twrp.png" width="18" height="18" valign="middle" /> &nbsp;**TWRP** | Unlocked Bootloader | Original touchscreen custom recovery for flashing Custom ROMs, kernels, GApps, and offline partition backups. | [TeamWin/TWRP](https://github.com/TeamWin/Team-Win-Recovery-Project) |
| **OrangeFox Recovery** | Unlocked Bootloader | Polished TWRP derivative with modern UI, built-in MIUI/HyperOS OTA helpers, and frequent FBE decryption updates. | [orangefox.download](https://orangefox.download/) |
| **PitchBlack Recovery (PBRP)** | Unlocked Bootloader | Material-themed TWRP derivative bundling built-in root utilities and broad community device support. | [PitchBlackRecoveryProject](https://github.com/PitchBlackRecoveryProject/android_bootable_recovery) |

### Play Integrity Verdicts Reality Check (December 2026)

| Verdict | What Google Checks (`Android 13–17`) | Realistic Rooted Status (Late 2026) |
|---|---|---|
| **`MEETS_BASIC_INTEGRITY`** | Software tampering & obvious root checks | **Reliable** via `PlayIntegrityFork` + proper root hiding (`ReZygisk` / `DenyList` / `umount`). |
| **`MEETS_DEVICE_INTEGRITY`** | Certified OEM build + hardware KeyMint attestation (enforced May 2025+) | **Requires `TrickyStore`** + `PlayIntegrityFork` + valid attestation config (cat-and-mouse). |
| **`MEETS_STRONG_INTEGRITY`** | Hardware TEE/StrongBox proof of locked bootloader + `< 1 yr` security patch | **Fragile on unlocked bootloaders** — leaked public keyboxes are rapidly revoked by Google. |

---

## 05 · Shizuku, ADB & Non-Root Power-User Toolkit

> **Full Deep Dive:** [Chapter 04 — 2-Minute PC-Free Wireless Debugging Setup, Device Owner Power & ADB/Fastboot Cookbook](docs/04-SHIZUKU-ADB-AND-NON-ROOT-POWER.md)

| Tool | Requirement / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| <img src="assets/icons/shizuku.png" width="18" height="18" valign="middle" /> &nbsp;**Shizuku** | Stock (`Android 11+ Wireless Debugging`) | Brokers privileged ADB (`uid=2000`) system APIs cleanly to approved apps with zero root, zero Knox trip, and zero PC needed. | [RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku) |
| <img src="assets/icons/canta.png" width="18" height="18" valign="middle" /> &nbsp;**Canta** | Shizuku | Clean on-device OEM bloatware uninstaller backed by UAD safety tiers (`Recommended` → `Unsafe`) with one-tap restore. | [samolego/Canta](https://github.com/samolego/Canta) |
| **UAD-NG (Universal Android Debloater)** | PC + USB ADB | Peer-reviewed desktop debloater GUI with detailed safety descriptions for Samsung, Xiaomi, Google, OnePlus, Motorola, and carrier bloat. | [Universal-Debloater-Alliance/uad-ng](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation) |
| **Hail** | Shizuku / Dhizuku / Root | Freezes rarely used or battery-draining apps on demand so they consume zero RAM or background wakeups until launched. | [aistra0528/Hail](https://github.com/aistra0528/Hail) |
| **App Ops (Rikka)** | Shizuku / Root | Granular control over hidden Android `appops` permissions (clipboard read, background run, sensors, wake locks). | [appops.rikka.app](https://appops.rikka.app/) |
| **IceBox** | Shizuku / Device Owner / Root | Classic polished app freezer organizing frozen apps into a dedicated cold-storage drawer with auto-refreeze on screen-off. | [Google Play / IceBox](https://play.google.com/store/apps/details?id=com.catchingnow.icebox) |
| **Install with Options** | Shizuku | Power-user installer enabling **app downgrades**, bypassing Android 14–17 low `targetSdk` blocks, and split APK installs. | [zacharee/InstallWithOptions](https://github.com/zacharee/InstallWithOptions) |
| **aShell** | Shizuku | Local on-device ADB shell terminal for running `pm`, `settings`, `dumpsys`, and `logcat` commands without a computer. | [sunilpaulmathew/ashell](https://github.com/sunilpaulmathew/ashell) |
| **SD Maid SE** | Stock + Shizuku | Open-source deep system cleaner removing leftover app corpses, orphaned caches, and duplicate files cleanly. | [d4rken-org/sdmaid-se](https://github.com/d4rken-org/sdmaid-se) |
| **SystemUI Tuner (`Tweaker`)** | Shizuku / ADB | Unlocks hidden Android UI tweaks (status bar icon hiding, animation scales, immersive tweaks) without root. | [zacharee/Tweaker](https://github.com/zacharee/Tweaker) |
| **Swift Backup** | Stock / Shizuku / Root | Fast modern cloud/local backup suite for APKs, SMS, call logs, Wi-Fi configs, and full app data (when rooted). | [swiftapps.org](https://swiftapps.org/) |
| **App Manager** | Stock / Shizuku / Root | All-in-one FOSS package inspector, tracker scanner, manifest/certificate viewer, APK exporter, and component disabler. | [MuntashirAkon/AppManager](https://github.com/MuntashirAkon/AppManager) |
| **Dhizuku** | Device Owner (ADB once) | Shares Android Enterprise Device Owner privileges cleanly with multiple privacy and freezing apps without root. | [IamR0s/Dhizuku](https://github.com/IamR0s/Dhizuku) |
| **OwnDroid** | Device Owner / Dhizuku | Open-source self-MDM control center exposing enterprise lockscreen, app freeze, network logging, and uninstall-block policies. | [BinTianqi/OwnDroid](https://github.com/BinTianqi/OwnDroid) |
| **LADB** | Stock (`Android 11+ Wireless ADB`) | Standalone local ADB shell client connecting directly to Android's built-in wireless ADB daemon. | [tytydraco/LADB](https://github.com/tytydraco/LADB) |
| <img src="assets/icons/scrcpy.png" width="18" height="18" valign="middle" /> &nbsp;**scrcpy** | PC + USB / Wi-Fi ADB | Ultra-low-latency open-source desktop screen mirroring, audio forwarding, virtual display, and mouse/keyboard control with zero phone app required. | [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) |

### Everyday ADB & Fastboot Quick Commands

```bash
# Safely remove OEM bloatware for current user (reversible!) & restore if needed
adb shell pm uninstall -k --user 0 com.example.bloat
adb shell cmd package install-existing com.example.bloat

# Sideload legacy low-SDK apps on Android 14–17 & install split APKs cleanly
adb install --bypass-low-target-sdk-block legacy-app.apk
adb install-multiple base.apk split_config.arm64_v8a.apk

# Mirror & control your phone wirelessly with screen off
scrcpy --tcpip --turn-screen-off --stay-awake

# Check active A/B slot & switch back if a bad OTA/module bootloops
fastboot getvar current-slot
fastboot --set-active=a && fastboot reboot
```

---

## 06 · Sideloading, FOSS App Stores, APK Verification & MicroG

> **Full Deep Dive:** [Chapter 05 — Split APKs, Stores, SHA-256 Verification & Handling Android 15–17 Restricted Settings / Developer Verification](docs/05-SIDELOADING-STORES-AND-APK-ECOSYSTEM.md)

| Tool / Store | Requirement / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| <img src="assets/icons/obtainium.png" width="18" height="18" valign="middle" /> &nbsp;**Obtainium** | Stock / Shizuku / Root | **2026 Updater Gold Standard.** Tracks and auto-updates Android APKs directly from upstream GitHub, GitLab, Codeberg, and F-Droid releases. | [ImranR98/Obtainium](https://github.com/ImranR98/Obtainium) |
| <img src="assets/icons/fdroid.png" width="18" height="18" valign="middle" /> &nbsp;**F-Droid** | Stock Android | Canonical Free and Open-Source app catalog building apps reproducibly from audited source code with tracker/anti-feature labeling. | [f-droid.org](https://f-droid.org/) · [f-droid/fdroidclient](https://github.com/f-droid/fdroidclient) |
| <img src="assets/icons/droidify.png" width="18" height="18" valign="middle" /> &nbsp;**Droid-ify** | Stock / Shizuku / Root | Fast Material You F-Droid client supporting F-Droid, IzzyOnDroid, and custom FOSS repos with silent Shizuku background updates. | [Droid-ify/client](https://github.com/Droid-ify/client) |
| **Neo Store** | Stock / Shizuku / Root | Feature-rich Material 3 F-Droid client with multi-repo sync, changelogs, and Shizuku/Root/Session install backends. | [NeoApplications/Neo-Store](https://github.com/NeoApplications/Neo-Store) |
| <img src="assets/icons/aurora.png" width="18" height="18" valign="middle" /> &nbsp;**Aurora Store** | Stock / Shizuku / Root | Open-source Google Play frontend letting you download official free Play Store APKs anonymously with built-in Exodus tracker counts. | [whyorean/AuroraStore](https://github.com/whyorean/AuroraStore) |
| **Accrescent** | Stock (`Android 12+`) | Security-hardened next-gen app store with split APK delivery and strict cryptographic key pinning (endorsed by GrapheneOS). | [accrescent.app](https://accrescent.app/) · [accrescent/accrescent](https://github.com/accrescent/accrescent) |
| **IzzyOnDroid Repository** | F-Droid Repo | Huge curated F-Droid-compatible repo hosting upstream developer-signed FOSS releases faster than the main F-Droid build queue. | [apt.izzysoft.de/fdroid](https://apt.izzysoft.de/fdroid/) |
| **APKMirror** | Web Archive | Most trusted archive of untouched Play Store APKs with strict cryptographic signature verification against original developers. | [apkmirror.com](https://www.apkmirror.com/) |
| **AppVerifier** | Stock Android | Open-source SHA-256 signing-certificate verifier confirming an APK matches its authentic upstream developer fingerprint before install. | [soupslurpr/AppVerifier](https://github.com/soupslurpr/AppVerifier) |
| **AntiSplit-M** | Stock Android | Merges split APKs (`.apks` / `.xapk` / `.apkm` or installed apps) into a clean single universal `.apk` ready for ReVanced patching. | [AbdurazaaqMohammed/AntiSplit-M](https://github.com/AbdurazaaqMohammed/AntiSplit-M) |
| **SAI (Split APKs Installer)** | Stock / Shizuku / Root | Open-source utility for installing and exporting multi-file `.apks` split bundles cleanly. | [Aefyr/SAI](https://github.com/Aefyr/SAI) |
| <img src="assets/icons/microg.png" width="18" height="18" valign="middle" /> &nbsp;**MicroG (`GmsCore`)** | Custom ROM (DeGoogled) | Open-source re-implementation of Google Play Services providing FCM push and maps APIs on DeGoogled Custom ROMs. | [microg/GmsCore](https://github.com/microg/GmsCore) |
| **ReVanced GmsCore** | Stock Android (Non-Root) | Standalone MicroG build enabling Google account sign-in inside non-root ReVanced-patched YouTube & YouTube Music. | [ReVanced/GmsCore](https://github.com/ReVanced/GmsCore) |

> [!NOTE]
> **Android 13–17 Sideloading Quick Fixes:**
> - **Restricted Settings blocked:** Open *Settings → Apps → [App] → `⋮` → Allow restricted settings*.
> - **Low `targetSdk` blocked (Android 14–17):** Install via `adb install --bypass-low-target-sdk-block app.apk` or **Install with Options**.
> - **Android Developer Verification (Sept 2026+ regional rollout → 2027 global):** `adb install` remains permanently exempt, and **Developer Options → Apps from Unverified Developers** (after the 24-hour cooling-off safeguard) enables the Advanced Flow for unregistered FOSS/patched APKs.

---

## 07 · Open-Source Patchers, YouTube/Music Clients & App Mods

> **Full Deep Dive:** [Chapter 06 — Safe DIY ReVanced/Morphe Workflows, Video/Music Clients & LSPosed App Mods](docs/06-OPEN-SOURCE-PATCHES-AND-MODDED-CLIENTS.md)

| Tool / Client | Requirement / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| <img src="assets/icons/revanced.png" width="18" height="18" valign="middle" /> &nbsp;**ReVanced Manager** | Stock (non-root) or Root | Official on-device open-source patcher cleanly applying ad-free, SponsorBlock, RYD, and UI patches to official APKs (YouTube, YT Music, Reddit, X, Twitch, TikTok). | [revanced.app](https://revanced.app/) · [ReVanced/revanced-manager](https://github.com/ReVanced/revanced-manager) |
| **ReVanced CLI** | PC (Windows / macOS / Linux) | Official command-line Java patcher for reproducible desktop APK patching and custom keystore signing. | [ReVanced/revanced-cli](https://github.com/ReVanced/revanced-cli) |
| **Morphe Manager & Patches** | Stock (non-root) or Root | Fast-growing 2025–2026 open-source APK patching manager and active community patch suite (`11k+` stars) alongside ReVanced. | [MorpheApp/morphe-manager](https://github.com/MorpheApp/morphe-manager) · [morphe-patches](https://github.com/MorpheApp/morphe-patches) |
| **anddea RVX Patches** | CLI / Custom Source | Active community continuation of ReVanced Extended patches adding granular UI toggles after `inotia00` archived. | [anddea/revanced-patches](https://github.com/anddea/revanced-patches) |
| <img src="assets/icons/newpipe.png" width="18" height="18" valign="middle" /> &nbsp;**NewPipe** | Stock Android | Lightweight, zero-Google-account open-source YouTube, SoundCloud, PeerTube, and Bandcamp player with background play, PiP, and downloads. | [newpipe.net](https://newpipe.net/) · [TeamNewPipe/NewPipe](https://github.com/TeamNewPipe/NewPipe) |
| **PipePipe** | Stock Android | Actively maintained NewPipe fork adding SponsorBlock, Return YouTube Dislike, Bilibili/Niconico support, and rapid extractor fixes (succeeds archived `Tubular`). | [InfinityLoop1308/PipePipe](https://github.com/InfinityLoop1308/PipePipe) |
| **Grayjay** | Stock Android (by FUTO) | Creator-first universal video client combining YouTube, Twitch, PeerTube, Odysee, Rumble, and Patreon into one local ad-free feed. | [grayjay.app](https://grayjay.app/) · [futo-org/grayjay-android](https://github.com/futo-org/grayjay-android) |
| **Metrolist** | Stock Android | Sleek Material 3 open-source YouTube Music client (`16k+` stars) with synced lyrics, account library sync, offline caching, and Android Auto. | [MetrolistGroup/Metrolist](https://github.com/MetrolistGroup/Metrolist) |
| **OuterTune** | Stock Android | Polished fork of `InnerTune` blending YouTube Music streaming with full local audio library playback and synced lyrics. | [OuterTune/OuterTune](https://github.com/OuterTune/OuterTune) |
| **SimpMusic** | Stock Android | Feature-rich FOSS YouTube Music client with SponsorBlock music-segment skipping, Spotify playlist import, and synchronized lyrics. | [maxrave-dev/SimpMusic](https://github.com/maxrave-dev/SimpMusic) |
| **Harmony Music** | Stock Android / Desktop | Cross-platform Flutter YouTube Music streaming client with dynamic theming, equalizer, and offline caching. | [anandnet/Harmony-Music](https://github.com/anandnet/Harmony-Music) |
| **Kreate** | Stock Android | Clean Compose open-source music client actively continuing the archived `RiMusic` / `ViMusic` lineage. | [knighthat/Kreate](https://github.com/knighthat/Kreate) |
| <img src="assets/icons/seal.png" width="18" height="18" valign="middle" /> &nbsp;**Seal** | Stock Android | Material You open-source `yt-dlp` GUI downloading video, audio, subtitles, and metadata from 1,000+ platforms cleanly. | [JunkFood02/Seal](https://github.com/JunkFood02/Seal) |
| **YTDLnis** | Stock Android | Power-user `yt-dlp` Android downloader supporting concurrent batch queues, custom format selection, cookies, and scheduled downloads. | [deniscerri/ytdlnis](https://github.com/deniscerri/ytdlnis) |
| **Revenge** | Stock or Root | **2026 Discord Mod Standard.** Modern open-source React Native Discord Android mod continuing after `Bunny` archived, with full plugin/theme support. | [revenge-mod/revenge-manager](https://github.com/revenge-mod/revenge-manager) |
| **Aliucord** | Stock Android | Classic native-Kotlin Discord mod targeting ultra-fast pre-React-Native Discord `126.21`, ideal for older or low-RAM phones. | [Aliucord/Aliucord](https://github.com/Aliucord/Aliucord) |
| **WaEnhancer** | Root + LSPosed | Open-source LSPosed module enhancing official unmodified WhatsApp with anti-revoke, privacy toggles, media quality boost, and theming. | [Waenhancer-Dev/WaEnhancer](https://github.com/Waenhancer-Dev/WaEnhancer) |
| **Instafel** | Stock Android | Open-source Instagram Alpha updater and developer-flag manager unlocking hidden official Instagram tweaks cleanly. | [mamiiblt/instafel](https://github.com/mamiiblt/instafel) |

---

## 08 · Custom ROMs, Project Treble GSIs & DeGoogling

> **Full Deep Dive:** [Chapter 07 — Full ROM Comparison, GrapheneOS Deep Dive, GSIs, GApps & Work Profile Sandboxing](docs/07-CUSTOM-ROMS-GSIS-AND-DEGOOGLING.md)

| ROM / Project | Requirement / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| <img src="assets/icons/lineageos.png" width="18" height="18" valign="middle" /> &nbsp;**LineageOS** | Custom ROM (`200+ devices`) | The gold-standard clean AOSP Custom ROM extending hardware lifespans for years with weekly security updates and optional `MindTheGapps` or `microG`. | [lineageos.org](https://lineageos.org/) · [LineageOS/android](https://github.com/LineageOS/android) |
| <img src="assets/icons/grapheneos.png" width="18" height="18" valign="middle" /> &nbsp;**GrapheneOS** | Custom ROM (`Google Pixel only`) | Maximum-security hardened Android OS with mandatory Verified Boot re-locking, **Sandboxed Google Play**, Network/Sensor scopes, and Vanadium browser. | [grapheneos.org](https://grapheneos.org/) · [GrapheneOS/os-issue-tracker](https://github.com/GrapheneOS/os-issue-tracker) |
| **CalyxOS** | Custom ROM (`Pixel / Fairphone / Moto`) | Approachable privacy-first ROM supporting Verified Boot re-locking, built-in Datura firewall, and optional out-of-the-box MicroG. | [calyxos.org](https://calyxos.org/) · [CalyxOS/calyxos](https://github.com/CalyxOS/calyxos) |
| **crDroid** | Custom ROM (`100+ devices`) | LineageOS stability paired with deep status-bar, lockscreen, Quick Settings, and performance customization. | [crdroid.net](https://crdroid.net/) · [crdroidandroid/android](https://github.com/crdroidandroid/android) |
| **Evolution X** | Custom ROM (`Community devices`) | Feature-packed Pixel-aesthetic AOSP ROM with bundled GApps and extensive visual customization. | [evolution-x.org](https://evolution-x.org/) · [Evolution-X/manifest](https://github.com/Evolution-X/manifest) |
| **Paranoid Android (AOSPA)** | Custom ROM (`Qualcomm / Pixel / Nothing`) | Clean, CAF/CLO-optimized AOSP experience focused on smooth animations, battery efficiency, and refined design. | [paranoidandroid.co](https://paranoidandroid.co/) · [AOSPA/manifest](https://github.com/AOSPA/manifest) |
| **DerpFest** | Custom ROM (`Community devices`) | Clean AOSP ROM offering tasteful Material You and Pixel-inspired UI enhancements. | [DerpFest-AOSP/manifest](https://github.com/DerpFest-AOSP/manifest) |
| **YAAP (Yet Another AOSP Project)** | Custom ROM (`OnePlus / Pixel / Nothing`) | Minimal, ultra-smooth, battery-focused AOSP build favored by performance enthusiasts. | [yaap/manifest](https://github.com/yaap/manifest) |
| **RisingOS Revived / VoltageOS / Project Infinity-X** | Custom ROM (`Community devices`) | Active 2025–2026 AOSP customization ROMs stepping up after `PixelExperience` and `PixelOS` archived. | [RisingOS-Revived](https://github.com/RisingOS-Revived/android) · [VoltageOS](https://github.com/VoltageOS/manifest) · [ProjectInfinity-X](https://github.com/ProjectInfinity-X/manifest) |
| **/e/OS (Murena)** | Custom ROM (`200+ devices`) | Turnkey DeGoogled LineageOS derivative bundling MicroG, App Lounge, and Murena cloud services. | [e.foundation](https://e.foundation/) |
| **DSU Sideloader** | Shizuku / ADB | Test-boot any Project Treble Generic System Image temporarily inside Android's Dynamic System Update slot without touching your real OS. | [VegaBobo/DSU-Sideloader](https://github.com/VegaBobo/DSU-Sideloader) |
| **AndyYan LineageOS GSIs** | Treble Unlocked Devices | Community-maintained universal LineageOS Treble GSIs (Vanilla & GApps) for devices lacking dedicated ROM maintainers. | [AndyCGYan/lineage_build_unified](https://github.com/AndyCGYan/lineage_build_unified) |
| **MindTheGapps** | Custom ROM Add-On | Minimal, officially recommended flashable Google Play package for LineageOS and clean AOSP builds. | [MindTheGapps/vendor_gapps](https://github.com/MindTheGapps/vendor_gapps) |
| **NikGapps** | Custom ROM Add-On | Highly modular flashable GApps suite (`Core` to `Full`) with custom `nikgapps.config` support. | [nikgapps.com](https://nikgapps.com/) · [nikgapps/nikgapps](https://github.com/nikgapps/nikgapps) |
| **Shelter** | Stock Android (No Root!) | Sandboxes invasive apps inside an isolated encrypted **Android Work Profile** with one-tap freezing and separate contacts/storage. | [PeterCxy/Shelter](https://github.com/PeterCxy/Shelter) |
| **Insular** | Stock Android (No Root!) | Clean open-source fork of `Island` offering Work Profile app isolation and cloning with zero proprietary telemetry. | [Insular on F-Droid](https://f-droid.org/packages/com.oasisfeng.island.fdroid/) |

---

## 09 · Curated Magisk, KernelSU & LSPosed Modules Directory

> **Full Deep Dive:** [Chapter 08 — Complete Directory of 80+ Essential Root & LSPosed Modules + Classic Xposed Hall of Fame](docs/08-MAGISK-KERNELSU-AND-LSPOSED-MODULES.md)

| Module | Requirement / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| **MMRL** | Root (`Magisk / KSU / APatch`) | Modern open-source multi-repo root module browser, update tracker, and WebUI host. | [MMRLApp/MMRL](https://github.com/MMRLApp/MMRL) |
| **BCR (Basic Call Recorder)** | Root (`Magisk / KSU / APatch`) | Gold-standard open-source automatic two-way voice call recorder (`Opus`/`WAV`/`FLAC`) with zero announcement beeps. | [chenxiaolong/BCR](https://github.com/chenxiaolong/BCR) |
| **ACC (Advanced Charging Controller)** | Root (`Magisk / KSU / APatch`) | Extends battery lifespan via 80% charge caps, idle bypass charging while gaming, and temperature-based current throttling. | [VR-25/acc](https://github.com/VR-25/acc) |
| **AccA** | Root Companion | Clean Material GUI frontend for configuring `ACC` charging profiles and schedules. | [MatteCarra/AccA](https://github.com/MatteCarra/AccA) |
| **ViPER4Android FX** | Root | Legendary system-wide audio DSP featuring convolver IRS profiles, Viper Clarity, bass boost, and multi-band EQ. | [AndroidAudioMods/ViPER4Android](https://github.com/AndroidAudioMods/ViPER4Android) |
| **JamesDSP Manager** | Root (or `RootlessJamesDSP`) | Open-source audiophile DSP engine featuring AutoEQ headphone curves, EEL audio scripting, and dynamic compression. | [james34602/JamesDSPManager](https://github.com/james34602/JamesDSPManager) |
| **Iconify** | Root + LSPosed | Deep Material You Quick Settings shape, status bar icon, lockscreen clock, and volume panel customization for AOSP/Pixel. | [Mahmud0808/Iconify](https://github.com/Mahmud0808/Iconify) |
| **ColorBlendr** | Stock / Shizuku / Root | Fine-tunes Android's Monet dynamic color engine with custom saturation, pitch-black AMOLED surfaces, and per-app overrides. | [Mahmud0808/ColorBlendr](https://github.com/Mahmud0808/ColorBlendr) |
| **Neo Backup** | Root | Audited open-source full app + data + split APK + permission backup utility (modern spiritual successor to Titanium Backup). | [NeoApplications/Neo-Backup](https://github.com/NeoApplications/Neo-Backup) |
| **BindHosts** | Root (`KSU / APatch / Magisk`) | Ultra-lightweight WebUI systemless `/etc/hosts` ad-blocking module designed specifically for KernelSU/APatch stealth unmounting. | [bindhosts/bindhosts](https://github.com/bindhosts/bindhosts) |
| **Re-Malwack** | Root (`KSU / APatch / Magisk`) | Fast WebUI-managed hosts ad, tracker, and malware blocker with scheduled list updates and custom allowlisting. | [ZG089/Re-Malwack](https://github.com/ZG089/Re-Malwack) |
| **Zygisk-Detach** | Root + Zygisk | Detaches root-mounted ReVanced apps from Google Play Store so Play never silently overwrites them. | [j-hc/zygisk-detach](https://github.com/j-hc/zygisk-detach) |
| **UpdateLocker** | Root + LSPosed | Blocks Google Play Store and Aurora Store from auto-updating specific apps you want pinned. | [Xposed-Modules-Repo/UpdateLocker](https://github.com/Xposed-Modules-Repo/ru.mike.updatelocker) |
| **CorePatch** | Root + LSPosed | Disables APK signature checks so you can downgrade apps without wiping data or install differently signed builds cleanly. | [LSPosed/CorePatch](https://github.com/LSPosed/CorePatch) |
| **DisableFlagSecure** | Root + LSPosed | Restores screenshot and screen-recording capability inside apps that arbitrarily enforce `FLAG_SECURE`. | [LSPosed/DisableFlagSecure](https://github.com/LSPosed/DisableFlagSecure) |
| **XPL-EX (XPrivacyLua Extended)** | Root + LSPosed | Active successor to `XPrivacyLua` feeding realistic fake/empty data (contacts, location, device IDs) to nosy apps without crashes. | [0bbedCode/XPL-EX](https://github.com/0bbedCode/XPL-EX) |
| **NoStorageRestrict** | Root + LSPosed | Removes Android 11–17's SAF Scoped Storage block on selecting `/Android/data` and `/Android/obb` folders. | [DanGLVK/NoStorageRestrict](https://github.com/DanGLVK/NoStorageRestrict) |
| **ChromeXt** | Root + LSPosed | Injects UserScripts (Tampermonkey/Violentmonkey), DevTools, and cosmetic filters into stock Chromium Android browsers. | [JingMatrix/ChromeXt](https://github.com/JingMatrix/ChromeXt) |
| **AlwaysTrustUserCerts** | Root (`Android 14–17 APEX`) | Automatically moves user-installed proxy CA certificates into Android's System CA store for HTTPS debugging. | [NVISOsecurity/AlwaysTrustUserCerts](https://github.com/NVISOsecurity/AlwaysTrustUserCerts) |
| **MSD (Mass Storage Device)** | Root (`USB configfs`) | Turns your rooted Android phone into a bootable USB flash drive / virtual CD-ROM to boot Linux or Windows ISOs on PCs. | [chenxiaolong/MSD](https://github.com/chenxiaolong/MSD) |
| **Smartspacer** | Stock / Shizuku / Root | Upgrades Pixel *At a Glance* (or brings it to any launcher) with modular plugins, widgets, and smart complications. | [KieronQuinn/Smartspacer](https://github.com/KieronQuinn/Smartspacer) |
| **Tap, Tap** | Stock / Shizuku | Ports Pixel's double/triple back-tap hardware gesture engine to any ARM64 Android phone. | [KieronQuinn/TapTap](https://github.com/KieronQuinn/TapTap) |
| **Ambient Music Mod** | Root / Shizuku | Ports Google Pixel's offline *Now Playing* song-recognition engine and lockscreen widget to non-Pixel devices. | [KieronQuinn/AmbientMusicMod](https://github.com/KieronQuinn/AmbientMusicMod) |
| **Pixel Launcher Mods** | Root | Adds custom icon packs, hidden apps, and widget customization directly to stock Google Pixel Launcher. | [KieronQuinn/PixelLauncherMods](https://github.com/KieronQuinn/PixelLauncherMods) |
| **YAMF** | Root + LSPosed | Launches any Android app in resizable floating desktop-style multi-windows over virtual displays. | [duzhaokun123/YAMF](https://github.com/duzhaokun123/YAMF) |
| **RSAF (rclone SAF)** | Stock / Root | Mounts 40+ `rclone` cloud & network remotes (S3, WebDAV, SFTP, Drive) directly inside Android's native file picker. | [chenxiaolong/RSAF](https://github.com/chenxiaolong/RSAF) |
| **Custota** | Root System App | Installs custom `avbroot`-signed or self-hosted A/B OTA updates cleanly from Android Settings. | [chenxiaolong/Custota](https://github.com/chenxiaolong/Custota) |

### Classic Xposed Hall of Fame (Historical Legends)

| Classic Module | Era | Why It Shaped Android History | Modern 2026 Equivalent |
|---|---|---|---|
| **Xposed Framework (`rovo89`)** | `Android 4.0 – 8.1` | Invented runtime Android hooking without recompiling ROMs ([rovo89/Xposed](https://github.com/rovo89/Xposed)). | **LSPosed (v2.x)** / **Vector** |
| **GravityBox** | `Android 4.1 – 11` | Turned stock AOSP into a full Custom ROM on demand ([GravityBox](https://github.com/GravityBox/GravityBox)). | **Iconify** / **crDroid** |
| **Greenify & Amplify** | `Android 4.0 – 10` | Pioneered app hibernation and wakelock control before Android Doze existed. | **Hail** / **TSBattery** |
| **XPrivacyLua (`M66B`)** | `Android 6 – 12` | Legendary fake-data privacy firewall feeding clean dummy data to intrusive apps ([M66B/XPrivacyLua](https://github.com/M66B/XPrivacyLua)). | **XPL-EX** / **GrapheneOS Scopes** |
| **Universal SafetyNet Fix (`kdrag0n`)** | `Android 8 – 13` | Pioneered hardware-attestation fallback during the SafetyNet era ([kdrag0n/safetynet-fix](https://github.com/kdrag0n/safetynet-fix)). | **PlayIntegrityFork** + **TrickyStore** |

---

## 10 · Emulation, Windows PC Gaming, Turnip Drivers & Streaming

> **Full Deep Dive:** [Chapter 09 — Complete Console Emulators, Winlator/Turnip Tuning, Frontends & Game Streaming Bible](docs/09-EMULATION-GAMING-AND-PC-PORTS.md)

| Emulator / Tool | Platform / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| <img src="assets/icons/retroarch.png" width="18" height="18" valign="middle" /> &nbsp;**RetroArch** | Multi-System (`50+ cores`, Stock) | Power-user all-in-one libretro frontend with run-ahead latency reduction, CRT shaders, RetroAchievements, and Netplay. | [retroarch.com](https://www.retroarch.com/) · [libretro/RetroArch](https://github.com/libretro/RetroArch) |
| **Lemuroid** | Multi-System (Stock) | Clean, zero-setup Material Design libretro frontend with automatic core downloads and cloud save sync. | [Swordfish90/Lemuroid](https://github.com/Swordfish90/Lemuroid) |
| <img src="assets/icons/duckstation.png" width="18" height="18" valign="middle" /> &nbsp;**DuckStation** | PlayStation 1 (Stock) | Best-in-class PS1 emulator featuring PGXP geometry correction, widescreen hacks, high-res upscaling, and RetroAchievements. | [stenzek/duckstation](https://github.com/stenzek/duckstation) |
| **Flycast** | Dreamcast / NAOMI (Stock) | Fast, accurate open-source Sega Dreamcast & arcade emulator with Vulkan renderer, HD textures, and rollback netplay. | [flyinghead/flycast](https://github.com/flyinghead/flycast) |
| **melonDS Android** | Nintendo DS / DSi (Stock) | Accurate open-source Nintendo DS emulator featuring RetroAchievements, custom dual-screen layouts, and DSi support. | [rafaelvcaetano/melonDS-android](https://github.com/rafaelvcaetano/melonDS-android) |
| <img src="assets/icons/ppsspp.png" width="18" height="18" valign="middle" /> &nbsp;**PPSSPP** | PlayStation Portable (Stock) | Ultra-fast open-source PSP emulator running nearly the entire PSP catalog at 4×–10× native resolution even on entry-level phones. | [ppsspp.org](https://www.ppsspp.org/) · [hrydgard/ppsspp](https://github.com/hrydgard/ppsspp) |
| <img src="assets/icons/dolphin.png" width="18" height="18" valign="middle" /> &nbsp;**Dolphin Emulator** | GameCube & Wii (Stock) | Gold-standard GameCube & Wii emulator supporting custom Mesa Turnip GPU drivers, HD texture packs, and motion-control mapping. | [dolphin-emu.org](https://dolphin-emu.org/) · [dolphin-emu/dolphin](https://github.com/dolphin-emu/dolphin) |
| <img src="assets/icons/azahar.png" width="18" height="18" valign="middle" /> &nbsp;**Azahar** | Nintendo 3DS (Stock) | **2026 3DS Gold Standard.** Open-source successor unifying Lime3DS & PabloMK7 Citra with Vulkan and Adreno Turnip support. | [azahar-emu.org](https://azahar-emu.org/) · [azahar-emu/azahar](https://github.com/azahar-emu/azahar) |
| **NetherSX2** | PlayStation 2 (Stock) | Clean community patcher removing ads and restoring frontend launcher support + GameDB fixes on top of final `AetherSX2`. | [Trixarian/NetherSX2-patch](https://github.com/Trixarian/NetherSX2-patch) |
| **ARMSX2** | PlayStation 2 (Stock) | Emerging 2025–2026 open-source ARM64 PS2 emulator (`2.9k+` stars) rebuilding open-source Android PS2 emulation from scratch. | [ARMSX2/ARMSX2](https://github.com/ARMSX2/ARMSX2) |
| **Cemu Android** | Nintendo Wii U (Stock) | Official Android port of the open-source Wii U emulator supporting Vulkan and custom Adreno Turnip drivers. | [SSimco/Cemu](https://github.com/SSimco/Cemu) |
| **Vita3K Android** | PlayStation Vita (Stock) | The only functional open-source PS Vita emulator for Android, with Vulkan and custom Turnip driver support. | [vita3k.org](https://vita3k.org/) · [Vita3K/Vita3K-Android](https://github.com/Vita3K/Vita3K-Android) |
| **Eden / Citron / Sudachi** | Nintendo Switch (Snapdragon + Turnip) | Active 2025–2026 community Switch emulation forks continuing optimization and Turnip driver support on flagship Android devices. | [eden-emu.dev](https://eden-emu.dev/) · [r/EmulationOnAndroid](https://www.reddit.com/r/EmulationOnAndroid/) |
| **RPCSX UI Android & aPS3e** | PlayStation 3 (Experimental) | Pioneering open-source experimental PS3 emulators bringing early PlayStation 3 emulation to high-RAM ARM64 Android flagships. | [RPCSX/rpcsx-ui-android](https://github.com/RPCSX/rpcsx-ui-android) · [aenu1/aps3e](https://github.com/aenu1/aps3e) |
| <img src="assets/icons/winlator.png" width="18" height="18" valign="middle" /> &nbsp;**Winlator** | Windows x86/x64 PC (Stock) | Runs DRM-free desktop Windows PC games natively on Android via Wine, Box64, DXVK/VKD3D, and Mesa Turnip drivers. | [brunodev85/winlator](https://github.com/brunodev85/winlator) |
| **GameNative** | Windows / Steam PC (Stock) | Open-source Steam-integrated Android container runner launching your legal Steam library directly on Android with Proton/Box64/Turnip. | [utkarshdalal/GameNative](https://github.com/utkarshdalal/GameNative) |
| **Mesa Turnip Adreno Drivers** | Snapdragon Adreno 6xx/7xx | Open-source Freedreno Vulkan drivers loadable inside emulators (no root!) to fix rendering glitches and boost FPS over stock Qualcomm drivers. | [K11MCH1/AdrenoToolsDrivers](https://github.com/K11MCH1/AdrenoToolsDrivers) |
| **ES-DE (EmulationStation)** | Console Frontend (Paid, FOSS) | Gold-standard console frontend featuring rich box-art themes, video previews, built-in scraper, and standalone emulator launchers. | [es-de.org](https://es-de.org/) |
| **Daijishō** | Console Frontend (Free) | Hugely popular zero-cost Android retro frontend with platform wallpapers, RetroAchievements dashboard, and clean folder scraping. | [TapiocaFox/Daijishou](https://github.com/TapiocaFox/Daijishou) |
| **Pegasus Frontend** | Console Frontend (FOSS) | Ultra-fast, lightweight Qt-based multi-platform frontend supporting custom QML themes. | [mmatyas/pegasus-frontend](https://github.com/mmatyas/pegasus-frontend) |
| **Apollo + Artemis** | PC → Android / TV Streaming | **2026 Streaming Gold Standard:** Sunshine/Moonlight fork with automatic Virtual Display matching (`120 Hz` / exact aspect ratio, no dummy plug). | [ClassicOldSong/Apollo](https://github.com/ClassicOldSong/Apollo) · [Artemis](https://github.com/ClassicOldSong/moonlight-android) |
| **Sunshine + Moonlight** | PC → Android / TV Streaming | Battle-tested upstream open-source GameStream host & client supporting NVIDIA, AMD, and Intel GPUs. | [SunshineStream/Sunshine](https://github.com/SunshineStream/Sunshine) · [Moonlight](https://github.com/moonlight-stream/moonlight-android) |
| **Chiaki-NG** | PS4 / PS5 → Android Streaming | Open-source PlayStation Remote Play client supporting DualSense haptics, HDR, high bitrates, and any controller. | [chiaki-ng/chiaki-ng](https://github.com/chiaki-ng/chiaki-ng) |
| **Amethyst (Android)** | Minecraft Java (Stock) | Actively maintained open-source successor to archived `PojavLauncher`, running modded Minecraft: Java Edition (Fabric/Forge/Sodium) natively. | [AngelAuraMC/Amethyst-Android](https://github.com/AngelAuraMC/Amethyst-Android) |
| **Zalith Launcher 2** | Minecraft Java (Stock) | Polished, actively developed Minecraft Java Android launcher (`2.4k+` stars) with built-in modpack installer and renderer controls. | [ZalithLauncher/ZalithLauncher2](https://github.com/ZalithLauncher/ZalithLauncher2) |

---

## 11 · Daily-Driver FOSS Media, Manga, Books, Security & Power Apps

> **Full Deep Dive:** [Chapter 10 — Complete Daily-Driver FOSS Suite, Fossify Replacements & Power Utilities](docs/10-FOSS-MEDIA-MANGA-BOOKS-AND-POWER-APPS.md)

| App | Category / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| <img src="assets/icons/mihon.png" width="18" height="18" valign="middle" /> &nbsp;**Mihon** | Manga / Comics (Stock) | Flagship open-source Tachiyomi successor for local CBZ/CBR and modular extension manga reading with AniList/MAL tracking. | [mihon.app](https://mihon.app/) · [mihonapp/mihon](https://github.com/mihonapp/mihon) |
| **Komikku** | Manga / Comics (Stock) | Feature-rich Mihon fork adding dynamic cover themes, smart double-page spread cropping, and recommendation enhancements. | [komikku-app/komikku](https://github.com/komikku-app/komikku) |
| **Anikku & Animetail** | Anime + Manga (Stock) | Active open-source forks continuing development after upstream `Aniyomi` archived. | [komikku-app/anikku](https://github.com/komikku-app/anikku) · [Animetailapp/Animetail](https://github.com/Animetailapp/Animetail) |
| **CloudStream** | Media Hub (Stock / TV) | Zero-ad open-source streaming hub supporting modular user-installed repositories, custom ExoPlayer subtitles, and AniList sync. | [recloudstream/cloudstream](https://github.com/recloudstream/cloudstream) |
| **Stremio** | Media Hub (Stock / TV) | Cross-platform media center organizing movies, TV shows, and community add-ons with instant cloud watch-progress sync. | [stremio.com](https://www.stremio.com/) |
| <img src="assets/icons/jellyfin.png" width="18" height="18" valign="middle" /> &nbsp;**Jellyfin Android** | Self-Hosted Media (Stock) | Official 100% open-source client for your self-hosted Jellyfin media server with zero subscription paywalls. | [jellyfin/jellyfin-android](https://github.com/jellyfin/jellyfin-android) |
| **Findroid** | Self-Hosted Media (Stock) | Snappy native Kotlin third-party Jellyfin client adding offline downloads, `mpv` playback engine, and Material 3 design. | [jarnedemeulemeester/findroid](https://github.com/jarnedemeulemeester/findroid) |
| **mpv-android** | Video Player (Stock) | Mobile port of desktop `mpv` offering unmatched `ASS/SSA` anime subtitle rendering and customizable `mpv.conf` playback. | [mpv-android/mpv-android](https://github.com/mpv-android/mpv-android) |
| **Nova Video Player** | Video Player (Stock / TV) | Open-source video player automatically scraping movie posters, streaming SMB/SFTP/WebDAV NAS shares, and fetching subtitles. | [nova-video-player/aos-AVP](https://github.com/nova-video-player/aos-AVP) |
| **VLC for Android** | Video Player (Stock / TV) | Battle-tested universal open-source media player handling virtually every codec, DVD ISO, and network stream ever made. | [videolan/vlc-android](https://github.com/videolan/vlc-android) |
| **LibreTorrent** | Torrents (Stock) | Clean, ad-free open-source BitTorrent client with DHT, sequential streaming, RSS feeds, and VPN/proxy binding. | [proninyaroslav/libretorrent](https://github.com/proninyaroslav/libretorrent) |
| **AntennaPod** | Podcasts (Stock) | Gold-standard open-source podcast player featuring silence trimming, variable speed, chapter markers, and OPML export. | [AntennaPod/AntennaPod](https://github.com/AntennaPod/AntennaPod) |
| **KOReader** | E-Books & PDFs (Stock / E-Ink) | Power-user FOSS EPUB/PDF/DjVu reader with smart PDF column reflow, margin auto-crop, and E-Ink optimization. | [koreader/koreader](https://github.com/koreader/koreader) |
| **Librera Reader** | E-Books & PDFs (Stock) | Feature-rich open-source reader with hands-free auto-scroll, text-to-speech, and OPDS book server support. | [foobnix/LibreraReader](https://github.com/foobnix/LibreraReader) |
| <img src="assets/icons/termux.png" width="18" height="18" valign="middle" /> &nbsp;**Termux** | Linux Terminal (Stock) | Full native Linux shell (`pkg`/`apt`), Python/Node/Git/SSH, `proot-distro` Linux containers, and `Termux:X11` desktops without root. | [termux/termux-app](https://github.com/termux/termux-app) |
| **Material Files** | File Manager (Stock / Root) | Crisp open-source Material file manager supporting SFTP, SMB, WebDAV, FTP server mode, archive browsing, and root. | [zhanghai/MaterialFiles](https://github.com/zhanghai/MaterialFiles) |
| **MiXplorer** | File Manager (Stock / Root) | Legendary XDA dual-pane power file manager supporting cloud drives, SQLite/APK editing, archive inspection, and root. | [XDA MiXplorer](https://xdaforums.com/t/app-2-2-mixplorer-v6-x-released-fully-featured-file-manager.1523691/) |
| <img src="assets/icons/bitwarden.png" width="18" height="18" valign="middle" /> &nbsp;**Bitwarden** | Password Manager (Stock) | Audited open-source cross-platform password & passkey manager with seamless Android autofill and optional `Vaultwarden` self-hosting. | [bitwarden/android](https://github.com/bitwarden/android) |
| **KeePassDX** | Password Manager (Stock) | Best-in-class offline open-source `.kdbx` KeePass vault supporting YubiKey hardware keys, passkeys, and biometrics. | [Kunzisoft/KeePassDX](https://github.com/Kunzisoft/KeePassDX) |
| **Ente Auth** | 2FA Authenticator (Stock) | Open-source end-to-end encrypted TOTP authenticator with cross-device cloud sync, offline mode, and open exports. | [ente/ente](https://github.com/ente/ente) |
| **Aegis Authenticator** | 2FA Authenticator (Stock) | Audited offline-first FOSS 2FA vault supporting automatic encrypted local backups and custom icon packs. | [beemdevelopment/Aegis](https://github.com/beemdevelopment/Aegis) |
| <img src="assets/icons/localsend.png" width="18" height="18" valign="middle" /> &nbsp;**LocalSend** | LAN File Sharing (Stock / TV) | Open-source cross-platform AirDrop replacement transferring files/text across Android, Windows, macOS, Linux, iOS, and TV with zero cloud. | [localsend/localsend](https://github.com/localsend/localsend) |
| <img src="assets/icons/syncthing.png" width="18" height="18" valign="middle" /> &nbsp;**Syncthing-Fork** | P2P Folder Sync (Stock) | Actively maintained continuous peer-to-peer folder sync for photos, Obsidian vaults, KeePass databases, and emulator saves. | [researchxxl/syncthing-android](https://github.com/researchxxl/syncthing-android) |
| **KDE Connect** | Desktop Integration (Stock) | Deep phone-to-PC integration: shared clipboard, notification mirroring, SMS replies from PC, media remote, and file transfer. | [KDE/kdeconnect-android](https://github.com/KDE/kdeconnect-android) |
| **FUTO Keyboard** | Keyboard (Stock) | Zero-internet-permission open-source keyboard featuring offline neural voice typing (Whisper) and glide typing. | [futo-org/android-keyboard](https://github.com/futo-org/android-keyboard) |
| **HeliBoard** | Keyboard (Stock) | Highly customizable open-source AOSP keyboard fork (`6.9k+` stars) with clipboard history, custom themes, and zero telemetry. | [HeliBorg/HeliBoard](https://github.com/HeliBorg/HeliBoard) |
| **Lawnchair** | Launcher (Stock) | Clean, open-source Pixel-style launcher supporting icon packs, custom grids, and Material You polish. | [LawnchairLauncher/lawnchair](https://github.com/LawnchairLauncher/lawnchair) |
| **Kvaesitso** | Launcher (Stock) | Search-first open-source launcher combining local file search, contacts, calendar, and minimalist vertical widgets. | [MM2-0/Kvaesitso](https://github.com/MM2-0/Kvaesitso) |
| **Niagara Launcher** | Launcher (Stock, freemium) | Ergonomic one-handed minimalist alphabetical launcher engineered for clean focus on large modern phones. | [niagaralauncher.app](https://niagaralauncher.app/) |
| **Breezy Weather** | Weather (Stock) | Gorgeous Material You open-source weather app supporting Open-Meteo, MET Norway, air quality, and animated widgets. | [breezy-weather/breezy-weather](https://github.com/breezy-weather/breezy-weather) |
| **Signal & Molly** | Encrypted Messaging (Stock) | Audited E2EE messaging (`Molly` is a hardened Signal fork adding passphrase database encryption and Tor routing). | [signalapp/Signal-Android](https://github.com/signalapp/Signal-Android) · [mollyim/mollyim-android](https://github.com/mollyim/mollyim-android) |
| **Element X** | Matrix Chat (Stock) | Ultra-fast next-gen open-source federated Matrix messenger built in Rust/Kotlin. | [element-hq/element-x-android](https://github.com/element-hq/element-x-android) |
| **Thunderbird for Android** | Email Client (Stock) | Official open-source successor to K-9 Mail supporting multi-account IMAP/POP3/JMAP and OpenPGP encryption. | [thunderbird/thunderbird-android](https://github.com/thunderbird/thunderbird-android) |
| **FairEmail** | Privacy Email (Stock) | Ultra-hardened open-source email client by `M66B` stripping remote tracking pixels, phishing links, and HTML bloat. | [M66B/FairEmail](https://github.com/M66B/FairEmail) |
| **CoMaps & Organic Maps** | Offline Maps (Stock) | Fast, zero-tracking offline OpenStreetMap turn-by-turn navigation (`CoMaps` is the community-governed fork of `Organic Maps`). | [CoMaps/comaps](https://github.com/CoMaps/comaps) · [organicmaps/organicmaps](https://github.com/organicmaps/organicmaps) |
| **Markor & Joplin** | Notes & Markdown (Stock) | Offline local-file Markdown editor (`Markor`) and full E2EE multi-device notebook app (`Joplin`). | [gsantner/markor](https://github.com/gsantner/markor) · [laurent22/joplin](https://github.com/laurent22/joplin) |
| **Fossify Gallery** | Photo Gallery (Stock) | Ad-free, offline open-source gallery with built-in photo editor, hidden folders, and zero internet permission. | [FossifyOrg/Gallery](https://github.com/FossifyOrg/Gallery) |
| **Fossify Contacts, Phone & Messages** | Core Comms (Stock) | Clean Material You open-source replacements for stock Google Contacts, Dialer, and SMS (`QUIK` is another great FOSS SMS option). | [FossifyOrg](https://github.com/FossifyOrg/General-Discussion) · [quik-sms/quik](https://github.com/quik-sms/quik) |
| **Fossify Calendar, Notes, Clock & Music** | Core Utilities (Stock) | Complete zero-tracking offline FOSS suite replacing bloated OEM system utilities. | [Calendar](https://github.com/FossifyOrg/Calendar) · [Notes](https://github.com/FossifyOrg/Notes) · [Clock](https://github.com/FossifyOrg/Clock) · [Music-Player](https://github.com/FossifyOrg/Music-Player) |

---

## 12 · System-Wide Ad-Blocking, Private DNS, Privacy & Networking

> **Full Deep Dive:** [Chapter 11 — Native Private DNS Setup, HaGeZi/OISD Blocklists, RethinkDNS, VPNs & Hardened Browsers](docs/11-ADBLOCKING-DNS-PRIVACY-AND-NETWORKING.md)

### 15-Second Zero-App Ad-Blocking (Native Private DNS — `Android 9–17`)
Open **Settings → Network & internet → Private DNS → Private DNS provider hostname** and enter one of these encrypted DNS-over-TLS (DoT) hostnames (zero apps, zero battery drain, VPN slot stays free!):

| DNS Provider / Blocklist | DoT Hostname / Usage | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| **AdGuard DNS** | `dns.adguard-dns.com` | Plug-and-play zero-account ad & tracker blocking (optional free dashboard for custom filter lists). | [adguard-dns.io](https://adguard-dns.io/) |
| **Mullvad DNS** | `base.dns.mullvad.net` | Zero-logging Swedish privacy DNS blocking ads, trackers, and malware with zero account required. | [mullvad.net/dns](https://mullvad.net/en/help/dns-over-https-and-dns-over-tls) |
| **NextDNS** | `<your-id>.dns.nextdns.io` | Power-user favorite (300k free queries/mo) with live logs, per-device profiles, and one-click HaGeZi/OISD blocklists. | [nextdns.io](https://nextdns.io/) |
| **Control D** | `p2.freedns.controld.com` *(or custom)* | Customizable modern DNS with native HaGeZi/OISD filters and granular per-service routing rules. | [controld.com](https://controld.com/) |
| **HaGeZi & OISD Blocklists** | *(Enable inside NextDNS / Control D / RethinkDNS / AdAway)* | The 2026 gold-standard curated blocklists (`HaGeZi Multi Pro` + `TIF`, and zero-breakage `OISD`). | [hagezi/dns-blocklists](https://github.com/hagezi/dns-blocklists) · [sjhgvr/oisd](https://github.com/sjhgvr/oisd) |

### Firewalls, Ad-Blockers, VPNs, Browsers & Packet Analyzers

| Tool | Requirement / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| <img src="assets/icons/rethinkdns.png" width="18" height="18" valign="middle" /> &nbsp;**RethinkDNS** | Stock Android (Local VPN) | All-in-one FOSS firewall, DNS ad-blocker, **WireGuard VPN chainer**, Tor router, and live per-app network logger. | [celzero/rethink-app](https://github.com/celzero/rethink-app) |
| <img src="assets/icons/adaway.png" width="18" height="18" valign="middle" /> &nbsp;**AdAway** | Root (Hosts) or Stock (Local VPN) | Classic open-source hosts-based ad-blocker running systemlessly with zero VPN slot usage on rooted devices. | [AdAway/AdAway](https://github.com/AdAway/AdAway) |
| **NetGuard** | Stock Android (Local VPN) | Battle-tested open-source no-root firewall letting you block Wi-Fi or mobile data individually per app. | [M66B/NetGuard](https://github.com/M66B/NetGuard) |
| **TrackerControl** | Stock Android (Local VPN) | Exposes and selectively blocks hidden third-party tracking SDKs inside every installed Android app. | [TrackerControl](https://github.com/TrackerControl/tracker-control-android) |
| <img src="assets/icons/tailscale.png" width="18" height="18" valign="middle" /> &nbsp;**Tailscale** | Stock Android / TV | Zero-config WireGuard mesh VPN securely linking your phone to your home NAS, Jellyfin, Pi-hole, or Apollo gaming PC from anywhere. | [tailscale/tailscale-android](https://github.com/tailscale/tailscale-android) |
| <img src="assets/icons/wireguard.png" width="18" height="18" valign="middle" /> &nbsp;**WireGuard** | Stock / Root | Fast, minimal official WireGuard VPN client with per-app split tunneling and kernel-module acceleration when rooted. | [WireGuard/wireguard-android](https://github.com/WireGuard/wireguard-android) |
| **Orbot** | Stock Android | Official Guardian Project Tor proxy routing chosen apps or your whole device through Tor with Snowflake bridges. | [guardianproject/orbot-android](https://github.com/guardianproject/orbot-android) |
| <img src="assets/icons/ironfox.png" width="18" height="18" valign="middle" /> &nbsp;**IronFox** | Stock Android | **2026 Hardened Firefox Gold Standard** (succeeds Mull): strips Mozilla telemetry, hardens defaults, and runs full `uBlock Origin`. | [ironfox-oss/IronFox](https://github.com/ironfox-oss/IronFox) |
| **Firefox for Android** | Stock Android | Official Mozilla browser — the only mainstream mobile browser supporting full desktop **`uBlock Origin`**, SponsorBlock, and Dark Reader. | [mozilla.org/firefox](https://www.mozilla.org/en-US/firefox/browsers/mobile/android/) |
| **Cromite** | Stock Android | Hardened open-source Chromium fork (successor to Bromite) with built-in ad-blocking, anti-fingerprinting, and UserScripts. | [uazo/cromite](https://github.com/uazo/cromite) |
| **Brave Browser** | Stock Android | Fast Chromium browser with strong built-in Brave Shields ad-blocking and background YouTube audio playback. | [brave/brave-browser](https://github.com/brave/brave-browser) |
| **ProxyPin** | Stock Android / Desktop | Open-source cross-platform HTTP/HTTPS MITM traffic capture & request rewriter with QR-code pairing. | [wanghongenpin/proxypin](https://github.com/wanghongenpin/proxypin) |
| **PCAPdroid** | Stock / Root | Open-source live packet sniffer inspecting every IP, SNI, and DNS query leaving your apps with Wireshark `.pcap` export. | [emanuele-f/PCAPdroid](https://github.com/emanuele-f/PCAPdroid) |

---

## 13 · Android TV, Google TV, Tablets & Samsung DeX

> **Full Deep Dive:** [Chapter 12 — 10-Minute Google TV Ad-Free Cleanup, ADB Private DNS on TV & Tablet/DeX Workflows](docs/12-ANDROID-TV-GOOGLE-TV-AND-TABLETS.md)

| App / Utility | Requirement / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| **Projectivy Launcher** | Android TV / Google TV | Replaces Google TV's ad-filled home screen with a blazing-fast, minimalist, ad-free dashboard featuring built-in Accessibility launcher override. | [spocky/miproja1](https://github.com/spocky/miproja1) |
| <img src="assets/icons/smarttube.png" width="18" height="18" valign="middle" /> &nbsp;**SmartTube** | Android TV / Google TV | Essential open-source ad-free YouTube TV client with SponsorBlock, Return YouTube Dislike, 4K60 HDR/AV1, and Auto Frame Rate switching. | [yuliskov/SmartTube](https://github.com/yuliskov/SmartTube) |
| **TiviMate** | Android TV / Google TV | Cable-box-grade IPTV player for your own legal M3U/Xtream playlists with multi-view, EPG guide, and instant channel zapping. | [tivimate.com](https://tivimate.com/) |
| <img src="assets/icons/kodi.png" width="18" height="18" valign="middle" /> &nbsp;**Kodi** | Android TV / Tablets | Open-source home theater powerhouse supporting Dolby Vision/Atmos passthrough, NAS libraries, custom skins, and Python add-ons. | [kodi.tv](https://kodi.tv/) · [xbmc/xbmc](https://github.com/xbmc/xbmc) |
| <img src="assets/icons/jellyfin.png" width="18" height="18" valign="middle" /> &nbsp;**Jellyfin for Android TV** | Android TV / Google TV | Official 100% free self-hosted Jellyfin TV client with direct-play HDR and customizable subtitles. | [jellyfin/jellyfin-androidtv](https://github.com/jellyfin/jellyfin-androidtv) |
| **Stremio** | Android TV / Google TV | Cross-device media center with native D-pad UI syncing your library and add-ons across phone, PC, and TV. | [stremio.com](https://www.stremio.com/) |
| **Nova Video Player** | Android TV / Google TV | Open-source TV video player scraping posters, streaming SMB/SFTP/UPnP NAS libraries, and auto-downloading subtitles. | [nova-video-player/aos-AVP](https://github.com/nova-video-player/aos-AVP) |
| **VLC for Android TV** | Android TV / Google TV | Rock-solid open-source fallback player for local USB drives, obscure codecs, and network streams. | [videolan/vlc-android](https://github.com/videolan/vlc-android) |
| **Downloader by AFTVnews** | Android TV Sideloading | Standard remote-friendly TV browser & numeric short-code APK downloader for sideloading without a PC. | [aftvnews.com/downloader](https://www.aftvnews.com/downloader/) |
| <img src="assets/icons/localsend.png" width="18" height="18" valign="middle" /> &nbsp;**LocalSend** | Android TV / Phone / PC | Instantly beam APKs, wallpapers, `.m3u` files, or videos from your phone/PC to your TV over local Wi-Fi. | [localsend/localsend](https://github.com/localsend/localsend) |
| **tvQuickActions Pro** | Android TV Remotes | Remap locked Netflix/Prime remote buttons to single/double/long-press shortcuts, radial menus, Auto Frame Rate, and mouse toggle. | [tvdevinfo.com/tvquickactions](https://tvdevinfo.com/tvquickactions/) |
| **Button Mapper** | Android TV Remotes | Simple, reliable remapper for assigning physical remote buttons to launch SmartTube, Projectivy, or Kodi. | [Google Play / Button Mapper](https://play.google.com/store/apps/details?id=flar2.homebutton) |
| **ADB TV & atvTools** | Phone → Android TV ADB | Debloat TV bloatware, sideload APKs, paste long URLs/passwords, and run ADB shell commands on your TV directly from your phone. | [adbtv.app](https://adbtv.app/) · [atvTools on Play](https://play.google.com/store/apps/details?id=dev.vodik7.atvtools) |
| **Aerial Views** | Android TV Screensaver | Open-source screensaver bringing Apple TV's stunning 4K HDR aerial drone flyovers with clock/weather overlays to Android TV. | [theothernt/AerialViews](https://github.com/theothernt/AerialViews) |

### Quick Google TV Ad-Free & Private DNS Commands (via ADB / `atvTools`)

```bash
adb connect <TV_IP>:5555
# 1. Enable system-wide Private DNS (hidden in Android TV settings UI!)
adb shell settings put global private_dns_mode hostname
adb shell settings put global private_dns_specifier dns.adguard-dns.com
# 2. Only AFTER setting Projectivy Launcher as default, disable stock ad-filled launcher:
adb shell pm disable-user --user 0 com.google.android.apps.tv.launcherx
# 3. Cut UI animations to 0.5x for instant D-pad responsiveness:
adb shell settings put global window_animation_scale 0.5
adb shell settings put global transition_animation_scale 0.5
adb shell settings put global animator_duration_scale 0.5
```

### Android Tablets & Samsung DeX Power Workflows

| Workflow | Recommended Stack | What It Unlocks |
|---|---|---|
| **Desktop Multi-Window Mode** | **Samsung DeX** (USB-C HDMI) or Android 15–17 **Desktop Windowing** | True resizable windows, taskbar, mouse right-click, and external 4K monitor output. |
| **Native Linux Workstation** | **Termux** + **`proot-distro`** (Debian/Ubuntu) + **Termux:X11** | Hardware-accelerated desktop VS Code, Firefox, GIMP, and LibreOffice right on your tablet. |
| **Wireless 120 Hz Second Monitor** | **Apollo Virtual Display + Artemis** | Ultra-low-latency wireless secondary display for Windows/macOS laptops. |
| **Manga, PDF & Retro Console** | **Mihon** (dual-page) + **KOReader** + **ES-DE / Dolphin / Winlator** | Large OLED screen + high thermal headroom for sustained reading and console emulation. |

---

## 14 · Developer Tooling, Termux Linux & Security Research

> **Full Deep Dive:** [Chapter 14 — Termux + X11 Desktop Setup, Static/Dynamic RE, Building AOSP/LineageOS & GKI Kernels](docs/14-DEVELOPER-TERMUX-AND-SECURITY-RESEARCH.md)

| Tool | Requirement / Scope | Plain-English Explanation | Direct Verified Link |
|---|---|---|---|
| **jadx (`jadx-gui`)** | PC (Windows / macOS / Linux) | Flagship open-source DEX-to-Java/Kotlin decompiler with full cross-referencing, manifest inspection, and resource decoding. | [skylot/jadx](https://github.com/skylot/jadx) |
| **Apktool** | PC (Windows / macOS / Linux) | Disassembles APKs into editable `smali` bytecode and decoded XML resources, then rebuilds APKs for clean re-signing. | [iBotPeaches/Apktool](https://github.com/iBotPeaches/Apktool) |
| **Frida** | Root (or Gadget) | Industry-standard JavaScript/TypeScript dynamic instrumentation toolkit hooking Java/ART and ARM64 native code live. | [frida.re](https://frida.re/) · [frida/frida](https://github.com/frida/frida) |
| **ZygiskFrida** | Root + Zygisk | Injects `frida-gadget` cleanly into selected target apps directly from Zygote without running a detectable `frida-server` daemon. | [lico-n/ZygiskFrida](https://github.com/lico-n/ZygiskFrida) |
| **Objection** | Python + Frida | Runtime mobile exploration CLI automating SSL pinning inspection, keystore analysis, SQLite inspection, and Activity launching. | [sensepost/objection](https://github.com/sensepost/objection) |
| **MT Manager** | Android On-Device | Power dual-pane on-device APK/DEX/ARSC editor with built-in smali syntax highlighting and one-tap APK re-signing. | [mt2.cn](https://mt2.cn/) |
| **LSPatch** | Android / PC (Non-Root) | Embeds open-source Xposed modules directly into target APKs for non-root hooking and testing. | [JingMatrix/LSPatch](https://github.com/JingMatrix/LSPatch) |
| **AnyKernel3** | Kernel Flashing | `osm0sis`'s universal flashable ZIP template used by custom Android kernel developers across devices. | [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3) |
| **Android Image Kitchen** | Boot Image Modding | `osm0sis`'s classic script suite for unpacking, inspecting, and repacking Android `boot.img` / `init_boot.img` ramdisks. | [osm0sis/Android-Image-Kitchen](https://github.com/osm0sis/Android-Image-Kitchen) |
| **proot-distro & Termux:X11** | Termux (Stock Android) | Runs full Debian/Ubuntu/Arch Linux userspaces and hardware-accelerated XFCE/KDE X11 desktops natively on phones and tablets. | [termux/proot-distro](https://github.com/termux/proot-distro) · [termux-x11](https://github.com/termux/termux-x11) |

### 60-Second Termux Linux Starter (Zero Root — Use GitHub/F-Droid Build!)

```bash
pkg update && pkg upgrade -y && termux-setup-storage
pkg install -y git curl openssh python nodejs-lts ffmpeg neovim proot-distro
proot-distro install debian && proot-distro login debian
```

---

## 15 · Bootloop Rescue, Unbricking, Safety & Legacy Android (`2.3–10`)

> **Full Deep Dives:** [Chapter 13 — Bootloop Rescue, Unbricking & Scam Red Flags](docs/13-TROUBLESHOOTING-UNBRICKING-AND-SAFETY.md) · [Chapter 15 — Vintage Android Revival Guide](docs/15-LEGACY-ANDROID-AND-COMMUNITIES.md)

### Emergency Rescue Cheat Sheet (Zero Data Loss)

| Emergency Situation | Instant Fix |
|---|---|
| **Magisk Module Bootloop** | Hold **`Volume Down`** during boot animation (Safe Mode disables all modules) — or run `adb wait-for-device shell magisk --remove-modules` over USB. |
| **KernelSU / KernelSU-Next Module Bootloop** | Press **`Volume Down` 3 times** during early boot logo (triggers Safe Mode and disables all modules cleanly). |
| **Bad Patched `init_boot.img` / `boot.img`** | Boot into `fastboot` and run `fastboot flash init_boot stock_init_boot.img` (or `boot` on Android ≤ 12 launch devices). |
| **Bad A/B OTA or Slot Corruption** | Check `fastboot getvar current-slot`, then flip to the working slot with `fastboot --set-active=a` (or `b`) and reboot. |
| **Play Integrity / Banking App Trigger** | Check `Key Attestation`, verify DenyList/umount + `Hide My Applist` + `PlayIntegrityFork` + `TrickyStore`, then wipe the banking app's cached data and reboot. |
| **Vintage Android (`≤ 7.1.1`) HTTPS Errors** | Install Let's Encrypt's **`ISRG Root X1`** (`isrgrootx1.pem`) certificate or browse using **Firefox/Fennec** (bundled NSS certs). |

### Best Second-Life Roles for Vintage Android Hardware (`Android 2.3 – 10`)

| Repurposed Role | Recommended Stack | Why It Works Great |
|---|---|---|
| **Offline Hi-Fi DAP / Podcast Player** | **Fossify Music Player** + **AntennaPod** + microSD | Older flagships (LG V-series, Xperia, older Galaxy) retain **3.5 mm jacks** and microSD expansion. |
| **Dedicated Retro Handheld** | **Lemuroid** / **RetroArch** / **PPSSPP** + clip-on controller | Even a 2018 Snapdragon 845 handles PS1, N64, Dreamcast, PSP, and GameCube smoothly. |
| **Smart Home Wall Dashboard** | **Fully Kiosk Browser** + Home Assistant + **ACC** (`60%` charge cap) | Zero-cost permanent control panel without risking battery swelling. |
| **Distraction-Free E-Book / Manga Reader** | **KOReader** + **Mihon** + **Syncthing-Fork** | Airplane-mode reading with multi-day standby battery life. |

### Scam & Malware Red Flags (Never Fall For These)
- **No "one-click root APK" works on Android 8–17:** `KingoRoot`, `KingRoot`, `iRoot`, `360Root`, and `OneClickRoot` are adware/spyware — real modern root requires an unlocked bootloader + `Magisk` / `KernelSU` / `APatch`.
- **Never download "pre-built ReVanced APKs" from random websites (`revanced.net`, `revanced.io`):** Only use official **[revanced.app](https://revanced.app/)** to patch your own verified APK locally.
- **Never download Magisk from `magiskmanager.com`:** The sole official source is **[topjohnwu/Magisk](https://github.com/topjohnwu/Magisk)**.
- **Always check unfamiliar APKs** against **[AppVerifier](https://github.com/soupslurpr/AppVerifier)**, **[VirusTotal](https://www.virustotal.com/)**, and **[Exodus Privacy](https://reports.exodus-privacy.eu.org/)** before installing.

---

## 16 · Communities, Subreddits, Wikis & Trackers

> **Full Deep Dive:** [Chapter 15 — Legacy Revival, Subreddits, XDA & Companion Trackers](docs/15-LEGACY-ANDROID-AND-COMMUNITIES.md)

| Community / Tracker | Focus | Direct Verified Link |
|---|---|---|
| **XDA Forums** | Device-specific Custom ROMs, kernels, bootloader guides, and unbrick threads | [xdaforums.com](https://xdaforums.com/) |
| **r/Android** | Mainstream Android OS news, AOSP releases, and Google platform policy updates | [reddit.com/r/Android](https://www.reddit.com/r/Android/) |
| **r/androidapps** | Power-user app discovery, launchers, utilities, and workflows | [reddit.com/r/androidapps](https://www.reddit.com/r/androidapps/) |
| **r/fossdroid** | 100% Free & Open-Source Android apps, F-Droid, IzzyOnDroid, and Obtainium | [reddit.com/r/fossdroid](https://www.reddit.com/r/fossdroid/) |
| **r/Magisk** | Magisk, KernelSU, APatch, Zygisk, LSPosed, root hiding & Play Integrity | [reddit.com/r/Magisk](https://www.reddit.com/r/Magisk/) |
| **r/LineageOS** | Official LineageOS builds, GApps/MicroG setup, and device support | [reddit.com/r/LineageOS](https://www.reddit.com/r/LineageOS/) |
| **r/GrapheneOS** | Hardened Pixel security, Sandboxed Google Play, and privacy scopes | [reddit.com/r/GrapheneOS](https://www.reddit.com/r/GrapheneOS/) |
| **r/revancedapp** | Official ReVanced Manager DIY patching help and patch updates | [reddit.com/r/revancedapp](https://www.reddit.com/r/revancedapp/) |
| **r/EmulationOnAndroid** | Dolphin, Azahar, NetherSX2, ARMSX2, Switch, RPCSX, Winlator & Turnip drivers | [reddit.com/r/EmulationOnAndroid](https://www.reddit.com/r/EmulationOnAndroid/) |
| **r/AndroidTV** | Projectivy Launcher, SmartTube, Kodi, Stremio & Google TV ADB debloating | [reddit.com/r/AndroidTV](https://www.reddit.com/r/AndroidTV/) |
| **r/degoogle** | Practical DeGoogling, MicroG, Work Profile isolation, and privacy setups | [reddit.com/r/degoogle](https://www.reddit.com/r/degoogle/) |
| **Awesome Shizuku** | Curated directory tracking 150+ Shizuku-powered non-root Android apps | [timschneeb/awesome-shizuku](https://github.com/timschneeb/awesome-shizuku) |
| **Awesome Android Root** | Community-maintained catalog of root managers, Zygisk modules, and LSPosed modules | [awesome-android-root](https://github.com/awesome-android-root/awesome-android-root) |
| **Android FOSS (`offa`)** | Long-running catalog of free and open-source Android applications | [offa/android-foss](https://github.com/offa/android-foss) |

---

<sub>**Disclaimer & License:** Maintained by [`ish4ra`](https://github.com/ish4ra) as an independent educational and open-source Android power-user reference (sister project to [`ish4ra/EverythingApplePro`](https://github.com/ish4ra/EverythingApplePro)). Android is a trademark of Google LLC; this project is not affiliated with Google or any device manufacturer. Unlocking bootloaders, rooting, and flashing firmware alter core device security models and carry risk — always maintain off-device backups first. Licensed under [MIT](LICENSE).</sub>