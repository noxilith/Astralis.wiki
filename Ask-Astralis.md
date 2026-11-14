# Ask Astralis

A writing assistant for the note you're on. It runs entirely on your computer: no account, no internet connection once the model is downloaded, and your notes never leave the device.

## Setting it up

1. Open a note and the side panel, then switch to **Chat**.
2. The first time, Astralis offers to download the model: **Qwen2.5 1.5B** (Q4_K_M), about **1.1 GB**, from Hugging Face. It's a one-time download.
3. The model loads when you send your first message and is freed when you close the panel.

It runs on the CPU. On a typical laptop a short rewrite takes a few seconds to a minute.

> If you used an older version, the previous model (Phi-3, 2.4 GB) is no longer used. You can delete its folder under `models/` in your [data folder](Installing-Astralis#where-your-data-lives).

## What it can do

One click works on the whole note, or only on the text you've selected.

| Job | What it does |
|---|---|
| **Improve writing** | Clearer, better flow, same meaning |
| **Expand** / **Shorten** | Develop each point, or cut it to half |
| **Fix grammar** | Spelling and punctuation only |
| **Make it look better** | Headings, lists and emphasis, without changing the words |
| **Professional** / **Casual tone** | Same facts, different voice |
| **Make a checklist** | Turns the note into tasks you can tick off |
| **Continue writing** / **Summarize** | New paragraphs, or key points, added below |
| **Suggest titles** / **Feedback** | Five title options, or what's unclear and what to cut |

You can also type your own request. Each reply can **replace** the note (or your selection) or be **added below** it, and it's undoable with `Ctrl`+`Z`. It keeps your `[[links]]` and images and is told not to invent facts.

## Your own name and picture for it

**Settings** lets you rename the assistant and give it a picture; the chat panel uses both.

## Tips

- A small model works best on short, clear jobs. For a long note, select a section and run the job on that.
- If a reply looks wrong, undo it and try a more specific request ("shorten to three bullet points").
- Encrypted vaults are never shown to the assistant.

## Graphics chip (experimental)

Builds from source can run the model on the graphics chip (Vulkan, or Metal on macOS). It isn't in the official releases. See [Building from source](Building-from-Source#graphics-chip-build).
