<div align="center">

# PASTRY
**Partition & System Entry** · *by Origamly*

<br />

<img src="https://raw.githubusercontent.com/origamlydev/Pastry/main/assets/super-x-boot.png" alt="Pastry v0.00.1 Super X Boot Screen" width="900" />

<br /><br />

<a href="https://github.com/origamlydev/Pastry/releases">
  <img src="https://raw.githubusercontent.com/origamlydev/Pastry/main/assets/btn-releases.svg" alt="Releases v0.00.1-a" width="236" height="28" />
</a>
<p align="center">
  <a href="#architecture">
    <img src="https://raw.githubusercontent.com/origamlydev/Pastry/main/assets/nav-architecture.svg" alt="Architecture" height="28" />
  </a>
  <a href="#requirements">
    <img src="https://raw.githubusercontent.com/origamlydev/Pastry/main/assets/nav-requirements.svg" alt="Requirements" height="28" />
  </a>
  <a href="#quick-start">
    <img src="https://raw.githubusercontent.com/origamlydev/Pastry/main/assets/nav-quickstart.svg" alt="Quick Start" height="28" />
  </a>
  <a href="#controls">
    <img src="https://raw.githubusercontent.com/origamlydev/Pastry/main/assets/nav-controls.svg" alt="Controls" height="28" />
  </a>
  <a href="#status--roadmap">
    <img src="https://raw.githubusercontent.com/origamlydev/Pastry/main/assets/nav-roadmap.svg" alt="Status & Roadmap" height="28" />
  </a>
</p>
<br />

[Architecture](#architecture) · [Requirements](#requirements) · [Quick Start](#quick-start) · [Controls](#controls) · [Status & Roadmap](#status--roadmap)

</div>

---

**Pastry** is a proprietary pre-boot manager and entry picker built by **Origamly**. Designed to run before operating system handoff, `pastry-v0.00.1-snapshot-a.iso` presents boot targets inside a pure `#000000` **Sable** interface—trading cosmetic noise for deterministic parsing, automated path recovery, and strict integrity verification.

> **Evaluation notice:** `v0.00.1` snapshots are foundational engineering builds. Always verify release digests and back up existing partitions before writing to physical media.

---

## Architecture

Every startup cycle passes through three isolated stages before transferring control to a target OS:

| Stage | Status Tag | What Happens |
| :--- | :--- | :--- |
| **Discovery & Healing** | `[AUTO]` `[HEALED]` | Scans bounded volumes, relocates moved boot targets, and repairs invalid default entries instead of aborting startup. |
| **Integrity Gate** | `[CFG]` `[LKG]` | Validates headers and digests (`SHA-256` / `FNV-1a`) under separated enforcement policies prior to handoff. |
| **Fault Isolation** | `[RECOVERY]` | Reports structured diagnostics (`code`, `subsystem`, `target`, summary, remediation) without locking the session. |

---

## Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Processor** | `x86_64` | `x86_64` with `VT-x` / `AMD-V` |
| **Firmware** | UEFI, Legacy BIOS, or `QEMU` | UEFI 2.3+ or `QEMU` with OVMF / KVM |
| **Memory** | `32 MB` RAM | `64 MB`–`128 MB` RAM |
| **Storage** | `16 MB` free (ISO / USB / virtual disk) | `64 MB+` dedicated FAT32 EFI partition |
| **Display** | `80x25` text or VGA/VESA | Linear VESA / GOP (`1024x768+`) |

---

## Quick Start

### 1. Verify Checksum
Confirm `pastry-v0.00.1-snapshot-a.iso` matches its accompanying `.sha256` file before booting:

```bash
# Linux / macOS
sha256sum -c pastry-v0.00.1-snapshot-a.iso.sha256
```

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
Get-FileHash .\pastry-v0.00.1-snapshot-a.iso -Algorithm SHA256
Get-Content .\pastry-v0.00.1-snapshot-a.iso.sha256
```

</details>

### 2. Boot or Evaluate

**QEMU:**
```bash
qemu-system-x86_64 -m 32M -cdrom pastry-v0.00.1-snapshot-a.iso -boot d -no-reboot
```

**Physical Media:** Write the image to an explicit, non-system USB or EFI test volume, then select it from your firmware boot menu. Pastry initializes directly into the **Sable (`#000000`)** picker.

---

## Controls

| Key | Action |
| :--- | :--- |
| `Up` / `Down` | Move selection and pause active countdown |
| `Enter` | Verify integrity and boot selected entry |
| `Space` / `Esc` | Pause or cancel countdown |
| `r` | Rescan storage and trigger path recovery |
| `e` | Inspect active fault details |
| `d` | Toggle diagnostics log |

---

## Status & Roadmap

**Current Scope (`v0.00.x`)**
- Active engineering snapshots focused on pre-boot determinism, configuration parsing, and self-healing paths.
- Hardware evaluation may still show variance across UEFI implementations, GOP resolution tables, and slow removable controllers; manual rescan (`r`) or explicit entries remain available when bounded scanning skips non-standard layouts.

**Planned Work**
- Expanded compatibility across UEFI firmware revisions, hybrid partition tables, and high-DPI framebuffers within the `32 MB` baseline.
- Remote pre-boot display and keyboard relay over serial, USB, or local network links.
- Stronger policy controls and persistent last-known-good (`[LKG]`) state across reboots.

**Reporting Issues**
Submit reports via **Origamly** official channels with:
- Exact release tag (`v0.00.1 Snapshot A`) and verified `SHA-256` match
- Environment details (`QEMU` flags or physical CPU, UEFI/BIOS mode, storage type)
- Status tags (`[CFG]`, `[AUTO]`, `[HEALED]`, `[LKG]`, `[RECOVERY]`) from `e` / `d` and steps to reproduce

---

<div align="center">

<sub>`pastry` · `origamly` · `xpilar` · `boot-manager` · `uefi` · `bootloader` · `pre-boot` · `qemu`</sub>

<br />

**Copyright © 2026 Origamly. All rights reserved.**
<sub>Proprietary software. Copying, modification, redistribution, reverse engineering, or public reuse without prior written permission is prohibited. See [`LICENSE`](LICENSE).</sub>

</div>
