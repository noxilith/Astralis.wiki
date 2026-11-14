# Getting started

A quick tour of Astralis. Everything here works offline.

## The layout

On a computer, the **rail** on the left switches between screens: **Notes, Tasks, Calendar, Planners, Graph, Brain, Templates, Settings**. Notes shows your vault's folders and notes, the editor in the middle, and a side panel (tags, links, tasks, and the assistant chat) on the right.

Handy keys:

| Keys | What it does |
|---|---|
| `Ctrl`/`⌘` + `K` | The command palette: search every note, jump to any screen, quick-capture a thought |
| `Ctrl`/`⌘` + `N` | New note |
| `Ctrl`/`⌘` + `Shift` + `T` | Go to Tasks |
| `Ctrl`/`⌘` + `F` | Find (and replace) in the note you're editing; also works in preview |

## Vaults

A **vault** is a separate collection of notes (like "Personal" and "Work"). Switch vaults, and make new ones, from the vault menu at the top of the notes list.

- **New vault**: a plain vault.
- **New encrypted vault**: protected with a password (Argon2id key, XChaCha20-Poly1305 encryption). Its notes are hidden from search, links, history and the AI until you unlock it. **There is no way to recover the password**, so keep it safe.
- **New cloud vault** / **Add existing cloud vault**: a vault kept on your Google Drive. See [Google Drive and cloud vaults](Google-Drive-and-Cloud-Vaults).
- **Share with paired device…**: share a vault with another of your devices. See [Sync and devices](Sync-and-Devices).

Right-click a note or folder and choose **Move to vault…** to move it to another vault (cloud vaults included).

## Notes

Write in Markdown. Switch between editing and **preview** with the toolbar; Astralis remembers which one you were in. In preview, task checkboxes (`- [ ]`) can be ticked directly.

- **Folders** nest as deep as you like. Drag notes into folders.
- **Tags** go in the side panel (and Astralis can suggest some).
- **Wiki links**: type `[[Another note]]` to link notes; the other note shows a backlink.
- **History**: every note keeps its versions, and you can restore an earlier one.
- **Whiteboards**: choose **New whiteboard** in the command palette to draw on a canvas (Excalidraw).
- **Archive**: deleting a note archives it first. Open the archive from the palette (**Go to Archive**) to restore it.
- **Templates** (rail → Templates): reusable notes such as a meeting-notes or daily-journal layout. Placeholders like `{{date}}`, `{{time}}`, `{{weekday}}` and `{{title}}` are filled in when you make a note from one. Save any note as a template.
- **Grammar and spelling** are checked offline as you type (Harper). Right-click a flagged word to see the fix, or to **ignore** it for good (words and sentences you ignore are remembered across restarts). Turn the check off in **Settings → Writing**.
- **Fill the whole width** (Settings → Notes) lets text run to the window's edge instead of a comfortable reading column.

## Tasks, planners and the calendar

- **Tasks**: type a task and press Enter. Set a due date, a repeat, a reminder, a priority and notes, and link it to a note or planner. Views: All open, Today, Next 7 days, No date, Completed. Reminders appear as system notifications.
- **Planners**: project boards. Make one for something you are building, and keep its tasks together.
- **Calendar**: a month view with **+ Event** for appointments and work sessions, with optional reminders.

AI agents can also add to these when you let them. See [The Brain and MCP](The-Brain-and-MCP).

## The graph

Open **Graph** to fly through your notes as a 3D galaxy. Notes that link to each other form **solar systems**: the most-linked note is the sun, notes linked to it are planets, and notes reached through a planet are moons. Unlinked notes are lone stars on the spiral arms.

- Drag to turn, `Ctrl` + scroll to zoom.
- Click a galaxy or a system to fly there; click a planet to open that note.
- Hover something and everything stops moving, so you can read its name.
- Encrypted vaults appear locked and cloaked.

## Ask Astralis

An on-device writing assistant for the note you're on. See [Ask Astralis](Ask-Astralis).

## Where next

- [Sync and devices](Sync-and-Devices) to use Astralis on more than one computer.
- [Themes and appearance](Themes-and-Appearance) to change the look.
- [The Brain and MCP](The-Brain-and-MCP) if you use an AI coding agent.
