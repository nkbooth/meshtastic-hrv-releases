# HRV Meshtastic Firmware — Public Releases

Public download mirror for the Ham Radio Village DEFCON 34 custom Meshtastic
firmware. This repo only holds built binaries and release notes — no source.

Grab the latest build from the [Releases page](../../releases/latest).

> [!WARNING]
> **Do not use a browser-based ("web") flasher for these builds.** Web
> flashers (WebUSB/WebSerial tools running in a browser tab) have been
> observed to corrupt the flashed image on these devices. Always flash from
> the command line using the tools below.

## Quick start

1. Download the release `.zip` and extract it — every device's files land
   together in one flat folder (no per-device subfolders).
2. Find your device's PlatformIO env name in the [artifact grid](#artifact-grid)
   below, then `ls`/`grep` the extracted folder for that name.
3. [Verify the download](#verifying-your-download) (optional but recommended).
4. [Flash it](#flashing-command-line-only).

## Artifact grid

Filenames always embed the PlatformIO env name below.

| Target device | PlatformIO env | MCU | Flash method |
|---|---|---|---|
| Heltec WiFi LoRa 32 V3 | `heltec-v3-hrv` | ESP32-S3 | esptool |
| Heltec WiFi LoRa 32 V4 | `heltec-v4-hrv` | ESP32-S3 | esptool |
| M5Stack Cardputer ADV | `m5stack-cardputer-adv-hrv` | ESP32-S3 | esptool |
| Seeed XIAO ESP32-S3 + Wio-SX1262 Kit | `seeed_xiao_s3_hrv` | ESP32-S3 | esptool |
| LilyGo T-Deck | `t-deck-hrv` | ESP32-S3 | esptool |
| LilyGo T-Beam (TBEAM_V10) | `tbeam-hrv` | ESP32 | esptool |
| Heltec Mesh Node T114 | `heltec-mesh-node-t114-hrv` | nRF52840 | UF2 copy |
| muzi works BASE ("SuperBase") | `muzi-base-hrv` | nRF52840 | UF2 copy |
| Seeed Wio Tracker L1 | `seeed_wio_tracker_L1_hrv` | nRF52840 | UF2 copy |
| Seeed XIAO nRF52840 Kit (BLE Sense) | `seeed_xiao_nrf52840_kit_hrv` | nRF52840 | UF2 copy |
| LilyGo T-Echo Plus | `t-echo-plus-hrv` | nRF52840 | UF2 copy |
| Seeed SenseCAP T1000-E | `tracker-t1000-e-hrv` | nRF52840 | UF2 copy |

Per-file MD5 sums aren't hardcoded in this README — they'd go stale the
moment the next version ships. Every device's own
`firmware-<env>-<version>.mt.json` manifest in the archive lists the MD5 and
byte size of each of its files. **Keep this manifest file next to the
firmware files** — the ESP32/ESP32-S3 flashing script reads it to find the
correct flash offsets, it isn't just for checksum verification.

## Verifying your download

Before flashing, confirm nothing got corrupted or truncated in transit:

```bash
jq -r '.files[] | "\(.md5)  \(.name)"' firmware-<env>-<version>.mt.json > CHECKSUMS
md5sum -c CHECKSUMS
```

If any line doesn't say `OK`, re-download before flashing.

## Flashing (command line only)

### ESP32 / ESP32-S3 devices

Install esptool and jq first — `device-install.sh` (used below) hard-fails
without `jq`, since it parses the `.mt.json` manifest to get the flash
offsets:

```bash
pip install esptool   # or: pipx install esptool
```
Full esptool installation notes (drivers, platform-specific quirks):
https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html

```bash
# jq: apt install jq / dnf install jq / brew install jq
```

Each release includes `device-install.sh` and `device-update.sh` (esptool
wrapper scripts, also as `.bat` for Windows). Run them from the extracted
release folder — `device-install.sh` needs the matching `.mt.json` manifest
in the same directory as the `.factory.bin`:

**First flash / factory reset** (writes bootloader partitions + filesystem —
use this if the device isn't already running Meshtastic, or you want a clean
slate):

```bash
./device-install.sh -p /dev/ttyUSB0 -f firmware-<env>-<version>.factory.bin
```

**Update an existing Meshtastic install** (app partition only, keeps your
settings — doesn't need `jq` or the manifest):

```bash
./device-update.sh -p /dev/ttyUSB0 -f firmware-<env>-<version>.bin
```

Replace `<env>` and `<version>` with your device's row from the grid above
and the release you downloaded. Replace `/dev/ttyUSB0` with your device's
serial port (`/dev/ttyACM0` on Linux is also common; on macOS look for
`/dev/tty.usbserial-*` or `/dev/tty.usbmodem*`; on Windows use `COM3` etc.
with `device-install.bat`/`device-update.bat`).

> [!NOTE]
> **Heltec V4, M5Stack Cardputer ADV, and Seeed XIAO S3** do not respond to
> software-triggered bootloader entry or reset. Before flashing, manually
> hold **BOOT** and tap **RESET** to force the device into its ROM
> bootloader; after flashing completes, manually press **RESET** again —
> don't rely on esptool's `--after hard_reset` to reboot the board for you.

### nRF52840 devices

No extra tooling needed — these boards use a UF2 bootloader that mounts as a
plain USB mass-storage drive.

1. Put the device in bootloader mode: **double-press the RESET button**
   quickly. A new USB drive should appear (the volume name varies by board).
2. Copy the firmware straight onto it, then `sync` before unplugging:

   ```bash
   # Linux
   cp firmware-<env>-<version>.uf2 /media/$USER/<mounted-volume-name>/ && sync

   # macOS
   cp firmware-<env>-<version>.uf2 /Volumes/<mounted-volume-name>/ && sync

   # Windows (PowerShell) — replace E: with the new drive's letter
   Copy-Item firmware-<env>-<version>.uf2 E:\
   ```

   The device flashes itself and reboots automatically once the write
   completes. `sync` (or waiting for the Windows copy dialog to close)
   guarantees the write actually landed before you unplug it — skipping it
   is exactly the kind of interrupted-transfer scenario that corrupts a
   flash.

Two extra utilities ship alongside every nRF52840 build for recovery
scenarios:

- `Meshtastic_nRF52_factory_erase_v3_S140_*.uf2` — full erase (wipes NVS/
  settings). Copy this on first, reboot into bootloader again, then copy the
  main firmware `.uf2`. Only needed if a device is misbehaving or arriving
  with very old/non-Meshtastic firmware.
- `update-lilygo_techo_bootloader-0.6.1_nosd.uf2` — bootloader updater
  specific to the **LilyGo T-Echo Plus**. Only use this if instructed to
  recover a T-Echo Plus with a broken/outdated bootloader.

## Source

Firmware source is private until after DEFCON 34 (August 2026) and isn't
hosted in this repo — this repo exists solely to publish built binaries
where anyone can download them.
