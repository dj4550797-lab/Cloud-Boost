<div align="center">

<img src="docs/assets/banner-header.png" alt="Flixora CloudBoost Banner" width="100%" />

<br />

# Flixora CloudBoost

**Optimize. Connect. Perform.**  
*A native Windows desktop utility for live hardware telemetry, safe cleanup, a 31-provider unified Cloud Drive (`Z:`), and multi-network acceleration.*

<p>
  <a href="https://github.com/dj4550797-lab/CloudBoost/releases/tag/v0.1.1-alpha">
    <img src="https://img.shields.io/badge/release-v0.1.1--alpha-2DA6B2?style=for-the-badge&logo=github" alt="Release v0.1.1-alpha" />
  </a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/.NET-10%20WPF%20%2B%20Go-512BD4?style=for-the-badge&logo=dotnet" alt=".NET 10 WPF + Go" />
  <img src="https://img.shields.io/badge/tests-46%20.NET%20%2B%20Go%20passing-BDD45B?style=for-the-badge&logo=checkmarx&labelColor=161B22" alt="Tests Passing" />
  <img src="https://img.shields.io/badge/status-Alpha%20Pre--Release-E5A93C?style=for-the-badge" alt="Alpha Pre-Release" />
</p>

<p>
  <a href="#-live-ui-showcase">Showcase</a> •
  <a href="#-downloads-v011-alpha">Downloads</a> •
  <a href="#-feature-gallery">Screenshots</a> •
  <a href="#-adaptive-glass-themes">Themes</a> •
  <a href="#-31-provider-cloud-catalog">Cloud Drives</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-build-from-source">Build</a> •
  <a href="#-known-limitations--alpha-disclosures">Limitations</a>
</p>

</div>

---

## ✨ Live UI Showcase

<div align="center">
  <img src="docs/assets/cloudboost-showcase.gif" alt="Flixora CloudBoost Native UI Showcase" width="90%" />
  <br />
  <sub>Captured directly from the compiled native WPF application (<code>FlixoraCloudBoost.exe</code>) across Dark Glass, Light Glass, Aurora Glass, Cloud Drives, Network Fusion, Deep Clean, Advanced Explorer, Control Center, and <code>Ctrl+K</code> Quick Search.</sub>
</div>

---

## 📥 Downloads (`v0.1.1-alpha`)

