<div align="center">

<img src="docs/assets/banner-header.png" alt="Flixora CloudBoost — Optimize. Connect. Perform." width="100%" />

# Flixora CloudBoost

**Optimize. Connect. Perform.**

A native Windows desktop utility for hardware monitoring, safer system maintenance, cloud-backed storage and network management.

**Created and maintained by [Tejasvi Gupta](https://github.com/dj4550797-lab) · A Flixora Dev project**

<p>
  <a href="https://github.com/dj4550797-lab/Cloud-Boost/releases"><img src="https://img.shields.io/github/v/release/dj4550797-lab/Cloud-Boost?include_prereleases&style=for-the-badge&color=2DA6B2&logo=github" alt="Public release version" /></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Status-Alpha-E7B65D?style=for-the-badge" alt="Alpha software" />
  <img src="https://img.shields.io/badge/Source-Private-294A9B?style=for-the-badge" alt="Private application source" />
</p>
<p>
  <a href="https://github.com/dj4550797-lab/Cloud-Boost/releases"><img src="https://img.shields.io/badge/GET%20CLOUDBOOST-Releases-2DA6B2?style=for-the-badge&logo=github" alt="Browse public releases" /></a>
  <a href="https://github.com/dj4550797-lab/Cloud-Boost/issues"><img src="https://img.shields.io/badge/Feedback-Report%20an%20Issue-294A9B?style=for-the-badge&logo=github" alt="Report an issue" /></a>
</p>

[Downloads](#downloads) · [Features](#features) · [Screenshots](#feature-gallery) · [Cloud storage](#cloud-storage) · [Setup](#installation-and-first-launch) · [Limitations](#known-limitations) · [Developer](#developer-and-credits)

</div>

> [!WARNING]
> CloudBoost is in alpha development. It is intended for evaluation and feedback, not production-critical use. Keep independent backups of important data. Some cloud, network and installer workflows still need real-world verification.

## About CloudBoost

CloudBoost brings system diagnostics, cleanup review, cloud-drive management and network tools together in one native desktop interface. Its design targets everyday Windows PCs, including older hardware, without relying on a browser-based desktop runtime.

The project focuses on measured resource usage, user-controlled changes, and transparent reporting of unsupported capabilities. Cloud storage is not additional physical RAM, and optimization does not guarantee higher FPS or lower temperatures.

## Application showcase

<div align="center">
  <img src="docs/assets/cloudboost-showcase.gif" alt="CloudBoost application showcase" width="90%" />
  <br />
  <sub>Development-build UI showcase. Individual screens and available controls may differ between alpha builds.</sub>
</div>

## Downloads

Official public builds are distributed through [Cloud-Boost Releases](https://github.com/dj4550797-lab/Cloud-Boost/releases). This repository contains documentation and product assets; the application source is maintained privately.

| Edition | Release asset | Recommended for |
|---|---|---|
| Windows installer | `FlixoraCloudBoost-Setup-x64.exe` | Normal installation and supported upgrade workflows |
| Standalone | `FlixoraCloudBoost.exe` | Evaluating the single-file Windows application |
| Portable | `FlixoraCloudBoost-Portable-x64.zip` | Extract-and-run use with the included components |
| Verification | `SHA256SUMS.txt` | Checking file integrity |
| Documentation | `RELEASE_NOTES.md`, `REQUIREMENTS.txt` | Build-specific changes, limitations and requirements |

**[Browse releases and download available assets](https://github.com/dj4550797-lab/Cloud-Boost/releases)**

If no release is listed, the public build has not yet been published. Use the version and requirements specified on the release page. The planned next public alpha is `v0.1.1-alpha`, subject to build verification.

<details>
<summary><strong>Verify a downloaded file on Windows</strong></summary>

```powershell
Get-FileHash .\FlixoraCloudBoost-Setup-x64.exe -Algorithm SHA256
```

Compare the result with the matching filename in the `SHA256SUMS.txt` distributed with that exact release. Do not use checksums from a different build. A matching checksum verifies file integrity against the published manifest; it is not a substitute for trusting the publisher or checking any available digital signature.

</details>

## Features

| Area | What CloudBoost provides |
|---|---|
| System monitoring | CPU, memory, disk and network telemetry; process views; hardware diagnostics where supported. |
| Safe maintenance | Cleanup candidate review, quarantine-oriented recovery, storage analysis and supported performance settings. |
| Cloud drives | A catalog of 31 provider configurations, OAuth or provider-specific manual setup, individual mounts and a proposed combined `Z:` workflow. Live access depends on account and backend capabilities. |
| Network tools | Adapter discovery, speed testing, experimental multi-network scheduling, application routing policies and HTTP Range downloads where supported. |
| Gaming & developer tools | Game profiles, monitoring restraint, toolchain detection and cache review; no guaranteed performance boost. |
| Backup & remote tools | Encrypted backup workflows, authorized remote/LAN compute and allowlisted Windows diagnostics; integration verification varies. |
| Desktop experience | Adaptive Glass themes, compact navigation, command palette, first-launch setup and Floating CloudBoost Island. |

The feature list describes the application scope, not a certification that every integration is fully functional.

---

## Feature gallery

<table>
  <tr>
    <td width="50%">
      <img src="docs/assets/screenshots/after-overview.png" alt="Overview Dark Glass" />
      <p align="center"><b>Overview (Dark Glass)</b> — Live CPU/RAM/Disk rings, rolling chart, top processes &amp; profiles</p>
    </td>
    <td width="50%">
      <img src="docs/assets/screenshots/after-cloud_drives.png" alt="Cloud Drives 31-Provider Marketplace" />
      <p align="center"><b>Cloud Drives (Z:)</b> — Combined pool card, 31-provider marketplace, OAuth &amp; Manual Setup</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/assets/screenshots/after-network_fusion.png" alt="Network Fusion" />
      <p align="center"><b>Network Fusion</b> — Physical link cards, flow scheduler topology &amp; virtual adapter filtering</p>
    </td>
    <td width="50%">
      <img src="docs/assets/screenshots/after-deep_clean.png" alt="Deep Clean" />
      <p align="center"><b>Deep Clean</b> — Category summary cards, folder picker &amp; Quarantine-first safety</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/assets/screenshots/after-advanced_explorer.png" alt="Advanced File Explorer" />
      <p align="center"><b>Advanced File Explorer</b> — Drive pills, ACL owner inspection &amp; protected-path guard</p>
    </td>
    <td width="50%">
      <img src="docs/assets/screenshots/after-backup_vault.png" alt="Encrypted Backup Vault" />
      <p align="center"><b>Encrypted Backup Vault</b> — Client-side encrypted backup interface &amp; recovery controls</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/assets/screenshots/after-gaming.png" alt="Gaming Center" />
      <p align="center"><b>Gaming Center</b> — Non-injection monitoring restraint &amp; native <code>.exe</code> profile library</p>
    </td>
    <td width="50%">
      <img src="docs/assets/screenshots/after-developer.png" alt="Developer Mode" />
      <p align="center"><b>Developer Mode</b> — Live .NET/Go/Git toolchain detection &amp; cache vs secret audit</p>
    </td>
  </tr>
</table>

<details>
<summary><strong>More screens: Live Performance, Task Manager, Diagnostics, Control Center, Ctrl+K Palette &amp; Floating Island</strong></summary>

<table>
  <tr>
    <td width="50%"><img src="docs/assets/screenshots/after-performance.png" alt="Live Performance" /><p align="center"><b>Live Performance</b></p></td>
    <td width="50%"><img src="docs/assets/screenshots/after-processes.png" alt="Task Manager" /><p align="center"><b>Task Manager</b></p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/screenshots/after-diagnostics.png" alt="Diagnostics" /><p align="center"><b>Diagnostics</b></p></td>
    <td width="50%"><img src="docs/assets/screenshots/after-settings.png" alt="Control Center &amp; About" /><p align="center"><b>Control Center &amp; About</b></p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/screenshots/after-search-overlay.png" alt="Ctrl+K Command Palette" /><p align="center"><b>Ctrl+K Command Palette</b></p></td>
    <td width="50%" align="center"><img src="docs/assets/screenshots/after-floating-island.png" alt="Floating Island" /><p align="center"><b>Floating CloudBoost Island</b></p></td>
  </tr>
</table>

</details>

---

## Adaptive Glass themes

The Adaptive Glass design includes Dark Glass, Light Glass, AMOLED, Aurora Glass, Cobalt Glass, Minimal and System Automatic modes. Lightweight translucent surfaces and a low-performance fallback are intended for older graphics hardware.

<table>
  <tr>
    <td width="33%"><img src="docs/assets/screenshots/after-light-overview.png" alt="Light Glass" /><p align="center"><b>Light Glass</b></p></td>
    <td width="33%"><img src="docs/assets/screenshots/after-amoled-overview.png" alt="AMOLED" /><p align="center"><b>AMOLED</b></p></td>
    <td width="33%"><img src="docs/assets/screenshots/after-aurora-overview.png" alt="Aurora Glass" /><p align="center"><b>Aurora Glass</b></p></td>
  </tr>
  <tr>
    <td width="33%"><img src="docs/assets/screenshots/after-cobalt-overview.png" alt="Cobalt Glass" /><p align="center"><b>Cobalt Glass</b></p></td>
    <td width="33%"><img src="docs/assets/screenshots/after-minimal-overview.png" alt="Minimal" /><p align="center"><b>Minimal (0% Glass)</b></p></td>
    <td width="33%"><img src="docs/assets/screenshots/after-compact-overview.png" alt="Compact 1120px" /><p align="center"><b>Compact Sidebar (1120×700)</b></p></td>
  </tr>
</table>

---


## Cloud storage

CloudBoost's marketplace groups personal cloud providers, object storage and self-hosted or custom storage backends. Authentication differs by provider.

<p>
  <img src="https://img.shields.io/badge/Google%20Drive-OAuth%20%2F%20Manual-4285F4?style=flat-square&logo=googledrive&logoColor=white" alt="Google Drive" />
  <img src="https://img.shields.io/badge/OneDrive-OAuth%20%2F%20Manual-0078D4?style=flat-square&logo=microsoftonedrive&logoColor=white" alt="OneDrive" />
  <img src="https://img.shields.io/badge/Dropbox-OAuth%20%2F%20Manual-0061FF?style=flat-square&logo=dropbox&logoColor=white" alt="Dropbox" />
  <img src="https://img.shields.io/badge/Box-OAuth%20%2F%20Manual-0061D5?style=flat-square&logo=box&logoColor=white" alt="Box" />
  <img src="https://img.shields.io/badge/MEGA-Manual%20Credentials-D9272E?style=flat-square&logo=mega&logoColor=white" alt="MEGA" />
  <img src="https://img.shields.io/badge/Proton%20Drive-Experimental-6D4AFF?style=flat-square&logo=protondrive&logoColor=white" alt="Proton Drive" />
  <img src="https://img.shields.io/badge/Nextcloud-WebDAV-0082C9?style=flat-square&logo=nextcloud&logoColor=white" alt="Nextcloud" />
  <img src="https://img.shields.io/badge/Cloudflare%20R2-Strict--Free%20Opt--In-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare R2" />
  <img src="https://img.shields.io/badge/Backblaze%20B2-Strict--Free%20Opt--In-E21E29?style=flat-square&logo=backblaze&logoColor=white" alt="Backblaze B2" />
  <img src="https://img.shields.io/badge/Amazon%20S3-Strict--Free%20Opt--In-569A31?style=flat-square&logo=amazons3&logoColor=white" alt="Amazon S3" />
  <img src="https://img.shields.io/badge/SFTP%20%2F%20SMB%20%2F%20WebDAV-Manual%20Setup-2DA6B2?style=flat-square" alt="SFTP SMB WebDAV" />
</p>

The catalog is **not** a list of 31 independently verified connections. Quotas, permissions, transfer limits, billing and mount compatibility depend on the service and the user's account. Billing-capable services require careful review; Strict-Free safeguards are not a guarantee against third-party charges.

### Connection workflow

```mermaid
flowchart LR
    A[Choose provider] --> B[Authorize or configure]
    B --> C[Verify account access]
    C --> D[Review quota and billing]
    D --> E[Mount supported remote]
    E --> F[Use individual drive or combined pool]
```

Use genuine provider authorization pages. Never send account passwords or OAuth tokens to support. Do not assume that a configured remote is connected or that a mounted drive is included in the combined pool.

## Architecture and technology

```mermaid
flowchart TB
    UI[Native WPF desktop interface] --> CORE[CloudBoost core services]
    CORE --> MON[Windows telemetry and diagnostics]
    CORE --> CLEAN[Cleanup and recovery]
    CORE --> CLOUD[Rclone and WinFsp storage]
    CORE --> NET[Go and Wintun network tools]
    CORE --> PRIV[On-demand elevated helper]
    CORE --> DB[(Local operation journal)]
```

<p>
  <img src="https://img.shields.io/badge/C%23%20%2F%20WPF-.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C# WPF .NET 10" />
  <img src="https://img.shields.io/badge/Go-Network%20tools-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/SQLite-Local%20journal-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Rclone-Cloud%20storage-3A75B0?style=flat-square" alt="Rclone" />
  <img src="https://img.shields.io/badge/Inno%20Setup-Windows%20installer-2DA6B2?style=flat-square" alt="Inno Setup" />
</p>

The application uses native WPF/XAML, C#, Go, SQLite and third-party storage/network components. The diagram describes the intended architecture at a product level; implementation source is not distributed in this repository.

## System requirements

| Component | Target / requirement |
|---|---|
| Operating system | Windows 10 22H2 or Windows 11, x64; consult release notes for verified compatibility. |
| Processor | x64 CPU; Intel Core i3-2350M is a development test target. |
| Memory | 8 GB RAM is the tested target, not a certified minimum. |
| Storage | Space for the selected release, extraction, dependencies, local caches and pending uploads. |
| Cloud drives | Compatible WinFsp installation and a supported authorized cloud account. |
| Network Fusion | Compatible Wintun setup and two or more independent eligible internet links for multi-link evaluation. |

The self-contained edition is designed not to require a development SDK. Optional drivers and provider dependencies may require additional setup. Use a supported, security-maintained Windows installation where possible.

## Installation and first launch

1. Download a published Windows x64 release from the official public repository and verify its checksum.
2. For normal installation, run the installer and review the destination, components and any genuine Windows UAC requests. For the portable edition, extract the complete archive before launching.
3. If upgrading, finish pending cloud uploads, stop active jobs and exit CloudBoost from its tray menu before proceeding. Back up configuration and important files.
4. Complete the available first-launch setup: compatibility, optional permissions, dependencies, appearance and Floating Island preferences.
5. Open Cloud Drives and configure only accounts you control. Review provider costs and connection status before mounting.
6. Use Network Fusion and remote compute only with authorized devices and supported configurations.

### Permission model

The intended model is normal-user execution with elevation only for operations that require administrator privileges. Optional permission setup does not replace Windows UAC or provider consent. Do not disable Windows security protections to run CloudBoost.

## Troubleshooting

<details>
<summary><strong>Cloud authorization fails with port 53682 already in use</strong></summary>

Cancel the current authorization if the application offers that option, close the completed or cancelled browser authorization session, and retry. Use the supported manual authorization flow if necessary. Do not terminate unrelated processes or share token JSON in a public issue.

</details>

<details>
<summary><strong>Uninstall or upgrade fails</strong></summary>

Finish pending cloud writes, safely unmount CloudBoost-owned drives, exit the tray application, and retry through Windows Apps & Features or the registered uninstaller. If the failure persists, collect the exact error and installed build identifier. Do not force-delete the application folder or dirty cloud caches. Installer improvements have been reported, but interactive failures have also been reported and remain a validation priority.

</details>

<details>
<summary><strong>High CPU usage, lag or heat</strong></summary>

Try Minimal or Low-Performance mode if available and stop nonessential monitoring and transfers. Compare CloudBoost's process-tree resource use against the system baseline. High temperature may have other hardware or software causes; no thermal improvement is guaranteed.

</details>

## Testing and verification

Development reports describe 46 passing .NET tests and passing Go tests for a recovery build. The available [historical testing log](docs/TESTING.md) documents an earlier 41-test build; neither should be treated as certification of the next public package. The supplied development README also reports 0.42% stabilized idle CPU, approximately 166 MB private memory and 291 MB working set for a later build. These are historical, build-specific reported measurements, not independently reproduced performance guarantees. Release-specific testing results should accompany each published build.

| Validation area | Current disclosure |
|---|---|
| Core/security and Go automated tests | Passing results reported in development; verify against the published build. |
| Installer and uninstall | Improvements and silent lifecycle testing reported; interactive reliability still needs confirmation. |
| Cloud accounts and file operations | Live authorization and CRUD coverage incomplete. |
| Multi-link network forwarding | Requires real multi-link field testing. |
| UI and motion | Development screenshots available; exact design matching is not fully verified. |

## Known limitations

- Some cloud-provider connections, manual authorization paths, and mount/file-operation workflows may fail or remain untested.
- Real multi-WAN aggregation, per-app routing enforcement and failover are not certified across hardware and networks.
- Legacy GPUs and drivers may not expose reliable utilization or thermal sensors.
- UI matching, installer reliability, memory use and startup performance remain active improvement areas.
- Cloud-backed game files and remote compute are not a means of adding physical RAM to a Windows PC. Future game-storage research is not a released capability.
- Cloud storage, transfers and external compute may involve provider fees or quotas. No unlimited free resources are promised.

## Roadmap

| Stage | Focus |
|---|---|
| Alpha foundation | Telemetry, cleanup/recovery, native shell, cloud catalog and network tooling. |
| Alpha recovery | Authorization lifecycle, manual connection, installer improvements and Adaptive Glass refinements. |
| Next validation cycle | Interactive installer testing, real cloud account workflows, routing field tests, UI parity and performance profiling. |
| Research | Cloud-backed game storage with bounded local caching, compatibility testing and safer remote compute workflows. |

Roadmap items are targets, not delivery promises.

## Security, feedback and distribution

- Read the [security design notes](docs/SECURITY.md); they describe intended safeguards and are not an independent security audit.
- Report reproducible bugs through [GitHub Issues](https://github.com/dj4550797-lab/Cloud-Boost/issues) if enabled. Include the application version, Windows version, steps, expected behavior and sanitized screenshots or error text.
- Never attach passwords, OAuth tokens, cloud configuration files, private keys or personal files. For sensitive security issues, contact the maintainer privately rather than posting exploit details or secrets in a public issue.
- This is the official public documentation and binary-distribution repository. The application source is private. Third-party components remain governed by their own licenses; see [Third-Party Notices](THIRD_PARTY_NOTICES.md) and the license materials shipped with the release. No open-source license for the original application code is implied by this repository.

## Developer and credits

<table>
  <tr>
    <td width="96" align="center"><a href="https://github.com/dj4550797-lab"><img src="https://github.com/dj4550797-lab.png?size=160" width="88" alt="Tejasvi Gupta's GitHub profile" /></a></td>
    <td><strong>Tejasvi Gupta</strong><br />Creator, independent developer and maintainer<br /><a href="https://github.com/dj4550797-lab">GitHub profile</a> · Flixora Dev</td>
  </tr>
</table>

CloudBoost is an independent Flixora Dev project led by Tejasvi Gupta. Product direction, feature requirements and release decisions are maintained by the developer. Development uses AI-assisted workflows, including Google Antigravity for coding assistance, Google Stitch for UI design references, and ChatGPT for planning, review and documentation assistance. These tools are not project owners or endorsers.

Thank you to the maintainers of .NET/WPF, CommunityToolkit.Mvvm, Go, SQLite, Rclone, WinFsp, Wintun, and other third-party components used in the application. See the release-specific notices for exact attribution and licensing.

---

<div align="center">

**Made by Tejasvi Gupta · Flixora Dev**

Optimize. Connect. Perform.

[Official releases](https://github.com/dj4550797-lab/Cloud-Boost/releases) · [Developer profile](https://github.com/dj4550797-lab) · [Feedback](https://github.com/dj4550797-lab/Cloud-Boost/issues)

</div>
