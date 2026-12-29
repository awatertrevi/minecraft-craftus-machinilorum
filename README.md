# Craftus Machinilorum

A Minecraft **1.7.10** Forge mod that adds machines and tools: conveyor belts, a wood cutter, a mob radar, sprinklers, a shopping cart you can ride and more.

![Stone Cutter, Fragmentizer, Egg Incubator, Wood Cutter and Mob Radar](docs/images/machines.png)

## Installing

1. Install [Forge for Minecraft 1.7.10](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.7.10.html) (built and tested with `10.13.4.1614`) and run the game with Java 8.
2. Download [Render Player API 1.4 for 1.7.10](https://www.curseforge.com/minecraft/mc-mods/render-player-api). The game does not start without it.
3. Build this mod (see [Building](#building)).
4. Put both jars in the `mods` folder. For multiplayer, do this on the server and on every client.

Do not use the jar from this repository's `lib` folder in a normal game, that one is only for development.

## Machines

Right-click an Egg Incubator, Wood Cutter, Conveyor Belt, Sprinkler or Chalkboard with an empty hand to rotate it. Hold <kbd>Shift</kbd> over an item in your inventory for a short description.

| Machine | What it does |
| --- | --- |
| **Stone Cutter** | A 5×5 crafting table for stone: slabs, stairs, walls, bricks and Chalk Bricks. |
| **Fragmentizer** | Grinds items down using furnace fuel. Needs a redstone signal, and a hopper on top before it opens. |
| **Egg Incubator** | Right-click with an egg and a chick hatches after 25 to 37 seconds. Wheat speeds it up. |
| **Wood Cutter** | Breaks the wooden block in front of it while it has a redstone signal. Hurts anything standing there. |
| **Mob Radar** | Counts one kind of mob within a radius and outputs the number as a redstone signal. |
| **Conveyor Belt** | Moves items, mobs and players. A redstone signal stops it. |
| **Sprinkler** | Waters farmland and puts out fires in an area 15 blocks ahead and about 21 wide. Every redstone pulse turns it a quarter. |
| **Chalkboard** | Right-click two points with Chalk to draw a line. Sneak and right-click to wipe it. |

### Stone Cutter

![The Stone Cutter screen with its 5 by 5 grid](docs/images/stone-cutter.png)

The mod **removes** these recipes from the normal crafting table, they only work in the Stone Cutter:

- stone slabs of every type and cobblestone walls;
- sandstone, stone bricks and nether brick blocks;
- cobblestone, brick, stone brick and quartz stairs.

### Fragmentizer

![The Fragmentizer grinding stone into cobblestone](docs/images/fragmentizer.png)

| Input | Output | | Input | Output |
| --- | --- | --- | --- | --- |
| Stone | Cobblestone | | Glowstone | 4 Glowstone Dust |
| Cobblestone | Sand | | Gravel | Flint |
| Glass (also stained) | Sand | | Ice | Snowball |
| Block of Quartz | 4 Nether Quartz | | Sugar Canes | 3 Sugar |
| Bricks | 4 Brick | | Bone | 6 Bone Meal |
| Wool | 4 String | | Blaze Rod | 4 Blaze Powder |

### Mob Radar

![The Mob Radar screen set to pigs](docs/images/mob-radar.png)

Detects cows, pigs, sheep, players, zombies, creepers, spiders, skeletons, blazes or endermen. On **High** the signal strength equals the number of mobs, on **Low** it is 15 minus that number. Type a radius and press **Set** to apply it.

### Conveyor Belt and Sprinkler

![Chalk Bricks, a Chalkboard and a row of Conveyor Belts](docs/images/conveyor-belt.png)

![A Sprinkler watering farmland](docs/images/sprinkler.png)

## Tools and other items

| Item | What it does |
| --- | --- |
| **Filter** | Right-click gravel to get sand and flint, or clay with water above it to get sand and a 1 in 3 chance of a gold nugget. 25 uses. |
| **Bomb** | Throw it, it explodes after 2.5 seconds. |
| **Checker** | Shows the name and metadata of a block, for debugging. |
| **Shopping Cart** | Place it on the ground, right-click to get in and drive it with the movement keys. |
| **Chalk** | Generates in the stone of ocean biomes. |

## Crafting recipes

Each row of the grid is separated by a `/`, and `·` is an empty slot.

| Result | Grid | Ingredients |
| --- | --- | --- |
| Stone Cutter | `CC / CC` | C cobblestone |
| Fragmentizer | `CCC / CSC / PSP` | C cobblestone, S Stone Cutter, P piston |
| Egg Incubator | `GGG / CWC / CCC` | G glass, C cobblestone, W wheat |
| Wood Cutter | `FFF / CAC / CRC` | F flint, C cobblestone, A iron axe, R redstone |
| Mob Radar | `·P· / CDC / CRC` | P compass, C cobblestone, D diamond, R redstone |
| 6 Conveyor Belts | `CIC` | C cobblestone, I iron ingot |
| Sprinkler | `·G· / ·IL / CRC` | G gold ingot, I iron ingot, L lapis lazuli, C cobblestone, R redstone |
| Chalkboard | `SSS / SCS / SSS` | S stick, C stained clay |
| Shopping Cart | `S·T / SSS / I·I` | S string, T stick, I iron ingot |
| Filter | `P·P / ·W·` | P planks, W wool |
| Bomb | `S / G` | S string, G gunpowder |
| Checker | `RI· / CGC / CRC` | R redstone, I iron ingot, C cobblestone, G glass |

The mod also adds recipes for some vanilla items:

| Result | Grid | Ingredients |
| --- | --- | --- |
| Saddle | `·L· / L·L / I·I` | L leather, I iron ingot |
| Cobweb | `S·S / ·S· / S·S` | S string |
| Obsidian | shapeless | lava bucket, water bucket |
| Moss Stone | shapeless | cobblestone, vines |
| 2 Bones | shapeless | raw chicken |
| Ice | shapeless | snowball, water bucket |

Every recipe in these two tables can be switched off in `config/craftus-machinilorum.cfg`, which is created the first time the game starts.

## Building

You need an internet connection and any JDK from version 17 up to start Gradle. Gradle downloads the other Java versions it needs by itself.

```sh
./gradlew build
```

The first build takes a few minutes because it downloads and decompiles Minecraft. The mod ends up in `build/libs/craftus-machinilorum-<version>.jar`. The `-dev` jar next to it is for development only.

| Command | What it does |
| --- | --- |
| `./gradlew runClient` | Starts the game with the mod, also on Apple Silicon. |
| `./gradlew runServer` | Starts a dedicated server with the mod. Asks you to accept the Minecraft EULA the first time. |

Render Player API is loaded from `lib` for both commands, so leave it out of `run/mods`: a second copy crashes the game.

The build uses [RetroFuturaGradle](https://github.com/GTNewHorizons/RetroFuturaGradle), a maintained replacement for the original ForgeGradle 1.2.

## Known limitations

- A Chalkboard holds one line, and other players only see it after the chunk is loaded again.
- <kbd>Esc</kbd> does not close the Mob Radar screen, use the **Close** button.
- The Conveyor Belt has six rotations, but only the first four work. In the other two it moves nothing and is drawn in the wrong place. Keep rotating to get back.
- The Shopping Cart cannot store items, even though its description says so.

## License

[Apache License 2.0](LICENSE). Created by Trevi Awater (Dalthow Game Studios).
