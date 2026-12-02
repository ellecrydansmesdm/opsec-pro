<div align="center">

<img src="assets/icon.png" width="68" alt="OPSEC Pro"/>

# OPSEC Pro

Observatoire Edition · `RELEASE` · Windows 10 / 11 (x64)

Third-party Discord client with account management, presence controls, automation and network diagnostics.

[Release history](https://github.com/ellecrydansmesdm/opsec-pro/releases) · [Support](https://discord.gg/W2YgEStqJ4)

</div>

> [!WARNING]
> The current release includes a **DDoS Panel, Webhook Raid, MultiFlood, DM ALL**, and other automated interaction and monitoring features. These capabilities can disrupt services, facilitate spam or harassment, and compromise other users' privacy. Do not use these features. The distributed binary should undergo a separate safety and compliance review before further distribution.
>
> Discord prohibits selfbots and unauthorized automation of user accounts. Using this client may result in account suspension or termination. This project is not affiliated with or endorsed by Discord.

---

<p align="center">
  <img src="assets/gallery/01-overview.png" width="100%" alt="OPSEC Pro Observatoire overview"/>
</p>

## Overview

OPSEC Pro is an Electron-based Windows desktop application. Its Observatoire interface includes adaptive WebGL2 rendering, navigation transitions, reduced-motion support, and English and French language settings.

The following inventory describes the capabilities documented for the current release. It is not an independent verification of the executable or an endorsement of its higher-risk features.

## Feature inventory

### Overview
- Active account information, Nitro and Boost milestones, and server and relationship counters.
- Saved-account switching, visual privacy controls and a notification center.

### Presence and audio
- **Identity:** profile, status and Rich Presence settings, including scheduled rotations.
- **Spotify:** synchronized lyrics using LRCLIB and Windows GSMTC, with a sequence editor.
- **Badges:** badge information and local milestone previews.
- **Voice:** voice connection management, local Opus playback and documented DAVE protocol support.

### Management and automation
- **Purge & Cleanup:** selective deletion of personal messages, server and conversation cleanup.
- **Cloner & Snapshots:** server configuration snapshots, exports and selective restoration. Only authorized server administration is appropriate.
- **Audit:** permission, role, webhook, invitation, emoji and bot inspection.
- **Auto Responder & Macros:** conditional replies, local simulation and multi-step workflows.
- **Local filtering and monitoring:** pattern detection, manual review queues and giveaway tracking.
- **Triggers:** event-based automation and notifications.
- **AI replies:** configurable local or external language model providers.
- **Scheduler:** scheduled messages, automated bumps and status rotation.
- **Nitro Sniper:** automated gift redemption, which carries a platform enforcement risk.

### Interactions — high-risk capabilities
- **MultiFlood & DM ALL:** automated bulk messaging and flooding.
- **Webhook Raid:** potentially destructive server operations and webhook flooding.
- **Last Word, Auto Report, Auto React & Multi Vote:** automated replies, reports, reactions and voting.

These capabilities may facilitate harassment, spam, coordinated abuse or manipulation. Their inclusion is not a recommendation to use them.

### Tools and network
- **Usernames, Vanity & Groups:** username classification, availability monitoring, group controls and Sentinel.
- **Network diagnostics:** transport information, DNS/TLS checks and proxy configuration.
- **Rate Limits:** request and error monitoring.
- **DDoS Panel:** integration with third-party traffic-generation/stresser services, including network- and application-layer capabilities. This module presents a serious abuse risk and should not be used or distributed without remediation.

### Journal and settings
- **Journal:** event history, process resource measurements and local diagnostic exports.
- **Intelligence & Watchlist:** deleted and edited message retention, DM archives and monitoring of user activity, relationships, roles and presence. These capabilities raise privacy and consent concerns.
- **Settings:** visual and audio preferences, performance profiles, account storage, command registry and configuration backups.

## Interface

<p align="center">
  <img src="assets/gallery/04-presence.png" width="49%" alt="Presence settings"/>
  <img src="assets/gallery/06-network.png" width="49%" alt="Network diagnostics"/>
</p>
<p align="center">
  <img src="assets/gallery/07-journal.png" width="49%" alt="Journal and telemetry"/>
  <img src="assets/gallery/08-settings-appearance.png" width="49%" alt="Observatoire appearance settings"/>
</p>

## System requirements and installer integrity

The documented platform is Windows 10 or Windows 11 (64-bit).

The release contains `OPSEC-Pro-RELEASE-Setup.exe` and an associated SHA-256 checksum. A checksum can confirm that a file matches the published digest; it does not establish that the software is safe, compliant or independently audited.

## License activation

The documented licensing system uses an individual `OPSEC-…` key.

- Initial activation requires an Internet connection and associates the license with a machine identifier (HWID).
- Each active license is associated with one machine at a time; HWID reset requests are handled by support.
- The documented offline grace period is up to seven days following successful validation.

## Local security and integrity

The project documentation describes Windows DPAPI / Electron safeStorage for local credentials, Electron context isolation and sandboxing, IPC sender validation, main-process license checks and ASAR integrity controls. These measures do not make an application inherently safe or eliminate the risks associated with the features above.

## Acceptable use and support

Do not use the application to disrupt systems, send unsolicited bulk messages, evade platform restrictions, manipulate engagement or monitor people without appropriate authorization. A license does not grant authorization to access third-party systems or exempt users from platform rules.

- [Discord Terms of Service](https://discord.com/terms)
- [GitHub Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies)
- [Support and licensing inquiries](https://discord.gg/W2YgEStqJ4)

No claim of platform compliance or independent binary safety verification is made for this release.
