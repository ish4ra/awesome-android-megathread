<div align="center">

[← 03 Root & Modules](03-ROOTING-AND-MODULES-GUIDE.md) · [Home](../README.md) · **04 Shizuku & Non-Root** · [05 Sideloading & Stores →](05-SIDELOADING-STORES-AND-APK-ECOSYSTEM.md)

</div>

# Chapter 04 — Shizuku, ADB & The Non-Root Power-User Bible

You do **not** need root or an unlocked bootloader to transform a locked Samsung Galaxy (One UI 8+), Xiaomi HyperOS, OPPO, Vivo, or carrier-locked Android phone into a clean, debloated, power-user machine. By combining **Shizuku** (powered by Android 11+ Wireless Debugging), **ADB**, and **Device Owner** tools, you get ~80% of everyday root perks with **zero Knox trip, zero warranty impact, and 100% intact `STRONG` Play Integrity**.

---

## Table of Contents

- [How Shizuku Works (Plain English)](#how-shizuku-works-plain-english)
- [2-Minute PC-Free Shizuku Setup (Wireless Debugging)](#2-minute-pc-free-shizuku-setup-wireless-debugging)
- [Essential Shizuku & Non-Root Power Apps](#essential-shizuku--non-root-power-apps)
- [Device Owner Power (`Dhizuku` & `OwnDroid`)](#device-owner-power-dhizuku--owndroid)
- [Desktop Control & Mirroring (`scrcpy`)](#desktop-control--mirroring-scrcpy)
- [Practical ADB & Fastboot CLI Cookbook](#practical-adb--fastboot-cli-cookbook)

---

## How Shizuku Works (Plain English)

Ordinary Android apps run with limited unprivileged user permissions. **ADB shell (`uid=2000`)**, however, has elevated system API privileges — it can uninstall/disable OEM bloatware for user 0, grant special permissions (`WRITE_SECURE_SETTINGS`), bypass low target-SDK install blocks, freeze background apps, and inspect deep app metadata.

<img src="../assets/icons/shizuku.png" width="18" height="18" valign="middle" /> &nbsp;**[Shizuku](https://github.com/RikkaApps/Shizuku)** runs a tiny local binder service with `uid=2000` (via Wireless Debugging or USB ADB) or `uid=0` (if rooted) and safely brokers those privileged APIs to any Shizuku-compatible app you explicitly approve.

---

## 2-Minute PC-Free Shizuku Setup (Wireless Debugging)

Requires **Android 11–17** and an active Wi-Fi connection (no computer required):

1. Install **Shizuku** from **[RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku)** (or Google Play).
2. Enable **Developer Options**: *Settings → About phone → tap Build number 7 times*.
3. Open **Shizuku** → under *Start via Wireless debugging*, tap **Pairing**.
4. Tap **Developer options** → enable **Wireless debugging** → tap into **Wireless debugging** → tap **Pair device with pairing code**.
5. Pull down the notification shade, tap Shizuku's **"Pairing service found"** notification, and type the 6-digit pairing code.
6. Return to Shizuku and tap **Start** — within 3 seconds, Shizuku displays **`Shizuku is running`**.

> [!NOTE]
> **Reboot behavior:** Because Wireless Debugging stops on reboot, you simply tap **Start** inside Shizuku (with Wi-Fi + Wireless Debugging enabled) once after each phone restart — no re-pairing required. On Xiaomi/HyperOS, also enable **USB debugging (Security settings)** in Developer Options.

---

## Essential Shizuku & Non-Root Power Apps

| App | Requirement | What It Unlocks Without Root | Official Link |
|---|---|---|---|
| <img src="../assets/icons/shizuku.png" width="18" height="18" valign="middle" /> &nbsp;**Shizuku** | Android 11+ Wireless Debugging (or USB ADB) | Core system API broker enabling every Shizuku app below with zero root. | [RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku) |
| <img src="../assets/icons/canta.png" width="18" height="18" valign="middle" /> &nbsp;**Canta** | Shizuku | Clean on-device OEM debloater backed by the **Universal Android Debloater** safety ratings (`Recommended`, `Advanced`, `Expert`, `Unsafe`) with one-tap restore. | [samolego/Canta](https://github.com/samolego/Canta) |
| **UAD-NG (Universal Android Debloater Next Generation)** | PC + USB ADB | The authoritative cross-platform desktop debloater GUI with peer-reviewed safety descriptions for Samsung, Xiaomi, Google, OnePlus, Motorola, and carrier bloat. | [Universal-Debloater-Alliance/uad-ng](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation) |
| **Hail** | Shizuku / Dhizuku / Root | Freezes rarely used or battery-draining apps (`suspend` / `disable` / `hide`) so they consume zero RAM or background wakeups until launched. | [aistra0528/Hail](https://github.com/aistra0528/Hail) |
| **App Ops (Rikka)** | Shizuku / Root | Fine-grained control over hidden Android `appops` permissions (clipboard read, sensors, background run, wake locks, install packages) invisible in stock Settings. | [appops.rikka.app](https://appops.rikka.app/) |
| **IceBox** | Shizuku / Device Owner / Root | Classic polished app-freezer placing frozen apps into a dedicated cold-storage drawer with auto-refreeze on screen-off. | [Google Play / IceBox](https://play.google.com/store/apps/details?id=com.catchingnow.icebox) |
| **Install with Options** | Shizuku | Power-user APK installer that enables **downgrading apps without wiping data**, bypassing Android 14–17 low `targetSdk` blocks, granting all runtime permissions on install, and installing split APKs. | [zacharee/InstallWithOptions](https://github.com/zacharee/InstallWithOptions) |
| **aShell** | Shizuku | Local ADB shell terminal directly on your phone — run `pm`, `dumpsys`, `settings`, `logcat`, and `cmd` commands without a PC. | [sunilpaulmathew/ashell](https://github.com/sunilpaulmathew/ashell) |
| **SD Maid SE** | Stock + Shizuku (enhanced) | Open-source deep system cleaner (corpse finder after uninstalls, app cache cleaner, deduplicator, scheduled maintenance) by `d4rken`. | [d4rken-org/sdmaid-se](https://github.com/d4rken-org/sdmaid-se) |
| **SystemUI Tuner (`Tweaker`)** | Shizuku / ADB `WRITE_SECURE_SETTINGS` | Unlocks hidden Android UI tweaks (status bar icon hiding, animation scales, immersive/lockscreen tweaks, custom notification settings) without root. | [zacharee/Tweaker](https://github.com/zacharee/Tweaker) |
| **Swift Backup** | Stock / Shizuku / Root | Fast modern cloud/local backup for APKs, SMS, call logs, wallpapers (plus full app data + split APKs when rooted). | [swiftapps.org](https://swiftapps.org/) |
| **App Manager** | Stock / ADB / Shizuku / Root | Full-featured open-source package analyzer: tracker scanner, manifest/signing cert viewer, component disabler, APK exporter, and backup tool. | [MuntashirAkon/AppManager](https://github.com/MuntashirAkon/AppManager) |
| **LADB** | Android 11+ Wireless Debugging | Standalone local ADB shell client that connects directly to Android's built-in wireless ADB daemon without a separate computer. | [tytydraco/LADB](https://github.com/tytydraco/LADB) |
| **Smartspacer** | Stock / Shizuku | Replaces or extends Pixel's *At a Glance* widget with customizable plugins, media widgets, and smart triggers — even on non-Pixel devices. | [KieronQuinn/Smartspacer](https://github.com/KieronQuinn/Smartspacer) |
| **DSU Sideloader** | Shizuku / ADB | Test-drive any Project Treble **GSI** (LineageOS, Pixel GSI, Android betas) safely in a temporary Dynamic System Update slot without touching your real OS. | [VegaBobo/DSU-Sideloader](https://github.com/VegaBobo/DSU-Sideloader) |
| **Awesome Shizuku Directory** | Reference | Curated community catalog tracking 150+ Shizuku-powered Android apps. | [timschneeb/awesome-shizuku](https://github.com/timschneeb/awesome-shizuku) |

---

## Device Owner Power (`Dhizuku` & `OwnDroid`)

Android's **Device Owner (DO)** API (built for enterprise MDM fleets) sits one privilege tier above regular Shizuku ADB for policy controls — allowing silent app freezing, hiding apps, disabling camera/USB data, setting system-wide HTTP proxies, and locking down permissions without root.

| Tool | Requirement | What It Does | Official Link |
|---|---|---|---|
| **Dhizuku** | ADB one-time setup *(requires temporarily removing user accounts during activation)* | Shares Android **Device Owner** privileges cleanly with multiple apps (like `Hail`, `Amarok`, and `OwnDroid`) using a Shizuku-like permission model. | [IamR0s/Dhizuku](https://github.com/IamR0s/Dhizuku) |
| **OwnDroid** | Device Owner (or Shizuku/Dhizuku) | Open-source self-MDM control center exposing Android Enterprise policies: block app uninstall/install, freeze packages, network logging, FRP controls, and lockscreen rules. | [BinTianqi/OwnDroid](https://github.com/BinTianqi/OwnDroid) |

> [!WARNING]
> Before activating Device Owner via `adb shell dpm set-device-owner`, you must temporarily sign out of all accounts under *Settings → Passwords & accounts* (you can sign right back in immediately afterward). Never set a Device Owner you do not trust.

---

## Desktop Control & Mirroring (`scrcpy`)

<img src="../assets/icons/scrcpy.png" width="18" height="18" valign="middle" /> &nbsp;**[scrcpy](https://github.com/Genymobile/scrcpy)** (by Genymobile) is the gold standard for controlling any Android phone, tablet, or Android TV from Windows, macOS, or Linux — zero app installation on the phone, ultra-low latency (`35–70 ms`), full audio forwarding (`Android 11+`), clipboard sync, and virtual desktop mode.

```bash
# Basic high-quality USB mirroring with screen turned off & awake
scrcpy --turn-screen-off --stay-awake

# Wireless mirroring over Wi-Fi (connect USB once, then unplug)
scrcpy --tcpip

# Launch a virtual desktop display (great for multitasking or Samsung DeX-style workflows)
scrcpy --new-display=1920x1080/240

# Forward physical PC keyboard & mouse via OTG/UHID + record lossless MP4
scrcpy --keyboard=uhid --mouse=uhid --record=demo.mp4

# Mirror an Android TV box over local network
adb connect 192.168.1.50:5555 && scrcpy -s 192.168.1.50:5555 --max-size=1280
```

---

## Practical ADB & Fastboot CLI Cookbook

### Package Management & Safe Debloating
```bash
# List all installed packages matching a keyword
adb shell pm list packages | grep -i facebook

# Safely uninstall a bloatware app for user 0 (reversible without factory reset!)
adb shell pm uninstall -k --user 0 com.example.bloatware

# Restore a mistakenly uninstalled system app
adb shell cmd package install-existing com.example.bloatware

# Disable / re-enable an app without uninstalling it
adb shell pm disable-user --user 0 com.example.app
adb shell pm enable com.example.app
```

### Sideloading, Downgrading & Bypassing Android 14–17 Install Blocks
```bash
# Standard APK install (and exempt from Android Developer Verification store blocks)
adb install app.apk

# Bypass Android 14–17 minimum targetSdkVersion block for legacy apps
adb install --bypass-low-target-sdk-block old-app.apk

# Downgrade an app while keeping data (on debuggable/compatible builds) or reinstall
adb install -r -d app-older-version.apk

# Install split APKs cleanly in one command
adb install-multiple base.apk split_config.arm64_v8a.apk split_config.xxhdpi.apk

# Pull an installed app's APK path and extract it to your PC
adb shell pm path com.example.app
adb pull /data/app/~~xxxx/com.example.app-xxxx/base.apk ./extracted.apk
```

### System Tweaks, Permissions & Diagnostics
```bash
# Grant WRITE_SECURE_SETTINGS to SystemUI Tuner / Tasker / Brevent
adb shell pm grant com.zacharee1.systemuituner android.permission.WRITE_SECURE_SETTINGS

# Speed up UI animations to 0.5x (or 0.75x)
adb shell settings put global window_animation_scale 0.5
adb shell settings put global transition_animation_scale 0.5
adb shell settings put global animator_duration_scale 0.5

# Set Private DNS (DNS-over-TLS) via ADB (works even on Android TV where UI hides it!)
adb shell settings put global private_dns_mode hostname
adb shell settings put global private_dns_specifier dns.adguard-dns.com

# Check battery health cycles & charge counter
adb shell dumpsys battery

# Capture filtered error logcat to a file
adb logcat -d *:E > crash_log.txt
```

### Fastboot Essentials
```bash
# Check active A/B slot & bootloader lock state
fastboot getvar current-slot
fastboot getvar unlocked

# Switch active A/B slot (instant bootloop recovery after bad OTA/patch!)
fastboot --set-active=a   # or --set-active=b

# Boot a recovery or patched image temporarily ONCE without flashing it
fastboot boot twrp.img

# Flash init_boot or boot cleanly
fastboot flash init_boot magisk_patched.img
fastboot reboot
```

---

<div align="center">

[← 03 Root & Modules](03-ROOTING-AND-MODULES-GUIDE.md) · [Home](../README.md) · [Next: 05 Sideloading, Stores & APK Ecosystem →](05-SIDELOADING-STORES-AND-APK-ECOSYSTEM.md)

</div>
