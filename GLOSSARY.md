<div align="center">

[Home](README.md) · **Glossary (A–Z)** · [01 History](docs/01-HISTORY-AND-TIMELINE.md) · [02 Bootloader Matrix](docs/02-BOOTLOADER-UNLOCKING-AND-OEM-MATRIX.md) · [Contributing](CONTRIBUTING.md)

</div>

# Android Power-User & Modding Technical Glossary (A–Z)

Plain-English definitions of every core term, partition, protocol, security mechanism, and modding concept referenced across the **Awesome Android Megathread**.

---

## A

- **A/B (Seamless) Partitions:** A dual-slot partition scheme (`slot_a` and `slot_b`) introduced in Android 7.0 Nougat. OTA updates install to the inactive slot in the background and switch on reboot, enabling instant rollback if a boot fails.
- **AAB (Android App Bundle):** Google Play's `.aab` publishing format from which Google generates device-specific split APKs (base APK + CPU ABI + screen density + language configs). Cannot be installed directly without converting via `bundletool` or installing split packages via `SAI` / `AntiSplit-M`.
- **ADB (Android Debug Bridge):** The official command-line client-server tool (`adb`) in Android SDK Platform Tools used over USB or Wireless Debugging to install APKs, pull logs (`logcat`), debloat packages, launch Shizuku, and run shell commands.
- **Adreno Turnip Drivers:** Open-source Mesa Freedreno Vulkan GPU drivers (`libvulkan_freedreno.so`) for Qualcomm Adreno GPUs. Loaded dynamically inside emulators (Dolphin, Azahar, Switch emulators, Winlator) via AdrenoTools to dramatically improve graphics accuracy and performance over stock OEM Qualcomm drivers.
- **Android Developer Verification:** Google's developer identity registration program rolled out across certified Android devices starting September 30, 2026 (Brazil, Indonesia, Singapore, Thailand) and expanding globally in 2027. Requires apps installed via participating stores to match a registered package name and signing key; unregistered apps remain sideloadable via ADB or Developer Options' Advanced Flow.
- **Anti-Rollback (ARB):** Hardware/bootloader fuse counter (notably on Xiaomi/Qualcomm devices) that permanently bricks a device if you flash firmware with a lower ARB index than currently burned into the device.
- **AOSP (Android Open Source Project):** The open-source foundation of Android maintained by Google, containing the core OS, Linux kernel interface, ART runtime, and system frameworks — without proprietary Google Mobile Services (GMS).
- **APatch:** A kernel-level root solution that patches `boot.img` directly with a KernelPatch (`KP`) layer to grant root (`SuperKey`) and load both KernelPatch Modules (`.kpm`) and Android-level modules without requiring custom GKI source compilation.
- **APK (Android Package):** The standard ZIP-based archive format (`.apk`) containing compiled DEX bytecode, resources, native `.so` libraries, `AndroidManifest.xml`, and cryptographic signing certificates (`v1`/`v2`/`v3`/`v4`).
- **APKS / XAPK / APKM:** Archive wrappers bundling multiple split APKs (and sometimes `.obb` game data) into one file for sideloading. Installed using Split APKs Installer (`SAI`) or merged back into a universal `.apk` using `AntiSplit-M`.
- **ART (Android Runtime):** Android's managed runtime environment (replaced Dalvik in Android 5.0 Lollipop) using Ahead-of-Time (AOT) and Profile-Guided JIT compilation to execute app bytecode. Modern Xposed/LSPosed frameworks hook ART via `LSPlant`.
- **AVB 2.0 (Android Verified Boot):** Cryptographic chain of trust from the hardware bootloader through `vbmeta`, `boot`, `init_boot`, `system`, and `vendor` partitions. Detects tampering and refuses to boot modified images unless the bootloader is unlocked or custom keys are enrolled (`avbroot`).

## B

- **Boot Image (`boot.img`) vs. Init Boot (`init_boot.img`):** Traditionally, `boot.img` stored both the Linux kernel and the `ramdisk`. Starting with devices launching on Android 13+ with GKI 2.0, the generic ramdisk moved into `init_boot.img` while `boot.img` holds only the kernel. Magisk/APatch patch `init_boot.img` on Android 13+ launch devices; KernelSU patches `boot.img` (the kernel itself).
- **Bootloader:** Low-level firmware that initializes hardware and verifies the OS kernel before Android boots. Unlocking the bootloader allows flashing custom recoveries, patched boot images, and Custom ROMs, but wipes `/data` and changes verified boot state to `orange`.
- **Bootloop:** A failure state where a device repeatedly restarts at the OEM logo or boot animation — commonly caused by an incompatible Magisk/KernelSU/LSPosed module, mismatched `vbmeta`, or broken system partition edit.
- **BROM (Boot ROM Mode):** Low-level hardware recovery mode baked into MediaTek SoCs, accessible via USB even when the bootloader is corrupted. Used by `mtkclient` for full flash backups and unbricking.

