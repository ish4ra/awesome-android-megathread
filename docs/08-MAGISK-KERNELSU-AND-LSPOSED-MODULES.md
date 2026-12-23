<div align="center">

[← 07 Custom ROMs & DeGoogling](07-CUSTOM-ROMS-GSIS-AND-DEGOOGLING.md) · [Home](../README.md) · **08 Root & LSPosed Modules** · [09 Emulation & Gaming →](09-EMULATION-GAMING-AND-PC-PORTS.md)

</div>

# Chapter 08 — Curated Magisk, KernelSU, APatch & LSPosed Modules Directory (80+ Essential Modules)

A vetted directory of **80+ verified root, Zygisk, KernelSU/APatch, and LSPosed modules** organized by purpose — plus the **Classic Xposed Hall of Fame** honoring the modules that shaped Android history.

> [!TIP]
> **Module Managers:** Install and track module updates safely using **[MMRL](https://github.com/MMRLApp/MMRL)** (modern open-source multi-repo module manager supporting Magisk, KernelSU, and APatch) or your root manager's built-in module tab. Always check your root manager's safe-mode bootloop shortcut ([Chapter 13](13-TROUBLESHOOTING-UNBRICKING-AND-SAFETY.md)) before flashing system UI or hooking modules.

---

## Table of Contents

- [1. Root Managers, Zygisk & Module Management (10)](#1-root-managers-zygisk--module-management-10)
- [2. Root Hiding, Stealth & Play Integrity (10)](#2-root-hiding-stealth--play-integrity-10)
- [3. Audio Processing & Equalizers (5)](#3-audio-processing--equalizers-5)
- [4. Battery, Charging & Thermal Control (4)](#4-battery-charging--thermal-control-4)
- [5. Call Recording & Telephony (4)](#5-call-recording--telephony-4)
- [6. UI Customization, Launchers & System Tweaks (12)](#6-ui-customization-launchers--system-tweaks-12)
- [7. Backups, Package Management & Updates (10)](#7-backups-package-management--updates-10)
- [8. Hosts Ad-Blocking & Networking (6)](#8-hosts-ad-blocking--networking-6)
- [9. Privacy, Permissions & Security Bypass (10)](#9-privacy-permissions--security-bypass-10)
- [10. Security Research, Certificates & Reverse Engineering (6)](#10-security-research-certificates--reverse-engineering-6)
- [11. App-Specific LSPosed Enhancements (7)](#11-app-specific-lsposed-enhancements-7)
- [12. Classic Xposed Hall of Fame (Historical Legends)](#12-classic-xposed-hall-of-fame-historical-legends)

---

## 1. Root Managers, Zygisk & Module Management (10)

| # | Module / Tool | Type | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|---|
| 1 | <img src="../assets/icons/magisk.png" width="18" height="18" valign="middle" /> &nbsp;**Magisk** | Root Suite | Universal systemless root manager with built-in Zygisk, DenyList, and `magiskboot`. | [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk) |
| 2 | <img src="../assets/icons/kernelsu.png" width="18" height="18" valign="middle" /> &nbsp;**KernelSU** | Root Suite | Official GKI 2.0 kernel-space root manager with strict per-app `su` allowlisting and automatic module unmounting. | [tiann/KernelSU](https://github.com/tiann/KernelSU) |
| 3 | **KernelSU-Next** | Root Suite | Community KernelSU fork adding broad non-GKI backports, updated mount modes, and first-class SUSFS support. | [KernelSU-Next/KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) |
| 4 | **SukiSU-Nova** | Root Suite | KernelSU derivative combining SUSFS stealth with `.kpm` KernelPatch Module support (formerly SukiSU-Ultra). | [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) |
| 5 | <img src="../assets/icons/apatch.png" width="18" height="18" valign="middle" /> &nbsp;**APatch** | Root Suite | Binary kernel-patching root solution (`KernelPatch`) supporting both `.kpm` kernel modules and standard Android modules. | [bmax121/APatch](https://github.com/bmax121/APatch) |
| 6 | **Zygisk Next** | Root Module | Reference standalone Zygisk implementation for Magisk, KernelSU, and APatch (maintained at `Dr-TSNG/ZygiskNext` after `LSPosed/ZygiskNext` archived Nov 2026). | [Dr-TSNG/ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext) |
| 7 | **ReZygisk** | Root Module (FOSS) | Transparent, fully open-source standalone Zygisk implementation focused on stealth and broad compatibility. | [PerformanC/ReZygisk](https://github.com/PerformanC/ReZygisk) |
| 8 | **NeoZygisk** | Root Module (FOSS) | Ptrace-based Zygisk injection with automatic trace cleanup; pairs directly with `JingMatrix/Vector`. | [JingMatrix/NeoZygisk](https://github.com/JingMatrix/NeoZygisk) |
| 9 | <img src="../assets/icons/lsposed.png" width="18" height="18" valign="middle" /> &nbsp;**LSPosed (v2.x) / Vector** | Zygisk Framework | Modern ART Xposed hooking frameworks (`LSPosed/LSPosed` & `JingMatrix/Vector`) supporting Android 9–18 with scoped per-app hooks. | [LSPosed/LSPosed](https://github.com/LSPosed/LSPosed) · [JingMatrix/Vector](https://github.com/JingMatrix/Vector) |
| 10 | **MMRL** | Module Manager App | Modern open-source Magisk/KernelSU/APatch module repository browser, WebUI host, and update manager. | [MMRLApp/MMRL](https://github.com/MMRLApp/MMRL) |

---

## 2. Root Hiding, Stealth & Play Integrity (10)

| # | Module | Type | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|---|
| 11 | **PlayIntegrityFork** | Zygisk Module | `osm0sis`'s clean, actively maintained Play Integrity spoofing module with automated Pixel Beta fingerprint fetching (`autopif2.sh`). | [osm0sis/PlayIntegrityFork](https://github.com/osm0sis/PlayIntegrityFork) |
| 12 | **KOWX712/PlayIntegrityFix** | Zygisk Module | Actively updated PlayIntegrityFix continuation offering toggleable `spoofBuild` and `spoofProvider` flags for TrickyStore compatibility. | [KOWX712/PlayIntegrityFix](https://github.com/KOWX712/PlayIntegrityFix) |
| 13 | **TrickyStore** | Root Module | Intercepts KeyMint/KeyStore hardware attestation calls to spoof locked-bootloader state and attestation chains for targeted apps. | [5ec1cff/TrickyStore](https://github.com/5ec1cff/TrickyStore) |
| 14 | **Tricky-Addon** | WebUI Companion | Graphical manager for TrickyStore's `target.txt` app list and security patch configuration. | [KOWX712/Tricky-Addon-Update-Target-List](https://github.com/KOWX712/Tricky-Addon-Update-Target-List) |
| 15 | **Shamiko** | Zygisk Module | High-stealth hiding module by the LSPosed team concealing Magisk/Zygisk traces from apps on the DenyList without enabling Enforce DenyList. | [LSPosed/LSPosed.github.io](https://github.com/LSPosed/LSPosed.github.io/releases) |
| 16 | **Zygisk-Assistant** | Zygisk Module (FOSS) | Open-source root-hiding module designed to hide root traces across Magisk, KernelSU, and APatch. | [snake-4/Zygisk-Assistant](https://github.com/snake-4/Zygisk-Assistant) |
| 17 | **SUSFS (`susfs4ksu-module`)** | KernelSU Module | Userspace companion configuring kernel-level SUSFS VFS hiding (mounts, paths, `uname`, overlay traces) on SUSFS-enabled kernels. | [sidex15/susfs4ksu-module](https://github.com/sidex15/susfs4ksu-module) |
| 18 | **Hide My Applist (HMA)** | LSPosed Module | Prevents banking/anti-cheat apps from detecting installed root managers, LSPosed modules, or sideloaded tools via `PackageManager` APIs. | [Dr-TSNG/Hide-My-Applist](https://github.com/Dr-TSNG/Hide-My-Applist) |
| 19 | **HMAL (Hide My Applist Fork)** | LSPosed Module | Actively updated community fork of Hide My Applist addressing Android 15–17 `PackageManager` query edge cases. | [pumPCin/HMAL](https://github.com/pumPCin/HMAL) |
| 20 | **Key Attestation** | Diagnostic App | Inspects your exact TEE/StrongBox hardware attestation chain, verified boot state, and patch level for debugging Play Integrity. | [vvb2060/KeyAttestation](https://github.com/vvb2060/KeyAttestation) |

---

## 3. Audio Processing & Equalizers (5)

| # | Module | Type | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|---|
| 21 | **ViPER4Android FX (Open Source / RE)** | Root Module | Legendary system-wide audio DSP featuring convolver IRS profiles, dynamic bass, Viper Clarity, tube simulator, and multi-band EQ (legacy `WSTxda/ViperFX-RE-Releases` archived; community fork continues at `AndroidAudioMods`). | [AndroidAudioMods/ViPER4Android](https://github.com/AndroidAudioMods/ViPER4Android) · [ViperFX-RE Archive](https://github.com/WSTxda/ViperFX-RE-Releases) |
| 22 | **JamesDSP Manager (Root)** | Root Module | Open-source system-wide DSP engine with AutoEQ headphone profiles, EEL programmable audio scripts, dynamic range compression, and stereo widening. | [james34602/JamesDSPManager](https://github.com/james34602/JamesDSPManager) |
| 23 | **RootlessJamesDSP** | Stock / Shizuku | Non-root port of JamesDSP using Android's internal audio capture API (supports apps that allow audio capture). | [timschneeb/RootlessJamesDSP](https://github.com/timschneeb/RootlessJamesDSP) |
| 24 | **Audio Modification Library (AML)** | Root Module | Framework that automatically merges `audio_effects.conf` / `.xml` files so multiple audio mods (ViPER + JamesDSP + Dolby) coexist cleanly. | [Zackptg5 / MMRL Repo](https://github.com/MMRLApp/MMRL) |
| 25 | **Ambient Music Mod** | Root / Shizuku | Ports Google Pixel's offline *Now Playing* song recognition database and lockscreen display to non-Pixel Android phones. | [KieronQuinn/AmbientMusicMod](https://github.com/KieronQuinn/AmbientMusicMod) |

---

## 4. Battery, Charging & Thermal Control (4)

| # | Module | Type | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|---|
| 26 | **ACC (Advanced Charging Controller)** | Root Module | Extends lithium-ion battery lifespan by capping max charge percentage (e.g., 80%), enabling idle bypass charging while gaming, and throttling charge speed on high temperatures. | [VR-25/acc](https://github.com/VR-25/acc) |
| 27 | **AccA (ACC Frontend App)** | Root Companion | Clean Material GUI for configuring `ACC` charging profiles, temperature limits, and schedules without touching CLI configs. | [MatteCarra/AccA](https://github.com/MatteCarra/AccA) |
| 28 | **TSBattery** | LSPosed Module | Modern background power-management and wakelock control module for Android 11–16+ devices. | [fankes/TSBattery](https://github.com/fankes/TSBattery) |
| 29 | **Androidacy / KSU WebUI Standalone** | Companion Tool | Lightweight standalone WebUI runner (`5ec1cff/KsuWebUIStandalone`, archived; now built into MMRL/KernelSU) for module dashboards. | [MMRLApp/MMRL](https://github.com/MMRLApp/MMRL) |

---

## 5. Call Recording & Telephony (4)

| # | Module | Type | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|---|
| 30 | **BCR (Basic Call Recorder)** | Root Module | **Gold-standard open-source automatic call recorder** by `chenxiaolong` capturing crystal-clear two-way voice audio natively (`OGG/Opus`, `M4A`, `WAV`, `FLAC`) with zero announcement beeps and automatic retention cleanup. | [chenxiaolong/BCR](https://github.com/chenxiaolong/BCR) |
| 31 | **NekoSMS** | LSPosed Module | Powerful open-source regex/keyword SMS spam filter hooking directly into Android's SMS receiver before notifications fire. | [apsun/NekoSMS](https://github.com/apsun/NekoSMS) |
| 32 | **VoLTE / Pixel IMS Enabler** | Shizuku / Root | Unlocks hidden carrier VoLTE, VoWiFi, and 5G provisioning toggles on unsupported international networks (see `Shizuku` + `Pixel IMS`). | [timschneeb/awesome-shizuku](https://github.com/timschneeb/awesome-shizuku) |
| 33 | **Cemiuiler / HyperCeiler** | LSPosed Module | Comprehensive MIUI/HyperOS system customization suite unlocking call recording, status bar, launcher, and hidden Xiaomi tweaks. | [Xposed-Modules-Repo/com.sevtinge.cemiuiler](https://github.com/Xposed-Modules-Repo/com.sevtinge.cemiuiler) |

---

## 6. UI Customization, Launchers & System Tweaks (12)

| # | Module | Type | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|---|
| 34 | **Iconify** | Root + LSPosed | Deep AOSP/Pixel Material You customization: custom Quick Settings tile shapes, status bar icons, lockscreen clocks, volume panels, and UI color engines. | [Mahmud0808/Iconify](https://github.com/Mahmud0808/Iconify) |
| 35 | **ColorBlendr** | Stock / Shizuku / Root | Fine-tunes Android's Monet / Material You dynamic color palette with custom saturation, pitch-black AMOLED backgrounds, and per-app color overrides. | [Mahmud0808/ColorBlendr](https://github.com/Mahmud0808/ColorBlendr) |
| 36 | **PixelXpert** *(archived)* | Root + LSPosed | Iconic Pixel SystemUI & launcher customization powerhouse (formerly `AOSPMods`); archived in 2026 but still widely referenced for Android 13–15 Pixels. | [siavash79/PixelXpert](https://github.com/siavash79/PixelXpert) |
| 37 | **Pixel Launcher Mods** | Root | Customizes the stock Google Pixel Launcher with custom icon packs, hidden apps, custom widgets, and At a Glance replacements. | [KieronQuinn/PixelLauncherMods](https://github.com/KieronQuinn/PixelLauncherMods) |
| 38 | **Smartspacer** | Stock / Shizuku / Root | Upgrades Pixel *At a Glance* (or brings it to any launcher) with rich plugin targets, complications, and smart triggers. | [KieronQuinn/Smartspacer](https://github.com/KieronQuinn/Smartspacer) |
| 39 | **Tap, Tap** | Stock / Shizuku | Ports Pixel's double/triple back-tap gesture engine to any ARM64 Android phone with customizable actions and Tasker integration. | [KieronQuinn/TapTap](https://github.com/KieronQuinn/TapTap) |
| 40 | **Classic Power Menu** | Root | Restores Android 11's full-screen Power Menu with quick Wallet cards and Smart Home device controls on Android 12–16+. | [KieronQuinn/ClassicPowerMenu](https://github.com/KieronQuinn/ClassicPowerMenu) |
| 41 | **YAMF (Yet Another Multi-Window Framework)** | LSPosed Module | Launches any Android app in resizable floating desktop-style windows over your screen with virtual displays. | [duzhaokun123/YAMF](https://github.com/duzhaokun123/YAMF) |
| 42 | **Oshin** | LSPosed Module | Rich MIUI / HyperOS / ColorOS UI & lockscreen customization module. | [Xposed-Modules-Repo/com.suqi8.oshin](https://github.com/Xposed-Modules-Repo/com.suqi8.oshin) |
| 43 | **DarQ** *(archived)* | Root / Shizuku | Enforces Android's hidden per-app Force Dark mode selectively on apps lacking native dark themes. | [KieronQuinn/DarQ](https://github.com/KieronQuinn/DarQ) |
| 44 | **LSPosed_mod** | Zygisk Framework | Feature-expanded LSPosed fork supporting custom UI & legacy module quirks. | [mywalkb/LSPosed_mod](https://github.com/mywalkb/LSPosed_mod) |
| 45 | **SystemUI Tuner (`Tweaker`)** | Shizuku / Root | Unlocks hidden Android system flags (status bar icons, animations, immersive mode, demo mode) cleanly. | [zacharee/Tweaker](https://github.com/zacharee/Tweaker) |

---

## 7. Backups, Package Management & Updates (10)

| # | Module / Tool | Type | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|---|
| 46 | **Neo Backup** | Root App | The gold-standard open-source full app + data + split APK + permission backup tool (modern spiritual successor to Titanium Backup) with Zstd compression and cloud sync. | [NeoApplications/Neo-Backup](https://github.com/NeoApplications/Neo-Backup) |
| 47 | **Swift Backup** | Root / Shizuku | Ultra-fast modern backup suite for apps, full app data (root), SMS, call logs, and Wi-Fi configs with Google Drive/Nextcloud/WebDAV sync. | [swiftapps.org](https://swiftapps.org/) |
| 48 | **App Manager** | Root / Shizuku | Swiss-army-knife open-source package manager: full encrypted backups, tracker blocking, component/service disabler, and debloating. | [MuntashirAkon/AppManager](https://github.com/MuntashirAkon/AppManager) |
| 49 | **Zygisk-Detach** | Zygisk Module | Detaches specific apps (such as root-mounted ReVanced YouTube or downgraded apps) from the Google Play Store so Play never auto-overwrites them. | [j-hc/zygisk-detach](https://github.com/j-hc/zygisk-detach) |
| 50 | **UpdateLocker** | LSPosed Module | Blocks Google Play Store and Aurora Store from silently updating selected apps you want pinned to a specific version. | [Xposed-Modules-Repo/ru.mike.updatelocker](https://github.com/Xposed-Modules-Repo/ru.mike.updatelocker) |
| 51 | **CorePatch** | LSPosed Module | Disables Android's package signature checks so you can **downgrade apps without wiping data** or install differently signed builds cleanly. | [LSPosed/CorePatch](https://github.com/LSPosed/CorePatch) |
| 52 | **AlterInstaller** | Root / LSPosed | Spoofs an app's `installerPackageName` (e.g., making a sideloaded app appear installed by Google Play) for apps that reject sideloads. | [chenxiaolong/AlterInstaller](https://github.com/chenxiaolong/AlterInstaller) |
| 53 | **avbroot** | PC / Root OTA Tool | Patches official OTA ZIPs with Magisk/KernelSU and re-signs them with custom AVB keys so you can keep a **re-locked bootloader** while rooted. | [chenxiaolong/avbroot](https://github.com/chenxiaolong/avbroot) |
| 54 | **Custota** | Root System App | Seamless A/B OTA updater app for installing custom `avbroot`-signed or self-hosted OTA packages directly from Android Settings. | [chenxiaolong/Custota](https://github.com/chenxiaolong/Custota) |
| 55 | **OEMUnlockOnBoot** | Root Module | Automatically keeps the *OEM Unlocking* toggle safely enabled on supported devices during custom AVB/OTA experiments. | [chenxiaolong/OEMUnlockOnBoot](https://github.com/chenxiaolong/OEMUnlockOnBoot) |

---

## 8. Hosts Ad-Blocking & Networking (6)

| # | Module | Type | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|---|
| 56 | <img src="../assets/icons/adaway.png" width="18" height="18" valign="middle" /> &nbsp;**AdAway** | Root (Hosts) or Stock (VPN) | Open-source system-wide ad and tracker blocker modifying `/system/etc/hosts` systemlessly with zero VPN slot usage or battery overhead. | [AdAway/AdAway](https://github.com/AdAway/AdAway) |
| 57 | **BindHosts** | Root Module (KSU/APatch/Magisk) | Lightweight, WebUI-managed systemless `/etc/hosts` mounting module engineered specifically for KernelSU, APatch, and Magisk with zero-footprint unmounting. | [bindhosts/bindhosts](https://github.com/bindhosts/bindhosts) |
| 58 | **Re-Malwack** | Root Module | Fast, WebUI-powered hosts ad, malware, and tracker blocker supporting automated blocklist updates and custom whitelist/blacklist rules. | [ZG089/Re-Malwack](https://github.com/ZG089/Re-Malwack) |
| 59 | **Systemless Hosts for KernelSU** | KernelSU Module | Minimal compatibility module exposing a writable `/system/etc/hosts` bind-mount so standard AdAway works smoothly on KernelSU. | [symbuzzer/systemless-hosts-KernelSU-module](https://github.com/symbuzzer/systemless-hosts-KernelSU-module) |
| 60 | **CloudflareDNS4Magisk** | Root Module | Forces system-wide `1.1.1.1` Cloudflare DNS resolvers via `resetprop`/iptables at boot. | [Magisk-Modules-Alt-Repo/CloudflareDNS4Magisk](https://github.com/Magisk-Modules-Alt-Repo/CloudflareDNS4Magisk) |
| 61 | **MSD (Mass Storage Device)** | Root App | Turns any rooted Android phone with USB gadget (`configfs`) support into a bootable USB flash drive / virtual CD-ROM to boot Linux/Windows ISOs on PCs! | [chenxiaolong/MSD](https://github.com/chenxiaolong/MSD) |

---

## 9. Privacy, Permissions & Security Bypass (10)

| # | Module | Type | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|---|
| 62 | **DisableFlagSecure** | LSPosed Module | Removes `FLAG_SECURE` restrictions so you can take screenshots and screen-record inside apps that arbitrarily block them. | [LSPosed/DisableFlagSecure](https://github.com/LSPosed/DisableFlagSecure) |
| 63 | **XPL-EX (XPrivacyLua Extended)** | LSPosed Module | Active open-source successor to `XPrivacyLua` feeding realistic fake/blank data (location, contacts, device IDs, sensors, apps list) to nosy apps without crashing them. | [0bbedCode/XPL-EX](https://github.com/0bbedCode/XPL-EX) |
| 64 | **NoStorageRestrict** | LSPosed Module | Removes Android 11–17's Scoped Storage SAF restriction that blocks users from selecting `/Android/data`, `/Android/obb`, or root storage folders in file pickers. | [DanGLVK/NoStorageRestrict](https://github.com/DanGLVK/NoStorageRestrict) |
| 65 | **RSAF (rclone SAF)** | Stock / Root App | Exposes 40+ cloud & network remotes (`rclone`: S3, WebDAV, SFTP, Drive, OneDrive) natively inside Android's system file picker (SAF). | [chenxiaolong/RSAF](https://github.com/chenxiaolong/RSAF) |
| 66 | **Clipboard Whitelist** | Zygisk / Riru Module | Allows chosen clipboard managers (`KDE Connect`, `Clipper`, `Tasker`) to read clipboard content in the background on Android 10–17. | [Kr328/Riru-ClipboardWhitelist](https://github.com/Kr328/Riru-ClipboardWhitelist) |
| 67 | **AllTrans / Translators** | LSPosed / Accessibility | On-the-fly UI translation modules for non-localized foreign apps via LSPosed hooks. | [LSPosed Module Repo](https://modules.lsposed.org/) |
| 68 | **Coderstory Toolkit** | LSPosed Module | Multi-purpose Chinese/Global Android utility toolkit for signature bypasses and OEM system cleanups. | [Xposed-Modules-Repo/com.coderstory.toolkit](https://github.com/Xposed-Modules-Repo/com.coderstory.toolkit) |
| 69 | **AndroidHiddenApiBypass** | Developer Library | Widely used LSPosed library enabling system utilities to call restricted non-SDK Android APIs safely. | [LSPosed/AndroidHiddenApiBypass](https://github.com/LSPosed/AndroidHiddenApiBypass) |
| 70 | **libsu** | Developer Library | `topjohnwu`'s official root shell & filesystem API powering virtually every modern root Android app. | [topjohnwu/libsu](https://github.com/topjohnwu/libsu) |
| 71 | **YukiHookAPI** | Developer Framework | Modern Kotlin-first Xposed module development framework supporting both LSPosed and YukiHook runtime targets. | [HighCapable/YukiHook](https://github.com/HighCapable/YukiHook) |

---

## 10. Security Research, Certificates & Reverse Engineering (6)

| # | Module | Type | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|---|
| 72 | **AlwaysTrustUserCerts** *(formerly MagiskTrustUserCerts)* | Root Module | Automatically promotes user-installed CA certificates (such as `Burp Suite`, `mitmproxy`, `HTTP Toolkit`, or `ProxyPin`) into Android's System CA store (`APEX` Conscrypt compatible on Android 14–17!). | [NVISOsecurity/AlwaysTrustUserCerts](https://github.com/NVISOsecurity/AlwaysTrustUserCerts) |
| 73 | **ZygiskFrida** | Zygisk Module | Injects `frida-gadget` cleanly into selected target apps directly from Zygote without running a detectable `frida-server` daemon. | [lico-n/ZygiskFrida](https://github.com/lico-n/ZygiskFrida) |
| 74 | **HTTP Toolkit Android** | Stock / Root App | One-tap HTTPS traffic interception and automated system-cert injection for debugging mobile APIs. | [httptoolkit/httptoolkit-android](https://github.com/httptoolkit/httptoolkit-android) |
| 75 | **LSPlant** | ART Hooking Engine | The core open-source ART runtime hooking library powering LSPosed and Vector across Android 5–18. | [LSPosed/LSPlant](https://github.com/LSPosed/LSPlant) |
| 76 | **AnyKernel3** | Kernel Flasher | `osm0sis`'s universal ZIP template used by custom Android kernel developers to flash `Image`/`dtb` cleanly onto any device's `boot.img`. | [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3) |
| 77 | **Android Image Kitchen** | Unpack/Repack Tool | `osm0sis`'s classic script suite for unpacking, inspecting, and repacking Android `boot.img` / `recovery.img` ramdisks. | [osm0sis/Android-Image-Kitchen](https://github.com/osm0sis/Android-Image-Kitchen) |

---

## 11. App-Specific LSPosed Enhancements (7)

| # | Module | Target App | Plain-English Explanation | Verified Upstream Link |
|---|---|---|---|---|
| 78 | **WaEnhancer** | WhatsApp / WA Business | Anti-revoke messages, privacy toggles, high-res media sending, custom themes, and granular tweaks for official WhatsApp. | [Waenhancer-Dev/WaEnhancer](https://github.com/Waenhancer-Dev/WaEnhancer) |
| 79 | **ChromeXt** | Chrome / Brave / Edge / Bromite | Brings full UserScript (`Tampermonkey`) support, DevTools, and cosmetic CSS ad-filtering to stock Chromium browsers. | [JingMatrix/ChromeXt](https://github.com/JingMatrix/ChromeXt) |
| 80 | **j-hc ReVanced Magisk Module** | YouTube / YT Music | Builds systemless root mount modules of ReVanced-patched official apps requiring zero `GmsCore`. | [j-hc/revanced-magisk-module](https://github.com/j-hc/revanced-magisk-module) |
| 81 | **QAuxiliary** | QQ / TIM | Extensive open-source LSPosed enhancement module for QQ/TIM clients. | [cinit/QAuxiliary](https://github.com/cinit/QAuxiliary) |
| 82 | **WeChatXposed** | WeChat | Classic open-source LSPosed utility module for WeChat enhancements. | [Xposed-Modules-Repo/com.fkzhang.wechatxposed](https://github.com/Xposed-Modules-Repo/com.fkzhang.wechatxposed) |
| 83 | **TwiFucker** *(archived)* | X / Twitter | Historical open-source LSPosed module for removing X ads and tracking (archived; use ReVanced/Morphe patches instead). | [Dr-TSNG/TwiFucker](https://github.com/Dr-TSNG/TwiFucker) |
| 84 | **BiliRoaming** *(archived)* | Bilibili | Iconic open-source LSPosed module for unlocking region restrictions and customizing Bilibili. | [yujincheng08/BiliRoaming](https://github.com/yujincheng08/BiliRoaming) |

---

## 12. Classic Xposed Hall of Fame (Historical Legends)

These pioneering modules from the Android 4.0–11 era defined modern Android customization — many of their innovations were later adopted directly into stock Android or reborn as LSPosed modules:

| Classic Module | Era | Why It Is Legendary | Modern 2026 Equivalent |
|---|---|---|---|
| **Xposed Framework (`rovo89`)** | Android 4.0 – 8.1 | Invented modular runtime Android hooking without recompiling ROMs ([rovo89/Xposed](https://github.com/rovo89/Xposed)). | **LSPosed (v2.x)** / **Vector** |
| **GravityBox** | Android 4.1 – 11 | Turned stock Nexus/Pixel/Moto AOSP into a full-featured Custom ROM with pie controls, status bar tweaks, and hardware key remapping ([GravityBox](https://github.com/GravityBox/GravityBox)). | **Iconify** / **crDroid** |
| **Greenify** | Android 4.0 – 10 | Pioneered aggressive app hibernation years before Android 6.0 Doze existed. | **Hail** + Android native Doze/App Standby |
| **Amplify** | Android 4.4 – 8.1 | Granular kernel wakelock, alarm, and service throttler beloved by battery-life tweakers on XDA. | **TSBattery** + stock Doze |
| **XPrivacy / XPrivacyLua** | Android 4.0 – 12 | Marcel Bokhorst (`M66B`)'s legendary fake-data privacy firewall ([M66B/XPrivacyLua](https://github.com/M66B/XPrivacyLua)). | **XPL-EX** / **GrapheneOS Scopes** |
| **Universal SafetyNet Fix (`kdrag0n`)** | Android 8 – 13 | Pioneered bypassing hardware attestation back to basic attestation for SafetyNet ([kdrag0n/safetynet-fix](https://github.com/kdrag0n/safetynet-fix)). | **PlayIntegrityFork** + **TrickyStore** |
| **Riru (`RikkaW`)** | Android 8.1 – 12 | Bridged Xposed (`EdXposed` / early `LSPosed`) into the Magisk era before Zygisk existed ([canyie/Riru](https://github.com/canyie/Riru)). | **Zygisk Next** / **ReZygisk** / **NeoZygisk** |

---

<div align="center">

[← 07 Custom ROMs & DeGoogling](07-CUSTOM-ROMS-GSIS-AND-DEGOOGLING.md) · [Home](../README.md) · [Next: 09 Emulation, Gaming & PC Ports →](09-EMULATION-GAMING-AND-PC-PORTS.md)

</div>
