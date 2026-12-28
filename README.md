# Custom Kernel Releases — Xiaomi Mi 11 Series

A repository dedicated exclusively to distributing pre-built custom kernels for **Xiaomi Mi 11 Ultra**, **Mi 11 Pro**, and **Mi 11**.

> ⚠️ **Warning:** Flashing a custom kernel carries risks (bootloops, data loss, or boot failures). Always back up your current `boot` / `init_boot` / `dtbo` partitions and verify compatibility with your ROM and active A/B slot before flashing.

## Available Kernels

| Device | Kernel | Root / Patches | ROM / Base | Android | Status | Download |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Mi 11 Ultra / Pro / 11 | `5.4.302` | BakaSU + SUSFS (2.4.0+) + NoMount (2.4.0+) | MIUI 14 – HyperOS 4 | Android 14 – 17 | Available | [Releases](../../releases) |
| Mi 11 Ultra / Pro / 11 | `5.4.302` | SukiSU-Nova + SUSFS (2.4.0+) + NoMount (2.4.0+) | MIUI 14 – HyperOS 4 | Android 14 – 17 | Available | [Releases](../../releases) |
| Mi 11 Ultra / Pro / 11 | `5.4.295` | BakaSU + SUSFS (2.4.0+) + NoMount (2.4.0+) | MIUI 14 – HyperOS 3 | Android 14 – 16 | Available | [Releases](../../releases) |

## Compatibility Notes

- **SUSFS / NoMount:** All listed variants include **2.4.0 and newer**.
- **ROM & Android Range:** Ensure your base matches the row (`5.4.302` for MIUI 14–HyperOS 4 / Android 14–17; `5.4.295` for MIUI 14–HyperOS 3 / Android 14–16).
- **File Integrity:** Check the `SHA256SUMS.txt` file attached to each release before flashing.

## Quick Installation

1. Go to [Releases](../../releases) and download the package matching your kernel version and root variant.
2. Verify the `SHA256` checksum.
3. Back up your current `boot` image.
4. Flash according to the release format (AnyKernel3 via custom recovery, or image via Fastboot) and reboot.

## Bug Reports

Please include: your exact device model, ROM/Android version, exact release filename, whether it hangs on the logo or bootloops, and any available logs (`recovery.log`, `pstore`/`ramoops` if available, or `logcat`).

