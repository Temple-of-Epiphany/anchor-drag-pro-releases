# Anchor Drag Pro — Firmware Releases

Public firmware release binaries for the Anchor Drag Pro family. Download `.bin` files here for SD-card OTA updates.

## Why this repo exists

The source code for Anchor Drag Pro is in a private repository. This public repo hosts only signed firmware binaries so customers can download updates without needing access to the source.

## How to update your device

1. Find the latest release on the [Releases page](https://github.com/Temple-of-Epiphany/anchor-drag-pro-releases/releases)
2. Download both files for your device variant:
   - `anchor-drag-pro_vX.Y.Z_<variant>.bin` — firmware binary
   - `anchor-drag-pro_vX.Y.Z_<variant>.sha256` — checksum
3. Copy both files to `/firmware/` on your device's SD card
4. Insert the SD card and power on the device
5. The touchscreen will prompt: "Firmware update available — Update?"
6. Tap **Update** and wait for the device to flash + reboot

The device automatically verifies the SHA256 checksum before flashing. If the new firmware fails to boot, the device automatically reverts to the previous version (built-in rollback).

For complete update procedure documentation, see [anchordrag.com/docs/firmware-update](https://anchordrag.com/docs/firmware-update).

## Variants

Two product variants ship separate firmware binaries:

| Variant | Filename suffix | Hardware |
|---|---|---|
| **Display** ($150) | `_display.bin` | Touchscreen + N2K connection (no internal sensors) |
| **IMU/GPS** ($250+) | `_imu_gps.bin` | All Display features + internal IMU + GPS + N2K transmission |

Make sure you download the correct variant for your hardware. The wrong variant won't work and the device will refuse to install it.

## Verifying downloads

Each release provides SHA256 checksums. Verify before flashing:

```bash
sha256sum -c anchor-drag-pro_v0.3.0_display.sha256
# Expect: anchor-drag-pro_v0.3.0_display.bin: OK
```

The device performs the same check automatically before flashing. Manual verification is optional but recommended for security-conscious users.

## Release schedule

Approximately 1-4 releases per year, primarily for bug fixes and security updates. Major feature releases follow the [Anchor Drag Pro v0.x roadmap](https://anchordrag.com/about).

## Reporting issues

Found a problem? Report it via [contact form](https://anchordrag.com/support) or email support.

## License

Firmware binaries © Temple of Epiphany. All rights reserved. Distribution of these binaries is authorized for use with Anchor Drag Pro hardware only.

## Related

- **Marketing site:** [anchordrag.com](https://anchordrag.com)
- **Documentation:** [anchordrag.com/docs](https://anchordrag.com/docs)
