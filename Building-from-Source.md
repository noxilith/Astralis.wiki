# Building from source

Astralis is a Rust core with a [Tauri 2](https://tauri.app) shell and a React + TypeScript interface. Everything is driven by one script, `run.sh`.

```bash
git clone https://github.com/noxilith/Astralis.git
cd Astralis
./run.sh app        # build and launch the desktop app in dev mode (hot reload)
```

The first build compiles llama.cpp (the assistant's model runner) and takes several minutes. `run.sh` keeps the build within a laptop's memory; set `CARGO_BUILD_JOBS` higher than the default 4 if you have RAM to spare.

## Requirements

Rust (stable), Node.js 20+, CMake and a C++ toolchain.

| System | Install |
|---|---|
| Arch | `sudo pacman -S --needed webkit2gtk-4.1 base-devel cmake clang` |
| Debian / Ubuntu | `sudo apt install libwebkit2gtk-4.1-dev build-essential cmake libclang-dev` |
| macOS | Xcode command line tools and `brew install cmake` |
| Windows | Visual Studio Build Tools (C++), CMake and LLVM |

## `run.sh` commands

| Command | What it does |
|---|---|
| `./run.sh app` | Desktop app in dev mode (hot reload); also builds the Brain's server |
| `./run.sh second [profile]` | A second window with its own profile, to try sync on one machine (needs `app` running) |
| `./run.sh ui` | Just the frontend in a browser, with a mock backend |
| `./run.sh test` | The Rust test suite |
| `./run.sh build` | Release installers (the official ones are built by GitHub Actions on each version tag) |
| `./run.sh fetch-model` | The note-embedding model (~90 MB), for related notes and auto-tags |
| `./run.sh seed-test-vault [profile]` | A 1,000-note test vault, for the graph |
| `./run.sh seed-test-brain [--fresh] [profile]` | 1,000 test memories in the Brain |
| `./run.sh check` / `clippy` / `fmt` | Rust tooling |
| `./run.sh mobile` | An Android emulator with the app installed (see [Phones](Phones-Android-and-iPhone)) |

Extra arguments are passed to cargo or tauri.

## Graphics-chip build

The assistant can run on the graphics chip (Vulkan; Metal on macOS). It's off by default and not in releases: a Vulkan build won't start on a computer without Vulkan drivers.

```bash
ASTRALIS_GPU=1 ./run.sh app
```

then set `ASTRALIS_LLM_GPU=1` to turn it on. On Linux and Windows you also need the Vulkan headers and `glslc` (Arch: `vulkan-headers shaderc spirv-headers`; Debian/Ubuntu: `libvulkan-dev glslc spirv-headers`; Windows: the [Vulkan SDK](https://vulkan.lunarg.com/)). If SPIRV-Headers isn't installed, `run.sh` fetches it into `.deps/`.

## Google sign-in in a build

To avoid typing a Google client into Settings, set `ASTRALIS_GOOGLE_CLIENT_ID` and `ASTRALIS_GOOGLE_CLIENT_SECRET` when building. See [Google Drive and cloud vaults](Google-Drive-and-Cloud-Vaults#set-up-your-own-google-client).

## How it's laid out

| Folder | What's in it |
|---|---|
| `crates/astralis-core` | All app logic, UI-agnostic and tested: notes, vaults, encryption, sync, the Brain, the assistant |
| `crates/astralis-net` | Peer-to-peer: pairing, sync, live editing |
| `crates/astralis-cloud` | Google sign-in, the Drive client, encrypted cloud sync |
| `crates/astralis-mcp` | The Brain's MCP server |
| `apps/desktop` | The Tauri app: Rust commands in `src-tauri/`, the React interface in `src/` |
| `skills/astralis-brain` | The skill that teaches AI agents to use the Brain |

The assistant and embedding models are the optional `ml` feature of the core; the phone builds leave it out.

## Releases

Pushing a version tag (`v1.2.3`) makes GitHub Actions build every platform and put the files in a **draft** release for a last look. The tag must match the version in `apps/desktop/src-tauri/Cargo.toml`. The workflow runs `npm run build` (a strict TypeScript check plus the bundle), so run that locally before tagging.
