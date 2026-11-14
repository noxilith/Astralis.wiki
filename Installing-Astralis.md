# Installing Astralis

Get the newest version from the [releases page](https://github.com/noxilith/Astralis/releases/latest). Every system has an installer and a portable version that runs without installing.

| System | Install | Portable |
|---|---|---|
| **Windows** 10, 11 | `Astralis_<version>_windows_x64_setup.exe`, an install wizard | `…_windows_x64_portable.exe`, a single file |
| **macOS** (Apple silicon) | `…_macos_arm64.dmg`: drag Astralis to Applications | `…_macos_arm64.app.zip`: unzip and run |
| **Linux** (x64) | `…_linux_x64.flatpak` | `…_linux_x64.AppImage` |

Each release also lists `SHA256SUMS` (checksums for every file) and `astralis-mcp_<version>_<system>` (the Brain's server; see [The Brain and MCP](The-Brain-and-MCP)).

## Windows

1. Download the setup `.exe` (or the portable one) and run it.
2. Windows may show a **SmartScreen** warning because the app isn't signed with a paid certificate yet. Choose **More info → Run anyway**.

## macOS

1. Open the `.dmg` and drag **Astralis** to **Applications** (or unzip the `.app.zip`).
2. The app isn't notarized by Apple yet. The first time, **right-click Astralis and choose Open**, then confirm.

Builds are for Apple silicon (M1 and newer).

## Linux

**Flatpak**

```bash
flatpak install --user ./Astralis_<version>_linux_x64.flatpak
flatpak run app.astralis.desktop
```

You can also open the `.flatpak` file in your software center.

**AppImage**

```bash
chmod +x Astralis_<version>_linux_x64.AppImage
./Astralis_<version>_linux_x64.AppImage
```

If it won't start with a message about FUSE, install `libfuse2` for your distribution, or run it extracted:

```bash
APPIMAGE_EXTRACT_AND_RUN=1 ./Astralis_<version>_linux_x64.AppImage
```

## Check the download (optional)

Compare the file's SHA-256 with the line in `SHA256SUMS`:

```bash
sha256sum Astralis_<version>_linux_x64.AppImage     # Linux
shasum -a 256 Astralis_<version>_macos_arm64.dmg    # macOS
```

On Windows: `Get-FileHash .\Astralis_<version>_windows_x64_setup.exe -Algorithm SHA256` in PowerShell.

## Updates

Astralis checks GitHub for a newer release when it starts and offers to install it in whichever form you have (installer, portable, AppImage, Flatpak), then restarts. Every download is checked against the release's checksums before anything is replaced.

**Settings → Updates** shows your version, lets you check any time, and has the switch to turn the automatic check off.

## Where your data lives

Astralis keeps everything in one folder, `app.astralis.desktop`:

| System | Location |
|---|---|
| Linux | `~/.local/share/app.astralis.desktop/` (Flatpak: `~/.var/app/app.astralis.desktop/data/app.astralis.desktop/`) |
| macOS | `~/Library/Application Support/app.astralis.desktop/` |
| Windows | `%APPDATA%\app.astralis.desktop\` |

Inside: `astralis.db` (all your notes, tasks and the Brain), your device key for syncing, and `models/` (the downloaded AI model). **Back up the whole folder** to back up Astralis. Copying it to another computer copies your notes (but then both copies are separate; use [sync](Sync-and-Devices) to keep two in step).

Setting the environment variable `ASTRALIS_PROFILE=name` runs a separate profile with its own database and device identity (stored in `profile-<name>`). It's handy for trying sync on one computer.

## Uninstalling

Remove the app the usual way for your system. Your notes stay in the data folder above until you delete it.
