# Ants & Uncles — Desktop Releases

Official desktop installers and auto-updater packages for **Ants & Uncles**, a 3D real-time strategy remake of the 1998 classic.

## Download

Grab the latest installer from the [**Releases**](https://github.com/dchadd427/ants-dist/releases/latest) page:

| Platform | Package | Notes |
| --- | --- | --- |
| **Windows** | `Ants & Uncles Setup <version>.exe` | Standard NSIS installer with automatic updates |
| **macOS (Apple Silicon)** | `Ants & Uncles-<version>-arm64.dmg` | Drag **Ants & Uncles** to Applications (`.zip` also included for auto-updates) |
| **Linux** | `Ants-and-Uncles-<version>-x86_64.AppImage` | `chmod +x` and run directly |

You can also play directly in your browser at **[play.playants.org](https://play.playants.org)**.

## Verify Downloads

Every release includes a `SHA256SUMS` file so you can verify your download before installing:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS --ignore-missing
```

```powershell
# Windows (PowerShell)
Get-FileHash "Ants & Uncles Setup 0.24.4.exe" -Algorithm SHA256
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for player-facing game updates and fixes.
