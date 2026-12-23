<div align="center">

[← 04 Shizuku & Non-Root](04-SHIZUKU-ADB-AND-NON-ROOT-POWER.md) · [Home](../README.md) · **05 Sideloading & Stores** · [06 Open-Source Patchers →](06-OPEN-SOURCE-PATCHES-AND-MODDED-CLIENTS.md)

</div>

# Chapter 05 — Sideloading, FOSS App Stores & the APK Ecosystem (A–Z)

Sideloading — installing apps outside Google Play — is Android's defining superpower. Whether you want reproducible open-source builds via **F-Droid**, instant upstream GitHub auto-updates via **Obtainium**, anonymous Play Store downloads via **Aurora Store**, or split-APK installation without breaking signatures, this chapter covers the entire legitimate APK ecosystem in December 2026.

---

## Table of Contents

- [APK vs. Split APKS / XAPK / APKM / AAB Explained](#apk-vs-split-apks--xapk--apkm--aab-explained)
- [FOSS App Stores & Updaters](#foss-app-stores--updaters)
- [Trusted APK Repositories & Verification Tools](#trusted-apk-repositories--verification-tools)
- [Split APK Installers & Mergers](#split-apk-installers--mergers)
- [MicroG (`GmsCore`) — Open-Source Google Play Services](#microg-gmscore--open-source-google-play-services)
- [Handling Android 13–17 Restricted Settings, Play Protect & Developer Verification](#handling-android-1317-restricted-settings-play-protect--developer-verification)

---

## APK vs. Split APKS / XAPK / APKM / AAB Explained

| Format | What It Is | How to Install It |
|---|---|---|
| **`.apk` (Universal APK)** | Single self-contained Android package bundling code, resources, and native libraries (`arm64-v8a`, `armeabi-v7a`, etc.). | Tap directly in any file manager, `Obtainium`, `F-Droid`, or `adb install app.apk`. |
| **`.aab` (Android App Bundle)** | Google Play's upload format — **not directly installable** on Android. Play Store compiles device-specific split APKs from it. | Developers convert `.aab` → `.apks` via Google's `bundletool`. |
| **`.apks` / `.xapk` / `.apkm`** | Archive bundles containing a `base.apk` plus split configuration APKs (CPU ABI, DPI, language) and optional `.obb` files. | Install with **SAI (Split APKs Installer)**, **Install with Options** (Shizuku), **APKMirror Installer**, or merge back into a standard single `.apk` using **AntiSplit-M** (essential before patching with ReVanced!). |

---

## FOSS App Stores & Updaters

| Store / Updater | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| <img src="../assets/icons/obtainium.png" width="18" height="18" valign="middle" /> &nbsp;**Obtainium** | Stock / Shizuku / Root | **2026 Power-User Essential.** Tracks and auto-updates Android APKs directly from upstream GitHub, GitLab, Codeberg, F-Droid, and web release pages with zero middleman delay. | [ImranR98/Obtainium](https://github.com/ImranR98/Obtainium) |
| <img src="../assets/icons/fdroid.png" width="18" height="18" valign="middle" /> &nbsp;**F-Droid** | Stock (unattended updates on Android 12+) | The canonical FOSS repository compiling apps reproducibly from audited source code, with anti-feature warnings for trackers and non-free network services. | [f-droid.org](https://f-droid.org/) · [GitHub](https://github.com/f-droid/fdroidclient) |
| <img src="../assets/icons/droidify.png" width="18" height="18" valign="middle" /> &nbsp;**Droid-ify** | Stock / Shizuku / Root | Fast, modern Material You F-Droid client supporting F-Droid, IzzyOnDroid, Guardian Project, and custom FOSS repositories with Shizuku silent background installs. | [Droid-ify/client](https://github.com/Droid-ify/client) |
| **Neo Store** | Stock / Shizuku / Root | Feature-rich Material 3 F-Droid client with multi-repo sync, screenshots, changelogs, and Shizuku/Root/Session installer backends. | [NeoApplications/Neo-Store](https://github.com/NeoApplications/Neo-Store) |
| <img src="../assets/icons/aurora.png" width="18" height="18" valign="middle" /> &nbsp;**Aurora Store** | Stock / Shizuku / Root | Open-source Google Play Store frontend letting you download official free Play Store APKs anonymously (no Google account required) with built-in Exodus tracker ratings and device spoofing. | [whyorean/AuroraStore](https://github.com/whyorean/AuroraStore) |
| **Accrescent** | Stock (Android 12+) | Next-generation security-hardened app store using split APKs, strict cryptographic developer key pinning, and mandatory TLS pinning — endorsed by GrapheneOS. | [accrescent.app](https://accrescent.app/) · [GitHub](https://github.com/accrescent/accrescent) |
| **IzzyOnDroid Repository** | F-Droid / Droid-ify / Neo Store Repo | Massive curated F-Droid-compatible repo hosting prebuilt upstream developer-signed FOSS APKs (faster release cadence than main F-Droid builds). | [apt.izzysoft.de/fdroid](https://apt.izzysoft.de/fdroid/) |

> [!TIP]
> **Best 3-Store Setup for Any Android Device (2026):**
> 1. **Obtainium** for fast-moving GitHub releases (`Mihon`, `Seal`, `SmartTube`, `ReVanced Manager`, `NewPipe`, `Cromite`, `Azahar`, `Winlator`).
> 2. **Droid-ify** (with F-Droid + IzzyOnDroid enabled) for curated FOSS daily drivers (`Fossify`, `Breezy Weather`, `Aegis`, `HeliBoard`).
> 3. **Aurora Store** (anonymous login) when you need a free mainstream banking or regional app without signing into Google Play.

---

## Trusted APK Repositories & Verification Tools

| Resource / Tool | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| **APKMirror** | Web Archive | The most trusted archive of official unmodified Google Play APKs; every upload's cryptographic signature is verified against the original developer's certificate before publication. | [apkmirror.com](https://www.apkmirror.com/) |
| **AppVerifier** | Stock Android App | Open-source SHA-256 signing-certificate verifier (recommended by GrapheneOS) that compares an APK's cryptographic hash against known official developer fingerprints before you install. | [soupslurpr/AppVerifier](https://github.com/soupslurpr/AppVerifier) |
| **App Manager** | Stock / Shizuku / Root | Inspects APK signing schemes (`v1`–`v4`), SHA-256 certs, permissions, and embedded trackers prior to installation. | [MuntashirAkon/AppManager](https://github.com/MuntashirAkon/AppManager) |
| **VirusTotal** | Web / API | Multi-engine malware scanner for checking unfamiliar APKs before sideloading (watch out for 1–2 generic heuristic false positives on open-source root/patcher tools). | [virustotal.com](https://www.virustotal.com/) |
| **Exodus Privacy** | Web / Integrated in Aurora | Independent nonprofit auditor listing every tracking SDK and dangerous permission bundled inside Play Store APKs. | [reports.exodus-privacy.eu.org](https://reports.exodus-privacy.eu.org/) |

---

## Split APK Installers & Mergers

| Tool | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| **AntiSplit-M** | Stock Android App | Merges installed split APKs (or `.apks` / `.xapk` / `.apkm` bundles) back into a single clean unsigned `.apk` — indispensable for feeding split apps into **ReVanced Manager**. | [AbdurazaaqMohammed/AntiSplit-M](https://github.com/AbdurazaaqMohammed/AntiSplit-M) |
| **SAI (Split APKs Installer)** | Stock / Shizuku / Root | Classic open-source utility for installing and backing up `.apks` split bundles cleanly. | [Aefyr/SAI](https://github.com/Aefyr/SAI) |
| **Install with Options** | Shizuku | Supports multi-APK split installs, downgrading without data loss, and bypassing Android 14–17 low-SDK restrictions. | [zacharee/InstallWithOptions](https://github.com/zacharee/InstallWithOptions) |

---

## MicroG (`GmsCore`) — Open-Source Google Play Services

<img src="../assets/icons/microg.png" width="18" height="18" valign="middle" /> &nbsp;**[MicroG (`GmsCore`)](https://github.com/microg/GmsCore)** is a lightweight, privacy-respecting open-source re-implementation of Google Play Services. It exists in two distinct flavors:

| Flavor | Target Use Case | Requirement | Official Link |
|---|---|---|---|
| **Upstream `microg/GmsCore`** | DeGoogled Custom ROMs (LineageOS for microG, CalyxOS, /e/OS) providing FCM push notifications, Google Maps API v2, and account auth without proprietary GMS. | Custom ROM with Signature Spoofing (or LSPosed `FakeGApps`) | [microg/GmsCore](https://github.com/microg/GmsCore) |
| **ReVanced `GmsCore`** | Standalone non-root sign-in service for patched YouTube / YouTube Music clients on stock Android devices (replaces legacy `Vanced MicroG`). | Stock Android (no root, no signature spoofing needed) | [ReVanced/GmsCore](https://github.com/ReVanced/GmsCore) |

---

## Handling Android 13–17 Restricted Settings, Play Protect & Developer Verification

### 1. Android 13–17 "Restricted Settings" (Accessibility / Notification Access Blocked)
When you sideload an app (such as `Bitwarden`, `Button Mapper`, `Tasker`, or `Hail`) via a browser or file manager, Android grays out Accessibility and Notification Listener permissions with *"For your security, this setting is currently unavailable."*
- **Fix (10 seconds):** Open **Settings → Apps → [Target App] → tap `⋮` (top-right menu) → Allow restricted settings** → authenticate with PIN/biometrics → return to Accessibility and toggle it ON.
- **Prevention:** Installing via session-based stores like **Droid-ify (Shizuku)**, **Obtainium (Shizuku)**, or **`adb install`** automatically avoids the Restricted Settings block on most builds.

### 2. Android 14–17 Minimum `targetSdkVersion` Block
Android 14+ refuses to install older APKs targeting `targetSdk < 23` (Android 6.0).
- **Fix via ADB:** `adb install --bypass-low-target-sdk-block legacy-app.apk`
- **Fix on-device (no PC):** Use **Install with Options** (Shizuku) and check **`Bypass Low Target SDK Block`**.

### 3. Android Developer Verification (Late 2026 – 2027 Rollout)
Starting **September 30, 2026** (initially in Brazil, Indonesia, Singapore, and Thailand, expanding globally in 2027), certified Google Play devices verify package names and signing certificates against Google's **Android Developer Console** for participating app stores.
- **How power users continue sideloading unregistered FOSS & locally patched APKs (like ReVanced):**
  1. **ADB Installation (Always Exempt):** Installing via `adb install app.apk` (or local ADB/Shizuku pipelines) bypasses store developer-verification blocks.
  2. **Advanced Flow (Developer Options):** Enable **Developer Options → Apps from Unverified Developers**, confirm the warning dialog, wait the mandatory **24-hour cooling-off period**, and enable **Allow** for advanced sideloading.
  3. **Uncertified AOSP Custom ROMs:** Devices running GrapheneOS or LineageOS without proprietary GMS Play certification do not enforce Google's developer-verification gatekeeper.
  4. **Stay Informed:** Follow **[Keep Android Open](https://keepandroidopen.org/)** and Google's official **[Android Developer Verification](https://developer.android.com/developer-verification)** docs for regional policy updates.

---

<div align="center">

[← 04 Shizuku & Non-Root](04-SHIZUKU-ADB-AND-NON-ROOT-POWER.md) · [Home](../README.md) · [Next: 06 Open-Source Patchers & Modded Clients →](06-OPEN-SOURCE-PATCHES-AND-MODDED-CLIENTS.md)

</div>
