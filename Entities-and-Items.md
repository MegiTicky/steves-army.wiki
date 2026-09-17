[Home](Home) | [Previous](Getting-Started) | [Next](Controls)

# Entities and Items

## Soldier roles

Each soldier has a **role** determined by its entity type (not by the weapon it
carries). Roles are authoritative — a machine gunner carrying a rifle still behaves as
a machine gunner. The six roles are:

| Role | Entity type | Key traits |
|------|-------------|------------|
| **Rifleman** | `steves_army:soldier` | Standard infantry. Follows/holds, covers, fights. |
| **Machine Gunner** | `steves_army:machine_gunner` | Longer detection range, area suppression, protected cover. |
| **Support** | `steves_army:support` | Rear positioning, no peeking, resupply pouches, revival. |
| **Garrison** | `steves_army:garrison_soldier` | Stationary defender, ping-immune, holds spawn post. |
| **Vehicle Crew** | `steves_army:vehicle_crew` | Mans ship seats and Tallyho hull MG/periscope stations. |
| **Anti-Tank** | `steves_army:anti_tank` | Armor hunter: engages enemy-crewed vehicles with a launcher. |

Roles can be converted freely through the **role dropdown** in the inventory screen
(all six roles are offered; Crew conversion requires Valkyrien Skies and Team
Garrisons cannot convert). Conversion preserves inventory, owner, squad, mode, and
team; converting to Garrison forces the GARRISON team + HOLD, converting to Crew
forces HOLD.

See [Garrison and Defense](Garrison-and-Defense) for garrison-specific mechanics and
[Vehicles, Crew, and Armor](Vehicles-Crew-and-Armor) for vehicle crew and anti-tank
doctrine.

## Entities

### Rifleman / Soldier (`steves_army:soldier`)

- **HP:** 20 (10 hearts)
- **Movement speed:** 0.35
- **Armor:** 4 (from attributes)
- **Melee attack damage (fallback):** 3.0
- **Follow range:** 32 blocks
- Owned by a player; persists (`requiresCustomPersistence=true`).
- Cannot be leashed.
- Assigned to a friendly scoreboard team and gets a persistent Glowing effect.
- On death, its owner receives a chat message with the death message.
- Default role: **Rifleman**. Can be converted to other roles via the inventory screen.

### Machine Gunner (`steves_army:machine_gunner`)

- **HP:** 20, same base attributes as the rifleman.
- Dedicated **area suppression** specialist with a longer focused detection range
  (96 blocks by default, configurable via `machineGunnerDetectionDistance`).
- Uses a **weighted squad threat centroid** to determine its suppression center,
  targeting the most pressing squad-wide threat rather than just the nearest enemy.
- Cover evaluation is oriented toward the suppression center.
- Has a **protected cover policy** — the cover system treats the machine gunner as a
  high-priority fire-support role when scoring cover positions.
- To create: Machine Gunner Spawn Egg, `/stevesarmy spawn machine_gunner`, or the
  **MG** role button in the inventory screen.

### Support (`steves_army:support`)

- **HP:** 20, same base attributes.
- **Peeking is disabled** — support soldiers do not peek out from cover.
- Prioritizes **rear positioning** behind the squad.
- **Support duties:**
  - **Revival:** Navigates to downed PlayerRevive players and revives them.
  - **Resupply:** Searches for friendly soldiers or the owner whose ammo or healing
    supply is below configured thresholds, then throws a **resupply pouch** from cover.
    Revive tasks are prioritized over resupply tasks.
- Has a **protected cover policy** (same as machine gunners).
- To create: Support Spawn Egg, `/stevesarmy spawn support`, or the **Support** role
  button in the inventory screen.

### Garrison Soldier (`steves_army:garrison_soldier`)

- **HP:** 20, same base attributes.
- **Stationary defender** owned by a player.
- Starts in **HOLD** mode and auto-establishes a defense position at its spawn point.
- **Ignores all pings** — does not respond to move, attack, hold, or any other order.
- Assigned to the **GARRISON** fire team, not Alpha/Bravo/Charlie/Delta.
- Can use cover and combat like normal soldiers.
- Is persisted and registered for squad ownership.
- To create: Garrison Spawn Egg, `/stevesarmy spawn garrison`, or the **Garrison**
  role button in the inventory screen. See [Garrison and Defense](Garrison-and-Defense).

### Team Garrison (`steves_army:team_garrison`)

