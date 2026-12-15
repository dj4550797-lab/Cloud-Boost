# Flixora CloudBoost — Testing Evidence Log (Phase 13)

**Last Run:** 2026-12-12  
**Host:** Microsoft Windows 10 Home 22H2 (Build `19045.6466`), x64, Intel Core i3-2350M @ 2.30 GHz, `7.89 GB` RAM

## Automated Test Results (`Release`)
- **`dotnet test CloudBoost.sln -c Release`:** **41/41 Passed (`0` failed, `0` skipped)** (`27/27` Core + `14/14` Security).
- **Go Engine (`engines/network-fusion`, `Go 1.27.5`):** `go vet ./...` Exit `0` (0 warnings); `go test ./...` passed (`internal/engine` `1.539s`, `internal/nics` cached PASS, `internal/wintun` `1.386s`); `go build` Exit `0`.

## Five-Minute Stabilized Benchmark (`FlixoraCloudBoost.exe`, `81.12 MB`)
- **Cold Startup (with first-run embedded extract):** `14,868 ms` (`14.87 s`)
- **Warm Startup to Interactive UI:** `3,559 ms` (`3.56 s`)
- **5-Minute (`300 s`) Stabilized Idle (after 15s warm-up):**
  - **Normalized CPU (across 4 logical cores):** **`0.85%`**
  - **Working Set:** `280.6 MB` (`TreeWorkingSetMB = 280.6 MB`, `ChildCount = 0`)
  - **Private Memory:** `155.2 MB`
- **Screenshots:** `after-overview.png`, `after-processes.png` (`CPU / Proc I/O / Net`), `after-network_fusion.png`, `after-cloud_drives.png` (`SCREENSHOTS_EXIT=0`).

## Go Engine & Live WinFsp Mount Tests
- `engines/network-fusion` (`Go 1.27.5`): `go vet ./...`, `go test ./...` (`internal/engine` `1.245s`, `internal/nics` `1.252s`), `go build -o ...\network-fusion.exe ./cmd/network-fusion` -> `ExitCode: 0`.
- **Live WinFsp + Rclone Mount (`Y:`):** `MountReady(Y:): True | ExplorerCRUD: Read='WinFsp-Stage11-Test' | RenamedExists=True | Deleted=True`.

## Blocked Tests (Honest Status — Not Faked)
- **Clean-Machine Test (No .NET Installed):** **Blocked** — Windows 10 Home lacks Windows Sandbox; no separate clean VM available.
- **Live 2-link physical WAN aggregation & Wintun TUN routing:** **Blocked** — host has 1 active physical internet link (`Wi-Fi`) + Wintun driver pending.
- **Live Cloud OAuth & External SSH Host:** **Blocked** — requires user browser OAuth sign-in and user-owned external SSH host credentials.
