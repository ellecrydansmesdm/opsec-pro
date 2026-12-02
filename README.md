<div align="center">

<img src="assets/icon.png" width="68" alt="OPSEC Pro"/>

# OPSEC Pro

Observatoire Edition · `RELEASE` · Windows 10 / 11 (x64)

Windows desktop client for presence management, network observability, and local workspace administration.

[Download Installer](https://github.com/ellecrydansmesdm/opsec-pro/releases/latest) · [Release Notes](https://github.com/ellecrydansmesdm/opsec-pro/releases) · [Support](https://discord.gg/W2YgEStqJ4)

</div>

---

<p align="center">
  <img src="assets/gallery/01-overview.png" width="100%" alt="OPSEC Pro — Observatoire Overview"/>
</p>

## Overview

OPSEC Pro is an Electron-based Windows desktop application featuring the **Observatoire** interface, with adaptive WebGL2 rendering, smooth view transitions, `prefers-reduced-motion` support, and English and French localization. Sensitive local configuration data and credentials are encrypted at rest using **Windows DPAPI** (`Electron safeStorage`).

## Features

### Overview
- Active profile summary, Nitro and Boost milestone tracking, and server and connection counters.
- Quick switching between saved profiles, visual privacy masking mode, and a live notification center.

### Presence & Audio
- **Identity:** Custom status, bio, Rich Presence (`RPC`) configuration, and scheduled presence rotations with dynamic variables.
- **Spotify & Media Sync:** Real-time lyric synchronization via `LRCLIB` and Windows Media Session (`GSMTC`), with a custom sequence editor.
- **Badges:** Badge reference viewer and local milestone previews.
- **Voice:** Persistent voice connection management with capped reconnection, local Opus audio playback, and **DAVE** end-to-end voice encryption protocol support.

### Management & Workflows
- **Cleanup:** Selective deletion of your own messages per channel or conversation with preview before execution.
- **Server Snapshots:** Authorized server structure backups (channels, roles, emojis), export, and selective restoration.
- **Permission Audit:** Inspection of `@everyone` permissions, administrator or unused roles, orphaned webhooks, permanent invites, and server bots for authorized administration.
- **Workflows & Triggers:** Event-driven local automation rules (journal logging, webhook notifications, responses, or macros) with `AND`/`OR` conditions, cooldowns, hourly caps, test mode, and preview.
- **AI Response Assistant:** Configurable local (`Ollama`) or API (`OpenAI`, `Groq`, or compatible) language model providers with custom persona, bounded context, filters, cooldowns, hourly caps, and fallback text.
- **Scheduler:** Scheduled messages, automated status rotation, configurable jitter, single or recurring execution, manual run, and global pause controls.

### Network & Diagnostics
- **Network Observability:** Transport breakdown across Chromium session, Node HTTP/HTTPS, WebSocket gateway, and UDP/DAVE voice streams, with on-demand DNS/TLS checks and per-profile `HTTP`/`SOCKS5` proxy settings.
- **Rate-Limit Telemetry:** Request bucket monitoring, HTTP 429/401/403 tracking, and automatic per-route throttling.

### Journal & Settings
- **Journal:** Live event stream, activity history, per-process Electron CPU/RAM telemetry, and secret-redacted local diagnostic exports (`JSON` / `CSV` / `TXT`).
- **Settings:** GPU/CPU performance profiles, visual and audio preferences, encrypted local vault, command registry, and `SHA-256`-verified configuration backups.

## Interface

<p align="center">
  <img src="assets/gallery/04-presence.png" width="49%" alt="Presence and profile rotation"/>
  <img src="assets/gallery/06-network.png" width="49%" alt="Network observability and transports"/>
</p>
<p align="center">
  <img src="assets/gallery/07-journal.png" width="49%" alt="Live journal and telemetry"/>
  <img src="assets/gallery/08-settings-appearance.png" width="49%" alt="Observatoire WebGL2 studio settings"/>
</p>

## Installation

Requirements: **Windows 10 or Windows 11 (64-bit)**.

1. Download **`OPSEC-Pro-RELEASE-Setup.exe`** and **`OPSEC-Pro-RELEASE-Setup.exe.sha256`** from the [Releases](https://github.com/ellecrydansmesdm/opsec-pro/releases/latest) page.
2. Verify the installer `SHA-256` checksum in PowerShell before running:
   ```powershell
   Get-FileHash .\OPSEC-Pro-RELEASE-Setup.exe -Algorithm SHA256
   ```
   Compare the output hash with the contents of `OPSEC-Pro-RELEASE-Setup.exe.sha256`.
3. Run `OPSEC-Pro-RELEASE-Setup.exe` to install the application.

## License Activation

Access to the application requires an individual `OPSEC-…` license key:

- **Initial Activation:** An Internet connection is required to validate the key over `HTTPS` (`TLS 1.3`) and bind it to your machine hardware identifier (`HWID`).
- **Single Device:** Each active license is bound to one machine at a time. HWID resets for hardware changes or OS reinstalls are handled by support.
- **Offline Grace Period:** After validation, the application supports offline operation for up to **7 days** before requiring online re-validation.

## Local Security & Integrity

- **Encryption at Rest:** Local session tokens, proxy credentials, webhooks, and third-party API keys are encrypted locally using **Windows DPAPI** and are never transmitted to license servers.
- **Process Isolation:** Electron `contextIsolation`, Chromium `sandbox`, strict `Content-Security-Policy`, IPC sender validation, and main-process license verification.
- **Binary Integrity:** Hardened Electron Fuses (`EnableEmbeddedAsarIntegrityValidation`, `OnlyLoadAppFromAsar`, `EnableCookieEncryption`, with `RunAsNode` and debug inspection flags disabled).

## Compliance & Support

This project is not affiliated with or endorsed by Discord. Users are responsible for complying with all applicable third-party platform terms of service and local laws.

- [Discord Support & Licensing](https://discord.gg/W2YgEStqJ4)
- [Official Releases](https://github.com/ellecrydansmesdm/opsec-pro/releases)
