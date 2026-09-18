[Home](Home) | [Previous](Configuration) | [Next](Garrison-and-Defense)

# Commands

All commands require **permission level 2** (operator). They are for administration,
debugging, and transport management. Both `/stevesarmy` and `/steves_army` are
registered as command roots.

## `/stevesarmy`

Main command with help text, spawning, grenades, loadouts, and a debug shortcut.

| Subcommand | Description |
|------------|-------------|
| *(none)* | Prints command help listing all available subcommands. |
| `debug` | Shortcut that enables debug mode: sets combat debug overlay to **minimal**, shows soldier cover and peek candidates, enables visualization, and enables cover debug logging. |
| `grenade <soldier> <target>` | Force a grenade throw from the soldier at the target. Reports the result (success or the reason the throw was blocked). Checks soldier type, target validity, grenade availability, range, safety, trajectory, and tactical eligibility. |
| `loadout save <soldier>` | Copy a soldier's inventory loadout as SNBT. Prints a click-to-copy chat button with the portable inventory NBT (items only). The argument accepts any soldier entity. |
| `spawn rifleman <owner> [squad <callsign>] <position> [yaw] [pitch] [loadout_nbt]` | Spawn an owned rifleman at the given coordinates. Optional squad assignment, yaw, pitch, and loadout NBT. Use `squad -` for no squad. |
| `spawn machine_gunner <owner> [squad <callsign>] <position> [yaw] [pitch] [loadout_nbt]` | Spawn an owned machine gunner. |
| `spawn support <owner> [squad <callsign>] <position> [yaw] [pitch] [loadout_nbt]` | Spawn an owned support soldier. |
| `spawn garrison <owner> [squad <callsign>] <position> [yaw] [pitch] [loadout_nbt]` | Spawn an owned garrison soldier. |
| `spawn anti_tank <owner> [squad <callsign>] <position> [yaw] [pitch] [loadout_nbt]` | Spawn an owned anti-tank soldier. |
| `spawn vehicle_crew <owner> [squad <callsign>] <position> [yaw] [pitch] [loadout_nbt]` | Spawn an owned vehicle crew soldier. |
| `spawn team_garrison <team> [squad <callsign>] <position> [yaw] [pitch] [loadout_nbt]` | Spawn a team garrison for the given scoreboard team name. No player owner. |
| `spawn enemy [squad <callsign>] <position> [yaw] [pitch] [loadout_nbt]` | Spawn an enemy soldier. No owner required. |
| `spawn enemy anti_tank <position> [yaw] [pitch] [loadout_nbt]` | Spawn an enemy anti-tank soldier. No owner required. |
| `spawn enemy vehicle_crew <position> [yaw] [pitch] [loadout_nbt]` | Spawn an enemy vehicle crew soldier. No owner required. |

Enemy anti-tank spawn eggs auto-equip a `tacz:rpg7` launcher plus an AK47 sidearm
when TaCZ is present.

Positional coordinates use Minecraft command vector syntax (e.g. `100 64 100`).
Yaw and pitch default to 0.0 if omitted. Loadout NBT is optional and validated
before application. The optional `squad <callsign>` parameter assigns the spawned
soldier to a named squad. Use `squad -` to skip squad assignment.

Examples:
- `/stevesarmy spawn rifleman @s ~ ~1 ~`
- `/stevesarmy spawn rifleman @s squad alpha ~ ~1 ~`

## `/stevesarmy squad`

Squad management and order commands. A **callsign** is a named squad identifier
used by these commands.

### Callsign format

- First character must be a **lowercase letter** (`a-z`).
- Remaining characters may be lowercase letters, digits, underscores, or hyphens.
- Maximum **16 characters**.
- Callsigns are normalized to lowercase for lookup; the original casing is preserved
  for display.
- Examples: `alpha`, `first-platoon`, `team_delta`, `a1`

### Squad management

| Subcommand | Description |
|------------|-------------|
| `squad create <callsign>` | Create a new squad with the given callsign, owned by the command sender. |
| `squad create <callsign> <owner>` | Create a squad for a specific player. |
| `squad create <callsign> team <team>` | Create a squad associated with a scoreboard team. |
| `squad create <callsign> enemy` | Create an enemy squad. |
| `squad list` | List all existing squads with their callsigns, leaders, and member counts. |
| `squad info <callsign>` | Show details of a squad: leader, members, mode, formation, callsign. |
| `squad disband <callsign>` | Disband a squad by callsign, removing all members. |

Examples:
- `/stevesarmy squad create alpha`
- `/stevesarmy squad info alpha`
- `/stevesarmy squad disband alpha`

### Squad orders

Issue structured orders to a named squad by callsign. These use the same order
types as the ping wheel but target a specific callsign.

| Subcommand | Description |
|------------|-------------|
| `squad order <callsign> goto <pos>` | Order the squad to move to a position and hold there. |
| `squad order <callsign> go_to <pos>` | Alias for `goto`. |
| `squad order <callsign> send <pos>` | Send the nearest available soldier to the position. |
| `squad order <callsign> attack <pos>` | Order the squad to attack and advance on the position. |
| `squad order <callsign> threat <pos>` | Mark a threat direction for the squad. |
| `squad order <callsign> suppress <pos>` | Order suppressive fire on an area. |
| `squad order <callsign> hold` | Order the squad to hold their current positions. |
| `squad order <callsign> hold <pos>` | Order the squad to hold at a specific position. |
| `squad order <callsign> follow` | Switch the squad to FOLLOW mode. |
| `squad order <callsign> follow <player>` | Order the squad to follow a specific player. |

