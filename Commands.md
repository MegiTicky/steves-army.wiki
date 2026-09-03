[Home](Home) | [Previous](Configuration) | [Next](FAQ)

# Commands

All commands require **permission level 2** (operator). They are for administration,
debugging, and transport management.

## `/stevesarmy`

Main command with a help text and a debug shortcut.

| Subcommand | Description |
|------------|-------------|
| *(none)* | Prints command help listing `/stevesarmy debug` and `/stevesarmy_debug`. |
| `debug` | Shortcut that enables debug mode: sets combat debug overlay to **minimal**, shows soldier cover and peek candidates, enables visualization, and enables cover debug logging. Redirects to `/stevesarmy_debug all` behavior. |
| `spawn <type> ...` | Spawn soldiers, machine gunners, garrisons, or enemies. See [Spawn](#stevesarmy-spawn) below. |
| `grenade <soldier> <target>` | Force a safe grenade throw from a soldier at a living target; reports the reason if blocked. See [Grenade](#stevesarmy-grenade). |
| `loadout save <rifleman>` | Export a soldier's inventory as SNBT for use as a spawn `loadout`. See [Loadout](#stevesarmy-loadout). |

Example: `/stevesarmy debug`

## `/stevesarmy spawn`

Spawns Steve's Army entities. The command is also available as `/steves_army spawn`.

| Subcommand | Description |
|------------|-------------|
| `rifleman <owner> [squad <callsign>] <position> [yaw] [pitch] [loadout]` | Spawn a regular soldier owned by the given player. |
| `machine_gunner <owner> [squad <callsign>] <position> [yaw] [pitch] [loadout]` | Spawn a machine gunner owned by the given player. |
| `garrison <owner> [squad <callsign>] <position> [yaw] [pitch] [loadout]` | Spawn a garrison (stationary fire team) owned by the given player. |
| `team_garrison <team> [squad <callsign>] <position> [yaw] [pitch] [loadout]` | Spawn a team garrison for a named scoreboard team (no player owner). |
| `enemy [squad <callsign>] <position> [yaw] [pitch] [loadout]` | Spawn an enemy soldier (no owner). |

Arguments:

- `<owner>` — player selector (name or `@p`, `@a`, etc.). The soldier is assigned to this
  player's squad and current fire team.
- `<team>` — scoreboard team name (`StringArgumentType.word()`), used only by `team_garrison`.
- `<position>` — `x y z` coordinates (world or relative `~ ~ ~`).
- `[yaw]` — horizontal facing in degrees (default `0.0`).
- `[pitch]` — vertical facing in degrees (default `0.0`).
- `[loadout]` — optional SNBT compound tag containing an `Items` list (see
  [Loadout](#stevesarmy-loadout) below). If omitted, the entity spawns with an empty inventory.
- `[squad <callsign>]` — optional named squad assignment. Use `squad -` to skip
  squad assignment.

Examples:

```
/stevesarmy spawn rifleman Steve 100 64 100
/stevesarmy spawn rifleman @p ~ ~1 ~ 90 0
/stevesarmy spawn machine_gunner @p 100 64 100 180 0
/stevesarmy spawn enemy ~ ~ ~ 0 0 {Items:[{Slot:5,id:"tacz:ak47",Count:1b}]}
/stevesarmy spawn team_garrison blue 100 64 100
```

A successfully spawned entity reports its UUID, owner, and loadout status in chat.

## `/stevesarmy squad`

Manage squads and issue orders by callsign. Callsigns are persistent named squad
identifiers. They must start with a lowercase letter, may contain lowercase
letters, digits, underscores, or hyphens, and may be at most 16 characters.
Lookup is normalized to lowercase; the display form may preserve entered casing.

### Squad management

| Subcommand | Description |
|------------|-------------|
| `squad create <callsign>` | Create a squad owned by the command sender. |
| `squad create <callsign> <owner>` | Create a squad for a specific player. |
| `squad create <callsign> team <team>` | Create a scoreboard-team squad. |
| `squad create <callsign> enemy` | Create an enemy squad. |
| `squad list` | List existing squads. |
| `squad info <callsign>` | Show squad details. |
| `squad disband <callsign>` | Disband a squad by callsign. |

### Squad orders

| Subcommand | Description |
|------------|-------------|
| `squad order <callsign> goto <pos>` | Move the squad to a position and hold there. |
| `squad order <callsign> go_to <pos>` | Alias for `goto`. |
| `squad order <callsign> send <pos>` | Send the nearest available soldier to a position. |
| `squad order <callsign> attack <pos>` | Attack and advance on a position. |
| `squad order <callsign> threat <pos>` | Mark a threat direction. |
| `squad order <callsign> suppress <pos>` | Order suppressive fire on an area. |
| `squad order <callsign> hold [pos]` | Hold current positions or a specified position. |
| `squad order <callsign> follow [player]` | Switch to FOLLOW, optionally targeting a player. |

Example: `/stevesarmy squad order alpha attack 100 64 100`

## `/stevesarmy grenade`

| Subcommand | Description |
|------------|-------------|
| `grenade <soldier> <target>` | Force the soldier to attempt a safe grenade throw at a living target. If the throw is blocked (no grenade, wrong range, no line of sight, etc.), a failure message explains why. |

Example: `/stevesarmy grenade @e[type=steves_army:soldier,limit=1] @p`

## `/stevesarmy loadout`

| Subcommand | Description |
|------------|-------------|
| `loadout save <rifleman>` | Export the soldier's inventory as an SNBT compound tag and show a clickable **\[Copy loadout NBT\]** button. The exported value contains only the soldier inventory item data and is portable across worlds/saves with matching items. |

The exported tag can be pasted directly into any `spawn` subcommand's `[loadout]` argument. The loadout
format is an `Items` list of item NBT, each entry with a `Slot` int plus standard item data (`id`,
`Count`, optional `tag`). Slots follow the soldier inventory layout:

| Slots | Contents |
|-------|----------|
| `0`–`3` | Armor: head, chest, legs, feet |
| `4` | Offhand — **not persisted** (moved to a general slot on load) |
| `5` | Main hand — guns only |
| `6`–`25` | General slots (ammo, healing items, extra gear) |

Example: `/stevesarmy loadout save @e[type=steves_army:soldier,limit=1]`

## `/stevesarmy transport`

VS2/Create ship transport management.

| Subcommand | Description |
|------------|-------------|
| `inspect <shipBlockPos>` | Inspect a ship at a block position; lists seats (block seats and SeatEntities), their world positions, and passenger counts. |
| `seat <soldier> <seatBlockPos>` | Seat a specific soldier onto a Create seat at the given position. Dismounts the soldier first if already riding, stops AI movement, and mounts it. |
| `status <soldier>` | Show a soldier's transport status: position, passenger state, vehicle/ship info, seat world position, bounding box. |
| `release <soldier>` | Release a soldier from transport: dismounts it and clears its transport/ship-dragging state. |

Example: `/stevesarmy transport seat @e[type=steves_army:soldier,limit=1] 100 64 100`

## `/stevesarmy_debug`

Powerful debug/analysis command. Help prints on bare execution. Permission level 2.

### Master toggles

| Subcommand | Description |
|------------|-------------|
| `all` | Enable ALL debug: combat overlay (verbose), soldier cover + peek visualization, all log categories. |
| `none` | Disable ALL debug. |

### `metrics`

| Subcommand | Description |
|------------|-------------|
| `metrics` | Show performance counters report. |
| `metrics on` / `off` | Enable/disable collecting performance counters. |
| `metrics reset` | Reset counters. |

### `log` (toggle logging)

| Subcommand | Description |
|------------|-------------|
| `log cover [on\|off]` | Cover behavior logging. |
| `log coverscore [on\|off]` | Verbose per-candidate cover scoring traces. |
| `log coverperf [on\|off]` | Compact cover search/path timing summaries. |
| `log attack [on\|off]` | Attack phase logging. |
| `log rotation [on\|off]` | Trace yaw writers for the nearest soldier. |
| `log peek [on\|off]` | Trace peek/suppression decisions for the nearest soldier. |
| `log damage [on\|off]` | Damage + gun integration logging. |
| `log suppression [on\|off]` | Suppression and incoming-fire logging. |
| `log spacing [on\|off]` | Formation spacing logging. |
| `log holerescue [on\|off]` | Hole-rescue diagnostics. |

### `render` (world/overlay visualization)

| Subcommand | Description |
|------------|-------------|
| `render soldiers` | Toggle soldier cover visualization lines/labels. |
| `render fireteam_suppression` | Toggle per-fire-team suppression indicators. |
| `render peekcandidates` | Toggle peek candidate boxes/LOS rays. |
| `render rays` | Toggle cover raycast visualization. |
| `render solid` | Toggle solid block visualization. |
| `render coverpoints` | Toggle cover point visualization. |
| `render mode [off\|minimal\|verbose]` | Combat detection overlay mode. |
| `render untargeted [count]` | Show/set max untargeted targets to render (0–10). |
| `render spacing` | Toggle formation spacing offset visualization. |
| `render status` | Show current render settings. |

### `info` (one-time readouts)

| Subcommand | Description |
|------------|-------------|
| `info state` | Cover state + movement for nearby soldiers. |
| `info threats` | Threat direction analysis. |
| `info reservations` | Cover reservations. |
| `info suppression` | Suppression levels. |
| `info intel` | Squad threat intel (shared enemy positions) + suppression assignments. |
| `info scan [radius]` | Scan for cover points around you (radius 1–20, default 10). |
| `info target [entity]` | Scan cover with a threat entity (auto-targets nearest TargetEntity if none given). |
| `info best [radius]` | Find best cover point (default 12). |
| `info debug <x> <y> <z>` | Debug a specific position (needs a threat set via `info target`). |

### `control` (soldier instructions)

| Subcommand | Description |
|------------|-------------|
| `control peek` | Force the nearest in-cover soldier to peek. |
| `control reposition` | Force the nearest in-cover soldier to abandon cover. |
| `control teleport_mode [on\|off]` | Toggle teleport-only movement mode. |
| `control pose` / `pose status` | Show pose state. |
| `control pose lowcrouch` / `stand` | Force pose. |
| `control pose noai` | Toggle AI off for nearest soldier. |
| `control pose config` / `set <param> <value>` / `reset` | Tune low-crouch config. |

### `status`

| Subcommand | Description |
|------------|-------------|
| `status` | Show all current debug toggle states. |

## Related

- `command/StevesArmyCommand.java`
- `command/CombatDebugCommand.java`
- `command/TransportCommand.java`
- Also see `04-controls.md` for the `H` key (quick player debug printout).

---

[Home](Home) | [Previous](Configuration) | [Next](FAQ)

