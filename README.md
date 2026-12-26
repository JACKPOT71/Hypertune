<div align="center">

# ZENIT HYPERTUNE

**Jackpot's Hardware Register Engine - Hypertune Premium Edition**

*Full-stack Windows performance engineering for competitive gaming.*

[![Latest release](https://img.shields.io/github/v/release/JACKPOT71/Hypertune?label=release&style=flat-square&color=8B6914)](https://github.com/JACKPOT71/Hypertune/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/JACKPOT71/Hypertune/total?style=flat-square&color=8B6914)](https://github.com/JACKPOT71/Hypertune/releases)
![Windows 10 / 11](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white)
![x64](https://img.shields.io/badge/arch-x64-555?style=flat-square)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/M92HV4zfag)
[![Donate](https://img.shields.io/badge/Donate-PayPal-00457C?style=flat-square&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?hosted_button_id=DTMM65KUFT732)

[**Download**](https://github.com/JACKPOT71/Hypertune/releases/latest) ·
[**Screenshots**](SCREENSHOTS.md) ·
[**Discord**](https://discord.gg/M92HV4zfag) ·
[**Donate**](https://www.paypal.com/donate/?hosted_button_id=DTMM65KUFT732) ·
[**Report a bug**](https://github.com/JACKPOT71/Hypertune/issues/new) ·
[**Changelog**](CHANGELOG.md)

`v8.9.0` · Windows 10 / 11 · x64 · Installer & Auto-Update

</div>

> [!WARNING]
> **This build is unsigned, and it says so.** The setup ends in `-unsigned`; Windows shows "Unknown publisher" on first run. The release page lists the SHA-256, and [SMARTSCREEN.md](https://github.com/JACKPOT71/Hypertune/releases/latest/download/SMARTSCREEN.md) explains the two clicks. Nothing here is called signed, verified or safe.

---

## What is this?

Hypertune is a single Windows application that unifies **every layer of system latency** — CPU, PCIe bus, GPU, network stack and memory — behind one interface and one switch.

Instead of a folder full of scripts that each touch a different layer, Hypertune builds a complete performance profile of your machine, applies the appropriate optimizations per layer, **verifies every write by reading it back from the hardware**, and re-applies the volatile parts automatically at every boot.

Nothing here is a "tweak list". It is an engine: scan → decide → apply → verify → persist → prove.

---

## What it does — and what it doesn't

| What it does | What it doesn't do |
|---|---|
| Tunes the layers that decide latency **before** a game starts: PCIe, CPU delivery, USB interrupts, network stack, GPU clock and power plan. | No DLL injection, no function hooking, no memory access in another process. |
| Reads every change back from the hardware and reports what really happened: applied, already optimal, refused or not applied. | No patching, unpacking or rebuilding of game files. |
| Takes a snapshot before every write. One click restores the previous state. | No simulated input, macros or gameplay automation. |
| Re-applies volatile settings at boot; process changes are journaled, and a crash guard releases anything left suspended. | No anti-cheat evasion — the tool configures your own machine, not the game. |
| Measures latency, jitter and DPC/ISR; profiles are portable files you can export, share and import. | No telemetry, no account. Hypertune only reads signed files from this repository and downloads what you ask for. |

![Hypertune v8.9.0 start page](screenshots/01_theme_platinum_v890.png)

*The v8.9.0 start page in the default theme Platin: choose the game, apply the profile, launch.*

The detailed boundaries are in [What Hypertune will never do](#what-hypertune-will-never-do).

---

## Five themes, one click

| | |
|---|---|
| ![Neonnacht](screenshots/02_theme_neon_night_v890.png)<br>*Neonnacht* | ![Farbglas](screenshots/03_theme_coloured_glass_v890.png)<br>*Farbglas* |
| ![Goldglas](screenshots/04_theme_gold_glass_v890.png)<br>*Goldglas* | ![Abendrot](screenshots/05_theme_sunset_v890.png)<br>*Abendrot* |

The Theme button at the bottom left switches the whole look at once, and your choice is kept. All pages are in the [screenshot gallery](SCREENSHOTS.md).

---

## Highlights

### One auto profile, built for your PC
Hypertune reads your hardware on the first start and offers one auto profile with every tweak that fits it. Steps for another processor, graphics card or network adapter are left out. Choices that need your own decision, such as a fixed GPU clock, stay off until you switch them on.

### One-click gaming readiness
**Apply** sets the whole profile: hardware configuration, CPU delivery steering, network stack and graphics settings. If you want it at every start, **System → Autostart → Create/update startup chain** applies the active profile again at each Windows sign-in.

### Hardware layer (Premium)
- Direct PCIe device configuration (link power management, request sizing, interrupt delivery) with per-device read-back verification and conservative guards on root ports
- Per-core CPU delivery control with live read-back of the current request/state on every logical core
- Boot-time low-power state limiting on modern Intel platforms, with safety detection for BIOS-locked systems
- USB controller interrupt tuning on the xHCI level
- All writes verified. All failures reported honestly — if the platform refuses a write, the log says so, in plain words. No silent fallback to stock.

### Process layer (Game Mode)
- Foreground-aware background control: when a game from your editable game list takes focus, background noise (launchers, overlays, updaters) is suspended — and resumed the moment you switch away
- Everything is journaled after every state change; a crash guard resumes anything still suspended on the next start. Nothing is ever terminated.
- A hard blocklist protects system processes, the game itself and anti-cheat components — they are never touched, by design.
- Optional Efficiency-Mode power throttling on the suspended set for extra headroom

### Network layer (S.U.C.K. Protocol)
- Hardened network stack engine with **Apply → Verify → Diff** cycle: every value is compared live after application, deviations are reported per key
- Vendor-aware profiles (Realtek / Intel), including deep adapter-specific latency profiles for modern Realtek 2.5G NICs (RTL8125/8126 family) — available as a selectable profile, on/off, with revert
- RSS distribution profiles, congestion provider management, MTU auto-detection, interrupt affinity pinning
- Portable profiles: every setting set is a file. Export, share, import — with a checksum-verified snapshot of the previous state before anything is written.

### Safety architecture
- **Snapshot before write.** Every import and every apply creates a byte-exact copy of the affected registry state. One click restores it.
- **Restore points** alongside snapshots for system-level rollback.
- **Honest reporting**: the verification step distinguishes between "applied", "already optimal", "platform refuses this write" and "not applied". Stock settings never masquerade as tuned.
- **Driver diagnostics**: a built-in doctor that checks every known blocker for kernel-level access and names the exact fix per item.

### Measurement
- **Preemptor:** shows which Windows or background threads take the core from your game. The measurement only reads, and needs no driver
- Before/after comparison in the game: average FPS, 1% low, 0.1% low, frame times and stutters
- End-to-end latency measurement with jitter analysis and a live sparkline history
- DPC/ISR latency reporting via Windows Performance Toolkit integration
- TSC/timer verification: shows whether your system actually uses the invariant hardware counter — with measured QPC call costs as proof

### Windows tools
- Win Tweak Verifier: static analysis of system binaries to verify that registry values are actually consumed by Windows code paths (not just present)
- Registry Shield: snapshot & rollback for arbitrary `.reg` files before you import them
- Device Cleaner, service profile management, power plan awareness, driver repair utilities
- GPU module: clock pinning via the official driver interface, NVIDIA control panel restoration, driver hygiene helpers

---

## Installation

### Before you install

<details>
<summary><strong>Full prerequisite list (target machine)</strong></summary>

| Requirement | Scope | Why |
|---|---|---|
| Administrator start | Mandatory | Kernel driver, bus configuration, boot settings |
| Antivirus exclusion for install folder | Strongly recommended | Kernel driver is classified as a generic "Hacktool" by pattern-based AV engines |
| BIOS: CFG Lock disabled | Intel platforms only | Firmware-locked power settings reject low-power-state writes; the engine detects and reports this |
| Memory Integrity (HVCI) disabled | Windows 11 only | HVCI enforces the Microsoft vulnerable-driver blocklist; irrelevant on Windows 10 |
| Realtek RTL8125/8126 NIC | Deep latency profile only | All other features are vendor-independent |

</details>

1. Download `Hypertune_Setup_<version>-unsigned.exe` from [Releases](https://github.com/JACKPOT71/Hypertune/releases).
2. Run it. The installer handles running instances, service state and the antivirus exclusion, and offers the companion programs (Npcap, Wireshark, RTSS and others) as a list you can tick.
3. Start Hypertune. The setup assistant offers the auto profile for your PC. New versions: **Help → Check for updates**, then install from inside the app.
4. For the complete first-run path - RTSS, Wireshark/Npcap, NetBench, frame cap and RXHP - read the two-page manual. It ships in the `Manuals` folder of the installation, in all seven tool languages.

Your settings, snapshots and profiles live in `%LOCALAPPDATA%` and survive updates **and** uninstallation.

### Antivirus notice

Hypertune uses an open-source kernel driver (WinRing0 family) for protected hardware register access. Because the same capability is used by malware, antivirus engines flag it generically. It is not — and here is why: the driver is a **public, open-source component** ([WinRing0 on GitHub](https://github.com/GermanAizek/WinRing0)) that monitoring tools like Open Hardware Monitor have used for years. Hypertune uses it solely to read and write your own hardware's configuration registers. For details on why pattern-based AV engines flag it anyway, use the one-click exclusion button in the app (**System → Drivers → Defender exclusion**).

---

## FAQ

**Will this trigger anti-cheat systems?**
The tool uses documented operating system and driver interfaces wherever they exist. There is no injection, no hooking, no memory manipulation of other processes. That is not a guarantee: anti-cheat vendors set their own rules and can change them at any time. The optional live frame limiter hands its value to RivaTuner Statistics Server, which you install and run yourself. Kernel access is used to read and write your own hardware's configuration registers. Close the tool before gaming if you prefer a minimal process footprint.

**Does it collect anything?**
No telemetry and no accounts. Hypertune reads two signed files from this repository: the version information and a list of blocked licences. Companion programs are only downloaded when you tick them, and network measurements only run when you start them.

**Is it free to try?**
Yes, for 5 days. After that you continue with a licence, which you get on [Discord](https://discord.gg/M92HV4zfag). Reading values and undoing changes stay free.

**What if something feels wrong?**
Every write is preceded by a snapshot. **System → Security** takes back everything since the start, **System → Undo** lists every run, and **Reset** at the top right returns the PC to the state before Hypertune. The driver diagnostics and the exported support bundle make remote debugging trivial.

**Does it work on my hardware?**
The engine is vendor-aware: Intel and AMD paths are separate, root-port guards protect mismatched boards, unsupported features report "unsupported" instead of guessing. The *Prerequisites* chapter in the Help Manual documents exactly what each feature needs.

---

## What Hypertune will never do

This project has hard boundaries. No exception, no "experimental" flag, no future release will cross them:

- **No DLL injection.** Hypertune never writes code into another process's address space.
- **No function hooking.** No patching of other processes' imports or code paths.
- **No memory manipulation of other processes.** Your game's memory is your game's business.
- **No modification of game files.** Nothing in a game installation is patched, unpacked or rebuilt.
- **No simulated input.** No macros, no automation, nothing a game could read as bot behavior.
- **No anti-cheat evasion.** Nothing here is designed to hide from detection — because there is nothing to detect.

Why this matters: Hypertune configures **your own hardware and operating system** — the state your machine is in *before* a game starts, not what happens *inside* a game while it runs. Configuration is not manipulation. That distinction is what this project is built on, and we intend to keep it exactly that way. It is still not a promise on behalf of the anti-cheat vendors: they decide what they accept.

---

## Repository contents

| Path | Purpose |
|---|---|
| `latest.json` | Signed version information for the in-app update check |
| `revoked.json` | Signed list of blocked licences, without names |
| [SCREENSHOTS.md](SCREENSHOTS.md) | Gallery of the current version |
| [Releases](https://github.com/JACKPOT71/Hypertune/releases) | Setup binaries per version, checksum listed in each release |
| [CHANGELOG.md](CHANGELOG.md) | Full release history, including Release Notes v8.9.0 |

---

<div align="center">

*Built by a tweaker, for tweakers. Measure first, change one layer at a time, verify everything.*

</div>
