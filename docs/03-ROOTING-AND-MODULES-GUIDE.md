<div align="center">

[← 02 Bootloader Matrix](02-BOOTLOADER-UNLOCKING-AND-OEM-MATRIX.md) · [Home](../README.md) · **03 Root & Modules** · [04 Shizuku & Non-Root →](04-SHIZUKU-ADB-AND-NON-ROOT-POWER.md)

</div>

# Chapter 03 — Rooting, KernelSU, Magisk, APatch, LSPosed & Play Integrity Guide (2026)

Android rooting in 2026 has evolved far beyond flashing a single `SuperSU.zip`. Depending on your kernel version (**GKI 2.0** vs. legacy non-GKI), security needs, and banking-app requirements, you can choose between userspace **Magisk** or kernel-space **KernelSU**, **KernelSU-Next**, **SukiSU-Nova**, and **APatch**.

---

## Table of Contents

- [Root Solutions Comparison (December 2026)](#root-solutions-comparison-december-2026)
- [Choosing `boot.img` vs. `init_boot.img` (Critical Rule)](#choosing-bootimg-vs-init_bootimg-critical-rule)
- [Step-by-Step: Rooting with Magisk](#step-by-step-rooting-with-magisk)
- [Step-by-Step: Rooting with KernelSU / KernelSU-Next / SukiSU-Nova](#step-by-step-rooting-with-kernelsu--kernelsu-next--sukisu-nova)
- [Step-by-Step: Rooting with APatch](#step-by-step-rooting-with-apatch)
- [Zygisk Implementations (`Zygisk Next`, `ReZygisk`, `NeoZygisk`)](#zygisk-implementations-zygisk-next-rezygisk-neozygisk)
- [Modern LSPosed & Vector Setup (`Android 9 – 17+`)](#modern-lsposed--vector-setup-android-9--17)
- [Play Integrity (`BASIC` / `DEVICE` / `STRONG`) Realities in Late 2026](#play-integrity-basic--device--strong-realities-in-late-2026)
- [Custom Recoveries (`TWRP`, `OrangeFox`, `PitchBlack`)](#custom-recoveries-twrp-orangefox-pitchblack)
- [Surviving Monthly OTA Updates Without Losing Root](#surviving-monthly-ota-updates-without-losing-root)

---

## Root Solutions Comparison (December 2026)

| Root Solution | Architecture | Kernel Requirement | Built-In Stealth / Hiding | Module Ecosystem | Best For | Official Link |
|---|---|---|---|---|---|---|
| <img src="../assets/icons/magisk.png" width="18" height="18" valign="middle" /> &nbsp;**Magisk** | Userspace (`ramdisk` patch) | Any Android 6.0+ device (GKI or non-GKI) | Built-in `Zygisk` + `DenyList` (pair with `Shamiko` or `ReZygisk`) | Universal standard (virtually every module supports Magisk) | Universal compatibility, legacy devices, simplest OTA survival | [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk) |
| <img src="../assets/icons/kernelsu.png" width="18" height="18" valign="middle" /> &nbsp;**KernelSU** | Kernel-space (`GKI` LKM or built-in) | Android 12+ GKI 2.0 (`5.10+`, `5.15`, `6.1`, `6.6`, `6.12`) or custom compiled kernel | **Excellent** (kernel-level `umount` + strict per-app `su` allowlist) | Magisk/KSU modules + WebUI (`ReZygisk` / `Zygisk Next` for Zygisk) | Modern GKI devices wanting clean, official kernel-level root | [tiann/KernelSU](https://github.com/tiann/KernelSU) |
| **KernelSU-Next** | Kernel-space fork of KernelSU | GKI 2.0 (`LKM` / `GKI`) + broader non-GKI backports | **Excellent** (first-class **SUSFS** integration & updated Magic Mount / OverlayFS) | Full KSU + Magisk modules + WebUI | Power users seeking maximum root stealth with SUSFS support | [KernelSU-Next/KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) |
| **SukiSU-Nova** *(formerly SukiSU-Ultra)* | Kernel-space KSU fork + KPM | GKI 2.0 + custom kernels | **Top-tier** (native **SUSFS** + KernelPatch Module `.kpm` loading) | Full KSU modules + `.kpm` kernel modules | Enthusiasts combining KernelSU ergonomics with `.kpm` kernel patching | [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) |
| <img src="../assets/icons/apatch.png" width="18" height="18" valign="middle" /> &nbsp;**APatch** | Kernel-space (`KernelPatch` binary patch) | Any ARM64 Linux kernel `3.18 – 6.x` (no source code needed!) | **Very Good** (kernel-level `SuperKey` + `Exclude modifications`) | Standard Android modules (`.zip`) + KernelPatch Modules (`.kpm`) | Non-GKI phones that want kernel-space root without compiling a kernel | [bmax121/APatch](https://github.com/bmax121/APatch) |

> [!TIP]
> **Quick Recommendation (December 2026):**
> - If your phone launched with **Android 12–17 (GKI 2.0)** and you care about banking-app stealth, start with **KernelSU** or **KernelSU-Next** (LKM mode) paired with **ReZygisk** or **Dr-TSNG/ZygiskNext**.
> - If your phone runs an older **non-GKI kernel** and you want kernel-space root without compiling a kernel, use **APatch**.
> - If you want the simplest, most battle-tested universal workflow across any device, **Magisk** remains rock-solid.

---

## Choosing `boot.img` vs. `init_boot.img` (Critical Rule)

Patching the wrong partition is the most common mistake on Android 13–17 devices:

| Device Launch Android Version | Partition for **Magisk** | Partition for **KernelSU (LKM)** | Partition for **APatch** |
|---|---|---|---|
| **Launched on Android 12 or older** *(even if upgraded to Android 14–16)* | `boot.img` | `boot.img` (GKI 2.0 required) | `boot.img` |
| **Launched on Android 13, 14, 15, 16, or 17** *(e.g. Pixel 7–10, Nothing Phone 2/3a, OnePlus 11–13)* | **`init_boot.img`** | **`init_boot.img`** (LKM) or `boot.img` (full GKI replacement) | **`boot.img`** *(always the kernel image!)* |
| **Samsung Galaxy (Legacy One UI ≤ 7)** | Full `AP_*.tar.md5` archive | Custom kernel / GKI `boot.img` | `boot.img` inside `AP` tar |

> [!CAUTION]
> Always extract `boot.img` or `init_boot.img` from the **exact stock firmware build number** currently installed on your phone (using tools like `payload-dumper-go` for A/B `payload.bin` OTAs or Google's official Pixel factory ZIPs). Flashing an image from a mismatched build causes immediate bootloops.

---

## Step-by-Step: Rooting with Magisk

1. Unlock your bootloader ([Chapter 02](02-BOOTLOADER-UNLOCKING-AND-OEM-MATRIX.md)).
2. Obtain your exact current stock `init_boot.img` (Android 13+ launch devices) or `boot.img` (older devices) and copy it to `/sdcard/Download`.
3. Download and install the official **Magisk APK** exclusively from **[topjohnwu/Magisk Releases](https://github.com/topjohnwu/Magisk/releases)** (never from unofficial `magiskmanager.com` clone sites).
4. Open Magisk → tap **Install** → **Select and Patch a File** → pick your stock `init_boot.img` (or `boot.img`).
5. Copy the resulting `magisk_patched-*.img` back to your PC:
   ```bash
   adb pull /sdcard/Download/magisk_patched-XXXXX.img .
   adb reboot bootloader
   ```
6. Flash to the matching partition (for Android 13+ launch devices, use `init_boot`; for older devices, use `boot`):
   ```bash
   fastboot flash init_boot magisk_patched-XXXXX.img
   fastboot reboot
   ```
7. Open the Magisk app after boot and complete any prompted additional environment setup.

---

## Step-by-Step: Rooting with KernelSU / KernelSU-Next / SukiSU-Nova

On GKI 2.0 devices (`uname -r` shows e.g. `6.1.xx-android14-...` or `6.6.xx-android15-...`), **LKM (Loadable Kernel Module) mode** is the cleanest method because it keeps your stock kernel intact:

1. Check your kernel version in **Settings → About phone → Android version → Kernel version** (or via `adb shell uname -r`).
2. Install the official Manager APK from **[tiann/KernelSU](https://github.com/tiann/KernelSU)**, **[KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)**, or **[SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)**.
3. Copy your stock `init_boot.img` (or `boot.img` if your device has no `init_boot`) to the phone.
4. Open the Manager → **Install → Select and patch a file** → select the matching KMI/GKI version if prompted.
5. Pull the patched image to your PC and flash via `fastboot`:
   ```bash
   adb reboot bootloader
   fastboot flash init_boot kernelsu_patched_XXXXX.img
   fastboot reboot
   ```
6. **Grant root strictly per-app:** Unlike Magisk, KernelSU denies root (`uid=0`) to all apps by default and automatically unmounts modules (`umount`) for non-root apps, providing strong out-of-the-box stealth.

---

## Step-by-Step: Rooting with APatch

1. Install **APatch Manager** from **[bmax121/APatch](https://github.com/bmax121/APatch)**.
2. Copy your stock **`boot.img`** (always `boot.img`, never `init_boot.img`, because APatch patches the Linux kernel binary directly) to `/sdcard/Download`.
3. Open APatch → tap the **Patch** icon → choose a strong **SuperKey** password (store it in your password manager!) → select `boot.img`.
4. Pull `apatch_patched_*.img` to your PC and flash:
   ```bash
   adb reboot bootloader
   fastboot flash boot apatch_patched_XXXXX.img
   fastboot reboot
   ```
5. Open APatch, unlock with your SuperKey, and install the **AndroidPatch** layer to enable standard root module ZIPs alongside `.kpm` kernel modules.

---

## Zygisk Implementations (`Zygisk Next`, `ReZygisk`, `NeoZygisk`)

`Zygisk` injects modules into Android's `Zygote` process (required by **LSPosed**, **PlayIntegrityFork**, **Zygisk-Detach**, and many modern modules). Because KernelSU and APatch do not bundle Zygisk natively — and many Magisk users prefer stealthier standalone Zygisk implementations — you choose **one** Zygisk provider:

| Zygisk Provider | License | Supported Root Managers | Highlights (Dec 2026) | Official Link |
|---|---|---|---|---|
| **Zygisk Next** | Closed-source | Magisk, KernelSU, KernelSU-Next, APatch | The reference standalone Zygisk implementation. Moved to `Dr-TSNG/ZygiskNext` after `LSPosed/ZygiskNext` was archived in Nov 2026. Pairs cleanly with `Shamiko`. | [Dr-TSNG/ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext) |
| **ReZygisk** | Open-source (GPL) | Magisk, KernelSU, KernelSU-Next, APatch | Leading fully open-source, transparent re-implementation of Zygisk focused on clean unmounting and minimal detection footprint. | [PerformanC/ReZygisk](https://github.com/PerformanC/ReZygisk) |
| **NeoZygisk** | Open-source | Magisk, KernelSU, APatch | Ptrace-based Zygisk injection by `JingMatrix` with built-in trace cleanup (designed to pair smoothly with `JingMatrix/Vector` without needing `Shamiko`). | [JingMatrix/NeoZygisk](https://github.com/JingMatrix/NeoZygisk) |
| **Magisk Built-In Zygisk** | Open-source | Magisk only | Toggle inside Magisk Settings. Turn **OFF** if installing `Zygisk Next`, `ReZygisk`, or `NeoZygisk` instead. | [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk) |

---

## Modern LSPosed & Vector Setup (`Android 9 – 17+`)

LSPosed provides the modern Xposed ART hooking API (`LSPlant`) scoped strictly to the individual apps you enable — keeping overhead minimal and hiding hooks from unselected apps.

| Framework | Status (Dec 2026) | Android Range | Notes | Official Link |
|---|---|---|---|---|
| <img src="../assets/icons/lsposed.png" width="18" height="18" valign="middle" /> &nbsp;**LSPosed (v2.x)** | **Active** | Android 9 – 18 | Official upstream framework supporting both legacy Xposed API and Modern `libxposed` API 102. | [LSPosed/LSPosed](https://github.com/LSPosed/LSPosed) |
| **Vector** *(formerly JingMatrix/LSPosed)* | **Active** | Android 9 – 17+ | High-velocity community fork with early Android 16/17 readiness, CLI manager support, and tight `NeoZygisk` compatibility. | [JingMatrix/Vector](https://github.com/JingMatrix/Vector) |
| **LSPosed_mod** | **Active** | Android 9 – 16+ | Popular fork preserving classic features and extended compatibility tweaks. | [mywalkb/LSPosed_mod](https://github.com/mywalkb/LSPosed_mod) |

**Installation:** Ensure exactly **one** Zygisk implementation is active → flash the LSPosed or Vector `.zip` in your root manager → reboot → open the LSPosed Manager from the persistent notification (or via the dialer code `*#*#5776733#*#*` / module Action button).

---

## Play Integrity (`BASIC` / `DEVICE` / `STRONG`) Realities in Late 2026

Following Google's **May 2025 Android 13+ Play Integrity enforcement**, passing attestation on rooted devices and Custom ROMs is significantly stricter than the old SafetyNet era. Understand the exact three tiers honestly:

| Play Integrity Verdict | What It Checks (Android 13–17) | Typical Apps Requiring It | Realistic Status on Rooted Devices (Dec 2026) |
|---|---|---|---|
| **`MEETS_BASIC_INTEGRITY`** | Basic software integrity & absence of obvious root/tampering flags | Most retail apps, McDonald's, basic games | **Reliable** with `PlayIntegrityFork` + proper root hiding (`DenyList` / `umount` / `ReZygisk`). |
| **`MEETS_DEVICE_INTEGRITY`** | Certified OEM build + hardware-backed KeyMint attestation (enforced on Android 13+ since May 2025) | Google Wallet (tap-to-pay), many banking apps, RCS messaging, ChatGPT | **Cat-and-mouse:** Requires `PlayIntegrityFork` + **`TrickyStore`** (plus valid hardware attestation configuration; leaked public keyboxes are regularly revoked by Google). |
| **`MEETS_STRONG_INTEGRITY`** | Hardware-backed TEE/StrongBox proof of a **locked bootloader** + recent security patch level (`< 1 year`) | High-security banking apps, corporate MDM, select competitive games | **Fragile on unlocked bootloaders:** Requires `TrickyStore` with an unrevoked hardware keybox (which Google continuously blacklists). **Zero-maintenance solution:** keep banking on a locked stock phone or GrapheneOS where supported. |

### Core Play Integrity & Root-Hiding Stack

| Module | Role | Official Link |
|---|---|---|
| **PlayIntegrityFork** | Actively maintained `osm0sis` fork spoofing certified Pixel Beta fingerprints (`autopif2.sh`) and custom props cleanly without bloated hooks. | [osm0sis/PlayIntegrityFork](https://github.com/osm0sis/PlayIntegrityFork) |
| **KOWX712/PlayIntegrityFix** | Popular community continuation of PlayIntegrityFix with toggleable `spoofBuild` / `spoofProvider` options for pairing with TrickyStore. | [KOWX712/PlayIntegrityFix](https://github.com/KOWX712/PlayIntegrityFix) |
| **TrickyStore** | Intercepts Android KeyStore/KeyMint attestation calls to present clean bootloader lock state and certificate chains for target packages. | [5ec1cff/TrickyStore](https://github.com/5ec1cff/TrickyStore) |
| **Tricky-Addon** | WebUI companion for TrickyStore to manage `target.txt` package lists and security patch dates cleanly. | [KOWX712/Tricky-Addon-Update-Target-List](https://github.com/KOWX712/Tricky-Addon-Update-Target-List) |
| **Zygisk-Assistant** | Open-source Zygisk root-hiding module designed for Magisk, KernelSU, and APatch. | [snake-4/Zygisk-Assistant](https://github.com/snake-4/Zygisk-Assistant) |
| **Shamiko** | Closed-source hiding module by LSPosed team for `Magisk` (disable Enforce DenyList) and `Zygisk Next` (distributed via [LSPosed/LSPosed.github.io](https://github.com/LSPosed/LSPosed.github.io/releases)). | [LSPosed Releases](https://github.com/LSPosed/LSPosed.github.io/releases) |
| **SUSFS (`susfs4ksu-module`)** | Kernel-level VFS hiding companion module for SUSFS-patched KernelSU / KernelSU-Next / SukiSU-Nova kernels. | [sidex15/susfs4ksu-module](https://github.com/sidex15/susfs4ksu-module) |
| **Hide My Applist (HMA / HMAL)** | LSPosed module that blocks nosey banking apps from querying installed root/LSPosed manager package names (`PackageManager` filtering). | [Dr-TSNG/Hide-My-Applist](https://github.com/Dr-TSNG/Hide-My-Applist) · [pumPCin/HMAL](https://github.com/pumPCin/HMAL) |
| **Key Attestation Checker** | Diagnostic utility by `vvb2060` to inspect your device's exact TEE/StrongBox hardware certificate chain and verified boot state. | [vvb2060/KeyAttestation](https://github.com/vvb2060/KeyAttestation) |

> [!NOTE]
> **We never link to leaked/stolen OEM `keybox.xml` files.** Sharing leaked OEM attestation private keys violates copyright/security policies and gets revoked by Google within days anyway.

---

## Custom Recoveries (`TWRP`, `OrangeFox`, `PitchBlack`)

On modern Android 12–17 devices with **File-Based Encryption (FBE v2)** and **A/B partitions**, you **no longer need** a custom recovery just to root (fastboot patching `init_boot.img`/`boot.img` is cleaner and safer). Custom recoveries remain valuable for flashing Custom ROMs, kernels, GApps, and offline zip recovery.

| Recovery | Strengths | Official Link |
|---|---|---|
| <img src="../assets/icons/twrp.png" width="18" height="18" valign="middle" /> &nbsp;**TWRP (Team Win Recovery Project)** | The original touch custom recovery supporting ZIP flashing, ADB sideload, partition backups, and terminal rescue. | [twrp.me](https://twrp.me/) · [GitHub](https://github.com/TeamWin/Team-Win-Recovery-Project) |
| **OrangeFox Recovery** | Polished TWRP-based recovery with modern UI, built-in MIUI/HyperOS OTA survival helpers, file manager, and frequent decryption updates (especially popular on Xiaomi/POCO). | [orangefox.download](https://orangefox.download/) |
| **PitchBlack Recovery Project (PBRP)** | Material-themed TWRP derivative with built-in Magisk tools and wide community device builds. | [PitchBlackRecoveryProject](https://github.com/PitchBlackRecoveryProject/android_bootable_recovery) |
| **LineageOS Recovery** | Minimal, rock-solid recovery bundled with every official LineageOS build; ideal for clean `adb sideload` ROM/GApps installs without FBE decryption headaches. | [lineageos.org](https://lineageos.org/) |

---

## Surviving Monthly OTA Updates Without Losing Root

### Method 1: A/B Seamless OTA Survival (Magisk & KernelSU LKM)
1. **Disable automatic reboot** after OTA in *Developer Options → Automatic system updates*.
2. **Restore stock images** before taking the OTA:
   - In Magisk: **Uninstall Magisk → Restore Images** (do **not** reboot!).
3. Install the system OTA update in Android Settings — **do NOT tap "Restart now"** when it finishes!
4. Switch back to **Magisk** (or **KernelSU LKM**): tap **Install → Install to Inactive Slot (After OTA)**.
5. Now reboot — your phone boots into the updated Android slot with root preserved automatically.

### Method 2: Locked-Bootloader Rooted OTAs (`avbroot` + `Custota`)
For **Google Pixel** and AVB-capable devices, **[avbroot](https://github.com/chenxiaolong/avbroot)** patches full official OTA ZIPs with Magisk or KernelSU and signs them with your own private AVB key — allowing you to **re-lock your bootloader** while staying rooted and taking seamless OTAs via **[Custota](https://github.com/chenxiaolong/Custota)**.

---

<div align="center">

[← 02 Bootloader Matrix](02-BOOTLOADER-UNLOCKING-AND-OEM-MATRIX.md) · [Home](../README.md) · [Next: 04 Shizuku, ADB & Non-Root Power →](04-SHIZUKU-ADB-AND-NON-ROOT-POWER.md)

</div>