- Extends GarrisonEntity — same stationary defender behavior.
- **No player owner.** Belongs to a **scoreboard team** instead.
- Friendly to all members of its scoreboard team.
- **Infinite reserve ammunition** — never runs out of ammo.
- **Ignores all pings** and is not part of any player's squad or recall system.
- Does not appear in the Squad Command screen.
- To create: Team Garrison Spawn Egg or `/stevesarmy spawn team_garrison <team>`.
  See [Garrison and Defense](Garrison-and-Defense).

### Enemy Soldier (`steves_army:enemy_soldier`)

- **HP:** 20, same base attributes as friendly soldiers.
- In `MobCategory.MONSTER`.
- **Auto-joins the shared enemy squad** (leader UUID `00000000-0000-0000-0000-000000000001`).
- Assigned to the `steves_army_enemy` scoreboard team (red).
- **Defends its spawn point:** stays within a 20-block radius of where it spawned,
  wandering back if it goes too far.
- Does **not** use ping guidance (no move-to-ping goal) and does not follow/hold like
  friendly soldiers.
- **Infinite reserve ammo:** enemies refill ammunition every tick (virtual reserve,
  never depletes). Uses TaCZ "dummy ammo" if present.
- Does not attack other enemy soldiers (`canAttack` returns false for them).
- Name tags are hidden from non-friendly players.

#### Equipping an enemy soldier

To give an enemy soldier gear:
1. Hold **nothing** in your main hand.
2. Hold the item to equip in your **offhand** (a TaCZ gun or armor).
3. **Shift + right-click** the enemy soldier.

The item is equipped and consumed (unless you are in Creative). If equipping a gun,
the enemy gets infinite reserve ammo configured automatically. The replaced item is
returned to your inventory (or dropped if full).

> Note: The Equip interaction reads the item from the *offhand* specifically.

### Vehicle Crew (`steves_army:vehicle_crew`)

- **HP:** 20, same base attributes.
- Seeks the nearest free **Create seat** on a VS2 ship (64-block teleport search by
  default) and stays seated, behaving like a normal infantryman only while unseated.
- While seated it mans **Tallyho hull MGs or periscopes** within 16 blocks of its
  seat (if the Tallyho mod is present): direct fire plus suppression of last-known
  positions up to 128 blocks, with limited turret traverse and sustained-fire bloom
  instead of recoil.
- To create: Vehicle Crew Spawn Egg, or the **Crew** entry in the role dropdown
  (requires VS2). Conversion forces HOLD mode. See
  [Vehicles, Crew, and Armor](Vehicles-Crew-and-Armor).

### Anti-Tank Soldier (`steves_army:anti_tank`)

- **HP:** 20, same base attributes.
- The squad's **armor hunter**: only an ANTI-TANK-role soldier *carrying* an AT gun
  (item id containing `rpg`, `rocket`, or `launcher` — e.g. `tacz:rpg7`) is
  designated the hunter. A rifleman who picks up a launcher does not hunt.
- Raises the launcher only during a **vehicle engagement** or a heavy-fire suppress
  ping (shelling the cover around the pinged position); otherwise carries the
  launcher stowed and fights with its normal gun. The launcher is **never fired at
  infantry**.
- Engages enemy-crewed vehicles up to 96 blocks using the normal direct-fire
  pipeline, and keeps a launcher-ammo reserve so rockets are not wasted.
- To create: Anti-Tank Spawn Egg, or the **Anti-Tank** entry in the role dropdown.
  See [Vehicles, Crew, and Armor](Vehicles-Crew-and-Armor).

### Enemy Vehicle Crew / Enemy Anti-Tank

- `steves_army:enemy_vehicle_crew` — hostile crew soldier; seats itself on ships and
  mans stations like the friendly role.
- `steves_army:enemy_anti_tank` — hostile armor hunter; hostile to everything except
  other enemy soldiers. Its spawn egg auto-equips a `tacz:rpg7` launcher plus an
  `ak47` sidearm when TaCZ is present.
- Both have their own spawn eggs and are otherwise subject to the same enemy-soldier
  rules (shared enemy squad, infinite reserve ammo, defend spawn radius).

### Target / Practice Dummy (`steves_army:target`)

- A stationary practice target for testing aim.
- **HP:** 20.
- Movement speed 0.0, knockback resistance 1.0.
- Cannot be pushed, no inventory, no equipment slots.
- Shows a damage-indicator particle when hit.
- Soldiers can target it (unless disabled in config: `targetTargetEntities`).
- Useful with `/stevesarmy_debug info target` and `info best` for cover testing.

### Resupply Pouch (`steves_army:resupply_pouch`)

