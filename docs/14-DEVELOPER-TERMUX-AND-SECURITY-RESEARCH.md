<div align="center">

[← 13 Unbricking & Safety](13-TROUBLESHOOTING-UNBRICKING-AND-SAFETY.md) · [Home](../README.md) · **14 Dev, Termux & RE** · [15 Legacy & Communities →](15-LEGACY-ANDROID-AND-COMMUNITIES.md)

</div>

# Chapter 14 — Developer Workflows, Termux Linux & Android Security Research

Android's open Linux foundation, ART bytecode model, and rich instrumentation tooling make it both a pocket Linux developer workstation (**Termux**) and one of the best platforms for learning mobile reverse engineering, dynamic instrumentation, and AOSP/kernel compilation.

---

## Table of Contents

- [Full Termux Linux Workstation Setup (`proot-distro` + `Termux:X11`)](#full-termux-linux-workstation-setup-proot-distro--termuxx11)
- [Android Reverse-Engineering & Static Analysis Toolchain](#android-reverse-engineering--static-analysis-toolchain)
- [Dynamic Instrumentation & SSL Pinning Research (`Frida`, `Objection`, `ProxyPin`)](#dynamic-instrumentation--ssl-pinning-research-frida-objection-proxypin)
- [Building AOSP / LineageOS Custom ROMs](#building-aosp--lineageos-custom-roms)
- [Building Custom GKI & KernelSU / SUSFS Kernels](#building-custom-gki--kernelsu--susfs-kernels)
- [Writing Modern LSPosed / Xposed Modules](#writing-modern-lsposed--xposed-modules)

---

## Full Termux Linux Workstation Setup (`proot-distro` + `Termux:X11`)

> [!IMPORTANT]
> **Always install Termux from [GitHub Releases](https://github.com/termux/termux-app/releases) or [F-Droid](https://f-droid.org/packages/com.termux/).** Never use legacy Google Play builds (they use incompatible package signing keys and outdated target-SDK constraints).

```bash
# 1. Update packages & grant shared storage access (/sdcard -> ~/storage/shared)
pkg update && pkg upgrade -y
termux-setup-storage

# 2. Install core developer essentials
pkg install -y git curl wget openssh python nodejs-lts clang cmake ripgrep jq tmux neovim ffmpeg

# 3. Run an SSH server on your phone (port 8022) so you can code from your laptop
passwd
sshd

# 4. Install a full Debian or Ubuntu userspace via proot-distro (zero root!)
pkg install -y proot-distro
proot-distro install debian
proot-distro login debian
```

### Launching a Hardware-Accelerated Linux Desktop (`Termux:X11`)
1. Install the **[Termux:X11](https://github.com/termux/termux-x11)** companion APK.
2. Inside Termux:
   ```bash
   pkg install -y x11-repo
   pkg install -y termux-x11-nightly xfce4 pulseaudio
   termux-x11 :0 -xstartup "dbus-launch --exit-with-session xfce4-session"
   ```
3. Switch to the **Termux:X11** app (or plug into a USB-C HDMI monitor / Samsung DeX) for a full 60+ FPS desktop Linux environment right on your Android device!

---

## Android Reverse-Engineering & Static Analysis Toolchain

| Tool | Environment | Plain-English Role | Official Link |
|---|---|---|---|
| **jadx (`jadx-gui`)** | Windows / macOS / Linux | **The #1 Android decompiler.** Decompiles `.apk`, `.dex`, `.aar`, and `.jar` binaries directly into readable, searchable Java/Kotlin source code with cross-references and resource decoding. | [skylot/jadx](https://github.com/skylot/jadx) |
| **Apktool** | Windows / macOS / Linux | Disassembles APKs cleanly into editable `smali` bytecode and decoded `AndroidManifest.xml` / `res/` resources, then rebuilds modified APKs for re-signing. | [iBotPeaches/Apktool](https://github.com/iBotPeaches/Apktool) |
| **MT Manager** | Android (On-Device) | Feature-packed closed-source dual-pane Android APK editor with on-device DEX/smali editor, XML viewer, ARSC translator, and one-tap v1–v3 APK re-signing (popular among Android modders). | [mt2.cn](https://mt2.cn/) |
| **LSPatch** *(archived / JingMatrix fork)* | Android / PC | Repackages an APK with an embedded Xposed module (`liblspatch.so`) for non-root dynamic hooking and testing. | [LSPosed/LSPatch](https://github.com/LSPosed/LSPatch) · [JingMatrix/LSPatch](https://github.com/JingMatrix/LSPatch) |
| **Android SDK Platform Tools** | Windows / macOS / Linux | Official `adb`, `fastboot`, `apksigner`, `zipalign`, and `bundletool` utilities. | [developer.android.com](https://developer.android.com/tools/releases/platform-tools) |
| **App Manager** | Android (FOSS) | On-device APK inspector exposing exported Activities/Receivers/Services/ContentProviders, signatures, DEX classes, and trackers. | [MuntashirAkon/AppManager](https://github.com/MuntashirAkon/AppManager) |

### Quick APK Unpack, Rebuild & Sign Workflow
```bash
# Decode APK into smali + readable XML resources
apktool d target.apk -o target_src

# Rebuild modified directory into an unsigned APK
apktool b target_src -o target_rebuilt.apk

# Align & sign with Android build-tools (v2/v3 signature scheme)
zipalign -p -f 4 target_rebuilt.apk target_aligned.apk
apksigner sign --ks my-debug.jks --out target_signed.apk target_aligned.apk
```

---

## Dynamic Instrumentation & SSL Pinning Research (`Frida`, `Objection`, `ProxyPin`)

> [!NOTE]
> Use dynamic instrumentation, HTTPS interception, and SSL unpinning tools **strictly on apps you own, open-source targets, or authorized security assessments / bug-bounty programs**.

| Tool | Requirement | Plain-English Explanation | Official Link |
|---|---|---|---|
| **Frida** | Root (`frida-server` or `ZygiskFrida`) or Non-Root (`frida-gadget`) | Industry-standard JavaScript/TypeScript dynamic instrumentation toolkit — hook Java/ART methods and native C/C++ ARM64 functions live in running apps. | [frida.re](https://frida.re/) · [frida/frida](https://github.com/frida/frida) |
| **ZygiskFrida** | Root + Zygisk | Injects `frida-gadget` cleanly per target app without exposing a global `frida-server` daemon process. | [lico-n/ZygiskFrida](https://github.com/lico-n/ZygiskFrida) |
| **Objection** | Python + Frida | Runtime mobile exploration CLI built on Frida providing one-line SSL unpinning (`android sslpinning disable`), Keystore dumping, SQLite inspection, and Activity launching. | [sensepost/objection](https://github.com/sensepost/objection) |
| **AlwaysTrustUserCerts** | Root (Magisk / KernelSU) | Automatically promotes user-installed proxy CA certs into Android 14–17's APEX Conscrypt System CA trust store. | [NVISOsecurity/AlwaysTrustUserCerts](https://github.com/NVISOsecurity/AlwaysTrustUserCerts) |
| **ProxyPin** | Stock Android / Desktop | Open-source cross-platform HTTP/HTTPS proxy & traffic debugger with QR-code pairing and JS request scripting. | [wanghongenpin/proxypin](https://github.com/wanghongenpin/proxypin) |
| **HTTP Toolkit** | Stock / Root + PC | Automated Android HTTPS interception handling ADB proxying, Frida unpinning, and system certificate injection automatically. | [httptoolkit/httptoolkit-android](https://github.com/httptoolkit/httptoolkit-android) |

---

## Building AOSP / LineageOS Custom ROMs

Compiling a modern Android 15–17 ROM from source requires serious disk and RAM headroom:

| Resource | Realistic Minimum (Android 15–17) | Recommended |
|---|---|---|
| **Host OS** | Ubuntu 22.04 / 24.04 LTS (64-bit) | Ubuntu 24.04 LTS |
| **RAM + Swap** | 32 GB RAM (or 16 GB + 32 GB zram/swap) | **64 GB RAM** |
| **Storage (NVMe SSD)** | 350–450 GB free (with `ccache`) | **500+ GB NVMe SSD** |
| **CPU** | 8+ threads | 16–32 threads |

```bash
# Official LineageOS source sync & build skeleton (example codename: lynx)
mkdir -p ~/android/lineage && cd ~/android/lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-22.2 --git-lfs
repo sync -c -j$(nproc) --force-sync --no-clone-bundle --no-tags

source build/envsetup.sh
breakfast <device_codename>
# Extract proprietary vendor blobs via TheMuppets or your device's extract-files.sh
brunch <device_codename>
```

Official device-specific build guides live at **[wiki.lineageos.org/devices](https://wiki.lineageos.org/devices/)**.

---

## Building Custom GKI & KernelSU / SUSFS Kernels

- **GKI 2.0 (`Android 12–17`):** Uses Google's standardized `repo` + **Bazel / Kleaf** kernel build system (`common` kernel tree + Clang/LLVM toolchain).
- **KernelSU / KernelSU-Next Integration:** Adding KernelSU to a kernel tree takes one curl command inside the kernel root (or building an LKM `.ko` matching the exact KMI symbol list):
  - Official KernelSU Integration Docs: [kernelsu.org/guide/how-to-build.html](https://kernelsu.org/guide/how-to-build.html)
  - Packaging custom kernels cleanly for any recovery/root manager: **[osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3)**
  - Unpacking/repacking `boot.img` & `init_boot.img` ramdisks: **[osm0sis/Android-Image-Kitchen](https://github.com/osm0sis/Android-Image-Kitchen)** or `magiskboot` from **[topjohnwu/Magisk](https://github.com/topjohnwu/Magisk)**.

---

## Writing Modern LSPosed / Xposed Modules

- **Modern API:** Target LSPosed's **`libxposed` Modern Xposed API** (with optional backward compatibility for legacy `de.robv.android.xposed`) — clean Kotlin ergonomics are provided by **[HighCapable/YukiHook](https://github.com/HighCapable/YukiHook)**.
- **Scope Declaration:** Always declare exact `xposedscope` package names in `arrays.xml` so LSPosed injects your module **only** into the intended target app rather than polluting global system processes.

---

<div align="center">

[← 13 Unbricking & Safety](13-TROUBLESHOOTING-UNBRICKING-AND-SAFETY.md) · [Home](../README.md) · [Next: 15 Legacy Android & Communities →](15-LEGACY-ANDROID-AND-COMMUNITIES.md)

</div>
