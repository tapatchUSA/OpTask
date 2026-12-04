<p align="center"><img src="optask-icon.png" width="112" alt="OpTask icon"></p>
<h1 align="center">OpTask</h1>
<p align="center"><b>The task manager that shows what actually costs you.</b></p>
<p align="center">Task Manager & PC Optimizer · Windows 10/11 · x64 · ~5 MB · Free for personal use</p>
<p align="center"><a href="https://github.com/tapatchUSA/OpTask/releases/latest"><b>⬇ Download OpTask 1.0.8</b></a> &nbsp;·&nbsp; <a href="https://tapatch.com/tools/optask/">tapatch.com/tools/optask</a></p>

<p align="center">
<img src="screenshots/optask-v1.0.0-processes.png" alt="OpTask v1.0.0 — Processes"><br>
<img src="screenshots/optask-v1.0.0-performance.png" alt="OpTask v1.0.0 — Performance graphs" width="49%"> <img src="screenshots/optask-v1.0.0-insights.png" alt="OpTask v1.0.0 — Insights: long-term rankings + advice" width="49%"><br>
<img src="screenshots/optask-v1.0.0-insights2.png" alt="OpTask v1.0.0 — Insights: disk I/O, health, disk space" width="49%"> <img src="screenshots/optask-v1.0.0-idle.png" alt="OpTask v1.0.0 — Idle Tasks" width="49%"><br>
<img src="screenshots/optask-v1.0.0-settings.png" alt="OpTask v1.0.0 — Settings" width="49%"> <img src="screenshots/optask-v1.0.0-settings2.png" alt="OpTask v1.0.0 — Settings: themes" width="49%"><br>
<img src="screenshots/optask-v1.0.0-diskscanner.png" alt="OpTask v1.0.0 — Disk Scanner" width="49%"> <img src="screenshots/optask-v1.0.0-health.png" alt="OpTask v1.0.0 — System Health score" width="49%"><br>
<img src="screenshots/optask-v1.0.0-health2.png" alt="OpTask v1.0.0 — System Health: hardware + maintenance" width="49%">
</p>

> Built because the stock Task Manager shows you a spike and nothing else. A process quietly sitting at 1% all day costs more total CPU-time, heat, and battery than a rare burst — OpTask is built to surface exactly that.

## What it does

OpTask is a modern Windows task manager and system monitor. A virtualised process list groups apps the way Task Manager does, with slim live meters, one-click end-task, priority control, and a shield on anything that needs admin to kill. Performance graphs cover CPU, every logical core, memory, GPU (any vendor), disk, and network. Insights ranks your real long-term resource hogs by integrated CPU-time, peak memory, and disk I/O — not headline percentages — and a roughly 30-check System Health scan reads uptime, storage, thermals, security (Defender, firewall, UAC, Secure Boot, TPM, BitLocker), drivers, and more. A full-screen Disk Scanner finds what's eating your space, and Idle Tasks auto-closes apps you choose once you step away. Five themes plus a custom editor. Zero network, zero telemetry — everything runs locally.