- A small homing entity thrown by Support soldiers to deliver items.
- **Size:** 0.25 × 0.25 blocks.
- **Lifetime:** 80 ticks (about 4 seconds).
- Ignores block collisions and flies toward its target.
- Delivers **ammunition and healing items** to friendly soldiers or the owner.
- If the pouch expires or loses its target, its contents are dropped into the world.
- Not saved to disk. Transient delivery entity.
- Players receive the items directly in their inventory.

## Items

| Item | Registry name | Behavior |
|------|---------------|----------|
| Recruit Item | `steves_army:recruit_item` | Right-click a block face to spawn an owned Rifleman. Stacks to 16. Consumed. |
| Surgical Knife | `steves_army:surgical_knife` | Right-click a soldier to open the YSM model picker. Shift-click to disable model. |
| Skin Knife | `steves_army:skin_knife` | Right-click an owned soldier to open the skin picker. Shift-click to cycle skins folder. |
| Command Stick | `steves_army:command_stick` | Select and reposition owned garrisons (right-click select, sneak-click move). |
| Crew Assign Stick | `steves_army:crew_assign_stick` | Select owned vehicle crew (right-click); shift-click a ship block to seat them (6-block reach). |
| Creative Command Stick | `steves_army:creative_command_stick` | Debug command tool for broader soldier selection. |
| Resupply Pouch | `steves_army:resupply_pouch` | Ammo/healing delivery item. Stacks to 16. |
| Rifleman Spawn Egg | `steves_army:soldier_spawn_egg` | Right-click a block to spawn an owned soldier. Not consumed in Creative. |
| Machine Gunner Spawn Egg | `steves_army:machine_gunner_spawn_egg` | Spawns a friendly Machine Gunner. |
| Support Spawn Egg | `steves_army:support_spawn_egg` | Spawns a friendly Support soldier. |
| Garrison Spawn Egg | `steves_army:garrison_spawn_egg` | Spawns a friendly Garrison Soldier. |
| Team Garrison Spawn Egg | `steves_army:team_garrison_spawn_egg` | Spawns a team-owned Team Garrison. |
| Vehicle Crew Spawn Egg | `steves_army:vehicle_crew_spawn_egg` | Spawns a friendly Vehicle Crew soldier. |
| Anti-Tank Spawn Egg | `steves_army:anti_tank_spawn_egg` | Spawns a friendly Anti-Tank soldier. |
| Enemy Soldier Spawn Egg | `steves_army:enemy_soldier_spawn_egg` | Right-click to spawn an enemy soldier. |
| Enemy Vehicle Crew Spawn Egg | `steves_army:enemy_vehicle_crew_spawn_egg` | Spawns an enemy crew soldier. |
| Enemy Anti-Tank Spawn Egg | `steves_army:enemy_anti_tank_spawn_egg` | Spawns an enemy armor hunter; auto-equipped with `tacz:rpg7` + AK47 sidearm when TaCZ is present. |
| Target Spawn Egg | `steves_army:target_spawn_egg` | Right-click to spawn a practice dummy. |

All are in the "Steve's Army" creative tab (icon: player head).

### Cloning a soldier (Creative Pick Block)

In Creative mode, **pick-block** a soldier (middle click / Pick Block) to get a
**Spawn Egg** whose NBT contains the soldier's saved data (owner, follow state,
squad mode, squad id, hold position, defend position, fire discipline, YSM model /
texture ids, and inventory). Placing that egg restores the soldier from that data.
The egg is a snapshot taken at pick time, so pick again after changing the soldier
to update it.

The egg type depends on the soldier's **role** (roles are preserved by choosing the
right egg, not by the stored `Role` tag):

| Soldier picked | Egg received |
|----------------|--------------|
| Rifleman | Soldier Spawn Egg |
| Machine Gunner | Machine Gunner Spawn Egg |
| Support | Support Spawn Egg |
| Garrison | Garrison Spawn Egg |
| Vehicle Crew | Vehicle Crew Spawn Egg |
| Anti-Tank | Anti-Tank Spawn Egg |
| Enemy Soldier | Enemy Soldier Spawn Egg (stores **inventory only**) |
| Team Garrison | Team Garrison Spawn Egg (stores the **team name**) |

Two caveats when you place an owned soldier's egg:

- The clone **re-joins your squad and your currently selected fire team** (Garrison
  eggs stay on the GARRISON team). Pick-block is a gear/role/mode clone, not a
  fire-team or squad-membership clone.
