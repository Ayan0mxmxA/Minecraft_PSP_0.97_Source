# Minecraft PSP 0.97

**Minecraft PSP** is an unofficial homebrew port of Minecraft: Pocket Edition for the PlayStation Portable. The project is based on the original [Minecraft-PE-PSP](https://github.com/Pencea-Flavius/Minecraft-PE-PSP) by Pencea-Flavius and has been further developed and expanded by **Ayan0_A**.

The goal of the project is to bring the Minecraft experience to the PSP while expanding the original port with additional content, improvements, gameplay features, and technical changes.

| Project information | |
|---|---|
| Project | Minecraft PSP |
| Version | 0.97 |
| Platform | Sony PlayStation Portable |
| Developer and maintainer | **Ayan0_A** |
| Original project | Pencea-Flavius / Minecraft-PE-PSP |
| Testing | PPSSPP, Sony PSP-2000 with ARK-5 |

---

## About the project

Minecraft PSP 0.97 is an expanded version of the original Minecraft PSP port. Rather than being just a repackaged build, the project continues development of the original game and introduces changes across multiple parts of the experience.

The project focuses on expanding the available gameplay content, improving existing systems, refining the presentation, and making the game more complete and enjoyable on PSP hardware.

A major part of the development is dedicated to bringing different Minecraft mechanics and content together in a form that works within the technical limitations of the PlayStation Portable.

The project retains the familiar sandbox gameplay of Minecraft: players can explore randomly generated worlds, collect resources, build structures, craft items, interact with the environment, and experiment with different gameplay systems.

## Development by Ayan0_A

**Ayan0_A is the developer and maintainer responsible for the continued development and expansion of Minecraft PSP 0.97.**

A significant amount of work has gone into extending the original project beyond its initial state. This includes adding and expanding game content, improving existing mechanics, working on block and item support, and refining different parts of the game's implementation.

Development covers several areas:

- **Game content expansion** — additional and improved blocks, items, and other gameplay content.
- **Creative inventory** — work on item categories and organization, making blocks and items easier to find and use.
- **Crafting system** — work on crafting recipes and their integration into the game's existing systems.
- **Redstone mechanics** — development and improvement of redstone-related blocks, components, textures, and interactions.
- **Visual improvements** — work on textures, item appearances, block rendering, particles, and other graphical elements.
- **Interface improvements** — changes to the presentation of the game, including menu information and item or block names.
- **Gameplay fixes** — corrections to existing mechanics and behavior, helping different parts of the game work together more reliably.
- **Performance and rendering** — work on graphical settings and rendering behavior with the limitations of PSP hardware in mind.

These changes are part of the ongoing development of Minecraft PSP and build upon the foundation created by the original project.

## Gameplay and features

### World generation

Explore procedurally generated Minecraft worlds with different environments and terrain.

The project includes several world generation options:

- **Old** — the classic limited-world generation style.
- **Flat** — a flat world suitable for building and experimentation.
- **Sky** — a world generation option with a different starting environment.

World generation includes terrain, chunks, biomes, and structures. The environment is designed to provide the familiar Minecraft sandbox experience while working within the memory and performance constraints of the PSP.

### Dimensions

The project includes the three familiar Minecraft dimensions:

- **Overworld** — the main world, with its terrain, resources, structures, and creatures.
- **Nether** — a separate dimension with its own environment and gameplay elements.
- **The End** — another dimension associated with End-specific content.

### Game modes

**Survival**

Gather resources, craft equipment, build shelters, explore the world, and survive. Resource management and interaction with the environment are important parts of the experience.

**Creative**

Build freely without the usual survival restrictions. Creative mode provides access to the available blocks and items through the inventory, making it useful for construction and experimentation.

### Blocks and items

Blocks and items are an essential part of Minecraft's sandbox gameplay. They are used for building, crafting, resource collection, decoration, and interaction with the world.

Minecraft PSP 0.97 includes work on expanding and improving the available content, its presentation, and its integration into the game's inventory and gameplay systems.

### Crafting

Crafting allows players to combine resources and materials to create useful items and equipment.

The project includes work on crafting content and its integration into the existing gameplay systems. Recipes form an important part of progression in Survival mode.

### Redstone and mechanisms

Redstone provides a way to create interactive mechanisms and more complex constructions.

Redstone-related development covers the different components used in mechanical builds, their visual representation, and their interaction with other blocks. This area receives particular attention to ensure that the components behave consistently within the limitations of the port.

### Mobs and creatures

The world contains creatures that make exploration and survival more dynamic. Mobs are part of the environment and contribute to the gameplay experience through their behavior and interaction with the player.

### Farming and transportation

Farming provides ways to grow and collect resources, while transportation-related gameplay gives players additional ways to move around and explore their worlds.

### Environment and world simulation

The game features familiar environmental systems, including:

- Day and night cycles.
- Weather effects.
- Different biomes and environments.
- Interactive blocks and world objects.
- Exploration across generated terrain.

### Audio

Sound effects and other audio resources contribute to the atmosphere of the game and provide feedback during gameplay.

### World saving

World data is stored so that players can return to their existing worlds and continue playing.

---

## Technical information

Minecraft PSP is developed in C++ and targets the PlayStation Portable hardware and software environment.

The project uses PSP-specific graphics functionality and memory management techniques to support gameplay on a system with limited hardware resources.

Some of the implementation details include:

- **Language:** C++.
- **Graphics:** PSP GU/GUM.
- **Chunk dimensions:** 16 × 16 × 128 blocks.
- **World storage:** region-based world data.
- **Data integrity:** CRC32 checksums for save data.
- **Platform:** PlayStation Portable.

Rendering, world data handling, and gameplay systems must account for the PSP's memory limitations and performance characteristics. These constraints are an important consideration throughout the development of the port.

## Installation

This repository provides a **prebuilt game release**. You do not need to compile the source code to play.

1. Download the available release archive from the project's GitHub page.
2. Extract the archive.
3. Copy the game folder into the `PSP/GAME/` directory on your PSP memory stick.
4. Make sure Memory Expansion is enabled.
5. Launch the game from the PSP's **Game** menu.

## System requirements and compatibility

**Important: PSP-1000 is not supported.**

The game requires:

- A PSP-2000 or another compatible PSP model with the required memory capabilities.
- Memory Expansion enabled.
- Custom Firmware capable of running homebrew applications.

The original PSP-1000 does not have the required memory configuration for this project.

## Testing

The project has been tested on:

- **PPSSPP** — PlayStation Portable emulator.
- **Sony PSP-2000** running **ARK-5 Custom Firmware**.

These are the tested configurations. Functionality on other hardware and firmware configurations may vary.

## Project resources

The project uses game resources stored in the `data/` directory. These include graphical assets, textures, sound resources, fonts, and other files required by the game.

Some resources originate from Minecraft and related community projects. Their respective owners retain the rights to their original materials.

## Credits and acknowledgements

**Ayan0_A**  
Developer and maintainer of Minecraft PSP 0.97. Responsible for the continued development of the project, substantial content expansion, gameplay improvements, and ongoing maintenance.

**Pencea-Flavius**  
Creator of the original [Minecraft-PE-PSP](https://github.com/Pencea-Flavius/Minecraft-PE-PSP) project, which serves as the foundation for this port.

**MCPE Community**  
Community resources and development work: [HTMonkeyG/mcpe-community](https://github.com/HTMonkeyG/mcpe-community).

**Old Minecraft Community**  
Minecraft: Pocket Edition-related resources and reference material: [oldminecraftcommunity/MCPE-0.8.1](https://github.com/oldminecraftcommunity/MCPE-0.8.1).

Thanks to everyone who contributed to the original projects, community resources, and development efforts that made this project possible.

## Disclaimer

Minecraft PSP is an unofficial fan-made homebrew project. It is not affiliated with, endorsed by, or sponsored by Mojang Studios, Microsoft, or Sony Interactive Entertainment.

Minecraft is a trademark of Mojang Studios. All original game assets, trademarks, and third-party materials belong to their respective owners.

This project is distributed with respect for the licenses and ownership of the original code and resources.