# Ants & Uncles — Desktop Releases

> [!IMPORTANT]
> **Desktop installers and automatic updates have moved to [`dchadd427/ants` Releases](https://github.com/dchadd427/ants/releases/latest).**
>
> `v0.27.4` is the final bridge release published here. Updating to `v0.27.4` automatically transitions your Ants & Uncles desktop client to receive all future updates (`v0.27.5+`) directly from `dchadd427/ants`.

Official desktop installers and auto-updater packages for **Ants & Uncles**, a 3D real-time strategy remake of the 1998 classic.

## Download

Grab the latest installer from the [**Releases**](https://github.com/dchadd427/ants/releases/latest) page:

| Platform | Package | Notes |
| --- | --- | --- |
| **Windows** | `Ants-and-Uncles-Setup-<version>.exe` | Standard NSIS installer with automatic updates |
| **macOS (Apple Silicon / Intel)** | `Ants & Uncles-<version>-arm64.dmg` / `-x64.dmg` | Drag **Ants & Uncles** to Applications |
| **Linux** | `Ants-and-Uncles-<version>-x86_64.AppImage` | `chmod +x` and run directly |

You can also play directly in your browser at **[play.playants.org](https://play.playants.org)**.

## Running the Standalone Game Binary (Without the Electron Client)

Every desktop installer already includes the standalone native `ants` game binary (with the built-in 3D Start Menu, solo/bot matches, Interactive Tutorial, and standalone **Online Lobbies**) alongside all 3D models and assets:

- **Windows:** Use the **Ants** Desktop or Start Menu shortcut installed alongside **Ants & Uncles** (or run `%LOCALAPPDATA%\Programs\ants-and-uncles-client\resources\bin\ants.exe --data-root "%LOCALAPPDATA%\Programs\ants-and-uncles-client\resources"`).
- **macOS:** Run from Terminal:
  ```bash
  "/Applications/Ants & Uncles.app/Contents/Resources/bin/ants" --data-root "/Applications/Ants & Uncles.app/Contents/Resources"
  ```
  (Or right-click **Ants & Uncles.app** -> **Show Package Contents** -> `Contents/Resources/bin/ants`.)
- **Linux (AppImage):** Extract the AppImage once and run the bundled binary directly:
  ```bash
  ./Ants-and-Uncles-<version>-x86_64.AppImage --appimage-extract
  ./squashfs-root/resources/bin/ants --data-root ./squashfs-root/resources
  ```

## Verify Downloads

Every release includes a `SHA256SUMS` file so you can verify your download before installing:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS --ignore-missing
```

```powershell
# Windows (PowerShell)
Get-FileHash "Ants-and-Uncles-Setup-0.27.4.exe" -Algorithm SHA256
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for player-facing game updates and fixes.