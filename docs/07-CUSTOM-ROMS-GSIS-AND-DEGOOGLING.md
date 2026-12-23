<div align="center">

[← 06 Open-Source Patchers](06-OPEN-SOURCE-PATCHES-AND-MODDED-CLIENTS.md) · [Home](../README.md) · **07 Custom ROMs & DeGoogling** · [08 Root & LSPosed Modules →](08-MAGISK-KERNELSU-AND-LSPOSED-MODULES.md)

</div>

# Chapter 07 — Custom ROMs, Project Treble GSIs & DeGoogling Guide

Flashing a **Custom ROM** breathes years of fresh Android updates into abandoned hardware, removes OEM bloat and telemetry, or turns a Google Pixel into the single most hardened privacy-respecting smartphone on earth. This chapter compares every major active ROM in December 2026 alongside **Project Treble GSIs**, **GApps**, **MicroG**, and **Work Profile sandboxing**.

---

## Table of Contents

- [Flagship Custom ROMs Comparison (December 2026)](#flagship-custom-roms-comparison-december-2026)
- [GrapheneOS Deep Dive (The Security & Privacy Gold Standard)](#grapheneos-deep-dive-the-security--privacy-gold-standard)
- [Project Treble GSIs & DSU Sideloader](#project-treble-gsis--dsu-sideloader)
- [GApps Packages vs. MicroG vs. Sandboxed Google Play](#gapps-packages-vs-microg-vs-sandboxed-google-play)
- [DeGoogling Without Flashing a ROM (`Shelter` & `Insular`)](#degoogling-without-flashing-a-rom-shelter--insular)
- [General Custom ROM Installation Checklist](#general-custom-rom-installation-checklist)

---

## Flagship Custom ROMs Comparison (December 2026)

| Custom ROM | Philosophy & Focus | Supported Devices | Bootloader Re-Lockable? | Google Services Approach | Official Link |
|---|---|---|---|---|---|
| <img src="../assets/icons/lineageos.png" width="18" height="18" valign="middle" /> &nbsp;**LineageOS** | Clean AOSP longevity, stability & massive device longevity (Android 15/16+) | **200+ official devices** (Pixel, OnePlus, Motorola, Xiaomi, Sony, Fairphone, Samsung legacy) | Only on rare custom builds (`avbroot`) | Optional `MindTheGapps` or `LineageOS for microG` | [lineageos.org](https://lineageos.org/) · [LineageOS/android](https://github.com/LineageOS/android) |
| <img src="../assets/icons/grapheneos.png" width="18" height="18" valign="middle" /> &nbsp;**GrapheneOS** | **Maximum security & privacy hardening** (hardened `malloc`, exploit mitigations, Network/Sensors scopes, Vanadium) | **Google Pixel only** (devices meeting strict hardware security & AVB requirements) | **Yes (Mandatory!)** Full Verified Boot | **Sandboxed Google Play** (runs GMS as a regular unprivileged app!) | [grapheneos.org](https://grapheneos.org/) · [GitHub](https://github.com/GrapheneOS/os-issue-tracker) |
| **CalyxOS** | User-friendly privacy & DeGoogling out of the box with Firewall & MicroG | Google Pixel, Fairphone, select Motorola | **Yes** (Verified Boot supported) | Built-in **MicroG** (optional during setup) | [calyxos.org](https://calyxos.org/) · [CalyxOS/calyxos](https://github.com/CalyxOS/calyxos) |
| **crDroid** | LineageOS stability + massive customization suite (status bar, lockscreen, QS, gaming mode) | Wide community roster (100+ devices) | No | Optional `NikGapps` / `MindTheGapps` | [crdroid.net](https://crdroid.net/) · [crdroidandroid/android](https://github.com/crdroidandroid/android) |
| **Evolution X** | Pixel UI aesthetics + heavy deep customization and frequent monthly security patches | Wide community roster | No | Bundled Pixel GApps | [evolution-x.org](https://evolution-x.org/) · [Evolution-X/manifest](https://github.com/Evolution-X/manifest) |
| **Paranoid Android (AOSPA)** | Polished CAF/CLO Qualcomm optimization, clean UX, zero bloat | OnePlus, Nothing, Xiaomi, Pixel, Sony | No | Bundled GApps | [paranoidandroid.co](https://paranoidandroid.co/) · [AOSPA/manifest](https://github.com/AOSPA/manifest) |
| **DerpFest** | Clean AOSP base with tasteful Material You & Pixel-inspired feature additions | Community-maintained devices | No | Bundled GApps | [DerpFest-AOSP/manifest](https://github.com/DerpFest-AOSP/manifest) |
| **YAAP (Yet Another AOSP Project)** | Ultra-fast, minimal, battery-optimized AOSP beloved on OnePlus & Pixel | OnePlus, Pixel, select Xiaomi/Nothing | No | GApps or Vanilla | [yaap/manifest](https://github.com/yaap/manifest) |
| **RisingOS Revived / VoltageOS / Project Infinity-X** | Active modern AOSP customization ROMs succeeding archived `PixelExperience` & `PixelOS` | Community-maintained devices | No | GApps or Vanilla | [RisingOS-Revived](https://github.com/RisingOS-Revived/android) · [VoltageOS](https://github.com/VoltageOS/manifest) · [ProjectInfinity-X](https://github.com/ProjectInfinity-X/manifest) |
| **/e/OS (Murena)** | Turnkey DeGoogled LineageOS derivative with Murena cloud, App Lounge & MicroG | Fairphone, Pixel, Teracube, 200+ legacy devices | On select official Fairphone/Pixel builds | Built-in **MicroG** | [e.foundation](https://e.foundation/) |

> [!NOTE]
> **Archived Classics:** **PixelExperience** (`PixelExperience/manifest`) and **PixelOS** (`PixelOS-AOSP/manifest`) have officially ended active development. For clean Pixel-like builds on Android 15–17, migrate to **LineageOS + MindTheGapps**, **Evolution X**, **YAAP**, or **crDroid**.

> [!TIP]
> **Real-World Companion Walkthrough:** See [`ish4ra/unofficial-lineageos-install-guide`](https://github.com/ish4ra/unofficial-lineageos-install-guide) for a complete device-level unofficial LineageOS installation & troubleshooting guide.

---

## GrapheneOS Deep Dive (The Security & Privacy Gold Standard)

Unlike typical Custom ROMs that weaken device security by leaving the bootloader unlocked, **GrapheneOS** strictly improves upon stock Android's security model while giving you full control:

- **WebUSB 5-Minute Installer:** Install directly from Chrome/Brave/Chromium at [grapheneos.org/install/web](https://grapheneos.org/install/web) — unlocks, flashes, and **re-locks** the bootloader with GrapheneOS's Verified Boot key automatically.
- **Sandboxed Google Play:** Install official Google Play Services directly from GrapheneOS's built-in **App Store** (`GrapheneOS/AppStore`) inside a regular unprivileged sandbox — no root privileges, toggleable per user profile, and removable anytime.
- **Unique Privacy Toggles:** Per-app **Network** permission (revoke internet from any app without a VPN!), per-app **Sensors** toggle, **Contact Scopes** and **Storage Scopes** (feed an app only the 2 contacts or 1 folder you choose), auto-reboot timeout, and duress PIN wipe.
- **Vanadium Browser:** Hardened Chromium build (`GrapheneOS/Vanadium`) with full site isolation and memory-safety mitigations.
- **Hardware Attestation:** Verify OS authenticity remotely via **[GrapheneOS Auditor](https://github.com/GrapheneOS/Auditor)**.

---

## Project Treble GSIs & DSU Sideloader

If your device has an unlockable bootloader but **no dedicated Custom ROM maintainer**, **Project Treble** (Android 8.0+) lets you flash a universal **Generic System Image (GSI)** directly into the `system` partition (or test it non-destructively via **DSU**!).

| Project | Role | Official Link |
|---|---|---|
| **DSU Sideloader** | Test-boot any GSI temporarily in a Dynamic System Update slot (requires Shizuku or ADB — zero permanent modification; rebooting returns to your stock OS!). | [VegaBobo/DSU-Sideloader](https://github.com/VegaBobo/DSU-Sideloader) |
| **AndyYan LineageOS GSIs** | Popular community-maintained LineageOS Treble GSIs (Vanilla, GApps, and VNDKLite variants). | [AndyCGYan/lineage_build_unified](https://github.com/AndyCGYan/lineage_build_unified) |
| **Ponce Treble AOSP** *(archived)* | Influential AOSP GSI project building directly on `phhusson`'s Treble Droid patches. | [ponces/treble_aosp](https://github.com/ponces/treble_aosp) |
| **phhusson Treble Experimentations** *(archived)* | The foundational open-source Project Treble wiki, hardware compatibility tracker, and GSI heritage repo. | [phhusson/treble_experimentations](https://github.com/phhusson/treble_experimentations) |

---

## GApps Packages vs. MicroG vs. Sandboxed Google Play

| Package | Best Paired With | Description | Official Link |
|---|---|---|---|
| **MindTheGapps** | **LineageOS** (officially recommended!) | Minimal, rock-solid Google Play Services + Play Store package built specifically for clean AOSP/LineageOS compatibility. | [MindTheGapps/vendor_gapps](https://github.com/MindTheGapps/vendor_gapps) |
| **NikGapps** | crDroid / custom AOSP ROMs | Highly modular GApps packages (`Core`, `Basic`, `Omni`, `Stock`, `Full`) plus add-ons and `nikgapps.config` customization. | [nikgapps.com](https://nikgapps.com/) · [nikgapps/nikgapps](https://github.com/nikgapps/nikgapps) |
| **MicroG (`GmsCore`)** | LineageOS for microG, CalyxOS, /e/OS | 100% open-source replacement for Google Play Services — lightweight, great battery life, zero Google telemetry. | [microg/GmsCore](https://github.com/microg/GmsCore) |
| **Sandboxed Google Play** | **GrapheneOS** | Official unmodified Play Services confined inside an ordinary unprivileged app sandbox. | [grapheneos.org/usage#sandboxed-google-play](https://grapheneos.org/usage#sandboxed-google-play) |

---

## DeGoogling Without Flashing a ROM (`Shelter` & `Insular`)

Even on a **locked stock phone**, you can drastically reduce tracking and isolate invasive apps (WhatsApp, Uber, banking, shopping, or Meta apps) using Android's built-in **Work Profile** encryption boundary:

| Tool | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| **Shelter** | Stock Android (FOSS) | Creates and manages an isolated **Android Work Profile** so invasive apps cannot read your main contacts/files — plus a one-tap **Freeze** button to stop background tracking completely. | [PeterCxy/Shelter](https://github.com/PeterCxy/Shelter) |
| **Insular** | Stock Android (FOSS) | Open-source fork of `Island` (`oasisfeng/island`) with identical Work Profile sandboxing, app cloning, and zero proprietary analytics. | [Insular on F-Droid](https://f-droid.org/packages/com.oasisfeng.island.fdroid/) · [Upstream Island](https://github.com/oasisfeng/island) |
| **Android FOSS Starter Kit (`ish4ra`)** | Companion Guide | Practical starter kit for replacing proprietary stock/Google apps with curated FOSS privacy-friendly daily drivers. | [ish4ra/android-foss-starter-kit](https://github.com/ish4ra/android-foss-starter-kit) |

---

## General Custom ROM Installation Checklist

1. **Verify exact codename:** Never flash a ROM for a different model variant (e.g., `citrus` vs `lime`, `cheetah` vs `panther`). Check `adb shell getprop ro.product.device`.
2. **Match required stock firmware/vendor base:** Many Custom ROMs require you to be on a specific stock Android firmware version before flashing so modem/DSP/vendor blobs match.
3. **Unlock bootloader & back up off-device:** Full wipe is mandatory when switching ROMs.
4. **Flash the ROM's recommended recovery** (`fastboot flash recovery recovery.img` or `vendor_boot` on newer Pixels/A/B devices).
5. **Format Data** in recovery (required to clear old encryption keys).
6. **Sideload the ROM ZIP** (`adb sideload rom.zip`).
7. **Reboot to Recovery once** (critical on A/B devices so the active slot switches!) before sideloading **MindTheGapps** (`adb sideload MindTheGapps.zip`) — otherwise GApps flashes to the wrong slot and bootloops.
8. Reboot to System and enjoy!

---

<div align="center">

[← 06 Open-Source Patchers](06-OPEN-SOURCE-PATCHES-AND-MODDED-CLIENTS.md) · [Home](../README.md) · [Next: 08 Magisk, KernelSU & LSPosed Modules Directory →](08-MAGISK-KERNELSU-AND-LSPOSED-MODULES.md)

</div>
