# Google Drive and cloud vaults

A **cloud vault** is a vault kept in an `Astralis/` folder on **your own Google Drive**, one subfolder per vault. Your devices stay in step through the Drive even when they're never online at the same time, and you can invite people by email to edit together.

- [What it is and isn't](#what-it-is-and-isnt)
- [Connect Google Drive](#connect-google-drive)
- [Create a cloud vault](#create-a-cloud-vault)
- [Use a cloud vault on your other devices](#use-a-cloud-vault-on-your-other-devices)
- [Invite people](#invite-people)
- [Set up your own Google client](#set-up-your-own-google-client)
- [Where things are stored](#where-things-are-stored)
- [Limits](#limits)

## What it is and isn't

- Notes are stored on **your** Drive. There is no Astralis cloud.
- The files Astralis puts there (`*.astr`) are **encrypted**; a stranger who opens the folder sees only scrambled files.
- Astralis only sees Drive files **it created** (Google's `drive.file` permission). It can't browse the rest of your Drive.

## Connect Google Drive

1. **Settings → Connected drives → Google Drive → Connect**.
2. Your browser opens. Sign in and allow access.
3. Return to Astralis. The row shows your email with a **Disconnect** button.

Official downloads have Google sign-in built in. If your row says **Set up** instead (for example a copy you built yourself), follow [Set up your own Google client](#set-up-your-own-google-client).

**Disconnect** removes the sign-in from this device and revokes it at Google.

## Create a cloud vault

In the vault menu, choose **New cloud vault…**, pick **Google Drive**, name it, and choose **Create on Google Drive**. Astralis makes `Astralis/<name>/` on your Drive.

You can also make the **Brain** a cloud vault; see [The Brain and MCP](The-Brain-and-MCP#a-brain-on-google-drive).

## Use a cloud vault on your other devices

1. On the other device, connect Google Drive with the **same Google account**.
2. In the vault menu, choose **Add existing cloud vault…**. It lists the cloud vaults in your Drive.
3. Choose **Add** next to the one you want. Its notes arrive within moments.

Adding needs only that device and Google Drive: **the device that made the vault doesn't have to be open.**

If a vault says *"Open the latest Astralis once on …"*, the device that made it hasn't run a recent enough version yet. Update and open Astralis there once (leave it a minute), then try again. That device puts the vault's key in a place in your Drive that is never shared with anyone.

## Invite people

1. Open the vault menu on a cloud vault you own and choose **Invite by email…**. Enter their Google email. Google emails them the folder.
2. **They** need Astralis with Google connected, then choose **Join shared vault from Google Drive…** in the vault menu and pick the folder in the browser.
3. **Your Astralis has to be open the first time they join.** The invite is checked device to device.

After that you edit together live, with no pairing code, whenever you're both online. The trash button next to someone in **Invite by email…** removes their Drive access and their copy.

> Google's folder picker is a web page, and it can be unreliable in a phone's browser. Use **Add existing cloud vault…** for your *own* devices; **Join shared vault** is for vaults other people share with you.

## Set up your own Google client

Only needed if your copy shows **Set up** (such as a build from source). Astralis then signs in to Google with **your own** OAuth client, so no server of ours is involved. It's free and takes about five minutes, once. People you invite use the same client ID and secret.

**1. Create a Google Cloud project.** Open <https://console.cloud.google.com/projectcreate>, name it (for example "Astralis"), and **Create**. Make sure it's selected at the top.

**2. Turn on two APIs.**
- Google Drive API: <https://console.cloud.google.com/apis/library/drive.googleapis.com> → **Enable**
- Google Picker API: <https://console.cloud.google.com/apis/library/picker.googleapis.com> → **Enable**

**3. Consent screen.** Open <https://console.cloud.google.com/auth/branding> → **Get started**: app name "Astralis", your email as support email, audience **External**, your email as contact, agree, **Create**. Then:
- **Data access → Add or remove scopes**: add `https://www.googleapis.com/auth/drive.file`, **Update**, **Save**.
- **Audience → Publish app**. `drive.file` is a non-sensitive scope, so no Google review is needed. If you leave the app in *Testing*, Google expires the sign-in every 7 days, and only accounts listed as test users can sign in (people you invite too).

**4. Create the client.** Open <https://console.cloud.google.com/auth/clients/create>, set **Application type** to **Desktop app**, **Create**, and copy the **Client ID** (ends in `.apps.googleusercontent.com`) and the **Client secret** (starts with `GOCSPX-`).

Google treats a desktop app's secret as non-confidential: on its own it can't open anyone's Drive; each person still signs in and approves.

**5. Connect.** **Settings → Connected drives → Google Drive → Set up**, paste both, **Save**, then **Connect**.

Building the app yourself? You can bake the client in so nobody has to type it. Set `ASTRALIS_GOOGLE_CLIENT_ID` and `ASTRALIS_GOOGLE_CLIENT_SECRET` when building (the official releases do this with repository secrets).

## Where things are stored

| What | Where |
|---|---|
| Notes | Encrypted `*.astr` change files in `Astralis/<vault>/` on your Drive, plus your normal local copy on each device |
| The vault's key | In the Astralis folder's private data on your Drive (never shared with anyone) and on each device that has the vault. It is **not** in the vault's own folder, which is what you share with people you invite |
| Your sign-in | On the device, in its Astralis database. **Disconnect** removes it and revokes it at Google |

Because Google can read both the encrypted files and the key kept in your own Drive, this protects your files from anyone who only gets the files (a shared link, a folder export), **not** from Google itself. If you need notes Google cannot read, use a local [encrypted vault](Getting-Started#vaults) and sync it device to device instead.

## Limits

- Only the **folder's owner uploads** to the Drive. People you invite sync with you device to device while you're both online (Google only lets each copy of Astralis read the files it made itself, so the Drive can't be a shared mailbox between different people).
- Google refuses to change who a folder is shared with while it holds files your copy of Astralis can't touch. If inviting or removing someone fails with that, everyone in the vault needs Astralis 1.0.2 or newer, opened once.
- A Google account's Astralis folder keeps about **30 vaults** available for adding to other devices (a limit of how much private data Google lets an app keep on a folder).
- OneDrive, Dropbox, Box and pCloud are planned, not available yet.
