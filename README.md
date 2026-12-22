# BotInventory

[![Release](https://img.shields.io/github/v/release/CodeW4VE/BotInventory-Carpet?label=release)](https://github.com/CodeW4VE/BotInventory-Carpet/releases)
![Minecraft](https://img.shields.io/badge/minecraft-26.2%20to%2026.3-62B47A)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A [Fabric Carpet](https://modrinth.com/mod/carpet) addon to view and edit the inventory and ender chest of a fake player, by right click or by command. Real and offline players can be allowed too.

![Right clicking a bot opens its inventory. Shift clicking the chestplate takes it off the bot](docs/img/botinventory.gif)

*Right click a bot to open its inventory, armor and offhand included. Here the chestplate is taken from it.*

## Features

- Covers the 36 main slots, the four armor slots and the offhand.
- Opens with a right click, or with `/player <name> view inventory` and `/player <name> view enderchest`.
- Also opens the ender chest:

  ![The ender chest of a bot](docs/img/enderchest.jpg)

- Optional access to real players, and to saved inventories while a player is offline.
- Offline edits are saved as they are made. Position, dimension, health and the rest of the player data are kept.
- Only one person can have an offline inventory open. The session closes if the player logs in, or if the data on disk changes.
- Server-side only. Players install nothing.

## Installation

Download the jar matching your Minecraft version from [GitHub Releases](https://github.com/CodeW4VE/BotInventory-Carpet/releases) or [Modrinth](https://modrinth.com/mod/botinventory-carpet-w4ve).

| Minecraft | Java | Fabric Loader | Carpet |
| --- | --- | --- | --- |
| 26.2 | 25 | 0.19.5 or newer | 26.2 |
| 26.3 | 25 | 0.19.5 or newer | 26.3 |

Install the jar and [Fabric Carpet](https://modrinth.com/mod/carpet) on the server. Clients need no extra mod. [sgui](https://github.com/Patbox/sgui) is bundled.

## Configuration

Use `/carpet <rule> <value>` for the current session or `/carpet setDefault <rule> <value>` to retain the rule across restarts.

| Rule | Default | Access controlled |
| --- | --- | --- |
| `viewFakePlayerInventoryRightClick` | `false` | Right click on fake players |
| `viewPlayerInventoryCommand` | `false` | Inventory command |
| `viewPlayerEnderchestCommand` | `false` | Ender chest command |
| `viewOfflinePlayerInventory` | `false` | Saved inventories of offline players |
| `viewRealPlayerInventory` | `true` | Real players instead of only Carpet bots |

Values: `true` for everyone, `false` to disable, `ops` for operator level 2 or higher, or a level from `0` to `4`. Offline and real player access also require the relevant inventory or ender chest command rule.

```
/carpet setDefault viewFakePlayerInventoryRightClick ops
/carpet setDefault viewPlayerInventoryCommand ops
/carpet setDefault viewPlayerEnderchestCommand ops
/carpet setDefault viewOfflinePlayerInventory ops
```

To update, stop the server and replace the jar. The world, player data and Carpet configuration stay as they are.

<!-- modrinth:end -->

## Building

Requires JDK 25. The wrapper downloads Gradle automatically.

```
python3 tools/multiversion.py
```

Both supported jars are written to `build/multiversion/`. Tagged releases publish the jars to GitHub and Modrinth.

## License

[MIT](LICENSE) © froyln.
