# Sync and devices

Astralis syncs **device to device**, with no Astralis server and no account. Devices find each other on your network or anywhere on the internet through encrypted relays, and everything between them is end-to-end encrypted ([iroh](https://iroh.computer) over QUIC).

Two things to know first:

- Only **vaults you share** sync. A paired device never sees your other vaults.
- Both devices need to be **open and online at the same time** to sync directly. For your own devices that are rarely online together, use a [cloud vault on Google Drive](Google-Drive-and-Cloud-Vaults).

## Pair two devices

You pair once; after that the devices reconnect on their own whenever they're both running.

**On the first device**

1. Go to **Settings → Devices** and choose **Pair a device**.
2. A 6-digit code appears (and, below it, a longer **invite**).

**On the second device**

1. Go to **Settings → Devices** and choose **Join with a code**.
2. Enter the 6 digits if both devices are on the **same network**. If they aren't, paste the **invite** (it starts with `astralis:`) instead; send it over any chat. It contains no IP address, only the device's identity and the code.
3. Choose **Pair**.

The code works once and expires after 5 minutes. Cancel the dialog to cancel pairing.

**Your name and color.** In the same section you set the *username* collaborators see and *your color* (your caret and avatar when you edit together).

**Unpair.** The trash button next to a paired device unpairs it: both devices disconnect, shared vaults go away on the other side, and pairing again needs a new code.

## Share a vault

1. Open the **vault menu** (top of the notes list), with the vault you want to share selected.
2. Choose **Share with paired device…** and pick the device.

On the other device the vault shows up as its **own vault** (with a shared badge) and syncs. It never mixes with their other vaults. Edits flow both ways, and **text streams live as you type**, with each person's caret in their own color; two people editing the same note at once both keep their changes.

- **Stop sharing** from the same menu: the other device's copy is removed (yours stays).
- **Leave vault** (on the receiving side) removes it from that device; the owner keeps it and can share it again.
- **Encrypted vaults** can't be shared.

## Anywhere on the internet

Pairing with an invite works across networks: Astralis uses public relays to connect, then upgrades to a direct connection when it can. You don't need to open ports or set up anything.

## When it doesn't connect

- Both devices must be running Astralis (not just installed). A sleeping laptop is offline.
- Check both show the other under **Settings → Devices**. If one shows *Nearby, not paired*, pair them.
- A firewall that blocks all outgoing UDP can stop direct connections; relays usually still work.
- Different versions can sync; if something looks off, update both to the latest release.
- See [Troubleshooting](Troubleshooting).

## What's sent

Only the changes to vaults you've shared, between devices you've paired. Nothing else, and nothing to us.
