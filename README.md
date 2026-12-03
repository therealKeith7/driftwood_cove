[HIO_0067_README.md](https://github.com/user-attachments/files/35823899/HIO_0067_README.md)
# HIO / Fe₂O₃ — Driftwood Cove

## Version 0.067 — A Captain's Orders

**Early development demo · Linux x86-64 · December 3, 2026**

Driftwood Cove is a first-person survival and village-building game in development. Begin with a small settlement, gather resources, build shelter and help a growing community become self-sufficient. Villagers have their own needs and activities, and the village develops through actual resources, labor and decisions rather than scripted construction alone.

The project uses a custom native C engine with Lua-authored gameplay rules and configuration. Our priority is enjoyable gameplay and a believable living village; graphics and interface polish will come later.

> This is a very early playable development build (A62), not a finished or fully qualified release. Expect bugs, placeholder graphics and incomplete systems.

## What's new in 0.067

- **Standing orders:** speak to villagers and assign duties such as building, hauling, quarrying or mining.
- **Temporary orders:** ask a villager to follow you or resume their standing duties. Needs, current responsibilities and blocked routes can delay their response.
- **Village Square:** build a gathering place with a notice board and bell. Post assignments and summon villagers to check the board in person.
- **More room to build:** the playable area has doubled to 56 × 32 metres.
- **Improved roof support:** additional supported roof arrangements are possible using completed walls and adjacent roofs.
- **Renewable surface iron:** loose iron finds slowly replenish, helping prevent early tool progression from becoming permanently blocked.
- **Work and care improvements:** more generous Lua-configured development balance, ground rest when a bed is inaccessible, and improved Wood storage and delivery. Newly built Wood Racks hold 64 units in this build.

## System requirements

- 64-bit Linux (x86-64).
- Linux Mint 21 or newer is the primary target; other compatible distributions may work.
- glibc 2.35 or newer.
- SDL2 and Lua 5.4 runtime libraries.
- A graphical desktop environment.

On Linux Mint or Ubuntu, install the runtime dependencies with:

```bash
sudo apt update
sudo apt install libsdl2-2.0-0 liblua5.4-0
```

No compilation, separate game engine or Python installation is required. Windows, macOS and ARM builds are not provided with this demo.

## Installation and launch

1. Download and extract the development ZIP into a new folder.
2. Open a terminal in the extracted `HIO_0067_DEVELOPMENT` directory (the folder containing `Play-HIO.sh`).
3. If the ZIP extractor did not preserve executable permissions, restore them:

   ```bash
   chmod +x bin/hio-host bin/hio-client
   ```

4. Start the game:

   ```bash
   bash Play-HIO.sh
   ```

The launcher starts the supplied local simulation host and graphical client together. Keep the package's files and directories together.

Optional package integrity check, from the same directory:

```bash
sha256sum -c SHA256SUMS
```

## Basic controls

| Control | Action |
| --- | --- |
| W, A, S, D | Move |
| Mouse | Look around |
| E | Interact with a villager or object |
| B | Open construction menu |
| R | Rotate construction preview |
| Left mouse button | Place or contribute to construction, or use the equipped tool as appropriate |
| F5 | Save the world |
| Esc | Close menus or open settings |

To try the new civic system, build a Village Square on a completed outdoor ground foundation. The square requires 4 Wood, 2 Stone and 8 labor. Use its notice board to post an assignment and ring its bell to summon residents. A posted assignment becomes known to the villager when they physically check the board.

## Development limitations

- Start a **fresh world** for this demo. Older saves and future versions are not guaranteed to be compatible. Back up any saves you wish to keep.
- The current launcher has a 15-minute session limit. Save with F5 before the session ends; relaunch to continue a compatible saved world.
- Villager work behavior, navigation, following and common NPC functionality are still being refined. Some villagers may stall or fail to carry out an assignment.
- Needs, production and storage balance are deliberately generous to make development and testing easier. They do not represent final survival difficulty.
- The interface, graphics and game content remain provisional. Broader platform compatibility and full regression testing are incomplete.

## Feedback

Feedback and bug reports are welcome. Please include your Linux distribution, what you were attempting, what happened and, if possible, a screenshot. Logs and saves are stored in the package's `state/` directory by default; session logs are under `state/logs/`. Review files for personal information before sharing them.

Thank you for trying Driftwood Cove at this early stage of development.

**Fun first. Graphics later.**