[![Watch on YouTube](https://img.youtube.com/vi/2OYFIl4xagw/hqdefault.jpg)](https://www.youtube.com/watch?v=2OYFIl4xagw)

## Features

A full system monitor in one tight binary. Here are the highlights.

**🧮 Smart process list**  
Virtualised, grouped Apps / Background / Windows view with live gradient meters, search, end-task, process-tree kill, and priority control. A shield marks every process that needs admin to end.

**📈 Performance graphs**  
Painted live graphs for CPU, every logical core, memory, GPU (NVIDIA / AMD / Intel), disk throughput, and network up/down — sourced from the same counters Task Manager uses.

**💡 Insights**  
Ranks your real long-term resource hogs by integrated CPU-time, peak memory, and disk I/O — the honest 'what actually costs me' number, not a momentary spike. Expand any ranking to the full list.

**🩺 System Health scan**  
Around 30 checks across system, memory, storage, thermals & power, network, security (Defender, firewall, UAC, Secure Boot, TPM, BitLocker), hardware, and maintenance — scored and colour-coded.

**🗂️ Disk Scanner**  
Full-screen WinDirStat-style scan: pick a drive, drill into folders with size bars, find the biggest files, and right-click to open in Explorer or send to the Recycle Bin. Runs at background I/O priority.

**🕐 Idle Tasks**  
Pick apps to auto-close once the PC sits idle for a time you set. Keeps watching even minimised or in the tray — handy for closing games or browsers when you walk away.

**🎨 Themes + tray**  
TAPATCH, VOID, NEON, EMBER, ARCTIC presets plus a full custom colour editor. Close-to-tray, always-on-top, °F/°C, and per-core or whole-machine CPU all toggle in Settings.

## Limitations

- Windows 10/11 only. GPU temperature requires an NVIDIA card (via NVML); utilisation and VRAM work on every vendor. Viewing Defender exclusions and ending elevated processes require running OpTask as administrator.

## What's new in 1.0.8

- Same font and text sizes as the other TAPATCH apps, so most text is a little bigger
- New UI size in Settings → Size and window: text, buttons and panels get bigger or smaller together (60–200%). Ctrl + and Ctrl − work too, Ctrl 0 goes back to 100%
- The window opens where you left it, on the same screen and at the same size. Or pick Full screen under When the window opens
- In the process list, names, ×N counts and admin shields no longer run into each other

Release notes for every version are on the [Releases](https://github.com/tapatchUSA/OpTask/releases) page and in [release-notes/](release-notes/).

## Install

1. Download **OpTask-Setup-1.0.8.exe** from the [latest release](https://github.com/tapatchUSA/OpTask/releases/latest) or from [tapatch.com](https://tapatch.com/tools/optask/).
2. Run it. The installer and the app come in 10 languages.
3. Accept the Terms of Service on first launch.

Windows may show a SmartScreen warning for new downloads. Click **More info → Run anyway**.

Or with [Scoop](https://scoop.sh):

```powershell
scoop bucket add tapatch https://github.com/tapatchUSA/packages
scoop install tapatch/optask
```

## All versions

| Version | Released | Installer | VirusTotal | SHA-256 |
|---|---|---|---|---|
| [1.0.8](https://github.com/tapatchUSA/OpTask/releases/tag/v1.0.8) | 2026-11-27 | [OpTask-Setup-1.0.8.exe](https://github.com/tapatchUSA/OpTask/releases/download/v1.0.8/OpTask-Setup-1.0.8.exe) | [1 / 68](https://www.virustotal.com/gui/file/1084b8b629e74a0ae11858fb4881ca8bd74480a0de301c1607cbcf09b67fc102/detection) | `1084b8b629e74a0a…` |
| [1.0.7](https://github.com/tapatchUSA/OpTask/releases/tag/v1.0.7) | 2026-11-11 | [OpTask-Setup-1.0.7.exe](https://github.com/tapatchUSA/OpTask/releases/download/v1.0.7/OpTask-Setup-1.0.7.exe) | [1 / 70](https://www.virustotal.com/gui/file/8e75430da2c43b146e392c92e06953e5b266e40441f05a8995e28c699a27a671/detection) | `8e75430da2c43b14…` |
| [1.0.6](https://github.com/tapatchUSA/OpTask/releases/tag/v1.0.6) | 2026-11-07 | [OpTask-Setup-1.0.6.exe](https://github.com/tapatchUSA/OpTask/releases/download/v1.0.6/OpTask-Setup-1.0.6.exe) | [1 / 71](https://www.virustotal.com/gui/file/f73e315c93e012c6c615c22edd50df4831739a06c6ac96965f72ab92a518d0c1/detection) | `f73e315c93e012c6…` |
| [1.0.5](https://github.com/tapatchUSA/OpTask/releases/tag/v1.0.5) | 2026-11-05 | [OpTask-Setup-1.0.5.exe](https://github.com/tapatchUSA/OpTask/releases/download/v1.0.5/OpTask-Setup-1.0.5.exe) | [1 / 71](https://www.virustotal.com/gui/file/f183be630c5f6be14b6687e836cb2c3523875b40c4e6c0d543ac71952cf18773/detection) | `f183be630c5f6be1…` |
| [1.0.4](https://github.com/tapatchUSA/OpTask/releases/tag/v1.0.4) | 2026-10-18 | [OpTask-Setup-1.0.4.exe](https://github.com/tapatchUSA/OpTask/releases/download/v1.0.4/OpTask-Setup-1.0.4.exe) | [0 / 70](https://www.virustotal.com/gui/file/bf67527b4e8a8564e24e07928210c1e9379766bf1688a0b495bc935258bf7e79/detection) | `bf67527b4e8a8564…` |
| [1.0.3](https://github.com/tapatchUSA/OpTask/releases/tag/v1.0.3) | 2026-10-17 | [OpTask-Setup-1.0.3.exe](https://github.com/tapatchUSA/OpTask/releases/download/v1.0.3/OpTask-Setup-1.0.3.exe) | [0 / 70](https://www.virustotal.com/gui/file/5a4dea60a6607af9ab91aa748c0437c4b0b4981018dfea352992779d358fd4de/detection) | `5a4dea60a6607af9…` |
| [1.0.2](https://github.com/tapatchUSA/OpTask/releases/tag/v1.0.2) | 2026-10-01 | [OpTask-Setup-1.0.2.exe](https://github.com/tapatchUSA/OpTask/releases/download/v1.0.2/OpTask-Setup-1.0.2.exe) | [1 / 71](https://www.virustotal.com/gui/file/6fe4d5f37e753263c247d1f89b518de22fef67c5732fd17ac57971d6707e8665/detection) | `6fe4d5f37e753263…` |
| [1.0.1](https://github.com/tapatchUSA/OpTask/releases/tag/v1.0.1) | 2026-09-30 | [OpTask-Setup-1.0.1.exe](https://github.com/tapatchUSA/OpTask/releases/download/v1.0.1/OpTask-Setup-1.0.1.exe) | [0 / 71](https://www.virustotal.com/gui/file/3f2e22dce9cb90de7c24905fe61026a78e1a7b22e5d3268bb3d81a19cff50b6a/detection) | `3f2e22dce9cb90de…` |
| [1.0.0](https://github.com/tapatchUSA/OpTask/releases/tag/v1.0.0) | 2026-09-16 | [OpTask-Setup-1.0.0.exe](https://github.com/tapatchUSA/OpTask/releases/download/v1.0.0/OpTask-Setup-1.0.0.exe) | [2 / 71](https://www.virustotal.com/gui/file/0eee816757756e884bfc6d2653a948a8cfc2cf44cc569be60bd65138624cc226/detection) | `0eee816757756e88…` |

## Security

Every installer is scanned on VirusTotal before release. OpTask 1.0.8: **1 / 68** engines flag it · [view report](https://www.virustotal.com/gui/file/1084b8b629e74a0ae11858fb4881ca8bd74480a0de301c1607cbcf09b67fc102/detection)

**SHA-256**
```
1084b8b629e74a0ae11858fb4881ca8bd74480a0de301c1607cbcf09b67fc102
```

## Built with

Rust · egui · eframe · windows · sysinfo

## License

Free for personal use. Business or commercial use requires a paid license (see [tapatch.com/terms](https://tapatch.com/terms/)). Full terms: [tapatch.com/terms/software](https://tapatch.com/terms/software/). Summary: [LICENSE](LICENSE).

This repository holds the official installers and release notes.

---

**[tapatch.com](https://tapatch.com)**: small tools, serious quality. Built solo, shipped with care.
