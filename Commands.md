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

Example: `/stevesarmy debug`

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

