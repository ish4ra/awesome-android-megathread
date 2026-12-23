<div align="center">

[← 05 Sideloading & Stores](05-SIDELOADING-STORES-AND-APK-ECOSYSTEM.md) · [Home](../README.md) · **06 Open-Source Patchers** · [07 Custom ROMs & DeGoogling →](07-CUSTOM-ROMS-GSIS-AND-DEGOOGLING.md)

</div>

# Chapter 06 — Open-Source Patchers, YouTube/Music Clients & App Mods

Instead of downloading sketchy, pre-modded APKs from random ad-filled websites (which are a primary vector for Android trojans), the modern Android community builds clean, reproducible patched apps **locally on your own device** using open-source patchers — or switches entirely to lightweight open-source clients.

> [!CAUTION]
> **NEVER download "pre-built ReVanced APKs" from random domains like `revanced.net`, `revanced.io`, or Telegram channels.** The official ReVanced project **only** ships open-source patching tools (`revanced.app`) — you always supply your own verified stock APK (e.g., from APKMirror) and patch it yourself.

---

## Table of Contents

- [Open-Source APK Patching Frameworks (ReVanced & Morphe)](#open-source-apk-patching-frameworks-revanced--morphe)
- [How to Patch Safely (DIY ReVanced Workflow)](#how-to-patch-safely-diy-revanced-workflow)
- [Open-Source YouTube & Video Clients](#open-source-youtube--video-clients)
- [Open-Source Music Streaming Clients (YouTube Music Backends)](#open-source-music-streaming-clients-youtube-music-backends)
- [Open-Source Video & Audio Downloaders](#open-source-video--audio-downloaders)
- [Open-Source Discord Client Mods](#open-source-discord-client-mods)
- [LSPosed App Mods (WhatsApp, Instagram & More)](#lsposed-app-mods-whatsapp-instagram--more)

---

## Open-Source APK Patching Frameworks (ReVanced & Morphe)

| Patcher | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| <img src="../assets/icons/revanced.png" width="18" height="18" valign="middle" /> &nbsp;**ReVanced Manager** | Stock (non-root) or Root (mount) | Flagship on-device Android patcher applying open-source patches (ad removal, SponsorBlock, Return YouTube Dislike, Shorts hiding, AMOLED theme) to official APKs (YouTube, YT Music, Reddit, X, Twitch, TikTok, Google Photos, etc.). | [revanced.app](https://revanced.app/) · [ReVanced/revanced-manager](https://github.com/ReVanced/revanced-manager) |
| **ReVanced CLI** | PC (Windows / macOS / Linux) | Official command-line Java patcher for automating reproducible desktop patching and custom keystore signing. | [ReVanced/revanced-cli](https://github.com/ReVanced/revanced-cli) |
| **ReVanced GmsCore** | Stock (non-root) | Open-source MicroG build required to sign into your Google account inside non-root patched YouTube and YouTube Music. | [ReVanced/GmsCore](https://github.com/ReVanced/GmsCore) |
| **Morphe Manager & Patches** | Stock (non-root) or Root | Fast-growing 2025–2026 open-source patching suite (`11k+` stars) offering clean patch management and active community patch maintenance alongside ReVanced. | [MorpheApp/morphe-manager](https://github.com/MorpheApp/morphe-manager) · [morphe-patches](https://github.com/MorpheApp/morphe-patches) |
| **anddea / RVX Patches** | CLI / Manager Custom Source | Actively maintained community continuation of ReVanced Extended (`RVX`) patches adding granular UI toggles after `inotia00/revanced-patches` archived. | [anddea/revanced-patches](https://github.com/anddea/revanced-patches) |
| **j-hc/revanced-magisk-module** | Root (Magisk / KernelSU) | Automated builder generating systemless mount modules so patched YouTube/YT Music replaces stock seamlessly without needing `GmsCore`. | [j-hc/revanced-magisk-module](https://github.com/j-hc/revanced-magisk-module) |

---

## How to Patch Safely (DIY ReVanced Workflow)

1. Install **[ReVanced Manager](https://github.com/ReVanced/revanced-manager/releases)** and **[ReVanced GmsCore](https://github.com/ReVanced/GmsCore/releases)** (non-root users only).
2. Open ReVanced Manager → tap **Patcher → Select an app** → note the exact **Suggested version** for YouTube (or your target app).
3. Download the exact **nodpi full `.apk`** (not the `.apkm` split bundle — or merge a split bundle first with **[AntiSplit-M](https://github.com/AbdurazaaqMohammed/AntiSplit-M)**) from **[APKMirror](https://www.apkmirror.com/)**.
4. In ReVanced Manager, tap **Storage**, select the downloaded `.apk`, review your desired patches (keep `GmsCore support` checked for non-root!), and tap **Patch**.
5. Tap **Install** (if upgrading later, export your custom keystore in Manager Settings so future updates install cleanly over your existing app without uninstalling).
6. **Root Users (Optional Mount Mode):** If you uncheck `GmsCore support` and install via Root mount, also install **[Zygisk-Detach](https://github.com/j-hc/zygisk-detach)** so Google Play Store never overwrites your mounted app with an unpatched auto-update.

---

## Open-Source YouTube & Video Clients

Prefer a 100% open-source native client that requires zero Google account and zero APK patching?

| Client | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| <img src="../assets/icons/newpipe.png" width="18" height="18" valign="middle" /> &nbsp;**NewPipe** | Stock Android | Lightweight, privacy-first open-source YouTube, PeerTube, SoundCloud, and Bandcamp frontend with background playback, pop-up PiP, local subscriptions, and direct video/audio downloads. | [newpipe.net](https://newpipe.net/) · [TeamNewPipe/NewPipe](https://github.com/TeamNewPipe/NewPipe) |
| **PipePipe** | Stock Android | Actively maintained NewPipe fork adding **SponsorBlock**, **Return YouTube Dislike**, Bilibili & Niconico support, bullet comments, and faster stream extraction fixes. | [InfinityLoop1308/PipePipe](https://github.com/InfinityLoop1308/PipePipe) |
| **Tubular** *(archived)* | Stock Android | Popular historical NewPipe fork adding SponsorBlock and Return YouTube Dislike; archived — migrate to **PipePipe** or **NewPipe** for ongoing extractor updates. | [polymorphicshade/Tubular](https://github.com/polymorphicshade/Tubular) |
| **Grayjay** | Stock Android (by FUTO) | Universal creator-centric video client unifying YouTube, Twitch, Rumble, Odysee, PeerTube, Patreon, and Nebula into one local subscription feed with background play and desktop sync. | [grayjay.app](https://grayjay.app/) · [futo-org/grayjay-android](https://github.com/futo-org/grayjay-android) |

---

## Open-Source Music Streaming Clients (YouTube Music Backends)

| Client | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| **Metrolist** | Stock Android | Sleek Material 3 open-source YouTube Music client (`16k+` stars) with synced lyrics, YouTube account library sync, offline caching, Discord RPC, and Android Auto support. | [MetrolistGroup/Metrolist](https://github.com/MetrolistGroup/Metrolist) |
| **OuterTune** | Stock Android | Polished fork of `InnerTune` combining YouTube Music streaming with full local audio library playback, synchronized lyrics, and multi-queue management. | [OuterTune/OuterTune](https://github.com/OuterTune/OuterTune) |
| **SimpMusic** | Stock Android | Feature-packed FOSS YouTube Music client featuring SponsorBlock music-segment skipping, Spotify playlist import, Musixmatch/LRCLIB lyrics, and AI-free clean UX. | [maxrave-dev/SimpMusic](https://github.com/maxrave-dev/SimpMusic) |
| **Harmony Music** | Stock Android / Desktop | Cross-platform Flutter music player streaming from YouTube Music with dynamic color themes, offline caching, equalizer, and Android Auto. | [anandnet/Harmony-Music](https://github.com/anandnet/Harmony-Music) |
| **Kreate** | Stock Android | Active open-source successor to the archived `ViMusic` / `RiMusic` lineage with lightweight Compose UI and offline playback. | [knighthat/Kreate](https://github.com/knighthat/Kreate) |
| **Echo** | Stock Android | Modular extension-based FOSS music player supporting community-built streaming and local audio extensions in a clean modern UI. | [brahmkshatriya/echo](https://github.com/brahmkshatriya/echo) |

---

## Open-Source Video & Audio Downloaders

| Tool | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| <img src="../assets/icons/seal.png" width="18" height="18" valign="middle" /> &nbsp;**Seal** | Stock Android | Gorgeous Material You GUI frontend for **`yt-dlp`** — downloads video/audio/subtitles/thumbnails from 1,000+ sites with SponsorBlock chapter trimming and custom command templates. | [JunkFood02/Seal](https://github.com/JunkFood02/Seal) |
| **YTDLnis** | Stock Android | Power-user `yt-dlp` Android downloader supporting simultaneous batch queues, custom format selection, metadata tagging, scheduled downloads, and cookie authentication. | [deniscerri/ytdlnis](https://github.com/deniscerri/ytdlnis) |

---

## Open-Source Discord Client Mods

| Mod | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| **Revenge** | Stock (via Revenge Manager) or Root (Xposed/LSPosed) | **2026 Active Standard.** Modern open-source React Native Discord Android mod continuing the legacy of Vendetta & Bunny (`pyoncord/Bunny` is archived), with full plugin and theme support. | [revenge-mod/revenge-manager](https://github.com/revenge-mod/revenge-manager) · [revenge-bundle](https://github.com/revenge-mod/revenge-bundle) |
| **Aliucord** | Stock (via Aliucord Installer) | Classic native-Kotlin Discord Android mod targeting the fast pre-React-Native Discord `126.21` client; still loved by users on low-end/older devices for its raw speed. | [Aliucord/Aliucord](https://github.com/Aliucord/Aliucord) |

> [!NOTE]
> Client modifications technically violate Discord's Terms of Service. Stick to benign UI/QoL plugins (themes, message timestamps, Nitro emoji preview) and never install self-bot or spam plugins.

---

## LSPosed App Mods (WhatsApp, Instagram & More)

Unlike closed-source modded WhatsApp/Instagram APKs (which carry high malware and account-ban risks), **LSPosed modules** hook the **100% official unmodified Google Play APK** cleanly in memory:

| Module | Scope | Plain-English Explanation | Official Link |
|---|---|---|---|
| **WaEnhancer** | Root + LSPosed (or LSPatch) | Open-source LSPosed module for official WhatsApp / WhatsApp Business adding anti-revoke deleted messages, hide view-once/blue-ticks, media quality boost, and UI theming. | [Waenhancer-Dev/WaEnhancer](https://github.com/Waenhancer-Dev/WaEnhancer) |
| **Instafel** | Stock Android (Alpha Updater) | Open-source manager & patcher for official Instagram Alpha builds exposing Meta's hidden developer flags, backup/restore configs, and custom tweaks cleanly. | [mamiiblt/instafel](https://github.com/mamiiblt/instafel) |
| **ChromeXt** | Root + LSPosed (or LSPatch) | Injects desktop-grade UserScripts (Tampermonkey/Violentmonkey), DevTools, and cosmetic ad filters into official Chromium-based Android browsers. | [JingMatrix/ChromeXt](https://github.com/JingMatrix/ChromeXt) |
| **LSPatch** *(archived / JingMatrix fork)* | Stock (Non-Root) | Embeds open-source LSPosed modules directly into an APK without root (note: changes APK signature, so apps checking signatures like WhatsApp may detect repackaging). | [LSPosed/LSPatch](https://github.com/LSPosed/LSPatch) · [JingMatrix/LSPatch](https://github.com/JingMatrix/LSPatch) |

---

<div align="center">

[← 05 Sideloading & Stores](05-SIDELOADING-STORES-AND-APK-ECOSYSTEM.md) · [Home](../README.md) · [Next: 07 Custom ROMs, GSIs & DeGoogling →](07-CUSTOM-ROMS-GSIS-AND-DEGOOGLING.md)

</div>
