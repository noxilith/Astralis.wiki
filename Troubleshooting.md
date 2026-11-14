# Troubleshooting

## Installing and starting

**Windows says "Windows protected your PC".** The app isn't signed with a paid certificate yet. Choose **More info → Run anyway**.

**macOS says it can't be opened.** The app isn't notarized yet. **Right-click Astralis and choose Open**, then confirm.

**The AppImage won't start (FUSE).** Install `libfuse2`, or run `APPIMAGE_EXTRACT_AND_RUN=1 ./Astralis_<version>_linux_x64.AppImage`.

**The update doesn't install.** Updates are verified against the release's checksums first. If a check fails, download the new version from the [releases page](https://github.com/noxilith/Astralis/releases/latest) by hand.

## Notes and the graph

**The graph is slow on a big vault.** Hover pauses all motion, and crowded systems hide their orbit lines automatically. A weak graphics driver (software rendering) makes it slower; check your system's graphics drivers.

**I forgot an encrypted vault's password.** It can't be recovered; the password is the only key. Keep a backup of notes you can't lose in an unencrypted vault.

**A note vanished.** Deleting archives a note first. Open the command palette (`Ctrl`/`⌘`+`K`) → **Go to Archive** and restore it. Version history keeps earlier versions of edited notes.

**Grammar flags something I want to keep.** Right-click it and **ignore** it; Astralis remembers, in every note.

## Ask Astralis

**It says the model isn't downloaded.** It needs a one-time 1.1 GB download from Hugging Face on first use. Check your connection and try again.

**Replies are slow.** The model runs on the CPU. Work on a selection instead of a whole long note, and close other heavy apps. See [Ask Astralis](Ask-Astralis).

## Sync

**Devices won't pair.** The code expires after 5 minutes and works once. For devices on different networks use the **invite** (it starts with `astralis:`), not the 6 digits. Both devices must be running Astralis. See [Sync and devices](Sync-and-Devices).

**Edits don't show up on the other device.** Both must be open at the same moment, and the vault must be shared with that device (vault menu → **Share with paired device…**). For devices that are rarely online together, use a [cloud vault](Google-Drive-and-Cloud-Vaults).

## Google Drive

**"Couldn't connect" under Google Drive.** The reason is shown under the row. Common ones: no internet, the browser sign-in was cancelled, or sign-in took too long. Try **Connect** again.

**Sign-in expires every week.** That happens when the Google Cloud app (yours, if you set up your own client) is in *Testing* mode. Publish it; see [Set up your own Google client](Google-Drive-and-Cloud-Vaults#set-up-your-own-google-client).

**Add existing cloud vault says "Open the latest Astralis once on …".** The device that made that vault hasn't run a recent enough version. Update it, open it once, wait a minute, try again.

**Inviting or removing someone fails with "members-files-in-folder".** Someone in that vault still has files in the Drive folder from an old Astralis. Everyone needs Astralis 1.0.2 or newer, opened once; then try again.

**The folder picker says there are no Google accounts / shows Google's Drive home page.** That's Google's picker page inside a phone browser. Use **Add existing cloud vault…** for your own devices. See [Google Drive and cloud vaults](Google-Drive-and-Cloud-Vaults#invite-people).

## The Brain and MCP

See the [troubleshooting section of The Brain and MCP](The-Brain-and-MCP#troubleshooting). The most common one: **Flatpak** users must use the standalone `astralis-mcp` with `--db` (see [Linux Flatpak](The-Brain-and-MCP#linux-flatpak-important)).

## Still stuck?

Open an [issue](https://github.com/noxilith/Astralis/issues) with your version (Settings → Updates), your system, and what you saw.
