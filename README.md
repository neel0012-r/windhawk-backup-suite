<div align="center">

# Windhawk Backup Suite

**Fast, ~277 KB portable Windows utility to backup, export, share, and restore Windhawk mods, applied mod settings, custom editor mods, compiled DLLs, and registry configurations in one click.**

[![Release](https://img.shields.io/github/v/release/neel0012-r/windhawk-backup-suite?style=flat-square&color=10E88A)](https://github.com/neel0012-r/windhawk-backup-suite/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0A84FF?style=flat-square)](https://github.com/neel0012-r/windhawk-backup-suite/releases)
[![Portable](https://img.shields.io/badge/Size-~277%20KB%20Portable%20.exe-F5C518?style=flat-square)](https://github.com/neel0012-r/windhawk-backup-suite/releases)

<br>

<img width="860" height="607" alt="Screenshot 2026-12-06 000642" src="https://github.com/user-attachments/assets/9ec57a50-cd0f-4286-b2db-011d101abfca" />


</div>

---

## Why Windhawk Backup Suite?

Reinstalling Windows, switching to a new PC, or sharing your Windows customization setup with friends normally means reinstalling every **Windhawk** mod one by one and manually reconfiguring all of your tweaks.

**Windhawk Backup Suite** packs your entire Windhawk setup into a single portable `.zip` archive — and restores it cleanly with zero glitches.

### Key Features

- **Ultra-Light Single `.exe` (~277 KB):** Standalone 64-bit Windows executable with no installer, no extra DLLs, and no bloat.
- **Saves Everything, Not Just Mod Names:**
  - Installed & disabled mods
  - Exact **applied mod settings** and registry configurations (`HKLM\SOFTWARE\Windhawk\Engine\Mods` & `ModsWritable`)
  - **Custom mods created in the Windhawk editor** (`ModsSource`)
  - **Compiled engine binaries** (`Engine\Mods\32` & `64` `.dll`s)
- **Selective Backup & Restore:** Search and pick exactly which mods to include or skip before exporting or restoring.
- **Save for Yourself or Share With Friends:** Send a single `.zip` archive so anyone can clone your exact Windhawk setup in seconds.
- **Glitch-Free Restore Engine (v1.2.0):**
  - Built-in Administrator UAC elevation for reliable registry and service access.
  - Cleanly stops `Windhawk` / `WindhawkService` and closes the tray UI before touching files or registry, then restarts them afterward.
  - Compares SHA-256 hashes and safely swaps memory-locked `.dll` files using `.old_*` rename handling + automatic cleanup.
  - One-click **Restart Explorer** and **Log Off Now** actions after restore so running processes pick up restored mods cleanly.
- **Drag & Drop Support:** Drop any compatible `.zip` backup (including `Windhawk Backup Manager` archives) anywhere onto the window to inspect and restore.

---

## Download & Quick Start

1. Download **`WindhawkBackupSuite.exe`** from the [**Latest Release**](https://github.com/neel0012-r/windhawk-backup-suite/releases/latest).
2. Double-click `WindhawkBackupSuite.exe` and accept the Windows Administrator prompt.

### How to Backup Windhawk Mods and Settings

1. Click **Export Mods** → **Create Backup**.
2. Review or search your installed mods (all are pre-selected — click any mod to include or exclude it) and click **Next: Name & Save**.
3. Choose an archive name and destination folder, then click **Create Backup Archive**.
4. Your portable `.zip` backup is ready to keep safe or share with friends.

### How to Restore or Transfer Windhawk Mods to a New PC

1. Click **Import Mods** → **Restore from File** (or **drag & drop** your `.zip` directly onto the app window).
2. Select which mods you want to restore and click **Restore Selected Mods**.
3. When restore finishes, click **Restart Explorer** or **Log Off Now (Recommended)** so Windows apps reload the restored mod binaries cleanly.

---
