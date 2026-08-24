[Home](Home) | [Previous](Overview) | [Next](Entities-and-Items)

# Getting Started

## Requirements

- **Minecraft 1.20.1**
- **Forge 47.4.0** or newer in the 47.x range
- The mod JAR in your `mods` folder.

The mod runs fine with no other mods installed. If you want soldiers to carry
firearms, install **TaCZ** (Timeless and Classic Guns, version 1.1.0 or newer).
Valkyrien Skies 2, Create, and PlayerRevive are all optional and light up specific
features when present.

## Install

1. Install Forge 47.4.0+ for Minecraft 1.20.1.
2. Place the Steve's Army JAR (and TaCZ, if you want guns) into your `mods` folder.
3. Launch the game.

## Getting your first soldier

There are two ways to get a friendly soldier:

### 1. Recruit Item

- Find the **Recruit Item** in the "Steve's Army" creative tab (or grab it in creative).
- **Right-click** a block surface (a block face) with the item.
- A soldier spawns at that position and is automatically **owned by you**.
- The item is consumed (each Recruit Item stacks to 16).
- A chat message confirms: *"Recruited soldier (N total)"*.

### 2. Soldier Spawn Egg

- Use the **Soldier Spawn Egg** (`steves_army:soldier_spawn_egg`) by right-clicking a block.
- The soldier is owned by the player who uses the egg.
- The egg is consumed unless you are in Creative mode.
- A chat message confirms the soldier was added to your squad.

> Note: Recruiting through the recruit item or spawn egg automatically creates a squad
> for you if you don't have one, and assigns the new soldier to your currently selected
> fire team (default Alpha).

## What happens when a soldier spawns

- The soldier is assigned to a **friendly scoreboard team** named
  `steves_army_friendly_<yourUUID>`.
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

## Without TaCZ

If TaCZ is not installed, soldiers have no firearms. Their combat goal falls back to
**melee** behavior: `hasGun=false`, melee range 3.0 blocks, attack damage 3.0.
Everything else (cover, suppression, squad commands) still works.

## Multiplayer note

Commands (`/stevesarmy*`) require permission level 2 (operator). Recruiting and all
normal gameplay actions work for any player.

## Next steps

- `03-entities-and-items.md` — soldier inventory layout and item details
- `04-controls.md` — full controls
- `05-ping-system.md` — how to command your squad

---

[Home](Home) | [Previous](Overview) | [Next](Entities-and-Items)

