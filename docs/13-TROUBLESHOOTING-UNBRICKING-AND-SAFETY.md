<div align="center">

[← 12 Android TV & Tablets](12-ANDROID-TV-GOOGLE-TV-AND-TABLETS.md) · [Home](../README.md) · **13 Unbricking & Safety** · [14 Dev, Termux & RE →](14-DEVELOPER-TERMUX-AND-SECURITY-RESEARCH.md)

</div>

# Chapter 13 — Troubleshooting, Bootloop Rescue, Unbricking & Safety Guide

Modding Android is remarkably forgiving **if you know the rescue commands before something goes wrong**. Almost every "brick" encountered during rooting, module testing, or ROM flashing is a **soft brick** that takes less than 5 minutes to fix without losing your data.

---

## Table of Contents

- [1. Module Bootloop Rescue (Zero Data Loss)](#1-module-bootloop-rescue-zero-data-loss)
- [2. A/B Slot Switching Rescue (`fastboot --set-active`)](#2-ab-slot-switching-rescue-fastboot---set-active)
- [3. Soft Brick vs. Hard Brick — Unbricking by OEM](#3-soft-brick-vs-hard-brick--unbricking-by-oem)
- [4. Play Integrity & Banking App Troubleshooting Checklist](#4-play-integrity--banking-app-troubleshooting-checklist)
- [5. APK Safety Verification Checklist (Before Installing Anything)](#5-apk-safety-verification-checklist-before-installing-anything)
- [6. Scam & Fake-Root Red Flags](#6-scam--fake-root-red-flags)

---

## 1. Module Bootloop Rescue (Zero Data Loss)

If your phone gets stuck on the boot animation right after flashing a bad **Magisk**, **KernelSU**, **APatch**, or **LSPosed** module, **DO NOT factory reset!** Use Safe Mode or ADB module removal first:

### Method A: Magisk Safe Mode & ADB Removal
- **Hardware Safe Mode:** Force reboot; as soon as the boot animation appears, press and hold **`Volume Down`** until Android finishes booting into Safe Mode. Magisk automatically disables every installed module! Reboot normally, open Magisk, and uninstall the culprit module.
- **ADB Rescue (works even mid-bootloop if USB Debugging was authorized):**
  ```bash
  adb wait-for-device shell magisk --remove-modules
  ```
  The moment `adbd` initializes during the bootloop, Magisk strips all modules and automatically triggers a clean reboot!

### Method B: KernelSU / KernelSU-Next / SukiSU-Nova Safe Mode
- **Hardware Safe Mode:** During the OEM boot logo / early boot sequence, **press `Volume Down` 3 times rapidly** (or hold `Volume Down` into Android Safe Mode). KernelSU detects the safe-mode trigger and disables all modules cleanly so Android boots normally.
- **ADB / Recovery Cleanup:** Remove the bad module folder directly inside `/data/adb/modules/<module_id>` (or create an empty file `/data/adb/modules/<module_id>/disable`).

### Method C: Flash Stock `init_boot.img` / `boot.img`
If your patched boot image itself fails to boot (wrong Android build or incompatible GKI kernel):
```bash
fastboot flash init_boot stock_init_boot.img   # (or boot stock_boot.img on Android <=12 launch devices)
fastboot reboot
```
Your phone boots immediately back to unrooted stock Android with **100% of your data intact**.

---

## 2. A/B Slot Switching Rescue (`fastboot --set-active`)

On **A/B seamless devices** (Pixel, OnePlus, Nothing, Motorola, newer Xiaomi), if a bad OTA or patch broke your current slot (e.g., `slot b`), you can flip instantly back to your previous working slot (`slot a`):

```bash
fastboot getvar current-slot
# If current-slot is b, switch back to a:
fastboot --set-active=a
fastboot reboot
```

---

## 3. Soft Brick vs. Hard Brick — Unbricking by OEM

| Brick Type | Symptoms | Recoverability |
|---|---|---|
| **Soft Brick** | Stuck on boot animation, boots straight to `fastboot`, Recovery, or Samsung Download Mode | **100% recoverable at home** by flashing stock firmware images via fastboot / Odin / MiFlash / Android Flash Tool. |
| **Hard Brick** | Completely black screen, no vibration, no fastboot/recovery; PC detects **`Qualcomm HS-USB QDLoader 9008`** or **`MediaTek PreLoader / BROM`** | Recoverable via **EDL 9008** or **MediaTek BROM (`mtkclient`)**, depending on whether an unsigned/community Firehose programmer exists for your OEM. |

### OEM-Specific Unbrick Tools

| OEM | Soft-Brick Recovery Tool | Hard-Brick Recovery Path |
|---|---|---|
| **Google Pixel** | **[Android Flash Tool](https://flash.android.com/)** (WebUSB) or official factory image `flash-all.sh` / `.bat` | Google Pixel factory rescue images + official warranty/service if ABL is corrupted. |
| **Samsung Galaxy** | **Odin3** (Windows) / **[Heimdall](https://github.com/Benjamin-Dobell/Heimdall)** (Linux/macOS) flashing full 4-file stock firmware (`BL`, `AP`, `CP`, `CSC`; use `HOME_CSC` to preserve data if compatible) | Samsung EDL / authorized service (Samsung Knox/Snapdragon EDL loaders are signed). |
| **Xiaomi / Redmi / POCO** | **MiFlash Tool** (Fastboot ROM `.tgz`) — **CRITICAL: always select `clean all` (NEVER `clean all and lock` on a cross-region ROM or custom recovery!)** | **MediaTek models:** **[mtkclient](https://github.com/bkerler/mtkclient)** (BROM mode). **Qualcomm models:** Authorized EDL / `bkerler/edl` if leaked Firehose exists. |
| **OnePlus** | Fastboot Enhanced / Official Full OTA | Legacy OnePlus (≤ 9/10): **MSMDownloadTool** (EDL 9008). Newer OnePlus (11–13): Requires signed Oplus EDL tool/auth. |
| **Motorola** | **Motorola Software Fix** (official Rescue & Smart Assistant) | `blankflash` Qualcomm EDL bundles (XDA model threads) or `mtkclient` (MediaTek Moto G models). |
| **MediaTek Devices (Universal)** | Standard `fastboot` / SP Flash Tool | **[bkerler/mtkclient](https://github.com/bkerler/mtkclient)** (open-source BROM dumper & flasher). |
| **Qualcomm Devices (Universal)** | Standard `fastboot` / `QFIL` | **[bkerler/edl](https://github.com/bkerler/edl)** (requires device-specific Firehose `.elf`/`.mbn`). |

---

## 4. Play Integrity & Banking App Troubleshooting Checklist

If a banking, payment, or government app refuses to open on a rooted phone or Custom ROM, troubleshoot systematically in order:

1. **Verify actual verdicts first:** Check `BASIC` / `DEVICE` / `STRONG` in Google Play Store (*Settings → About → tap Play Store version 7 times → General → Developer options → Check integrity*) and inspect hardware attestation with **[Key Attestation](https://github.com/vvb2060/KeyAttestation)**.
2. **Ensure root is actually hidden from that specific app:**
   - **Magisk:** Add the app to **Configure DenyList** (and check all sub-processes!). If using `Shamiko`, keep *Enforce DenyList* **OFF**; if not using `Shamiko`, turn it **ON** or switch to `ReZygisk` + `Zygisk-Assistant`. Also use **Hide the Magisk app** (repackages Magisk under a random package name).
   - **KernelSU / KernelSU-Next:** Verify **`Umount modules`** is enabled by default for non-root apps; add **SUSFS** if your kernel supports it.
3. **Hide root/LSPosed app list:** Many banking apps simply scan `PackageManager` for `com.topjohnwu.magisk`, `org.lsposed.manager`, or `com.termux`. Configure **[Hide My Applist](https://github.com/Dr-TSNG/Hide-My-Applist)** (or **[HMAL](https://github.com/pumPCin/HMAL)**) in whitelist/blacklist mode for the banking app.
4. **Update Play Integrity modules:** Run **[PlayIntegrityFork](https://github.com/osm0sis/PlayIntegrityFork)** action script (`autopif2.sh`) to refresh fingerprints, and ensure **[TrickyStore](https://github.com/5ec1cff/TrickyStore)** targets `com.google.android.gms` and `com.android.vending` cleanly via **[Tricky-Addon](https://github.com/KOWX712/Tricky-Addon-Update-Target-List)**.
5. **Clear app data & reboot** after changing hiding rules — many banking apps cache a "rooted detected" flag permanently in their SharedPreferences until their data is wiped.
6. **Check non-root triggers:** Some aggressive banking apps complain simply because **USB Debugging** or **Developer Options** is toggled ON, or an **Accessibility Service** (like a screen overlay) is active!

---

## 5. APK Safety Verification Checklist (Before Installing Anything)

Before sideloading any APK from outside F-Droid / Accrescent / Google Play:

| Step | Tool | What to Verify |
|---|---|---|
| **1. Source Check** | Official GitHub Releases / F-Droid / APKMirror | Confirm the repo owner matches the real project (check star count, commit history, and official links — watch for typosquatted clones!). |
| **2. Cryptographic Signature Check** | **[AppVerifier](https://github.com/soupslurpr/AppVerifier)** / **[App Manager](https://github.com/MuntashirAkon/AppManager)** | Verify the APK's SHA-256 signing certificate fingerprint matches the official developer's published hash. |
| **3. Multi-AV Scan** | **[VirusTotal](https://www.virustotal.com/)** | Upload unfamiliar APKs or check their SHA-256 hash. *(Note: 1–2 generic heuristic flags like `PUP/RiskTool` are common on open-source root/patcher apps; 5+ major AV detections or `Banker`/`Spyware` flags = immediate delete!)* |
| **4. Tracker & Permission Audit** | **[Exodus Privacy](https://reports.exodus-privacy.eu.org/)** / **Aurora Store** | Check why a simple flashlight or wallpaper app is asking for `Accessibility`, `SMS`, `Contacts`, or `Install Unknown Apps` — never grant Accessibility to untrusted APKs! |

---

## 6. Scam & Fake-Root Red Flags

- **Fake "One-Click Root APKs" (`KingoRoot`, `KingRoot`, `iRoot`, `360Root`, `OneClickRoot`, `RootGenius`):** Cannot root Android 8–17; known for injecting persistent adware, telemetry, and unwanted apps.
- **Fake "Pre-Patched ReVanced" Websites (`revanced.net`, `revanced.io`, `youtubevanced.com`):** The **only** official ReVanced website is **[revanced.app](https://revanced.app/)** (and **[ReVanced on GitHub](https://github.com/ReVanced/revanced-manager)**). Always patch your own official APK locally.
- **Fake Magisk Domains (`magiskmanager.com`, `magiskapp.com`, `magiskzip.com`):** Unofficial ad-funded clone sites. The **only** official Magisk source is **[topjohnwu/Magisk](https://github.com/topjohnwu/Magisk)**.
- **Paid "Remote Bootloader Unlock" Scammers on Telegram/YouTube:** Be extremely wary of strangers demanding crypto/gift cards to unlock permanently locked Samsung One UI 8, Huawei, or Verizon bootloaders — the overwhelming majority are scams.
- **"Free Unlocked Mod APK" Warez Sites:** Frequently inject banking trojans (Accessibility keyloggers, overlay stealers, and session-cookie hijackers) into pirated paid APKs. Stick to legitimate FOSS apps and DIY open-source patchers.

---

<div align="center">

[← 12 Android TV & Tablets](12-ANDROID-TV-GOOGLE-TV-AND-TABLETS.md) · [Home](../README.md) · [Next: 14 Developer, Termux & Security Research →](14-DEVELOPER-TERMUX-AND-SECURITY-RESEARCH.md)

</div>