## C

- **Custom Recovery:** A replacement for the stock Android recovery partition (`TWRP`, `OrangeFox`, `PitchBlack`, or LineageOS Recovery) enabling ZIP flashing, partition wiping, ADB sideloading, and NANDroid backups.
- **Custom ROM:** A third-party Android build compiled from AOSP (such as LineageOS, GrapheneOS, CalyxOS, crDroid, or Evolution X) replacing the OEM's stock firmware for longer updates, privacy, deGoogling, or extra customization.

## D

- **Dalvik:** Android's original register-based virtual machine (Android 1.0–4.4 KitKat), superseded by ART in Android 5.0.
- **DeGoogling:** Replacing proprietary Google Mobile Services (GMS), Play Store, and Google apps with open-source equivalents (F-Droid, Aurora Store, MicroG, or GrapheneOS's Sandboxed Google Play).
- **DenyList / Umount:** Mechanisms used by Magisk (`Zygisk DenyList`) and KernelSU (`umount modules`) to revert mount-namespace modifications and hide root traces from selected apps such as banking or payment apps.
- **Device Owner (DO):** An Android Enterprise privilege mode (used by tools like `OwnDroid` and `Dhizuku`) granting deep system management capabilities (app freezing, firewall policies, permission controls) without root access.
- **DoH / DoT (DNS over HTTPS / DNS over TLS):** Encrypted DNS protocols preventing ISPs or local networks from snooping on or tampering with DNS queries. Android 9+ natively supports **Private DNS (DoT)** in system settings for zero-app system-wide ad blocking.
- **Download Mode (Odin Mode):** Samsung's proprietary flashing interface (replacing standard `fastboot`) used with `Odin` (Windows) or `Heimdall` (Linux/macOS).
- **DSU (Dynamic System Updates):** An Android 10+ feature allowing users to boot a Generic System Image (GSI) temporarily alongside their existing OS without overwriting the system partition, simplified by `DSU Sideloader`.

## E

- **EDL (Emergency Download Mode / 9008):** Qualcomm's low-level Sahara/Firehose hardware recovery mode used to flash raw partition images when `fastboot` is inaccessible. Modern OEMs often require signed Firehose programmers (`prog_firehose_*.elf`) or authorized service accounts.
- **eFuse (Knox Warranty Bit):** A one-time programmable hardware fuse on Samsung devices (`0x0` → `0x1`) permanently tripped when unlocking the bootloader or flashing unofficial binaries. Once tripped, Samsung Pass, Samsung Pay, and Secure Folder (without root workarounds) stop working permanently even if you relock.

## F

- **Fastboot / Fastbootd:** Protocol and CLI tool (`fastboot`) for flashing partitions and unlocking bootloaders over USB. `fastbootd` (userspace fastboot, Android 10+) runs inside recovery to resize and flash logical partitions inside the `super` partition.
- **F-Droid:** The flagship repository and catalog of Free and Open-Source Software (FOSS) Android apps built reproducibly from source code and signed by F-Droid's build servers.
- **FLAG_SECURE:** An Android window flag used by banking, DRM streaming, and private apps to block screenshots and screen recording. Can be bypassed with root via LSPosed (`DisableFlagSecure`).
- **FOSS (Free and Open-Source Software):** Software released under OSI/FSF-approved licenses (GPL, Apache, MIT, MPL) allowing anyone to inspect, audit, compile, and redistribute the source code.

## G

- **GApps (Google Apps):** Flashable ZIP packages (`MindTheGapps`, `NikGapps`) that install proprietary Google Play Services and Google Play Store onto AOSP-based Custom ROMs like LineageOS.
- **GKI (Generic Kernel Image):** Google's Android 12+ Linux kernel standardization separating the core generic kernel (`android12-5.10`, `android13-5.15`, `android14-6.1`, `android15-6.6`, `android16-6.12`) from vendor hardware modules. Enables drop-in prebuilt `KernelSU` / `KernelSU-Next` boot images.
- **GMS (Google Mobile Services):** Google's proprietary closed-source apps and background APIs (`com.google.android.gms`) including Play Store, FCM push notifications, Play Integrity, and location services.
- **GSI (Generic System Image):** A pure AOSP system image built under Project Treble that can boot across thousands of Treble-compliant Android devices without device-specific ROM trees.

## H

- **Hard Brick vs. Soft Brick:** A **soft brick** leaves the device able to enter `fastboot`, Download Mode, or recovery (recoverable via flashing stock firmware). A **hard brick** destroys primary bootloaders so the screen stays black — recoverable only via low-level hardware modes (`EDL 9008` / MediaTek `BROM`).
- **Hosts File (`/system/etc/hosts`):** Operating-system-level domain-to-IP mapping file. Root ad-blockers (`AdAway`, `BindHosts`) redirect ad/tracker domains to `0.0.0.0` system-wide with zero VPN overhead.

## K

- **KernelSU / KernelSU-Next / SukiSU-Nova:** Kernel-space root solutions for Android GKI devices. Because root privileges and module hiding are managed inside the Linux kernel itself (rather than userspace `su` binaries), they offer superior stealth compared to traditional userspace root.
- **Key Attestation (Hardware-Backed):** Cryptographic proof signed by a device's Trusted Execution Environment (TEE) or StrongBox chip attesting bootloader lock state (`verifiedBootState`), OS version, and security patch level. Forms the backbone of Play Integrity `DEVICE` and `STRONG` verdicts on Android 13+.
- **KPM (KernelPatch Module):** Loadable binary kernel modules used by `APatch` and `SukiSU-Nova` to extend or hook kernel functions dynamically.

## L

- **LSPatch:** A non-root implementation of the LSPosed framework that repackages target APKs to embed Xposed module hooks directly into the app without needing root access (changes the app's signature).
- **LSPosed / Vector:** Modern ART hooking frameworks descended from the original Xposed Framework. Powered by `LSPlant` and loaded via `Zygisk`, they inject runtime modifications strictly into scoped target apps without permanently modifying APKs or system partitions.

## M

- **Magisk:** The revolutionary systemless root and modding suite created by John Wu (`topjohnwu`). Modifies Android at boot time via overlay mounts without touching the read-only `/system` partition, introduced `MagiskHide` (legacy) and `Zygisk`.
- **MicroG (`GmsCore`):** A free, open-source re-implementation of Google's proprietary Play Services libraries allowing apps that depend on Google APIs (maps, FCM push notifications, ReVanced sign-in) to run without full GMS bloat or tracking.
- **Mount Namespace / Magic Mount / OverlayFS:** Linux kernel filesystem isolation techniques used by Magisk and KernelSU to make modules appear inside `/system` or `/vendor` without writing to the physical read-only partitions.

## O

- **Obtainium:** Open-source Android app updater that fetches and tracks APK releases directly from upstream GitHub, GitLab, Codeberg, F-Droid, and web release pages — eliminating middleman app stores.
- **Odin / Heimdall:** Firmware flashing tools for Samsung Galaxy devices in Download Mode (`Odin` is Samsung's official leaked Windows utility; `Heimdall` is the open-source cross-platform alternative).
- **OEM Unlocking:** A toggle inside Android Developer Options that permits the bootloader to accept unlock commands (`fastboot flashing unlock`). Hidden or permanently disabled on carrier-locked US phones, Huawei/Oppo/Vivo devices, and Samsung Galaxy devices running One UI 8.0+.
- **OTA (Over-The-Air) Update:** Official incremental or full system software update delivered wirelessly by the OEM or Custom ROM maintainer.

## P

- **Play Integrity API:** Google's successor to SafetyNet used by banks, Google Wallet, ChatGPT, and games to verify device trustworthiness. Returns three escalating verdicts:
  - `MEETS_BASIC_INTEGRITY` — basic device checks passed (software-level).
  - `MEETS_DEVICE_INTEGRITY` — certified Android device with intact boot integrity (enforced via hardware-backed attestation on Android 13+ since May 2025).
  - `MEETS_STRONG_INTEGRITY` — hardware-backed TEE/StrongBox proof of a locked bootloader and current security patch level.
- **Private DNS:** Native Android 9+ system setting (`Settings → Network & internet → Private DNS`) routing all device DNS lookups over encrypted DNS-over-TLS (DoT) to providers like NextDNS, AdGuard DNS, Mullvad DNS, or Control D.
- **Project Treble:** Google's Android 8.0 Oreo modularization separating the vendor hardware implementation (`/vendor`) from the Android OS framework (`/system`) via a stable HIDL/AIDL interface, making Generic System Images (GSIs) possible.

## R

- **Restricted Settings (Android 13–17):** Security guardrail blocking sideloaded apps (installed outside session-based app stores) from requesting sensitive Accessibility or Notification Listener permissions until the user manually enables **"Allow restricted settings"** on the app's App Info screen.
- **ReVanced / Morphe:** Open-source patching ecosystems that apply modular patches (ad removal, SponsorBlock, Return YouTube Dislike, background playback, AMOLED themes) cleanly to official unmodified APKs on-device (`ReVanced Manager`) or via CLI (`revanced-cli`), never distributing copyrighted pre-patched binaries.
- **Root (Superuser / `uid=0`):** Full administrative privileges over Android's Linux kernel and filesystems, equivalent to `sudo` on desktop Linux.
- **Riru:** Legacy Zygote injection framework (created by RikkaW) that enabled EdXposed and early LSPosed before being superseded by Magisk's native `Zygisk` API.

## S

- **SafetyNet:** Google's deprecated device attestation API (fully shut down and replaced by the **Play Integrity API**).
- **Sandboxed Google Play:** GrapheneOS's unique compatibility layer that runs official unmodified Google Play Services as an ordinary unprivileged user app inside the standard Android sandbox — giving full app compatibility without privileged Google telemetry or root access.
- **Scoped Storage:** Android 10/11+ filesystem privacy model restricting apps from freely browsing arbitrary directories in `/sdcard` (including `/Android/data` and `/Android/obb`) unless granted special `MANAGE_EXTERNAL_STORAGE` permissions or accessed via SAF / Shizuku.
- **scrcpy:** Ultra-low-latency, open-source screen mirroring and mouse/keyboard control tool (by Genymobile) that displays and controls Android devices over USB or Wi-Fi via ADB with zero app installation required on the phone.
- **SELinux (Security-Enhanced Linux):** Mandatory Access Control (MAC) kernel security module running in `Enforcing` mode on Android 5.0+ to confine every app and system daemon to strict least-privilege policies.
- **Shamiko / Zygisk Assistant / SUSFS:** Root-hiding layers that conceal Zygisk injection, mount namespaces, and kernel filesystem traces from aggressive banking and anti-cheat detectors.
- **Shizuku:** Open-source system service that lets ordinary non-root apps invoke privileged Android system APIs using either **Wireless Debugging (ADB `uid=2000`)** or **Root (`uid=0`)** — unlocking debloating (`Canta`), freezing (`Hail`), advanced installs (`Install with Options`), and system tweaking on locked stock phones.
- **Sideloading:** Installing an Android application (`.apk` / `.apks`) from outside the pre-installed default app store (via F-Droid, Obtainium, GitHub Releases, browser downloads, or `adb install`).
- **Signature Spoofing:** A permission or patch allowing `MicroG` to impersonate the cryptographic signing certificate of official Google Play Services so apps accept it as authentic GMS.
- **Super Partition (Dynamic Partitions):** A single large physical partition (Android 10+) containing dynamically resizable logical partitions (`system`, `vendor`, `product`, `system_ext`, `odm`).
- **SUSFS (`susfs4ksu`):** A kernel-level stealth patchset for KernelSU / KernelSU-Next / SukiSU that hides mounted files, overlay paths, `/proc/mounts` entries, and `uname` strings directly inside VFS syscalls.
- **Systemless:** Any modification (Magisk/KernelSU module) applied dynamically in memory or via mount overlays at boot rather than writing permanently to `/system`, preserving OTA compatibility and enabling one-reboot recovery.

## T

- **TEE (Trusted Execution Environment) / StrongBox:** Hardware-isolated secure processor inside modern Android SoCs that stores encryption keys, biometric templates, and hardware key attestation certificates inaccessible even to root (`uid=0`).
- **Termux:** Full-featured terminal emulator and Linux package environment (`pkg` / `apt`) for Android requiring zero root access, capable of running Python, Node.js, Git, SSH, `proot-distro` Linux desktops, and `Termux:X11`.
- **TrickyStore:** A modern root module that intercepts Android KeyStore / KeyMint attestation calls to spoof bootloader lock status and hardware keyboxes for Play Integrity evaluation.
- **TWRP (Team Win Recovery Project):** The most famous touch-based open-source custom recovery for Android, used to flash Custom ROMs, Magisk ZIPs, kernels, and create full partition backups.

## V

- **vbmeta (`vbmeta.img`):** Verified Boot Metadata partition holding the cryptographic root hashes and verification flags for AVB 2.0. Sometimes flashed with `--disable-verity --disable-verification` when installing unsigned custom images or GSIs.

## W

- **Work Profile:** Built-in Android multi-profile sandbox (managed via `Shelter` or `Insular`) that isolates invasive apps in a separate encrypted user space with independent contacts/storage and one-tap freezing.

## X

- **Xposed Framework:** The pioneering Android runtime hooking framework created by `rovo89` (Android 4.0–8.1), allowing modules (`GravityBox`, `Greenify`, `XPrivacy`) to alter apps and Android UI in memory. Succeeded on Android 9–17+ by **LSPosed** and **Vector**.

## Z

- **Zygisk (`Zygisk Next` / `ReZygisk` / `NeoZygisk`):** Framework that runs root modules inside Android's `Zygote` process (the parent process forked for every launched app). Originally built into Magisk; standalone implementations (`Dr-TSNG/ZygiskNext`, `PerformanC/ReZygisk`, `JingMatrix/NeoZygisk`) bring Zygisk support to KernelSU, APatch, and Magisk alike.

---

<div align="center">

[Home](README.md) · [01 History & Timeline →](docs/01-HISTORY-AND-TIMELINE.md)

</div>