> **Alpha Notice:** `v0.1.1-alpha` is an **early pre-release** intended for testing and development feedback. It is **not** production-ready. See [Known Limitations](#-known-limitations--alpha-disclosures) before deploying.

<div align="center">

| Edition | Description | Size | Download |
|---|---|---|---|
| **Windows Installer (`x64`)** | 8-screen Dark Glass Inno Setup (`FlixoraCloudBoost-Setup-x64.exe`), bundles Rclone, Go worker, Wintun DLL, and UAC Helper | `137.5 MB` | [![Download Installer](https://img.shields.io/badge/Download-Installer%20EXE-2DA6B2?style=for-the-badge&logo=windows)](https://github.com/dj4550797-lab/CloudBoost/releases/download/v0.1.1-alpha/FlixoraCloudBoost-Setup-x64.exe) |
| **Standalone Single-File (`x64`)** | Self-contained compressed `.NET 10` EXE (`FlixoraCloudBoost.exe`); zero SDK required | `85.1 MB` | [![Download Standalone](https://img.shields.io/badge/Download-Standalone%20EXE-294A9B?style=for-the-badge&logo=dotnet)](https://github.com/dj4550797-lab/CloudBoost/releases/download/v0.1.1-alpha/FlixoraCloudBoost.exe) |
| **Portable Archive (`x64`)** | Extract-and-run ZIP (`FlixoraCloudBoost-Portable-x64.zip`) with all bundled workers | `148.3 MB` | [![Download Portable](https://img.shields.io/badge/Download-Portable%20ZIP-BDD45B?style=for-the-badge&labelColor=161B22)](https://github.com/dj4550797-lab/CloudBoost/releases/download/v0.1.1-alpha/FlixoraCloudBoost-Portable-x64.zip) |
| **Checksums & Notes** | `SHA256SUMS.txt`, `RELEASE_NOTES.md`, `REQUIREMENTS.txt` | — | [![Release Page](https://img.shields.io/badge/View-v0.1.1--alpha%20Release-161B22?style=for-the-badge&logo=github)](https://github.com/dj4550797-lab/CloudBoost/releases/tag/v0.1.1-alpha) |

</div>

<details>
<summary><strong>🔐 Verify SHA-256 Checksums (PowerShell)</strong></summary>

```powershell
Get-FileHash .\FlixoraCloudBoost.exe, .\FlixoraCloudBoost-Setup-x64.exe, .\FlixoraCloudBoost-Portable-x64.zip -Algorithm SHA256
```

- `FlixoraCloudBoost.exe`: `9fcfefd741dfa1a37a457a1687ebb32c6e96ed77c61f95ab323bf02be87d6acc`
- `FlixoraCloudBoost-Setup-x64.exe`: `5d1c793e7cc474f847bd3dde8373d915840d18ad286fec39ade1a88632f47389`
- `FlixoraCloudBoost-Portable-x64.zip`: `4316b9379b41b127dc3547f995b13eb1bdad240fc906bd3a44d4fc378ee5f6e7`

</details>

---

## 🚀 Key Features

- **Real-Time Telemetry & Task Manager**: Win32 `GetSystemTimes`, `GlobalMemoryStatusEx`, PDH/IOCTL disk metrics, per-core CPU history (`60s` / `10m` / `1h`), process filtering, graceful close, and EcoQoS efficiency mode — `0.42%` measured 5-minute stabilized idle CPU.
- **Safe Deep Clean & Storage Analyzer**: Rule-based bottleneck detection, recoverable Quarantine (`QuarantineService`), strict `ProtectedPathPolicy` (blocks `.git`, `.env`, `.ssh`, and user Known Folders), and SHA-256 duplicate review.
- **31-Provider Cloud Drives (`Z:`)**: Rclone `v1.76.1` + WinFsp integration with `Strict-Free` billing protection, `CloudAuthorizationCoordinator` (prevents `127.0.0.1:53682` OAuth port conflicts), `CloudManualSetupWindow` (headless `rclone authorize` token paste + S3/R2/B2/WebDAV/SFTP/SMB forms), and multi-account isolation.
- **Network Fusion & Range Downloader**: Go multi-network balancing engine (`network-fusion.exe` + signed `wintun.dll`), physical vs virtual adapter filtering, per-app routing policies, speed test, and 4-chunk HTTP Range downloader with SHA-256 verification.
- **Encrypted Backup Vault, Remote/LAN Compute & Diagnostics**: Client-side Rclone Crypt backups, mutual HMAC-SHA256 LAN worker pairing, allowlisted CMD/PowerShell diagnostics, Advanced File Explorer, 9-step First-Launch Permission Center, and Floating CloudBoost Island HUD.

---

## 📸 Feature Gallery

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
      <p align="center"><b>Encrypted Backup Vault</b> — Client-side Rclone Crypt AES encryption &amp; test restore</p>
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
<summary><strong>🔎 More Screens: Live Performance, Task Manager, Diagnostics, Control Center, Ctrl+K Palette &amp; Floating Island</strong></summary>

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

## 🎨 Adaptive Glass Themes

Flixora Adaptive Glass ships **7 theme modes** using lightweight translucent brushes and 1px specular borders (zero heavy `BlurEffect` shaders on legacy GPUs) plus automatic solid-surface fallback in **Low-Performance Mode**:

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

## ☁️ 31-Provider Cloud Catalog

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
  <img src="https://img.shields.io/badge/SFTP%20%2F%20SMB%20%2F%20WebDAV-Verified%20Local-2DA6B2?style=flat-square" alt="SFTP SMB WebDAV" />
</p>

See [`docs/CLOUD_CAPABILITY_MATRIX.md`](docs/CLOUD_CAPABILITY_MATRIX.md) for the complete 31-provider matrix, billing risk flags, and honest verification status.

---

## 🏗 Architecture

```mermaid
flowchart TB
    UI["CloudBoost.App (WPF / XAML .NET 10)<br/>Adaptive Glass Shell · 24 Views · Island HUD · Setup Wizard"]
    Core["CloudBoost.Core<br/>Telemetry · Cleaner · CloudAuthCoordinator · Catalog · ShutdownCoordinator"]
    Helper["CloudBoost.Helper.exe<br/>On-Demand UAC Named-Pipe IPC"]
    Rclone["Rclone v1.76.1 + WinFsp<br/>OAuth 53682 / Manual Config / Z: Union Mount"]
    GoNet["network-fusion.exe (Go + Wintun)<br/>Physical Link Filter &amp; Packet Balancer"]
    SQLite[("SQLite Operation Journal<br/>%LocalAppData%\\Flixora\\CloudBoost")]

    UI --> Core
    Core --> Helper
    Core --> Rclone
    Core --> GoNet
    Core --> SQLite
```

<details>
<summary><strong>🔄 OAuth Port-53682 Conflict &amp; Graceful Shutdown Workflows</strong></summary>

```mermaid
sequenceDiagram
    participant User
    participant View as CloudDrivesView
    participant Auth as CloudAuthorizationCoordinator
    participant Port as Port 53682 Inspector
    participant Rclone as rclone.exe

    User->>View: Click Connect (OAuth)
    View->>Auth: AuthorizeOAuthAsync()
    Auth->>Port: Check 127.0.0.1:53682
    alt Port in use by external app
        Auth-->>View: Conflict (shows PID + Manual Connection fallback)
    else Port free
        Auth->>Rclone: Start rclone config create (registered in ShutdownCoordinator)
        Rclone-->>Auth: Success / Timeout / Cancel
        Auth-->>View: Update CloudConnectionState
    end
```

</details>

---

## 🛠 Technology Stack & System Requirements

<p>
  <img src="https://img.shields.io/badge/C%23%20%2F%20WPF-.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C# WPF .NET 10" />
  <img src="https://img.shields.io/badge/Go-1.22%2B%20Wintun-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/SQLite-e__sqlite3-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Rclone-v1.76.1-3A75B0?style=flat-square" alt="Rclone" />
  <img src="https://img.shields.io/badge/Inno%20Setup-6.7.3-2DA6B2?style=flat-square" alt="Inno Setup" />
</p>

| Component | Minimum / Tested Target |
|---|---|
| **Operating System** | Windows 10 (64-bit, 22H2+) or Windows 11 (64-bit) |
| **Processor** | Intel Core i3-2350M @ 2.30 GHz (x64) or equivalent |
| **Memory** | 8 GB RAM (`~166 MB` private / `~290 MB` working set idle) |
| **Disk Space** | ~335 MB free for full installer bundle + local cache |
| **Optional Drivers** | [WinFsp 2.2+](https://winfsp.dev/) (Cloud Drive `Z:`), Wintun + 2+ physical internet links (Network Fusion) |

---

## 📖 Usage & Setup Guide

1. **Install**: Run `FlixoraCloudBoost-Setup-x64.exe`, select **New / Upgrade / Repair / Reinstall**, review System Requirements & Optional Components, and complete installation.
2. **First-Launch Permission Center**: On first run (or via **Control Center → Launch Setup & Permission Center**), configure optional permissions (System Monitoring, Optimization/UAC, Storage, Cloud, Networking, Tray/Island). Skipping optional permissions never blocks unrelated features.
3. **Connect Cloud Accounts**: Open **Cloud Drives**, pick any provider, and use **Connect (OAuth)** or **Manual / Custom Setup** (paste `rclone authorize` token JSON or enter S3/R2/B2/WebDAV/SFTP/SMB parameters).
4. **Network Fusion & Remote Compute**: View physical adapters in **Network Fusion** (virtual/loopback/Wi-Fi Direct adapters are excluded) or launch authorized SSH/notebook workflows in **Remote Compute**.

---

## 🧑‍💻 Build From Source

```powershell
# 1. Run .NET & Go test suites
dotnet test CloudBoost.sln --verbosity minimal
Push-Location engines\network-fusion; go test ./... -v; Pop-Location

# 2. Publish compressed self-contained single-file EXE
dotnet publish src\CloudBoost.App\CloudBoost.App.csproj -c Release -r win-x64 `
  --self-contained true -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true `
  -o artifacts\release\staged

# 3. Compile Dark Glass Installer (Inno Setup 6)
& "$env:LOCALAPPDATA\Programs\Inno Setup 6\ISCC.exe" installer\CloudBoost.iss
```

<details>
<summary><strong>📁 Repository Structure</strong></summary>

```text
CloudBoost/
├── src/
│   ├── CloudBoost.App/          # Native WPF UI, Themes, Controls, 24 Views, Island HUD, Setup Wizard
│   ├── CloudBoost.Core/         # Telemetry, Cleaner, CloudAuthCoordinator, Catalog, ShutdownCoordinator, Security
│   └── CloudBoost.Helper/       # Short-lived UAC helper over authenticated named-pipe IPC
├── engines/
│   ├── network-fusion/          # Go packet balancer & adapter discovery
│   └── lan-worker/              # Optional mutual HMAC-SHA256 LAN compute worker
├── tests/                       # Core.Tests (32), Security.Tests (14), Network.Tests, UI.Tests
├── resources/                   # providers.json (31 backends), cleanup-rules.json, commands.json, profiles
├── installer/                   # Branded 8-screen Inno Setup script (CloudBoost.iss)
├── stitch_flixora_cloudboost_ui_redesign/  # 37 Google Stitch HTML references + Adaptive Glass design system
└── docs/                        # Assets, screenshots, STITCH_REDESIGN_REPORT.md, CLOUD_CAPABILITY_MATRIX.md
```

</details>

---

## ❓ Troubleshooting & FAQ

<details>
<summary><strong>Port 53682 OAuth error ("listen tcp 127.0.0.1:53682: bind...")</strong></summary>

Another Rclone or external process is listening on `127.0.0.1:53682`. Use **Cancel Session** in the Cloud Drives error card if CloudBoost owns it, or click **Manual Connection** to authorize on another machine via `rclone authorize "<type>"` and paste the JSON token.

</details>

<details>
<summary><strong>Uninstall fails while tray or Floating Island is open</strong></summary>

`v0.1.1-alpha` fixes Mutex ownership so `FlixoraCloudBoost.exe --shutdown` cleanly closes running windows, tray, mounts, and workers before Inno Setup removes files. Choose **Yes** on the post-uninstall prompt to preserve `%LocalAppData%\Flixora\CloudBoost`.

</details>

---

## ⚠️ Known Limitations & Alpha Disclosures

- **Live Cloud File Operations**: Rclone `v1.76.1` discovery, OAuth port-53682 handling, and manual schemas are verified; live remote `lsd`/`about`/mount/upload/download against personal Google Drive, OneDrive, or S3 accounts have **not** been tested without user authorization.
- **Multi-WAN Aggregation**: `network-fusion.exe` + `wintun.dll` pass Go unit tests and probes, but live multi-link aggregation requires **2+ independent physical internet connections** (only 1 physical Wi-Fi link was available on the test host).
- **Legacy Hardware Telemetry**: `NVIDIA GeForce 610M` on Windows 10 WDDM does not expose utilization/temperature counters (`Sensor N/A`); CSS `backdrop-filter: blur` is simulated with lightweight translucent brushes for i3-2350M performance.
- **Memory Target**: Stabilized idle memory is `~165.7 MB` private / `~290.6 MB` working set (above the `180 MB` long-term working-set target).

---

## 🗺 Roadmap & Third-Party Credits

- [x] **v0.1.0-alpha**: Core telemetry, Safe Clean, Network Fusion PoC, Adaptive Glass shell
- [x] **v0.1.1-alpha**: 31-provider catalog, OAuth `53682` coordinator, Manual Setup wizard, 8-screen branded installer, 9-step Permission Center, `0.42%` idle CPU
- [ ] **v0.2.0**: Live user-authorized OAuth integration suite, multi-WAN 2-link field benchmarks, further working-set reduction

Built with .NET / WPF, CommunityToolkit.Mvvm, SQLite (`e_sqlite3`), Rclone, WinFsp, Wintun, and Go. See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
