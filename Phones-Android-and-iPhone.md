# Phones: Android and iPhone

**Status: in progress, not released yet.** There are no phone downloads. This page describes what's planned and how it's coming along.

## The plan

The phone apps are the same Astralis with a layout made for a phone: one screen at a time with tabs along the bottom (Notes, Tasks, Calendar, Graph, More), a touch-friendly graph, and long-press menus.

They'll have what can work on a phone:

- Notes, vaults (including encrypted ones), tasks, planners, the calendar, templates, the graph, themes and accent colors.
- Syncing with your other devices ([Sync and devices](Sync-and-Devices)), and cloud vaults on Google Drive ([Google Drive and cloud vaults](Google-Drive-and-Cloud-Vaults)), including **Add existing cloud vault…**.
- Reminders as system notifications.

Left out, because they can't run on a phone: **Ask Astralis** (the on-device model), **the Brain** and its MCP server, and installing updates by hand (the app stores handle updates).

## Things to know

- A phone puts apps to sleep in the background, so **direct device-to-device sync only happens while Astralis is open**. For notes that should arrive while it's closed, use a cloud vault on Google Drive.
- Android: builds are APKs made by GitHub Actions. iPhone: needs Apple signing and TestFlight, and waits on Apple's approval before it can be released.

## Trying it out (developers)

Android runs in an emulator with one command:

```bash
./run.sh mobile
```

The first run downloads Java, the Android tools and a phone image (about 2.5 GB) into `.deps/android`. It needs hardware virtualization (KVM on Linux). It installs the newest successful "Mobile" build from GitHub Actions; run that workflow from the Actions tab first if there isn't one. The emulator runs without a window and `scrcpy` shows the screen, so it also works on Wayland.
