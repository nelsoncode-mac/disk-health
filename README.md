# Disk Health

**Understand your drives.**

Check the health of your Mac internal and external storage drives clearly so you know which backups you can still trust.

> **Paid Mac software** — **$9.90** · **7-day free trial included** · macOS 14 (Sonoma) or later · Apple Silicon (M1 or newer)
>
> **[Visit Product Page](https://nelsoncode.com/products/disk-health/?utm_source=github&utm_medium=repo&utm_campaign=disk-health)** · **[Download 7-Day Trial](https://nelsoncode.com/download/?utm_source=github&utm_medium=repo&utm_campaign=disk-health)** · **[Support Guide](https://nelsoncode.com/support/disk-health/?utm_source=github&utm_medium=repo&utm_campaign=disk-health)**

> This repository hosts public product documentation, release notes, and issue links for Disk Health. Source code is not published here.

---

## Why Disk Health?

Internal SSDs and external hard drives quietly carry years of work, archives, and backups — until a drive starts slowing down, disconnecting, or failing without an obvious warning.

- **Drive health is hidden out of sight**: macOS only surfaces a basic pass/fail status buried inside system reports.
- **Uncertainty around aging external drives**: Before reusing an older drive or trusting it with important archives, it is hard to tell whether the hardware is still dependable.
- **Cryptic diagnostic tools**: Raw command-line outputs are full of unexplained numbers that make routine storage checks intimidating.

## Solution & Clear Boundaries

Disk Health presents drive health information in a clean, understandable Mac interface — helping you check your drives calmly and plan backups or replacements before problems escalate.

- **Strictly read-only**: Never modifies, formats, or reorganizes files on your drives.
- **No saved passwords**: macOS asks for administrator permission once per session only when viewing detailed health data; your password is never stored.
- **Honest limits**: No software can predict sudden hardware failure with certainty. Health reports are for reference and do not replace independent backups.

## Key Capabilities

- **Drive Health Overview**: View internal and connected external drives in one list that refreshes automatically as drives are plugged in or removed, with `Enclosure`, `Disk`, and `SMART` tabs.
- **Plain-English Health Status**: Translates raw drive readings into clear statuses (`Good`, `Caution`, `Unknown`, or `Unavailable`) and separates cable/interface warnings from actual media issues.
- **Honest Unavailable States**: When a device or USB bridge cannot report SMART data, risk and error cards display `N/A` instead of misleading zero counts.
- **Safe Eject & On-Demand Permission**: Safely eject multi-volume external drives directly from the toolbar after checking them.
- **English & Simplified Chinese**: Automatically follows your macOS system language.

## How It Works

1. **Connect your drives** — Open Disk Health to see your Mac’s internal drive and connected external drives automatically.
2. **Review drive & SMART details** — Switch between `Enclosure`, `Disk`, and `SMART` tabs. macOS asks for administrator permission once per session when reading detailed health data.
3. **Act clearly & eject safely** — Use plain-English health statuses to plan backups or replacements, then click `Eject` to unmount external drives cleanly.

## Requirements & Licensing

| Item | Details |
| :--- | :--- |
| **Platform** | macOS 14 (Sonoma) or later |
| **Architecture** | Apple Silicon (M1 or newer) |
| **Hardware** | Mac internal storage and supported external drives |
| **License** | **$9.90** paid license · **7-day free trial** included |

See [License Details](https://nelsoncode.com/license/?utm_source=github&utm_medium=repo&utm_campaign=disk-health) and [Refund Policy](https://nelsoncode.com/refund-policy/?utm_source=github&utm_medium=repo&utm_campaign=disk-health).

## Support & Releases

- **User Guide & FAQ**: [USER_GUIDE.md](./USER_GUIDE.md)
- **Release Notes**: [CHANGELOG.md](./CHANGELOG.md) · [Releases](https://github.com/nelsoncode-mac/disk-health/releases)
- **Help & FAQ**: [nelsoncode.com/support/disk-health](https://nelsoncode.com/support/disk-health/?utm_source=github&utm_medium=repo&utm_campaign=disk-health)
- **Feedback**: [nelsoncode.com/feedback](https://nelsoncode.com/feedback/?utm_source=github&utm_medium=repo&utm_campaign=disk-health)

## More From Nelson Code

- **[Disk Gather](https://github.com/nelsoncode-mac/disk-gather)** — *Bring your files together.* Consolidate files from old drives one source drive at a time ($19.90 · 7-day free trial).
- **[Photo Archive](https://github.com/nelsoncode-mac/photo-archive)** — *Preserve your memories.* Rescue photos from legacy iPhoto libraries, old folders, and iCloud ($29.90 · 7-day free trial).
