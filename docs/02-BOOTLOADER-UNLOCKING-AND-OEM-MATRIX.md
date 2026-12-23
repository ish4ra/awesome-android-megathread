<div align="center">

[← 01 History](01-HISTORY-AND-TIMELINE.md) · [Home](../README.md) · **02 Bootloader Matrix** · [03 Root Guides →](03-ROOTING-AND-MODULES-GUIDE.md)

</div>

# Chapter 02 — Bootloader Unlocking & OEM Friendliness Matrix (December 2026)

Before you can install **Magisk**, **KernelSU**, **APatch**, **TWRP**, or a **Custom ROM**, your device must have an **unlockable bootloader**. Unlike iOS — where every iPhone is locked identically by Apple — Android bootloader policies vary wildly by manufacturer, region, carrier, and even software update version.

> [!WARNING]
> **Unlocking a bootloader ALWAYS triggers an immediate factory reset** (wiping all internal storage, photos, apps, and user data) as an anti-theft security measure. Back up everything off-device first.

---

## Table of Contents

- [OEM-by-OEM Bootloader Unlock Matrix (December 2026)](#oem-by-oem-bootloader-unlock-matrix-december-2026)
- [OEM Deep-Dive Notes & Gotchas](#oem-deep-dive-notes--gotchas)
- [Carrier-Locked vs. Factory-Unlocked Devices](#carrier-locked-vs-factory-unlocked-devices)
- [Standard Fastboot Unlock Procedure](#standard-fastboot-unlock-procedure)
- [Flashing & Partition Tools Reference](#flashing--partition-tools-reference)
- [Key Hardware Modes (Fastboot, Fastbootd, Download, EDL, BROM)](#key-hardware-modes-fastboot-fastbootd-download-edl-brom)

---

## OEM-by-OEM Bootloader Unlock Matrix (December 2026)

| OEM / Brand | Modding Rating (2026) | Unlock Method | Wait Time / Friction | Custom ROM / Kernel Support | Critical Caveats |
|---|---|---|---|---|---|
| **Google Pixel** *(Factory Unlocked)* | **S-Tier (Best)** | `fastboot flashing unlock` | **Zero** (instant, no account, no token) | **Best in class** (GrapheneOS, LineageOS, CalyxOS, crDroid, AVB custom keys) | **Avoid Verizon / carrier-locked Pixels** (`OEM Unlocking` permanently greyed out). Supports re-locking bootloader with custom AVB keys (`GrapheneOS` / `avbroot`). |
| **Fairphone** *(FP4 / FP5 / FP6)* | **S-Tier (Best)** | Official unlock code + `fastboot flashing unlock` | Instant via Fairphone portal | **Excellent** (LineageOS, /e/OS, CalyxOS, Ubuntu Touch) | Explicit right-to-repair warranty protection; supports custom AVB re-locking on supported builds. |
| **Nothing / CMF** | **A-Tier (Great)** | `fastboot flashing unlock` | **Zero** (instant, no account) | **Strong** (LineageOS, Paranoid Android, crDroid, KernelSU) | Straightforward Pixel-like unlock flow; active community on Phone (1)/(2)/(2a)/(3a) series. |
| **OnePlus** *(Global / India / EU)* | **A-Tier (Great)** | `fastboot flashing unlock` | **Zero** on Global/EU/IN | **Strong** (LineageOS, YAAP, crDroid, Evolution X) | **Avoid T-Mobile US carrier models** (requires SIM unlock + token). Relocking on unofficial ROM bricks device; unbricking newer Qualcomm models requires signed EDL firehose loaders. |
| **Motorola** | **B-Tier (Good)** | Official Motorola Unlock Portal token (`fastboot oem unlock <KEY>`) | Instant token generation (Motorola account required) | **Good** (LineageOS on many Moto G / Edge models) | **Carrier-locked US models (Verizon, Tracfone, AT&T) are ineligible.** Some recent budget MediaTek models have limited ROM dev ecosystems. |
| **Sony Xperia** *(Global)* | **B-Tier (Good)** | Official Sony Developer Portal unlock code | Instant via Sony web form | **Moderate–Good** (LineageOS, Open Devices Program) | **Avoid US carrier/Japanese carrier variants** (`Bootloader unlock allowed: No` in `*#*#7378423#*#*`). Older models historically lost DRM/TA keys, though modern Xperia 1/5/10 series preserve camera quality much better. |
| **Xiaomi / Redmi / POCO** *(HyperOS)* | **C-Tier (Severely Restricted)** | Xiaomi Community App quota + Mi Unlock Tool | **High friction:** 30-day account age, strict daily global quotas, 1 device/year limit | **Large legacy community**, shrinking on 2025–2026 models | **Chinese ROM models:** Unlocking effectively eliminated/locked behind Level 5 CN community gates in 2025–2026. **Never relock a bootloader on a cross-region ROM** (instant hard brick). Always check **Anti-Rollback (ARB)** before downgrading. |
| **Realme** | **C-Tier (Limited)** | Official "Deep Testing" APK + `fastboot flashing unlock` | App approval + limited per-model windows | **Moderate** (select GT / Narzo / Number models) | Deep Testing servers frequently close for older or regional models; varies heavily between India, Global, and China SKUs. |
| **ASUS** *(Zenfone / ROG Phone)* | **D-Tier (Dead Official Unlock)** | Official Unlock Tool server **shut down in 2023** and never restored | Permanently unavailable officially | **Legacy only** (previously unlocked devices) | ASUS removed its official bootloader unlock servers in mid-2023. New ASUS phones cannot be officially unlocked. |
| **Samsung Galaxy** *(One UI 8.0+ / 2025–2026)* | **D-Tier (Locked Globally on One UI 8+)** | **Removed in One UI 8.0 (Android 16)**; legacy One UI ≤ 7 Exynos/Global used Download Mode long-press `Vol Up` | **Unavailable on One UI 8.0+** (and permanently unavailable on US/Canada Snapdragon models) | **Declining** (older unlocked Exynos/Global devices only) | **Knox eFuse (`0x1`) trips permanently** upon unlock (breaks Samsung Pass/Pay forever). Starting with **One UI 8.0** (July 2025+), Samsung silently removed the `OEM Unlocking` toggle globally on S25/Fold 7/Flip 7 and updated devices. |
| **OPPO / Vivo / iQOO / Honor / Huawei** | **F-Tier (Permanently Locked)** | None (official unlock portals discontinued or never offered) | Permanently blocked | **None** (non-root Shizuku/ADB tweaks only) | Huawei closed unlock codes in 2018; OPPO, Vivo, iQOO, and Honor enforce locked bootloaders on consumer devices. Use **[Chapter 04 (Shizuku & ADB)](04-SHIZUKU-ADB-AND-NON-ROOT-POWER.md)** instead. |

---

## OEM Deep-Dive Notes & Gotchas

### Google Pixel — Why It Remains the Modding Gold Standard
- **Cleanest unlock:** Enable *Developer Options* → toggle *OEM unlocking* → `adb reboot bootloader` → `fastboot flashing unlock`.
- **Full factory images & OTA archives:** Google publishes official signed factory images and full OTAs for every Pixel directly at [developers.google.com/android/images](https://developers.google.com/android/images), making soft-brick recovery trivial.
- **Custom AVB Key Re-locking:** Pixels support `fastboot flashing lock` with custom-signed Verified Boot keys (`avb_custom_key`). This lets **GrapheneOS** and **CalyxOS** run with full Verified Boot enabled, and lets advanced root users re-lock their bootloader while rooted using **[avbroot](https://github.com/chenxiaolong/avbroot)**.

### Samsung Galaxy — Knox eFuse & the One UI 8 Cutoff
- **US & Canada (`U` / `U1` / `W` models):** Have shipped with non-unlockable bootloaders for years.
- **Global / Exynos (`B` / `F` / `N` / `0` models):** Historically supported unlocking via *Developer Options → OEM Unlocking* followed by holding `Vol Up` inside Download Mode.
- **The July 2025 One UI 8 Change:** Starting with **One UI 8.0 (Android 16)**, Samsung removed the `OEM Unlocking` option globally across new flagships and updated builds. If you own an older Global Galaxy still on One UI 7 or earlier and plan to install LineageOS or root, **do not take the One UI 8 OTA** before verifying your model's XDA thread.
- **Knox eFuse (`0x0` → `0x1`):** Unlocking trips a physical one-time fuse. Even flashing stock firmware and relocking cannot reset `0x1` back to `0x0`.

### Xiaomi / Redmi / POCO — HyperOS Quotas & ARB Danger
- **MIUI vs. HyperOS:** Older MIUI devices used a simple 7-day Mi Unlock wait timer. Under **HyperOS (2024–2026)**, Global accounts must be at least 30 days old, apply through the **Xiaomi Community App** at midnight Beijing time (`UTC+8`) for limited daily slots, and are capped on unlocks per account per year.
- **Chinese SKU Warning:** Devices sold with China-region firmware require mainland Chinese Xiaomi Community credentials and have been effectively locked down in 2025–2026.
- **Companion Guide:** For a real-world Xiaomi/POCO walkthrough covering bootloader unlock, custom recovery, and LineageOS installation, see [`ish4ra/unofficial-lineageos-install-guide`](https://github.com/ish4ra/unofficial-lineageos-install-guide).

---

## Carrier-Locked vs. Factory-Unlocked Devices

Buying a phone directly from a US or regional carrier (Verizon, AT&T, T-Mobile, Japanese Docomo/au/SoftBank) is the #1 mistake new modders make:

| Purchase Channel | Typical Bootloader Reality | Recommendation |
|---|---|---|
| **Factory Unlocked (Direct from OEM / Retail)** | Matches the OEM's official unlock policy (e.g., Pixel, Nothing, OnePlus, Fairphone unlock immediately). | **Always buy factory unlocked** if modding or Custom ROMs matter to you. |
| **Verizon / AT&T Branded Models** | Bootloader unlock is almost always **permanently disabled in firmware** — even after paying off the phone and SIM-unlocking it. | Avoid for modding; stick to Shizuku & FOSS sideloading. |
| **T-Mobile Branded Models** | Usually requires full payoff + SIM unlock before `OEM Unlocking` becomes toggleable (or requires an OEM unlock token). | Verify exact model number (`SM-XXXX`, `CPHXXXX`, `Pixel GXXXX`) on XDA before buying. |

---

## Standard Fastboot Unlock Procedure

Applies to **Google Pixel**, **Nothing**, **OnePlus (Global)**, **Fairphone**, and standard AOSP-compliant devices:

1. **Back up everything** off your phone (photos, authenticator seeds, chats, local files).
2. Install official **Android SDK Platform Tools** (`adb` & `fastboot`) from [developer.android.com/tools/releases/platform-tools](https://developer.android.com/tools/releases/platform-tools).
3. On Android: **Settings → About phone → tap Build number 7 times** to enable *Developer Options*.
4. Go to **Settings → System → Developer options**:
   - Enable **OEM unlocking** (requires active internet connection on first boot so the device checks carrier eligibility).
   - Enable **USB debugging**.
5. Connect the phone via a reliable USB data cable and authorize the RSA fingerprint prompt on screen:
   ```bash
   adb devices
   adb reboot bootloader
   ```
6. Verify fastboot detects the device, then unlock:
   ```bash
   fastboot devices
   fastboot flashing unlock
   ```
   *(Older devices prior to 2016 or Motorola/Sony use `fastboot oem unlock` or `fastboot oem unlock <TOKEN>`.)*
7. Use the **Volume keys** on the phone screen to select **Unlock the bootloader**, and press **Power** to confirm.
8. The device wipes `/data` and reboots cleanly with an unlocked bootloader warning screen (this warning is normal and expected).

---

## Flashing & Partition Tools Reference

| Tool | Platforms | Supported OEMs | Plain-English Role | Verified Upstream Link |
|---|---|---|---|---|
| **Android SDK Platform Tools (`adb` / `fastboot`)** | Windows / macOS / Linux | Universal (Pixel, Nothing, OnePlus, Motorola, Xiaomi, Sony, Fairphone) | Official Google CLI for USB/Wi-Fi debugging, bootloader unlocking, and flashing partitions (`boot`, `init_boot`, `vbmeta`, `recovery`). | [developer.android.com](https://developer.android.com/tools/releases/platform-tools) |
| **Android Flash Tool (WebUSB)** | Chrome / Chromium / Brave | Google Pixel & AOSP | Official Google browser-based flasher to restore stock Pixel factory images or relock the bootloader with zero CLI setup. | [flash.android.com](https://flash.android.com/) |
| **Odin3** | Windows | Samsung Galaxy | Official Samsung flashing utility for flashing `.tar.md5` firmware (`BL`, `AP`, `CP`, `CSC`) and Magisk-patched `AP` images in Download Mode. | [XDA Odin Thread](https://xdaforums.com/t/patched-odin-3-13-1.3762572/) |
| **Heimdall** | Linux / macOS / Windows | Samsung Galaxy (legacy/mid-gen) | Open-source cross-platform alternative to Odin for flashing partitions over Samsung's Download Mode protocol. | [Benjamin-Dobell/Heimdall](https://github.com/Benjamin-Dobell/Heimdall) |
| **mtkclient** | Linux / Windows / macOS | MediaTek (`MT67xx`, `Dimensity`) | Open-source Python BROM/Preloader tool for full flash dumps, unbricking hard-bricked MediaTek devices, and reading/writing raw partitions. | [bkerler/mtkclient](https://github.com/bkerler/mtkclient) |
| **bkerler/edl** | Linux / Windows / macOS | Qualcomm Snapdragon (`EDL 9008`) | Open-source Qualcomm Sahara/Firehose client for reading/writing partitions and rescuing hard-bricked Snapdragon phones (requires a valid Firehose loader). | [bkerler/edl](https://github.com/bkerler/edl) |
| **QFIL / QPST** | Windows | Qualcomm Snapdragon | Official Qualcomm Flash Image Loader for flashing factory `.mbn`/`.elf` rawprogram XML images in `9008` EDL mode. | [qfiltool.com](https://qfiltool.com/) |
| **avbroot** | Linux / Windows / macOS | Pixel & AVB-capable devices | Patches full OTA ZIPs with Magisk/KernelSU and re-signs them with your own AVB keys so you can keep a **locked bootloader** while rooted. | [chenxiaolong/avbroot](https://github.com/chenxiaolong/avbroot) |

---

## Key Hardware Modes (Fastboot, Fastbootd, Download, EDL, BROM)

| Mode | How You Reach It | What It Can Do |
|---|---|---|
| **Bootloader (`fastboot`)** | `adb reboot bootloader` or `Power + Vol Down` (OEM-dependent) | Unlock/relock bootloader, switch A/B slots (`--set-active`), flash physical partitions (`boot`, `init_boot`, `recovery`, `vbmeta`). |
| **Userspace Fastboot (`fastbootd`)** | `adb reboot fastboot` or `fastboot reboot fastboot` | Runs inside Android 10+ recovery to resize and flash **logical partitions** inside `super` (`system`, `vendor`, `product`, GSIs). |
| **Recovery Mode** | `adb reboot recovery` or `Power + Vol Up` | Factory reset, ADB sideload signed OTAs, or boot into **TWRP / OrangeFox / LineageOS Recovery**. |
| **Samsung Download Mode** | Hold `Vol Up + Vol Down` while plugging in USB cable | Flash Samsung stock firmware or Magisk-patched `AP` archives via Odin/Heimdall. |
| **Qualcomm EDL (`9008`)** | `adb reboot edl`, EDL deep-flash cable, or motherboard test points | Emergency hardware recovery below the bootloader; rescues hard bricks if a compatible Firehose programmer exists. |
| **MediaTek BROM** | Hold `Vol Up + Vol Down` while connecting powered-off USB | Raw MediaTek boot-ROM interface used by `mtkclient` for full backups and unbricking. |

---

<div align="center">

[← 01 History & Timeline](01-HISTORY-AND-TIMELINE.md) · [Home](../README.md) · [Next: 03 Rooting & Modules Guide →](03-ROOTING-AND-MODULES-GUIDE.md)

</div>
