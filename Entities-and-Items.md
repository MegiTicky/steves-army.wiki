[Home](Home) | [Previous](Getting-Started) | [Next](Controls)

# Entities and Items

## Entities

### Soldier (`steves_army:soldier`)

- **HP:** 20 (10 hearts)
- **Movement speed:** 0.35
- **Armor:** 4 (from attributes)
- **Melee attack damage (fallback):** 3.0
- **Follow range:** 32 blocks
- Owned by a player; persists (`requiresCustomPersistence=true`).
- Cannot be leashed.
- Assigned to a friendly scoreboard team and gets a persistent Glowing effect.
- On death, its owner receives a chat message with the death message.

### Enemy Soldier (`steves_army:enemy_soldier`)

- **HP:** 20, same base attributes as friendly soldiers.
- In `MobCategory.MONSTER`.
- **Auto-joins the shared enemy squad** (leader UUID `00000000-0000-0000-0000-000000000001`).
- Assigned to the `steves_army_enemy` scoreboard team (red).
- **Defends its spawn point** (EnemyDefendGoal): stays within a 20-block radius of where
  it spawned, wandering back if it goes too far.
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

> Note: The vanilla name-tag render for enemy soldiers is hidden (DENY) on the client.
> The Equip interaction reads the item from the *offhand* specifically.

### Target / Practice Dummy (`steves_army:target`)

- A stationary practice target for testing aim.
- **HP:** 20.
- Movement speed 0.0, knockback resistance 1.0.
- Cannot be pushed, no inventory, no equipment slots.
- Shows a damage-indicator particle when hit.
- Soldiers can target it (unless disabled in config: `TARGET_TARGET_ENTITIES`).
- Useful with `/stevesarmy_debug info target` and `info best` for cover testing.

## Items

| Item | Registry name | Behavior |
|------|---------------|----------|
| Recruit Item | `steves_army:recruit_item` | Right-click a block face to spawn an owned soldier. Stacks to 16. Consumed. |
| Soldier Spawn Egg | `steves_army:soldier_spawn_egg` | Right-click a block to spawn an owned soldier. Not consumed in Creative. |
| Enemy Soldier Spawn Egg | `steves_army:enemy_soldier_spawn_egg` | Right-click to spawn an enemy soldier. |
| Target Spawn Egg | `steves_army:target_spawn_egg` | Right-click to spawn a practice dummy. |

All are in the "Steve's Army" creative tab (icon: player head).

### Picking up a soldier's data (Creative)

In Creative mode, **pick-block** a soldier (middle click / Pick Block) to get a
**Soldier Spawn Egg** whose NBT contains the soldier's saved data (owner, follow state,
squad mode, squad id, hold position, and inventory). Placing that egg restores the
soldier from that data. The same applies to enemy soldiers (gives an Enemy Soldier
Spawn Egg with inventory).

## Soldier Inventory

The soldier's inventory has **26 slots** (see `SoldierInventory`):

| Slots | Purpose |
|-------|---------|
| 0–3 | Armor: helmet, chestplate, leggings, boots |
| 4 | Offhand — **reserved for healing**; you cannot persist items here (moved to general slots on load) |
| 5 | Main hand — **guns only** (TaCZ weapons); vanilla items are not auto-placed here |
| 6–25 | General slots (20 slots) for ammo, healing items, extra gear |

Key rules:

- The **main-hand slot only accepts guns** (`GunIntegration.isGun`). The soldier's
  main hand is protected from vanilla pickup replacing the gun with random items.
- Soldiers **pick up loot** from the ground (they `canPickUpLoot`), preferring to merge
  into existing stacks in general slots, then empty general slots. A dropped gun goes
  into the main hand only if the main hand is empty.
- Switching guns during a reload is **blocked** (both in the menu and via item changes).
- Soldiers consume **ammo from their own inventory** when using TaCZ guns. When the
  magazine is empty they auto-reload.

### Opening the soldier inventory

- **Shift + right-click** an owned soldier (server side opens the menu).
- Or open the **Squad Command screen** (`K`), find the soldier row, and click the
  **chest icon** (only enabled if the soldier is loaded and within 20 blocks).

The inventory GUI shows a gun-only main-hand slot, four armor slots, and a 4x5 general
area, plus a total ammo counter in the title bar (`◆<total>` = magazine + inventory
ammo for the equipped gun).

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

---

[Home](Home) | [Previous](Getting-Started) | [Next](Controls)

