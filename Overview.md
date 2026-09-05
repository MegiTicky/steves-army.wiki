[Home](Home) | [Next](Getting-Started)

# Overview

## What is Steve's Army?

Steve's Army is a Minecraft Forge mod (mod id `steves_army`) that adds **AI soldiers**
you can recruit, equip, organize, and command. Soldiers behave like trained infantry:
they detect enemies by line of sight, take cover, suppress enemies, reload, heal, throw
grenades, and follow your orders through a tactical ping system.

## Quick facts

- **Minecraft version:** 1.20.1
- **Mod loader:** Forge (47.4.0 or newer in the 47.x range)
- **Required at runtime:** only Minecraft + Forge. All other mods are optional.
- **Optional integrations:**
  - **TaCZ** (Timeless and Classic Guns) — firearms for soldiers
  - **Point Blank** (Vic's Point Blank) — alternative firearms for soldiers
  - **Valkyrien Skies 2** — soldiers ride ships
  - **Create** — soldiers sit in Create seats (used with VS2 ship transport)
  - **PlayerRevive** — soldiers help revive downed players
  - **Yes Steve Model** (YSM) — custom soldier models and textures
  - **LesRaisins Tactical Equipments** — soldier grenade AI
- **License:** GPL-3.0

## Feature summary

### Squad command
- Recruit and command a squad of AI soldiers.
- Switch between **Follow** and **Hold** modes.
- Order soldiers to attack positions, move to locations, or provide suppressive fire.
- Open soldier inventories to equip weapons, armor, ammunition, and grenades.
- Recall or dismiss individual soldiers.

### Soldier roles
- **Rifleman** — standard infantry soldier (default role).
- **Machine Gunner** — area suppression specialist with longer detection range.
- **Support** — rear-positioned resupply and revival specialist.
- **Garrison** — stationary defender that holds a fixed position and ignores pings.

### Fire teams
- Divide your squad into up to four maneuver fire teams (Alpha, Bravo, Charlie, Delta).
- A dedicated **Garrison** fire team holds defensive soldiers outside the maneuver teams.
- Assign recruits directly to a team.
- Soldiers are distributed intelligently by weapon type and position.
- Issue pings scoped to a specific fire team.

### Smart combat AI
- Soldiers detect enemies by **line of sight only** — no x-ray vision.
- Aim quality governs accuracy and fire rate based on target exposure, movement,
  weapon accuracy, and recoil.
- Target acquisition speed responds to visibility, exposure, movement, and brightness.
- Soldiers reload from their own inventories, preferably from behind cover.
- Soldiers use healing items when injured.
- Machine guns are especially effective at pinning enemies down.
- Soldiers can throw grenades at enemies (with LesRaisins Tactical Equipments).

### Tactical cover system
- Soldiers automatically seek cover when under fire.
- They crouch behind low walls and side-step around full-height cover to peek and shoot.
- Behavior timing is randomized so soldiers do not act like robots.
- Soldiers abandon positions with no viable firing angle and search for better cover.
- Each cover position is reserved for one soldier to prevent crowding.

### Suppression
- Incoming fire suppresses soldiers and reduces their combat effectiveness.
- Heavily suppressed soldiers stay pinned behind cover.
- Order your squad to suppress a last-seen enemy position, or use area suppression to
  deny an entire zone.

### Attack movement
- When ordered to attack, soldiers advance from cover to cover.
- They spread out to avoid clustering and continue moving toward the objective.

### Respawn as a squadmate
- When you die, you automatically respawn as your nearest living squadmate, keeping
  their equipment.

### Valkyrien Skies support
- Soldiers automatically board ships when you do.
- They stay seated while the ship moves and disembark safely.
- They avoid Valkyrien Skies ships while pathfinding and teleport away if entangled.

### Gun compatibility
- Steve's Army supports **TaCZ** (Timeless and Classic Guns) and **Point Blank**
  (Vic's Point Blank) firearms. Soldiers use supported weapons with aiming, recoil,
  magazine management, and manual bolting, while consuming ammunition from their own
  inventories.

### Grenade system
- With **LesRaisins Tactical Equipments** installed, soldiers autonomously throw
  explosive grenades at live or last-known enemy positions, respecting safety margins
  and cooldowns.

### Ping wheel system
- Eight ping types: Go To, Attack, Threat Direction, Suppress Area, Follow, Hold,
  Send, and Location.

## Entities added

| Entity | Registry name | Purpose |
|--------|---------------|---------|
| Rifleman | `steves_army:soldier` | Friendly AI soldier owned by a player |
| Machine Gunner | `steves_army:machine_gunner` | Area suppression specialist |
| Support | `steves_army:support` | Resupply and revival specialist |
| Garrison Soldier | `steves_army:garrison_soldier` | Stationary defensive soldier |
| Team Garrison | `steves_army:team_garrison` | Scoreboard-team-owned garrison |
| Enemy Soldier | `steves_army:enemy_soldier` | Hostile AI soldier that defends its spawn |
| Target | `steves_army:target` | Practice dummy / target entity |
| Resupply Pouch | `steves_army:resupply_pouch` | Homing delivery entity for ammo/healing |

## Items added

| Item | Registry name | Purpose |
|------|---------------|---------|
| Recruit Item | `steves_army:recruit_item` | Right-click a block to recruit a soldier |
| Surgical Knife | `steves_army:surgical_knife` | YSM model customization for soldiers |
| Command Stick | `steves_army:command_stick` | Select and reposition owned garrisons |
| Creative Command Stick | `steves_army:creative_command_stick` | Debug command tool |
| Resupply Pouch | `steves_army:resupply_pouch` | Ammo/healing delivery item |
| Rifleman Spawn Egg | `steves_army:soldier_spawn_egg` | Spawns a rifleman |
| Machine Gunner Spawn Egg | `steves_army:machine_gunner_spawn_egg` | Spawns a machine gunner |
| Support Spawn Egg | `steves_army:support_spawn_egg` | Spawns a support soldier |
| Garrison Spawn Egg | `steves_army:garrison_spawn_egg` | Spawns a garrison soldier |
| Team Garrison Spawn Egg | `steves_army:team_garrison_spawn_egg` | Spawns a team garrison |
| Enemy Soldier Spawn Egg | `steves_army:enemy_soldier_spawn_egg` | Spawns an enemy soldier |
| Target Spawn Egg | `steves_army:target_spawn_egg` | Spawns a practice target dummy |

All items are in the mod's creative tab ("Steve's Army").

## Player-facing keybinds (defaults)

| Action | Default key |
|--------|-------------|
| Ping wheel (hold) | Middle mouse |
| Formation wheel | `G` |
| Squad command screen | `K` |
| Fire team wheel | `P` (also Ctrl + middle mouse) |
| Cycle fire team | `` ` `` (grave accent) |
| Debug info | `H` |

These are configurable in the vanilla Controls options (category "Steve's Army").

## Read more

- [Getting Started](Getting-Started) — installation and first soldier
- [Entities and Items](Entities-and-Items) — entities, items, roles, and soldier inventory details
- [Controls](Controls) — all controls, wheels, and screens
- [Ping System](Ping-System) — every ping type in detail
- [Garrison and Defense](Garrison-and-Defense) — garrison soldiers and defensive positions
