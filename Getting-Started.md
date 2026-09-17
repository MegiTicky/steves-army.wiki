[Home](Home) | [Previous](Overview) | [Next](Entities-and-Items)

# Getting Started

## Requirements

- **Minecraft 1.20.1**
- **Forge 47.4.0** or newer in the 47.x range
- The mod JAR in your `mods` folder.

The mod runs fine with no other mods installed. If you want soldiers to carry
firearms, install **TaCZ** (Timeless and Classic Guns, version 1.1.0 or newer) or
**Point Blank** (Vic's Point Blank, version 1.7.0 or newer). Valkyrien Skies 2,
Create, PlayerRevive, Yes Steve Model, and LesRaisins Tactical Equipments are all
optional and light up specific features when present.

## Install

1. Install Forge 47.4.0+ for Minecraft 1.20.1.
2. Place the Steve's Army JAR (and TaCZ, if you want guns) into your `mods` folder.
3. Launch the game.

## Getting your first soldier

There are several ways to get a friendly soldier:

### 1. Recruit Item

- Find the **Recruit Item** in the "Steve's Army" creative tab (or grab it in creative).
- **Right-click** a block surface (a block face) with the item.
- A soldier spawns at that position and is automatically **owned by you**.
- The item is consumed (each Recruit Item stacks to 16).
- A chat message confirms: *"Recruited soldier (N total)"*.

### 2. Soldier Spawn Eggs

Multiple spawn eggs are available for different soldier types:

| Spawn Egg | Registry name | Role produced |
|-----------|---------------|---------------|
| Rifleman Spawn Egg | `steves_army:soldier_spawn_egg` | Rifleman |
| Machine Gunner Spawn Egg | `steves_army:machine_gunner_spawn_egg` | Machine Gunner |
| Support Spawn Egg | `steves_army:support_spawn_egg` | Support |
| Garrison Spawn Egg | `steves_army:garrison_spawn_egg` | Garrison |
| Team Garrison Spawn Egg | `steves_army:team_garrison_spawn_egg` | Team Garrison |
| Vehicle Crew Spawn Egg | `steves_army:vehicle_crew_spawn_egg` | Vehicle Crew |
| Anti-Tank Spawn Egg | `steves_army:anti_tank_spawn_egg` | Anti-Tank |
| Enemy Soldier Spawn Egg | `steves_army:enemy_soldier_spawn_egg` | Enemy Soldier |
| Enemy Vehicle Crew Spawn Egg | `steves_army:enemy_vehicle_crew_spawn_egg` | Enemy Vehicle Crew |
| Enemy Anti-Tank Spawn Egg | `steves_army:enemy_anti_tank_spawn_egg` | Enemy Anti-Tank (auto-equipped with an RPG when TaCZ is present) |
| Target Spawn Egg | `steves_army:target_spawn_egg` | Target Dummy |

All spawn eggs are in the "Steve's Army" creative tab. Right-click a block to spawn.
The egg is consumed unless you are in Creative mode.

### 3. Role conversion

You can also convert an existing soldier's role by opening its inventory screen (`K`
→ chest icon) and picking a role from the **role dropdown** at the top (Rifleman,
MG, Support, Garrison, Crew, Anti-Tank). Conversion preserves inventory, owner,
squad, mode, and team state. Crew conversion requires Valkyrien Skies.

> Note: Recruiting through the recruit item or spawn egg automatically creates a squad
> for you if you don't have one, and assigns the new soldier to your currently selected
> fire team (default Alpha).

## What happens when a soldier spawns

- The soldier is assigned to a **friendly scoreboard team** named
  `steves_army_friendly_<yourUUID>` (or to your real scoreboard team if you are on one).
- The soldier receives the **Glowing** effect (infinite) so you can see it through walls.
- The soldier gets an **auto-generated name** (rank + last name, e.g. "Sgt. Miller").
  Names try to be unique per owner.
- The soldier is registered so it can be **recalled across dimensions** later.

## Basic workflow

1. **Recruit** soldiers (Recruit Item or spawn egg).
2. **Equip** them: shift + right-click a soldier to open its inventory, or open the
   Squad Command screen (`K`) and click the chest icon (within 20 blocks).
3. Give the soldier a **gun** (TaCZ weapon) in its main-hand slot and **ammo** in the
   general slots. Give it **armor** in the armor slots.
4. **Command** them with the ping wheel (hold middle mouse) or the formation wheel (`G`).
5. Watch them take cover, suppress, and fight.

## Additional items

- **Surgical Knife** (`steves_army:surgical_knife`) — Right-click a soldier to open the
  YSM model picker (requires Yes Steve Model). Shift + right-click to disable the
  soldier's custom model.
- **Skin Knife** (`steves_army:skin_knife`) — Right-click a soldier to open the skin
  picker (custom textures from `<game dir>/stevesarmy/skins/`); shift + right-click
  to cycle skins.
- **Command Stick** (`steves_army:command_stick`) — Select and reposition your owned
  garrison soldiers. Right-click to select a garrison in your view; shift + right-click
  to move selected garrisons to a pointed location. Works within 64 blocks.
- **Crew Assign Stick** (`steves_army:crew_assign_stick`) — Select owned vehicle crew
  soldiers and seat them on a ship (shift + right-click a ship block).
- **Creative Command Stick** (`steves_army:creative_command_stick`) — Debug command tool
  for broader soldier selection and commands.

## Without TaCZ / Point Blank

If neither TaCZ nor Point Blank is installed, soldiers have no firearms. Their combat
goal falls back to **melee** behavior: `hasGun=false`, melee range 3.0 blocks, attack
damage 3.0. Everything else (cover, suppression, grenades, squad commands) still works.

## Multiplayer note

Commands (`/stevesarmy*`) require permission level 2 (operator). Recruiting and all
normal gameplay actions work for any player.

## Next steps

- [Entities and Items](Entities-and-Items) — soldier inventory layout and item details
- [Controls](Controls) — full controls
- [Ping System](Ping-System) — how to command your squad