Examples:
- `/stevesarmy squad order alpha attack 100 64 100`
- `/stevesarmy squad order alpha hold`
- `/stevesarmy squad order alpha follow @s`

## `/stevesarmy transport`

VS2/Create ship transport management.

| Subcommand | Description |
|------------|-------------|
| `inspect <shipBlockPos>` | Inspect a ship at a block position; lists seats (block seats and SeatEntities), their world positions, passenger counts, and ship ID. |
| `seat <soldier> <seatBlockPos>` | Seat a specific soldier onto a Create seat at the given position. Dismounts the soldier first if already riding, stops AI movement, and mounts it. |
| `status <soldier>` | Show a soldier's transport status: position, passenger state, vehicle/ship info, seat world position, bounding box. |
| `release <soldier>` | Release a soldier from transport: dismounts it and clears its transport/ship-dragging state. |

Example: `/stevesarmy transport seat @e[type=steves_army:soldier,limit=1] 100 64 100`

## `/stevesarmy_debug`

Powerful debug/analysis command. Help prints on bare execution. Permission level 2.

### Master toggles

| Subcommand | Description |
|------------|-------------|
| `all` | Enable ALL debug: combat overlay (verbose), soldier cover + peek visualization, machine-gunner visualization, all log categories. |
| `none` | Disable ALL debug. |
| `status` | Show all current debug toggle states. |
| `armor off\|minimal\|verbose` | Armor-doctrine debug: armor hunters, vehicle contacts, doctrine branch (verbose adds the debug renderer). |
| `suppressping on\|off` | Suppress-area ping reliability logging. |
| `skins reload` | Reload soldier skins from `<game dir>/stevesarmy/skins/*.png`. |
| `sidearm on\|off` | Sidearm debug overlay: swap state, restore blockers for nearby soldiers. |

### `mg evaluate`

| Subcommand | Description |
|------------|-------------|
| `mg evaluate` | Evaluate the machine-gunner firing-position pipeline (read-only) for the nearest machine gunner within 32 blocks. |
| `mg evaluate <entity>` | Evaluate the pipeline for a specific machine gunner entity. Reports cover state, suppression, targets, candidates, and the selected position. |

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
| `log grenade [on\|off]` | Grenade decisions, target state, intel, safety, and throws. |
| `log firing [on\|off]` | Dynamic firing gate: personalities, burst pacing, suppression aim, miss streaks. |
| `log rotation [on\|off]` | Trace yaw writers for the nearest soldier (requires nearby soldier). |
| `log peek [on\|off]` | Trace peek/suppression decisions for the nearest soldier. |
| `log damage [on\|off]` | Damage + gun integration logging. |
| `log suppression [on\|off]` | Suppression and incoming-fire logging. |
| `log spacing [on\|off]` | Formation spacing logging. |
| `log holerescue [on\|off]` | Hole-rescue diagnostics. |

### `render` (world/overlay visualization)

| Subcommand | Description |
|------------|-------------|
| `render soldiers` | Toggle soldier cover visualization lines/labels. |
| `render crew [off\|minimal\|verbose]` | Toggle vehicle-crew debug (seat/station selection, station gunner state). |
| `render mg` | Toggle machine-gunner firing-position visualization. |
| `render mgprotection` | Toggle machine-gunner protection area visualization. |
| `render fireteam_suppression` | Toggle per-team suppression indicators. |
| `render peekcandidates` | Toggle peek candidate boxes/LOS rays. |
| `render rays` | Toggle cover raycast visualization. |
| `render solid` | Toggle solid block visualization. |
| `render coverpoints` | Toggle cover point visualization. |
| `render spacing` | Toggle formation spacing offset visualization. |
| `render mode [off\|minimal\|verbose]` | Combat detection overlay mode. Cycles with no argument. |
| `render untargeted [count]` | Show/set max untargeted targets to render (0–10). |
| `render status` | Show current render settings. |

### `info` (one-time readouts)

| Subcommand | Description |
|------------|-------------|
| `info state` | Cover state + movement for nearby soldiers within 30 blocks. |
| `info threats` | Threat direction analysis for nearby soldiers. |
| `info reservations` | Cover reservations (position, count, total). |
| `info suppression` | Suppression levels for nearby soldiers. |
| `info intel` | Squad threat intel (shared enemy positions) + suppression assignments. |
| `info scan [radius]` | Scan for cover points around you (radius 1–20, default 10). |
| `info target [entity]` | Scan cover with a threat entity (auto-targets nearest TargetEntity if none given). |
| `info best [radius]` | Find best cover point (default 12). Requires a threat set via `info target`. |
| `info debug <x> <y> <z>` | Debug a specific position (requires a threat set via `info target`). |

### `control` (soldier instructions)

| Subcommand | Description |
|------------|-------------|
| `control peek` | Force the nearest in-cover soldier to peek. |
| `control reposition` | Force the nearest in-cover soldier to abandon cover. |
| `control teleport_mode [on\|off]` | Toggle teleport-only movement mode (soldiers teleport instead of walking). |
| `control pose` | Show pose status. |
| `control pose status` | Show pose, low-crouch, and NoAI state for nearby soldiers. |
| `control pose lowcrouch` | Force low-crouch pose on the nearest soldier. |
| `control pose stand` | Force standing pose on the nearest soldier. |
| `control pose noai` | Toggle AI off for the nearest soldier. |
| `control pose config` | Display the current low-crouch PoseConfig report. |
| `control pose set <param> <value>` | Set a pose parameter (float). |
| `control pose reset` | Reset pose configuration to defaults. |

Also see [Controls](Controls) for the `H` key (quick player debug printout).
