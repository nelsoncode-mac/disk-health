# Disk Health User Guide

## Overview

**Disk Health** is a read-only macOS utility for inspecting internal and external storage drives with clear, plain-English SMART health diagnostics. Visit the [Disk Health product page](https://nelsoncode.com/products/disk-health/?utm_source=github&utm_medium=repo&utm_campaign=disk-health) for pricing, downloads, and system requirements.

## Getting Started

1. **Install Disk Health**: Open the downloaded `.dmg` installer and drag **Disk Health** into your **Applications** folder.
2. **Launch and browse drives**: Open Disk Health on macOS 14 (Sonoma) or later. Internal and external physical drives appear automatically in the sidebar and refresh when plugged in or removed.
3. **Inspect Enclosure and Disk details**:
   - **Enclosure**: View USB vendor, enclosure model, VID:PID, matched bridge chipset, link speed, and transport protocol (UAS/BOT).
   - **Disk**: View capacity, media type, bus protocol, partition scheme, block size, and read/write status.
4. **Read SMART health data**: Switch to the **SMART** tab or click **Read SMART**. macOS asks for administrator permission once per session to read low-level ATA or NVMe health data; your password is never saved.
5. **Eject safely**: When inspecting an external ejectable drive, click **Eject** in the toolbar to unmount all volumes cleanly before unplugging.

## What It Does / What It Does Not Do

**What It Does**
- Automatically discovers internal and external physical drives and reacts to hot-plug changes.
- Reads ATA and NVMe SMART attributes, temperature, power-on time, self-test logs, and error logs.
- Summarizes overall health clearly as **Good**, **Caution**, **Unknown**, or **Unavailable**.
- Separates cable or USB bridge CRC transfer warnings from actual media faults.
- Safely ejects multi-volume external drives and verifies no volumes remain mounted.

**What It Does Not Do**
- Does not format, erase, partition, repair, or modify any files on your drives.
- Does not store your administrator password.
- Does not display misleading zero-risk indicators when SMART data cannot be read.
- Does not guarantee prediction of sudden electronic or controller failures.
- Does not replace independent backups of important data.

## Tips & Troubleshooting

- **Seeing `Unknown` on a USB flash drive or dock?** Most USB flash drives and some USB enclosures do not expose SMART pass-through on macOS. Disk Health reports `Unknown` and marks risk fields as `N/A` instead of guessing.
- **UDMA CRC errors (ID 199)**: CRC errors usually indicate a cable, port, or USB bridge issue rather than a failing drive. Try a different cable or direct port and watch whether the count increases.
- **Waiting before unplugging HDDs**: After clicking **Eject** on a spinning hard drive, wait 3–5 seconds for the platters to spin down before unplugging the cable.
- **Language support**: Disk Health follows your macOS system language and supports English and Simplified Chinese.
- **Checking for updates**: Choose **Check for Updates…** from the Disk Health menu in the menu bar to check for newer releases.

## Frequently Asked Questions (FAQ)

### Why does a drive show Caution?
**Caution** appears when a drive reports a failed SMART check, a failing attribute, non-zero bad-sector or uncorrectable media counts, ATA error log records, failed self-tests, or NVMe critical warnings. Back up important data first and inspect the listed evidence.

### What is the difference between Good and Unknown?
**Good** means SMART data was successfully read and no media errors or warnings were detected. **Unknown** means not enough SMART data was returned to assess health (common on USB flash drives or unsupported bridges).

### Why does macOS ask for my administrator password?
macOS requires elevated permission to query low-level SMART data from physical drives. Disk Health prompts once per session, reuses that session authorization while the app stays open, and never saves your password.

### Can Disk Health predict every drive failure?
No. SMART telemetry helps catch gradual wear and reported faults, but no software can predict every sudden hardware failure. Always maintain independent backups.

### Does Disk Health work offline?
Yes. After starting your 7-day trial or activating a paid license, Disk Health works offline on that Mac.

## 7-Day Free Trial & License Activation

Disk Health is **$9.90 paid Mac software** with a **7-day free trial included**:

1. Open Disk Health and click the trial badge in the bottom-right footer (or choose **License…** from the app menu).
2. Connect to the internet once to start your 7-day free trial with all features unlocked.
3. Purchase a one-time license from [nelsoncode.com](https://nelsoncode.com/products/disk-health/?utm_source=github&utm_medium=repo&utm_campaign=disk-health) and enter your license key in the License window.
4. Click **Activate** to unlock Disk Health on your Mac.

## More Help

- **Support & FAQ**: [nelsoncode.com/support/disk-health](https://nelsoncode.com/support/disk-health/?utm_source=github&utm_medium=repo&utm_campaign=disk-health)
- **Send Feedback**: [nelsoncode.com/feedback](https://nelsoncode.com/feedback/?utm_source=github&utm_medium=repo&utm_campaign=disk-health)
