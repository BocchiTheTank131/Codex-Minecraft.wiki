# In-Game Console Commands

> Command syntax, cheats permissions, relative coordinates, and reference.

## The Command Console

Press **`/`** during gameplay to open the command input terminal. Privileged commands require **Cheats: Enabled** in world settings; `/help` and `/seed` do not. The standalone demo disallows privileged commands.

* **Autocomplete (`Tab`)**: Cycles through matching command suggestions and argument keywords.
* **History (`Up` / `Down`)**: Recalls up to 100 recent session commands.
* **Relative Coordinates (`~`)**: Use `~` for current position (e.g. `~ ~5 ~` places 5 blocks above player).

## Complete Command Reference (12 Registered Commands)

| Command Syntax | Cheats Req | Description & Parameters | Example Usage |
|---|---|---|---|
| `/help [command]` | No | Displays available commands or usage for a specific command. | `/help give` |
| `/seed` | No | Outputs the numeric world generation seed. | `/seed` |
| `/gamemode <survival\|creative\|spectator>` | **Yes** | Switches active player game mode (use the complete mode names). | `/gamemode creative` |
| `/time <set <day\|noon\|night\|midnight\|sec>\|add <sec>>` | **Yes** | Sets or advances the 1,200s day/night world clock. | `/time set noon` |
| `/weather <clear\|rain\|thunder> [seconds]` | **Yes** | Changes weather pattern for up to 86,400 seconds. | `/weather thunder 300` |
| `/weather query` | **Yes** | Displays active weather state and remaining duration. | `/weather query` |
| `/give [@s] <item> [count]` | **Yes** | Grants items (1 to 2,304 count). Respects stack limits. | `/give @s diamond_sword 1` |
| `/clear [item] [count]` | **Yes** | Clears player inventory or specified item quantity. | `/clear cobblestone 64` |
| `/tp <x> <y> <z>` | **Yes** | Teleports player to absolute or relative coordinates. | `/tp ~ 10 ~` |
| `/kill [@s]` | **Yes** | Slays player entity (bypasses Creative invulnerability). | `/kill` |
| `/summon <mob> [x y z]` | **Yes** | Spawns mob entity at coordinates or 3 blocks along aim. | `/summon HitoriGotoh` |
| `/summon lightning_bolt [x y z]`| **Yes** | Strikes a lightning bolt at target loaded coordinates. | `/summon lightning_bolt ~ ~ ~` |
| `/setblock <x> <y> <z> <block>` | **Yes** | Replaces a single block in a loaded chunk. | `/setblock ~ ~-1 ~ stone_bricks` |
| `/fill <x1> <y1> <z1> <x2> <y2> <z2> <block>` | **Yes** | Fills an inclusive region (capped at 4,096 blocks). | `/fill ~-2 ~-1 ~-2 ~2 ~-1 ~2 glass` |

## Related Pages

- [Controls](Controls)
- [Game Modes](Game-Modes)
- [Settings](Settings)

← [Inventory and QoL](Inventory-and-QoL) • [Wiki Home](Home) • [Developer Guide](Developer-Guide) →



## Sources and scope

[src/CommandSystem.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/CommandSystem.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
