# Flixora CloudBoost — Security & Threat Model

**Version:** 1.0 (Stage 0 Baseline)

## 1. Security Boundaries & Trust Model

1. **Least Privilege:** `CloudBoost.App` and `Rclone` mounts run in the standard-user session. `CloudBoost.Helper` runs elevated only on explicit UAC consent for a single allowlisted operation ID and exits immediately.
2. **Authenticated Local IPC:** Named pipes use Windows ACLs restricting access to the current user / Administrators, versioned structured messages, and nonce/operation-ID validation. Arbitrary command strings are rejected at both UI and Helper boundaries.
3. **Secret Handling:** Credentials, OAuth tokens, and SSH key passphrases are protected via Windows DPAPI (`DataProtectionScope.CurrentUser`) and ACL-restricted files. Secrets are never written to SQLite plaintext columns, logs, crash reports, or CLI arguments.
4. **Filesystem & Cleaner Safety:**
   - Protected roots: Windows Known Folders (`Desktop`, `Documents`, `Downloads`, `Pictures`, `Videos`, `Music`), Git repos, `.env`/SSH/API keys, `Windows`, `Program Files`, `ProgramData` (except audited safe subpaths), cloud mounts, and dirty VFS caches.
   - Canonical path resolution + reparse-point/junction/symlink traversal blocking + pre-delete handle identity revalidation.
5. **Network Safety:**
   - No route modifications on startup without explicit user start.
   - Route snapshot & rollback journal: only CloudBoost-owned routes and Wintun adapter are torn down on stop, crash, or uninstall.
   - Virtual/disconnected adapters (Microsoft Wi-Fi Direct, Bluetooth PAN, loopback, disconnected Ethernet) are excluded from internet aggregation.
6. **Strict-Free & Billing Protection:** Billing-capable providers (R2, B2, paid cloud VMs) are disabled by default and fail closed when quota/cost cannot be verified.
7. **Supply Chain:** Pinned versions, SHA-256 verification for external binaries (`wintun.dll`, `rclone.exe`), no `Invoke-Expression` or blind pipe-to-shell scripts.
