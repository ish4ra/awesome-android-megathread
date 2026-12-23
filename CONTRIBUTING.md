<div align="center">

[Home](README.md) · [Glossary](GLOSSARY.md) · [01 History](docs/01-HISTORY-AND-TIMELINE.md) · [02 Bootloader Matrix](docs/02-BOOTLOADER-UNLOCKING-AND-OEM-MATRIX.md)

</div>

# Contributing to Awesome Android Megathread

Thanks for helping keep **Awesome Android Megathread** accurate, comprehensive, and genuinely useful for the Android sideloading, FOSS, root, custom ROM, emulation, Android TV, and power-user community.

---

## What Makes a Great Contribution

- **Verified upstream URLs:** Always link directly to canonical upstream sources (official GitHub/GitLab repositories, official project websites, F-Droid / IzzyOnDroid / Accrescent listings, or official XDA threads) rather than ad-ridden APK re-upload mirrors or SEO blogs.
- **Honest status & scope labels:** Clearly distinguish between **Stock / Non-Root**, **Shizuku / ADB**, **Root (Magisk / KernelSU / APatch)**, **LSPosed**, **Custom ROM**, **Android TV**, **Active**, and **Archived / Legacy** tools.
- **Version & OEM accuracy:** When documenting bootloader unlock rules, Play Integrity verdicts, Android Developer Verification policies, or kernel/GKI compatibility, verify against official documentation, release notes, or reproducible device reports and note the verification month/year.
- **Preserving history:** When a major project is archived or superseded (for example, `SuperSU` → `Magisk` → `KernelSU`, `LSPosed/ZygiskNext` → `Dr-TSNG/ZygiskNext` / `ReZygisk`, `PojavLauncher` → `Amethyst-Android`, `Citra` → `Azahar`, or `Tachiyomi` → `Mihon`), retain the historical context clearly labeled rather than erasing lineage.

---

## How to Submit Changes

1. **Fork** the repository and create a descriptive branch:
   ```bash
   git checkout -b update/kernelsu-next-guide
   ```
2. **Edit or add** content in the appropriate chapter under `docs/` (and update `README.md` or `GLOSSARY.md` if applicable).
3. **Follow the table readability standard:** Give every tool, app, module, ROM, and emulator its own dedicated table row with clear requirement/scope, a plain-English 1-sentence description, and a verified upstream link.
4. **Check all links and anchors:** Ensure relative links (`docs/...`, `../README.md`, `#section-anchor`), icon paths (`assets/icons/*.png`), and external URLs resolve cleanly.
5. **Open a Pull Request** summarizing what changed and linking the upstream release, commit, or documentation as proof.

---

## Content Standards & Guardrails

- **No piracy, warez, or cracked paid APKs:** Do not submit links to copyrighted ROM download sites, cracked/pirated paid APK portals, or leaked proprietary firmware decryption keys (`keybox.xml` files, Play Integrity private keys, or Switch/PS3 console keys). Document legitimate open-source patchers (such as ReVanced Manager, Morphe, and LSPosed modules) and official tools only.
- **No fake root or malware apps:** Never submit links to spyware/adware "one-click root" apps (`KingoRoot`, `KingRoot`, `360Root`, etc.) as recommendations — they may only be mentioned in safety warnings.
- **Clear risk disclosures:** Whenever documenting bootloader unlocking (data wipe, Knox eFuse), partition flashing (`init_boot`, `vbmeta`, EDL/BROM), Play Integrity workarounds, or system debloating, explicitly note backup prerequisites and brick/bootloop recovery steps.
- **Clean native GitHub formatting:** Use clean Markdown tables, concise callouts (`> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`, `> [!CAUTION]`), and consistent top/bottom navigation bars. Avoid decorative SVG banners, badge walls, or emoji clutter.
