<div align="center">

# Minecraft PSP 0.97

**An expanded homebrew port of Minecraft: Pocket Edition for the PlayStation Portable.**

![Version](https://img.shields.io/badge/version-0.97-blue)
![Platform](https://img.shields.io/badge/platform-PlayStation%20Portable-0066CC)
![Language](https://img.shields.io/badge/language-C%2B%2B-orange)
![Project](https://img.shields.io/badge/project-homebrew-green)

</div>

---

## About

**Minecraft PSP** is an unofficial homebrew port of Minecraft: Pocket Edition for the Sony PlayStation Portable. It is based on the original [Minecraft-PE-PSP](https://github.com/Pencea-Flavius/Minecraft-PE-PSP) project by **Pencea-Flavius** and has been further developed and expanded by **Ayan0_A**.

The project aims to bring the familiar Minecraft sandbox experience to PSP while expanding the original port with additional content, gameplay improvements, visual changes, and technical updates. Players can explore generated worlds, gather resources, build structures, craft items, interact with the environment, and experiment with different gameplay systems.

## Project information

| Detail | Information |
|---|---|
| Project | Minecraft PSP |
| Version | 0.97 |
| Platform | Sony PlayStation Portable |
| Developer and maintainer | **Ayan0_A** |
| Original project | [Pencea-Flavius / Minecraft-PE-PSP](https://github.com/Pencea-Flavius/Minecraft-PE-PSP) |
| Tested on | PPSSPP and Sony PSP-2000 with ARK-5 |

## Features

### World generation

Explore procedurally generated worlds with different terrain and environments. Available generation options include:

- **Old** — the classic limited-world generation style.
- **Flat** — a flat world for building and experimentation.
- **Sky** — a world generation option with a different starting environment.

World generation includes terrain, chunks, biomes, and structures, with memory use and performance designed around PSP hardware limitations.

### Dimensions and game modes

The project includes the three familiar Minecraft dimensions:

- **Overworld** — the main world, with terrain, resources, structures, and creatures.
- **Nether** — a separate dimension with its own environment and gameplay elements.
- **The End** — a dimension associated with End-specific content.

Two game modes are available:

- **Survival** — gather resources, craft equipment, build shelters, explore, and survive.
- **Creative** — build freely using the blocks and items available through the inventory.

### Gameplay content

Minecraft PSP 0.97 includes ongoing work and improvements across several gameplay systems:

- Blocks, items, and creative inventory organization.
- Crafting recipes and their integration into gameplay.
- Redstone-related blocks, components, textures, and interactions.
- Mobs and creatures.
- Farming and transportation-related gameplay.
- Interactive blocks and world objects.
- Day and night cycles, weather effects, and different biomes.
- Sound effects and other audio resources.
- World saving, allowing players to return to existing worlds.

### Improvements by Ayan0_A

Development extends the original project in multiple areas, including:

- **Content expansion** — additional and improved blocks, items, and gameplay content.
- **Visual improvements** — textures, item appearances, block rendering, particles, and other graphical elements.
- **Interface improvements** — menu presentation, item names, and block names.
- **Gameplay fixes** — corrections to existing mechanics and behavior.
- **Performance and rendering** — graphical settings and rendering behavior adapted to PSP hardware limitations.

## Technical information

Minecraft PSP is developed in **C++** for the PlayStation Portable environment. It uses PSP-specific graphics functionality and memory-management techniques to support gameplay on hardware with limited resources.

| Component | Details |
|---|---|
| Programming language | C++ |
| Graphics | PSP GU/GUM |
| Chunk dimensions | 16 × 16 × 128 blocks |
| World storage | Region-based world data |
| Save-data integrity | CRC32 checksums |
| Target platform | PlayStation Portable |

Rendering, world-data handling, and gameplay systems must account for the PSP's memory and performance constraints.

## Installation

This repository provides a **prebuilt game release**. You do not need to compile the source code to play.

1. Download the available release archive from the project's GitHub page.
2. Extract the archive.
3. Copy the game folder into the `PSP/GAME/` directory on your PSP memory stick.
4. Make sure **Memory Expansion** is enabled.
5. Launch the game from the PSP's **Game** menu.

## System requirements and compatibility

> **Important: PSP-1000 is not supported.**

The game requires:

- A **PSP-2000** or another compatible PSP model with the required memory capabilities.
- **Memory Expansion** enabled.
- Custom Firmware capable of running homebrew applications.

The original PSP-1000 does not have the required memory configuration for this project.

## Testing

The project has been tested on the following configurations:

- **PPSSPP** — PlayStation Portable emulator.
- **Sony PSP-2000** running **ARK-5 Custom Firmware**.

Functionality on other hardware and firmware configurations may vary.

## Project resources

Game resources are stored in the `data/` directory. They include graphical assets, textures, sound resources, fonts, and other files required by the game.

Some resources originate from Minecraft and related community projects. Their respective owners retain the rights to their original materials.

## Credits and acknowledgements

- **Ayan0_A** — developer and maintainer of Minecraft PSP 0.97; responsible for continued development, content expansion, gameplay improvements, and ongoing maintenance.
- **Pencea-Flavius** — creator of the original [Minecraft-PE-PSP](https://github.com/Pencea-Flavius/Minecraft-PE-PSP) project, which serves as the foundation for this port.
- **MCPE Community** — community resources and development work: [HTMonkeyG/mcpe-community](https://github.com/HTMonkeyG/mcpe-community).
- **Old Minecraft Community** — Minecraft: Pocket Edition-related resources and reference material: [oldminecraftcommunity/MCPE-0.8.1](https://github.com/oldminecraftcommunity/MCPE-0.8.1).

Thanks to everyone who contributed to the original projects, community resources, and development efforts that made this project possible.

## Disclaimer

Minecraft PSP is an **unofficial fan-made homebrew project**. It is not affiliated with, endorsed by, or sponsored by Mojang Studios, Microsoft, or Sony Interactive Entertainment.

Minecraft is a trademark of Mojang Studios. All original game assets, trademarks, and third-party materials belong to their respective owners. This project is distributed with respect for the licenses and ownership of the original code and resources.