- The clone is owned by the egg's stored owner. If someone else places it, the
  soldier still belongs to that original owner.

### Soldier skins and the Skin Knife

Soldiers can wear custom textures (vanilla player-skin format) independent of the
Yes Steve Model integration:

- **Skin Knife** (`steves_army:skin_knife`): **right-click** an owned soldier (or be
  in Creative) to open the **skin picker screen** — it lists the default Steve
  texture, every skin in the skins folder, and resource-pack skins, with a live
  preview. **Shift + right-click** a soldier to cycle through the skins folder
  without opening the menu (shows an action-bar message).
- **Skins folder:** `<game dir>/stevesarmy/skins/*.png`. PNGs use the vanilla
  player-skin format (64x64, or legacy 64x32); the filename without extension is the
  skin name. The folder is auto-created with a README on server start, and
  `/stevesarmy_debug skins reload` rescans it.
- **Dedicated-server sync:** the server pushes all skins to clients on login —
  players don't need the PNG files themselves.
- **Config:** `skins.randomizeOnSpawn` (default `false`) gives newly spawned soldiers
  a random folder skin.
- Resource-pack skins can be provided at
  `assets/steves_army/textures/entity/soldier_skin/...`; folder skins take priority
  over resource packs.
- This textures the vanilla soldier model. YSM replaces the whole model/animation,
  which is a separate system (Surgical Knife).

## Soldier Inventory

The soldier's inventory has **26 slots**:

| Slots | Purpose |
|-------|---------|
| 0–3 | Armor: helmet, chestplate, leggings, boots |
| 4 | **Sidearm slot** — holds exactly one gun (TaCZ or Point Blank), rendered slung on the soldier's back |
| 5 | Main hand — **guns only** (TaCZ or Point Blank weapons); vanilla items are not auto-placed here |
| 6–25 | General slots (20 slots) for ammo, healing items, grenades, extra gear |

Key rules:

- The **main-hand slot only accepts guns**. The soldier's main hand is protected from
  vanilla pickup replacing the gun with random items.
- The **sidearm slot** (slot 4) accepts exactly one gun. A soldier whose primary gun
  runs dry while fighting in the open (no cover) **emergency-draws the sidearm**
  instead of reloading, then swaps back once in cover or the fight ends.
- Anti-Tank soldiers keep the launcher stowed in the sidearm slot and swap to it only
  for vehicle engagements or heavy-fire suppress pings — never at infantry.
- Soldiers **pick up loot** from the ground, preferring to merge into existing stacks
  in general slots, then empty general slots. A dropped gun goes into the main hand
  only if the main hand is empty.
- Switching guns during a reload is **blocked** (both in the menu and via item changes).
- Soldiers consume **ammo from their own inventory** when using guns. When the
  magazine is empty they auto-reload.
- **Grenades** (LesRaisins `throwable` items — frag and smoke) are used from the
  general slots when the grenade AI is enabled.

### Opening the soldier inventory

- **Shift + right-click** an owned soldier (server side opens the menu).
- Or open the **Squad Command screen** (`K`), find the soldier row, and click the
  **chest icon** (only enabled if the soldier is loaded and within 20 blocks).

The inventory GUI shows a gun-only main-hand slot, the sidearm (back-weapon) slot,
four armor slots, and a 4x5 general area, plus a total ammo counter in the title bar
(`◆<total>` = magazine + inventory ammo for the equipped gun).

The top bar of the inventory screen has a **role dropdown** offering all six roles:
Rifleman, MG, Support, Garrison, Crew, and Anti-Tank. Picking one converts the soldier
to that role while preserving its inventory, owner, squad, mode, and team. Crew
conversion requires Valkyrien Skies; Team Garrisons cannot convert. Conversion is
blocked while the soldier is riding, recalling, or pending as a respawn target.

## Healing items

Soldiers heal themselves using items in the `steves_army:soldier_healing_items` item
tag. The default datapack tag includes (all optional):

- `combatgear:bandages`
- `combatgear:bandagerealistic`
- `combatgear:medpack`
- `lrtactical:consumable` — LesRaisins medical consumables only; food variants
  (e.g. condensed milk) are filtered out by NBT
- `minecraft:golden_apple`

Healing items are consumed from the soldier's **general slots**.

The healing goal:
- Triggers when health ≤ 50%.
- Between 25% and 50% health, the soldier must already be **in cover** to heal.
- Below 25%, it heals anywhere.
- Consumes the item from a general slot.
- Won't heal while recalling, in water, on fire, riding, or reloading.
