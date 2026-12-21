<div align="center">

# PASTRY SE
**Partition & System Entry · Studio Edition** · *by Origamly*

<br />

<img src="https://raw.githubusercontent.com/origamlydev/Pastry/main/assets/super-x-boot.png" alt="Pastry SE v0.00.x Boot Screen" width="900" />

<br /><br />

<a href="https://github.com/origamlydev/Pastry/releases">
  <img src="https://raw.githubusercontent.com/origamlydev/Pastry/main/assets/btn-releases.svg" alt="Releases v0.00.x" width="236" height="28" />
</a>

<br />

<img src="https://img.shields.io/badge/arch-x86__64-000000?style=flat-square&labelColor=111111" alt="Architecture" />
<img src="https://img.shields.io/badge/target-UEFI%20%7C%20BIOS%20%7C%20QEMU-000000?style=flat-square&labelColor=111111" alt="Target" />
<img src="https://img.shields.io/badge/release-v0.00.x-000000?style=flat-square&labelColor=111111" alt="Release" />
<img src="https://img.shields.io/badge/theme-Sable%20%23000000-000000?style=flat-square&labelColor=111111" alt="Theme" />
<img src="https://img.shields.io/badge/license-proprietary-000000?style=flat-square&labelColor=111111" alt="License" />

<br /><br />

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
  <a href="#history--roadmap">
    <img src="https://raw.githubusercontent.com/origamlydev/Pastry/main/assets/nav-roadmap.svg" alt="Status & Roadmap" height="28" />
  </a>
</p>

</div>

---

## About Pastry SE

**Pastry SE** stands for **Partition & System Entry — Studio Edition**, a proprietary system software line built by **Origamly**.

- **Pastry (Partition & System Entry):** The core pre-boot layer and entry picker that runs before operating system handoff. It is responsible for discovering bootable volumes, verifying integrity, recovering relocated targets, and presenting entries on a high-contrast **`#000000` Sable** surface.
- **SE (Studio Edition):** The extended edition label that distinguishes this repository and its upcoming control layer from unrelated projects. Beyond the pre-boot picker itself, **Studio Edition** defines the broader ecosystem for curating visual layouts, behavior presets, and structured component tiers (**Mod**, **Bundle**, and **Edition**) while keeping the core pre-boot boundary clean and isolated.

> **Evaluation notice:** `v0.00.x` builds are foundational engineering snapshots. Always verify release digests and back up existing partitions before writing to physical media.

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
Confirm the downloaded `v0.00.x` ISO matches its accompanying `.sha256` file before booting:

```bash
# Linux / macOS
sha256sum -c pastry-v0.00.x.iso.sha256
```

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
Get-FileHash .\pastry-v0.00.x.iso -Algorithm SHA256
Get-Content .\pastry-v0.00.x.iso.sha256
```

</details>

### 2. Boot or Evaluate

**QEMU:**
```bash
qemu-system-x86_64 -m 32M -cdrom pastry-v0.00.x.iso -boot d -no-reboot
```

**Physical Media:** Write the image to an explicit, non-system USB or EFI test volume, then select it from your firmware boot menu. Pastry SE initializes directly into the **Sable (`#000000`)** picker.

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

## History & Roadmap

The `v0.00.x` line tracks the step-by-step evolution of Pastry SE from a minimal pre-boot baseline into a graphical UEFI boot picker. Full artifacts, checksums, and release notes are published on the [**Releases page**](https://github.com/origamlydev/Pastry/releases).

### Release History (`v0.00.x`)

- **[`v0.00.1 SS A` (Snapshot A)](https://github.com/origamlydev/Pastry/releases#release-v0.00.1-Snapshot-A)** — Established the initial **Sable (`#000000`)** default interface, basic `EFI/BOOT` configuration and recovery layout, and safe target installation guards requiring explicit confirmation and dry-run validation before writing to any destination drive. Shipped as a `77,824`-byte verified ISO package with its `SHA-256` checksum, documentation, and proprietary license.
- **[`v0.00.1 SS B` (Snapshot B)](https://github.com/origamlydev/Pastry/releases#release-v0.00.1-Snapshot-B)** — Upgraded `BOOTX64.EFI` into an `x86_64` UEFI runtime payload that initializes high-contrast white-on-black Sable output cleanly without reboot looping. Expanded configuration support for selectable boot and recovery entries, automatic path healing, digest verification (`SHA-256` + `FNV-1a`), and status tags (`[CFG]`, `[AUTO]`, `[HEALED]`, `[LKG]`, `[RECOVERY]`) inside a `79,872`-byte release bundle.
- **[`v0.00.1 SS C` (Snapshot C)](https://github.com/origamlydev/Pastry/releases#release-v0.00.1-Snapshot-C)** — Replaced crowded ASCII borders with a centered Sable presentation and introduced a live UEFI keyboard event loop supporting diagnostics, status/recovery polling, target inspection, and clean return handling with zero reboot looping. Refined configuration and verification policies into schema `v3` within the same clean 4-file `79,872`-byte release bundle.
- **[`v0.00.1 SS D` (Snapshot D)](https://github.com/origamlydev/Pastry/releases#release-v0.00.1-Snapshot-D)** — Transitioned the pre-boot layer to a native `x86_64` UEFI C runtime with real filesystem probing (`EFI_SIMPLE_FILE_SYSTEM_PROTOCOL`), live 64-bit `FNV-1a` configuration hashing from disk, and real-time probe results inside the diagnostics view. Added automated path healing, multi-entry keyboard navigation, and fallback resolution across primary, last-known-good, and recovery targets.
- **[`v0.00.1 Super X` (Latest)](https://github.com/origamlydev/Pastry/releases)** — Delivered a zero-header, double-buffered `x86_64` UEFI GOP graphical boot picker over a `#000000` canvas. Introduced a centered horizontal OS dock (`Windows`, `macOS`, `Linux`, `PastryOS`) with wrap-around navigation, active entry card and upward-arrow badge, bottom circular power controls, ESP/filesystem chainloading, auxiliary toggles, diagnostics overlay, schema validation, and verified `SHA-256` / `FNV-1a-64` artifacts with QEMU boot verification.

### Planned Work
- Expanded compatibility across UEFI firmware revisions, hybrid partition tables, and high-DPI framebuffers within the `32 MB` baseline.
- Remote pre-boot display and keyboard relay over serial, USB, or local network links.
- Stronger policy controls and persistent last-known-good (`[LKG]`) state across reboots.

### Reporting Issues
Submit reports via **Origamly** official channels with:
- Exact `v0.00.x` build tag and verified `SHA-256` match
- Environment details (`QEMU` flags or physical CPU, UEFI/BIOS mode, storage type)
- Status tags (`[CFG]`, `[AUTO]`, `[HEALED]`, `[LKG]`, `[RECOVERY]`) from `e` / `d` and steps to reproduce

---

<div align="center">

<sub>`pastry-se` · `origamly` · `xpilar` · `boot-manager` · `uefi` · `bootloader` · `pre-boot` · `qemu`</sub>

<br />

**Copyright © 2026 Origamly. All rights reserved.**
<sub>Proprietary software. Copying, modification, redistribution, reverse engineering, or public reuse without prior written permission is prohibited. See [`LICENSE`](LICENSE).</sub>

</div>
````[cite: 4, 5, 6, 7, 8]
