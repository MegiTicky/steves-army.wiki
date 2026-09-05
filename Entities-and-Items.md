[Home](Home) | [Previous](Getting-Started) | [Next](Controls)

# Entities and Items

## Soldier roles

Each soldier has a **role** determined by its entity type (not by the weapon it
carries). Roles are authoritative — a machine gunner carrying a rifle still behaves as
a machine gunner. The four roles are:

| Role | Entity type | Key traits |
|------|-------------|------------|
| **Rifleman** | `steves_army:soldier` | Standard infantry. Follows/holds, covers, fights. |
| **Machine Gunner** | `steves_army:machine_gunner` | Longer detection range, area suppression, protected cover. |
| **Support** | `steves_army:support` | Rear positioning, no peeking, resupply pouches, revival. |
| **Garrison** | `steves_army:garrison_soldier` | Stationary defender, ping-immune, holds spawn post. |

Roles can be converted freely through the inventory screen buttons (Rifle / MG /
Support / Garrison). Conversion preserves inventory, owner, squad, mode, and team.

See [Garrison and Defense](Garrison-and-Defense) for garrison-specific mechanics.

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
| Command Stick | `steves_army:command_stick` | Select and reposition owned garrisons (right-click select, sneak-click move). |
| Creative Command Stick | `steves_army:creative_command_stick` | Debug command tool for broader soldier selection. |
| Resupply Pouch | `steves_army:resupply_pouch` | Ammo/healing delivery item. Stacks to 16. |
| Rifleman Spawn Egg | `steves_army:soldier_spawn_egg` | Right-click a block to spawn an owned soldier. Not consumed in Creative. |
| Machine Gunner Spawn Egg | `steves_army:machine_gunner_spawn_egg` | Spawns a friendly Machine Gunner. |
| Support Spawn Egg | `steves_army:support_spawn_egg` | Spawns a friendly Support soldier. |
| Garrison Spawn Egg | `steves_army:garrison_spawn_egg` | Spawns a friendly Garrison Soldier. |
| Team Garrison Spawn Egg | `steves_army:team_garrison_spawn_egg` | Spawns a team-owned Team Garrison. |
| Enemy Soldier Spawn Egg | `steves_army:enemy_soldier_spawn_egg` | Right-click to spawn an enemy soldier. |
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
| Enemy Soldier | Enemy Soldier Spawn Egg (stores **inventory only**) |
| Team Garrison | Team Garrison Spawn Egg (stores the **team name**) |

Two caveats when you place an owned soldier's egg:

- The clone **re-joins your squad and your currently selected fire team** (Garrison
  eggs stay on the GARRISON team). Pick-block is a gear/role/mode clone, not a
  fire-team or squad-membership clone.
- The clone is owned by the egg's stored owner. If someone else places it, the
  soldier still belongs to that original owner.

## Soldier Inventory

The soldier's inventory has **26 slots**:

| Slots | Purpose |
|-------|---------|
| 0–3 | Armor: helmet, chestplate, leggings, boots |
| 4 | Offhand — **reserved for healing**; you cannot persist items here (moved to general slots on load) |
| 5 | Main hand — **guns only** (TaCZ or Point Blank weapons); vanilla items are not auto-placed here |
| 6–25 | General slots (20 slots) for ammo, healing items, grenades, extra gear |

Key rules:

- The **main-hand slot only accepts guns**. The soldier's main hand is protected from
  vanilla pickup replacing the gun with random items.
- Soldiers **pick up loot** from the ground, preferring to merge into existing stacks
  in general slots, then empty general slots. A dropped gun goes into the main hand
  only if the main hand is empty.
- Switching guns during a reload is **blocked** (both in the menu and via item changes).
- Soldiers consume **ammo from their own inventory** when using guns. When the
  magazine is empty they auto-reload.
- **Grenades** (LesRaisins `throwable` items) are used from the general slots when
  the grenade AI is enabled.

### Opening the soldier inventory

- **Shift + right-click** an owned soldier (server side opens the menu).
- Or open the **Squad Command screen** (`K`), find the soldier row, and click the
  **chest icon** (only enabled if the soldier is loaded and within 20 blocks).

The inventory GUI shows a gun-only main-hand slot, four armor slots, and a 4x5 general
area, plus a total ammo counter in the title bar (`◆<total>` = magazine + inventory
ammo for the equipped gun).

The top bar of the inventory screen has **role conversion buttons**: Rifle, MG, Support,
and Garrison. Clicking one converts the soldier to that role while preserving its
inventory, owner, squad, mode, and team. Conversion is blocked while the soldier is
riding, recalling, or pending as a respawn target.

## Healing items

Soldiers heal themselves using items in the `steves_army:soldier_healing_items` item
tag. The default datapack tag includes (all optional):

- `combatgear:bandages`
- `combatgear:bandagerealistic`
- `combatgear:medpack`

The healing goal:
- Triggers when health ≤ 50%.
- Between 25% and 50% health, the soldier must already be **in cover** to heal.
- Below 25%, it heals anywhere.
- Uses the item from the offhand (temporary), consuming it from a general slot.
- Won't heal while recalling, in water, on fire, riding, or reloading.
