# The Brain and MCP

AI coding agents forget everything between chats, so they re-read your files and old conversations every time. **The Brain** gives them a memory: short Markdown notes about each project (decisions, conventions, gotchas, build commands, a map of the code) plus a section about you. Agents read and write it through a small [MCP](https://modelcontextprotocol.io) server called **`astralis-mcp`**, and the answers are kept short to save tokens.

You stay in charge: you review what they saved in the app (rail → **Brain**), it's mirrored to plain Markdown if you like, and you decide whether agents may touch your notes, tasks and calendar.

- [How it works](#how-it-works)
- [Set it up](#set-it-up)
- [Claude Code](#claude-code) · [Codex](#codex) · [Cursor](#cursor) · [Claude Desktop](#claude-desktop)
- [The skill](#the-skill) and [hooks](#hooks-claude-code) (makes it automatic)
- [What agents may do with your notes, tasks and calendar](#access-settings)
- [Tool reference](#tool-reference)
- [The Markdown mirror](#the-markdown-mirror) · [A Brain on Google Drive](#a-brain-on-google-drive)
- [Linux Flatpak](#linux-flatpak-important) · [Command line](#command-line)
- [Troubleshooting](#troubleshooting)

## How it works

- `astralis-mcp` is a program that AI tools **start themselves** (it talks over stdio). It opens Astralis's database directly, so it works **whether or not the app is open**.
- It works out which **project** you're in from the git repository it was started in (the nearest folder with `.git`), so each project has its own memories.
- A few things are never saved: anything that looks like a key, token or password is refused. Memories are one idea each, near-duplicates are merged, old unused ones drop out of the index (they're still found by search), and memories that mention files you've deleted are flagged.
- Each project has one **hand-off note** ("where we left off") that leads the index, so the next session continues without reading the last chat.

## Set it up

**Open Astralis → Brain → Connect.** It shows the exact commands for your computer, with the path to the server already filled in, and a Copy button for each. The rest of this page explains them.

You need the server file, `astralis-mcp`:

- **Installed from the Windows/macOS/AppImage downloads:** it's already installed next to the app, and Brain → Connect shows its path.
- **Flatpak:** see [Linux Flatpak](#linux-flatpak-important) below.
- **Anywhere else:** download `astralis-mcp_<version>_<system>` from the [releases page](https://github.com/noxilith/Astralis/releases/latest), put it somewhere permanent, and make it executable (`chmod +x`).

Check it runs:

```bash
astralis-mcp --version
```

## Claude Code

Run once in a terminal (use the command from Brain → Connect, which has your real path):

```bash
claude mcp add --scope user astralis-brain -- /path/to/astralis-mcp
```

`--scope user` makes it available in every project. Check with `claude mcp list`.

## Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.astralis-brain]
command = "/path/to/astralis-mcp"
args = []
```

## Cursor

Add to `~/.cursor/mcp.json` (or a project's `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "astralis-brain": {
      "command": "/path/to/astralis-mcp",
      "args": []
    }
  }
}
```

## Claude Desktop

The MCP tools work in Claude Desktop. Open its config file and add the same `mcpServers` entry as for Cursor:

| System | File |
|---|---|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |

Restart Claude Desktop afterwards. On Windows, write backslashes doubled in JSON (`"C:\\Program Files\\Astralis\\astralis-mcp.exe"`).

Claude Desktop isn't a coding agent working in a git folder, so it can't tell which project you mean; the **skill** and **hooks** below are specific to Claude Code (and the skill to Codex too). Other MCP apps use the same `mcpServers` entry.

## The skill

The `astralis-brain` **skill** teaches an agent to use the Brain well: ask it first, save as you go, keep memories short, write a hand-off note before stopping, and never dig through old chat logs.

**Brain → Connect → Skill** installs (or updates) it for **Claude Code** and **Codex** with one click. You can also copy `skills/astralis-brain/SKILL.md` from the repository into your tool's skills folder yourself.

Without the skill, paste the snippet shown at the bottom of Brain → Connect into your project's `CLAUDE.md` or `AGENTS.md` instead.

## Hooks (Claude Code)

Without hooks the AI has to *remember* to ask the Brain. With hooks:

- When a session starts, the Brain's index is placed in the AI's context.
- When you send a message, any memory that **clearly matches** it is added to the message (once per session, so it isn't paid for twice). Nothing is added when nothing matches.
- Optionally, when the AI is about to finish, it's reminded to save what it learned and update the hand-off note (at most every 20 minutes; it costs the AI one extra turn).

**Brain → Connect → Install hooks** adds them to `~/.claude/settings.json`. Your other settings stay as they are and the original file is backed up. **Remove hooks** takes them out again.

To add them by hand, merge this into `~/.claude/settings.json` (use your real path; Brain → Connect → *Or add them by hand* shows it ready to copy):

```json
{
  "hooks": {
    "SessionStart": [{ "hooks": [{ "type": "command", "command": "/path/to/astralis-mcp hook session-start", "timeout": 10 }] }],
    "UserPromptSubmit": [{ "hooks": [{ "type": "command", "command": "/path/to/astralis-mcp hook prompt", "timeout": 10 }] }]
  }
}
```

The optional save reminder is the same shape with the `Stop` event and `hook stop`.

Hooks and skills are loaded when a session starts, so **start a new Claude Code session** after installing them.

## Access settings

Brain → Connect has two switches, each **Read and edit**, **Read only** or **No access**:

- **Your notes**: find, read, write, edit, move and delete notes, and organize folders, across your vaults. **Encrypted vaults are never reachable.** Every edit keeps the note's history, and a deleted note goes to the archive first.
- **Tasks and calendar**: plan projects, add and tick off tasks, and put appointments and work sessions on your calendar when you ask.

Changes agents make show up in the app right away.

## Tool reference

You normally never call these yourself; the agent does.

**Memory**

| Tool | What it does |
|---|---|
| `brain_context` | A short index of what's known for this project (one line per memory), led by the hand-off note. Called once at the start, with the task in a sentence so relevant memories come first |
| `brain_recall` | Find memories by meaning (understands everyday synonyms) |
| `brain_read` | Read one memory in full |
| `brain_remember` | Save a memory: a type, a one-line hook, optional details |
| `brain_update` / `brain_forget` | Fix or remove a memory |
| `brain_map` / `brain_map_note` | The code map: which file does what, and which files changed since it was noted |
| `brain_handoff` | Write the "where we left off" note for the project |

**Code**

| Tool | What it does |
|---|---|
| `code_outline` | A file's definitions with line numbers, so the agent reads only the lines it needs |
| `code_find` | Where something is defined, instead of grepping |

**Your notes** (when access allows): `notes_vaults`, `notes_search`, `notes_list`, `notes_read`, `notes_create`, `notes_edit`, `notes_move`, `notes_delete`, `notes_restore`, `notes_folders`, `notes_folder_create`, `notes_folder_rename`, `notes_folder_delete`.

**Tasks and calendar** (when access allows): `plan_overview`, `planner_create`, `planner_update`, `planner_delete`, `tasks_add`, `tasks_edit`, `tasks_list`, `tasks_delete`, `calendar_add`, `calendar_edit`, `calendar_list`, `calendar_delete`. Times are your local time.

## The Markdown mirror

**Brain → Connect → Markdown mirror** keeps a copy of the Brain as plain Markdown files in a folder you choose. Open it in Obsidian, or let any tool read it. It updates as memories change.

## A Brain on Google Drive

**Brain → Connect** can turn the Brain into a cloud vault so your other devices share it: the memories live on your own Google Drive, and **Use as this device's Brain** on another computer points it at the same one. This needs Google Drive connected first; see [Google Drive and cloud vaults](Google-Drive-and-Cloud-Vaults).

## Linux Flatpak (important)

The Flatpak app runs in a sandbox, so a coding agent on your computer **can't run the server that's inside it**, and it would look for the database in the wrong place. Use the standalone server instead:

1. Download `astralis-mcp_<version>_linux_x64` from the [releases page](https://github.com/noxilith/Astralis/releases/latest), make it executable, and keep it somewhere permanent, for example `~/.local/bin/astralis-mcp`.
2. Point it at the Flatpak's database with `--db`:

```bash
claude mcp add --scope user astralis-brain -- \
  ~/.local/bin/astralis-mcp --db ~/.var/app/app.astralis.desktop/data/app.astralis.desktop/astralis.db
```

Use the same `--db` argument in hooks (`… --db <path> hook prompt`) and in the Codex/Cursor/Claude Desktop entries (as items in `args`).

## Command line

```text
astralis-mcp [--db <path>] [--profile <name>]
astralis-mcp hook <session-start|prompt|stop>
astralis-mcp --version
```

- `--db <path>`: use this database instead of the app's default.
- `--profile <name>` (or the `ASTRALIS_PROFILE` environment variable): use that Astralis profile, for example the one you run for testing.
- `hook …`: for Claude Code hooks; reads the hook's JSON from standard input and prints the text to add.

The default database is `astralis.db` in the [data folder](Installing-Astralis#where-your-data-lives).

## Troubleshooting

- **"astralis-brain" doesn't show up in my tool.** Restart the tool (many only read MCP settings at launch) and check the path in the config exists: run it by hand with `--version`.
- **It says the database can't be opened.** Run Astralis once so the database exists, or give the right `--db`. With Flatpak, see above.
- **Hooks installed but nothing seems to change.** Start a *new* session. Hooks add nothing when no memory matches your message; the index still arrives at the session start.
- **My agent still reads old chats.** Install the skill and the hooks. The rule "the Brain, never the old chats" is in the skill.
- **On Windows the path has spaces.** Quote it in the Claude Code command, and double the backslashes in JSON.
