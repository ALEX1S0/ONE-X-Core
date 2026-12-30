# ONE X Core (Beta)

Official distribution & issue tracker repository for **ONE X Core** — a native Windows 10/11 (x64) WinUI 3 hardware monitor, floating gaming OSD, compact desktop widget, and safe user-mode tuning utility.

- **Official Website:** https://allinonex.app/core
- **Download Latest Release:** https://github.com/ALEX1S0/ONE-X-Core/releases/latest
- **Report a Bug / Hardware Compatibility Issue:** https://github.com/ALEX1S0/ONE-X-Core/issues/new
- **TikTok:** https://www.tiktok.com/@one_x0_

## Key Highlights
- **Real-Time Telemetry:** CPU (per-core & hybrid P/E-core), multi-GPU (NVIDIA NVML, Intel IGCL, AMD ADL2, DXGI), RAM, Disk, Network, Battery, and FPS.
- **Floating Gaming OSD:** 4 built-in templates, click-through mode, global hotkeys, and 3 FPS engines (Smart Auto / RTSS / Windows ETW).
- **Zero Kernel Drivers:** 100% user-mode (no WinRing0), designed to stay safe alongside anti-cheat systems.
- **Bilingual UI:** Native English (LTR) and Arabic (RTL).

## System Requirements
- Windows 10 (Version 2004 / Build 19041+) or Windows 11 — **64-bit (x64)**
- Self-contained installer (no separate .NET runtime required)

## Security & Verification
Every installer ships with a matching `.sha256.txt` checksum on the Releases page:
```powershell
Get-FileHash .\ONE-X-Core-Setup-v1.0.2.exe -Algorithm SHA256
```

> **Beta & SmartScreen Note:** ONE X Core is currently in **Beta** and is an independent free release without a paid code-signing certificate yet. If Windows SmartScreen displays a prompt, verify the SHA-256 hash matches the release page, then click **More info → Run anyway**.