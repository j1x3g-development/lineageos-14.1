<div align="center">
  <img src="https://i.imgur.com/k5tUT1V.png" alt="LineageOS Logo" width="300" />
  <h1>LineageOS 14.1</h1>
  <p><strong>Samsung Galaxy J1 (2016) • SM-J120H (<code>j1x3g</code>)</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Android-7.1.2-167C80?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.1.2" />
    <img src="https://img.shields.io/badge/Kernel-Linux_3.10.65-167C80?style=for-the-badge&logo=linux&logoColor=white" alt="Linux 3.10.65" />
    <img src="https://img.shields.io/badge/Status-UNOFFICIAL-167C80?style=for-the-badge" alt="Unofficial" />
  </p>
</div>

> [!WARNING]
> This is an **unofficial** build, provided **as is, without any warranty** express or implied. It is not affiliated with or endorsed by Samsung, Google or Unisoc.

### Download

- Latest builds: [GitHub Releases](https://github.com/j1x3g-development/lineageos-14.1/releases/latest)
- CI artifacts (kept for 90 days): [GitHub Actions](https://github.com/j1x3g-development/j1x3g-build/actions)

### Installation

Requires a custom recovery for `j1x3g` - [**Download TWRP**](https://twrp.me/samsung/j1x3g.html).

1. Boot into TWRP and back up your data.
2. Wipe **System**, **Data**, **Cache** and **Dalvik/ART Cache** (clean flash is recommended).
3. Flash `lineage-14.1-YYYYMMDD-UNOFFICIAL-j1x3g.zip`.
4. Optionally flash **GApps** and/or **Magisk** right after the ROM, before the first boot.
5. Reboot. First boot can take several minutes.

To update from a previous build, flash the new ZIP in TWRP and re-flash GApps/Magisk if you use them.

### Addons

- [**Magisk**](https://github.com/topjohnwu/Magisk/releases/latest) - systemless root. The ROM has no built-in `su` and current Magisk releases support Android 7.0+.
- [**OpenGApps**](https://opengapps.org/) - choose **Platform: ARM**, **Android: 7.1**, **Variant: pico** (or nano). Do **not** use ARM64 or newer Android packages.

### Known issues

- **FM Radio** is not available - the FM packages are disabled and the FM stack is not implemented.
- **Audio HAL quirks** may only occur when AudioFX is enabled (AudioFX is disabled by default).
- **HWC** is not enabled, so occasional lag is possible.
- SMS and the second SIM slot are not verified.

### Build notes

- **Removed packages** compared to stock LineageOS 14.1: `Email`, `Exchange2`, `Terminal`, `Updater`.
- **No OTA updates** - update manually via TWRP.
- **SELinux** is Permissive.
