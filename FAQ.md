[Home](Home) | [Previous](Vehicles-Crew-and-Armor)

# FAQ and Troubleshooting

## Getting started

### How do I get soldiers?

Several ways:
1. **Recruit Item** (`steves_army:recruit_item`) — right-click a block face. Produces a Rifleman.
2. **Rifleman Spawn Egg** (`steves_army:soldier_spawn_egg`) — right-click a block.
3. **Machine Gunner Spawn Egg** (`steves_army:machine_gunner_spawn_egg`)
4. **Support Spawn Egg** (`steves_army:support_spawn_egg`)
5. **Garrison Spawn Egg** (`steves_army:garrison_spawn_egg`)
6. **Team Garrison Spawn Egg** (`steves_army:team_garrison_spawn_egg`)
7. **Vehicle Crew Spawn Egg** (`steves_army:vehicle_crew_spawn_egg`)
8. **Anti-Tank Spawn Egg** (`steves_army:anti_tank_spawn_egg`)
9. **Role conversion** — open a soldier's inventory (`K` → chest) and pick a role in the top dropdown (Rifleman, MG, Support, Garrison, Crew, Anti-Tank).

All create a soldier owned by you (except Team Garrison, which is team-owned) and add
it to your squad. See [Getting Started](Getting-Started).

### Why is my soldier not shooting?

- Soldiers are **melee-only without TaCZ or Point Blank**. Install one and give them a gun.
- The gun must be in the soldier's **main-hand slot** (only guns fit there).
- Give them **ammo** in their general inventory slots; they reload from their own ammo.
- They need **line of sight** and enough aim time to fire.
- Check config `targetMonsters`/`targetTargetEntities` are not disabled for your target.

### How do I open a soldier's inventory?

Shift + right-click the soldier, or press `K` and click the chest icon (within
20 blocks). See [Entities and Items](Entities-and-Items).

### Why is my soldier just standing there?

- If it's in **HOLD** mode, it stays near its hold point. Switch to **FOLLOW** with the
  Follow ping, or send a Go To / Attack ping.
- If it's **suppressed**, it stays pinned behind cover until suppression decays.
- If it's **seeking cover**, it will move once it finds cover.
- If no threats, soldiers may idle/stroll (in FOLLOW or when far from HOLD).
- If it's a **garrison**, it holds its post by design and ignores all pings.

## Controls

### How do I command my squad?

Hold **middle mouse** to open the ping wheel, then move the mouse to a sector and
release. See [Controls](Controls) and [Ping System](Ping-System).

### The fire team wheel doesn't open.

It's **disabled by default** (`enableFireTeamWheel = false`). Enable it in the client
config `steves_army-client.toml` under `controls`, or just use the cycle key
(`` ` ``). See [Configuration](Configuration).

### What does the `H` key do?

It prints a debug readout to chat: nearby owned soldiers, their mode, distance, current
target, and whether they have a gun. It does **not** enable the fancy HUD overlays —
those come from `/stevesarmy_debug`. See [Controls](Controls) and [Commands](Commands).

### What is the Command Stick?

The **Command Stick** (`steves_army:command_stick`) selects and repositions your owned
garrison soldiers. Right-click to select a garrison in your view (within 64 blocks,
10-degree cone). Sneak + right-click to move selected garrisons to the targeted block.
The **Creative Command Stick** provides broader debug selection for any soldier type.

## Combat

### How do soldiers detect enemies? Is it cheaty?

No. Detection is **line-of-sight only**, with a point system and sight arcs. Riflemen
and enemy soldiers reach 72 blocks (`basicDetectionDistance`), while machine gunners
reach 96 blocks (`machineGunnerDetectionDistance`). No x-ray. See [Combat AI](Combat-AI).

### Why are my soldiers dying to suppression?

Suppression pins soldiers behind cover. Keep them behind solid cover (full blocks),
avoid open fields, and don't order attacks through open ground. Machine guns pin harder.
See [Cover and Suppression](Cover-and-Suppression).

### Can my soldiers hurt me or each other?

No, by default. `squadFriendlyFire` is true, and soldiers will not target friendlies in
the aim cone. For scoreboard-team setups use `/team modify <team> friendlyfire false`.
See [Squads and Fire Teams](Squads-and-Fire-Teams).

### How do I make an Anti-Tank soldier?

Give a soldier the **Anti-Tank** role (spawn egg, role dropdown, or
`/stevesarmy spawn anti_tank`) and put an AT gun
in its inventory — any TaCZ gun whose id contains `rpg`, `rocket`, or `launcher`
(e.g. `tacz:rpg7`). Only an Anti-Tank-role soldier carrying such a gun becomes the
squad's **armor hunter**: it stows the launcher, fights with its normal gun, and
raises the launcher only against enemy-crewed vehicles or on a heavy-fire suppress
ping. It never fires the launcher at infantry. See
[Vehicles, Crew, and Armor](Vehicles-Crew-and-Armor).

### What are vehicle crew?

Vehicle Crew soldiers board your ships (VS2 + Create seats) and man **Tallyho hull
MGs and periscopes** near their seat, firing with realistic turret traverse and
sustained-fire bloom. Unseated, they behave like normal infantry. Seat them with the
Crew Assign Stick, the vehicle wheel **MOUNT_CREW** order, or let them self-seat.
See [Vehicles, Crew, and Armor](Vehicles-Crew-and-Armor).

### How do I customize soldier skins?

Put PNG skins (vanilla player-skin format, 64x64) in `<game dir>/stevesarmy/skins/`
on the server, then right-click a soldier with the **Skin Knife** to open the skin
picker (shift-click cycles). The server auto-syncs skins to clients.
`skins.randomizeOnSpawn` gives new soldiers random folder skins. This is independent
of Yes Steve Model (which replaces the whole model). See
[Entities and Items](Entities-and-Items).

### Why did my soldier pull out a second gun?

That's the **sidearm**: a gun in the soldier's sidearm slot (rendered on its back).
When the primary runs dry while fighting in the open, the soldier draws the sidearm
instead of reloading, and swaps back once in cover or the fight ends.

### Why do soldiers avoid fire, lava, or barbed wire?

Those blocks are in the `steves_army:hazard_blocks` tag: soldiers refuse to path
through them or take cover next to them. The tag is a normal Minecraft block tag, so
a datapack can add or remove blocks.

### How do I make soldiers owned by different players friendly to each other?

Soldiers of two different *online* players are already friendly to each other by
default (each owner is on a private `steves_army_friendly_<uuid>` team), but they
will still target the other *owner player*, and the friendliness stops when an owner
is offline. To fully ally two players put both on **one** scoreboard team:
`/team add <name>`, then `/team join <name> <playerA> <playerB>`. Their soldiers
follow them onto that team automatically, so both sides stop firing at each other
and at both players, online or not. Putting the owners on two *different* teams makes
their soldiers hostile to each other. See [Squads and Fire Teams](Squads-and-Fire-Teams).

### How do I duplicate / clone a soldier?

In Creative, **pick-block** (middle click) a soldier to get its spawn egg with the
soldier's saved data (owner, mode, hold position, inventory). The egg type keeps the
role — Rifleman, Machine Gunner, Support, and Garrison each give their own egg, while
enemy soldiers give an Enemy Soldier egg (inventory only) and Team Garrisons keep
their team name. Placing the egg spawns a clone that re-joins your squad and current
fire team, so it copies gear/role/mode rather than fire-team membership. Re-pick to
refresh the snapshot. See [Entities and Items](Entities-and-Items).

### How do soldiers throw grenades?

1. Install **LesRaisins Tactical Equipments**.
2. Put an `lrtactical:throwable` grenade (M67 or RGN) in a soldier's general inventory.
3. Ensure `grenades.enabled` is true in `steves_army-server.toml`.
4. Soldiers autonomously throw at live or last-known enemy positions.
5. Each soldier has a 30-second personal cooldown and the squad has an 8-second interval.

You can also force a throw with `/stevesarmy grenade <soldier> <target>`.

### Why are my grenades not throwing?

- LesRaisins Tactical Equipments must be installed.
- `grenades.enabled` must be true.
- The grenade item must be an `lrtactical:throwable` with `ThrowableId` of `lrtactical:m67` or `lrtactical:rgn`.
- The grenade must be in the soldier's general inventory slots.
- The target must be within range (6–32 blocks) and the throw must be safe (clear of friendlies).
- Cooldowns may be active (30s personal, 8s squad).

## Squads & teams

### How many fire teams can I have?

Up to 4 maneuver teams (Alpha, Bravo, Charlie, Delta), plus the GARRISON team for
defensive soldiers. Set the maneuver count in the Squad Command screen
(`K`) with `-` / `+`. See [Squads and Fire Teams](Squads-and-Fire-Teams).

### How do I only command part of my squad?

Set the fire-team scope (`` ` `` to cycle, or the fire team wheel) then send a ping —
it only affects that team. See [Ping System](Ping-System).

### How do I name or address a squad?

Use a callsign. Create one with `/stevesarmy squad create <callsign>`, then address
that squad with `/stevesarmy squad order <callsign> ...`. Callsigns start with a
lowercase letter, may contain lowercase letters, digits, `_`, or `-`, and are at
most 16 characters. For example: `/stevesarmy squad order alpha attack 100 64 100`.
See [Squads and Fire Teams](Squads-and-Fire-Teams) and [Commands](Commands).

### What orders can I issue by callsign?

`/stevesarmy squad order` supports `goto`/`go_to`, `send`, `attack`, `threat`,
`suppress`, `hold`, and `follow`. `hold` can receive a position, and `follow` can
receive a player. These orders target the named squad rather than the current
fire-team scope. See [Commands](Commands).

### How do I configure support resupply?

Open the Squad Command screen with `K` and use the **Resupply** tab. It controls
ammo and healing thresholds and whether support soldiers resupply ammunition or
healing supplies. Values change in increments of 5. See [Controls](Controls).

### Can I get a soldier back from far away / another dimension?

Yes — **Recall** from the Squad Command screen. It teleports the soldier to a safe spot
near you, even across dimensions, and works for unloaded chunks (may take a moment).
See [Squads and Fire Teams](Squads-and-Fire-Teams).

### How do I permanently remove a soldier?

**Dismiss** it from the Squad Command screen (barrier button). See
[Squads and Fire Teams](Squads-and-Fire-Teams).

## Garrison & defense

### What is a garrison soldier?

A garrison is a **stationary defender** that holds its spawn post. It ignores all pings,
patrols a small radius, seeks cover, and fights enemies automatically. It never follows
you or maneuvers with the squad. See [Garrison and Defense](Garrison-and-Defense).

### Why do my garrison soldiers ignore pings?

Garrisons are stationary defenders by design. They hold their post and fight
automatically, but they never respond to pings. Convert them back with the Rifleman
entry in the role dropdown to restore normal squad behavior.

### What is a team garrison?

A team garrison is a **scoreboard-team-owned** stationary defender with no player owner.
It is friendly to members of its own scoreboard team, has infinite reserve ammunition,
and is not part of any player's squad. See [Garrison and Defense](Garrison-and-Defense).

### How do I convert a soldier to garrison?

Open the soldier's inventory screen and pick **Garrison** in the role dropdown at the
top. This places the soldier in HOLD mode and assigns it to the GARRISON fire team.
Convert back with the **Rifleman** entry.

## Roles

### How do I create a machine gunner or support?

Use the Machine Gunner or Support Spawn Egg, the `/stevesarmy spawn` command (all six
roles have spawn branches, e.g. `/stevesarmy spawn vehicle_crew`), or pick the role
in a soldier's inventory-screen **role dropdown**. Role conversion preserves
inventory, owner, squad, mode, and team state.

### How do detection ranges differ by role?

- Riflemen and enemy soldiers: 72 blocks (`basicDetectionDistance`)
- Machine gunners: 96 blocks (`machineGunnerDetectionDistance`)

Machine gunners have longer range because they need area-suppression reach.

## Respawn

### I died and respawned somewhere unexpected.

You respawned **as your nearest living soldier** (respawn-as-squadmate). This is a
feature: you keep the soldier's equipment. If you have no living soldiers, you respawn
normally. See [Respawn and Revival](Respawn-and-Revival).

## Integrations

### Do I need TaCZ / Point Blank / VS2 / PlayerRevive / YSM?

No — all optional. Without TaCZ/Point Blank soldiers are melee-only; without VS2 no
ship transport, vehicle crew, or armor doctrine; without PlayerRevive no
downed-revival; without YSM no custom soldier models; without Tallyho no hull
MG/periscope stations for crew. See [Integrations](Integrations).

### My soldiers aren't boarding my ship.

- Check VS2 is installed and config `valkyrienskies.enabled` + `autoTransport` are true.
- Soldiers must be in **FOLLOW** mode and near the owner.
- The ship needs **Create seats**.
- Max auto-transported soldiers defaults to 32.
- You can manually seat soldiers with `/stevesarmy transport seat`. See
  [Integrations](Integrations) and [Commands](Commands).

## Performance / bugs

### My game lags with many soldiers.

- Lower `performance.optimizationLevel` (0–3) in `steves_army-server.toml`.
- Enable async pathfinding: `asyncPathfindingEnabled = true` (default) and adjust
  `asyncPathfindingThreads` for your CPU.
- Disable `targetMonsters`/`targetTargetEntities` if unneeded.
- Reduce `spacing.spacingDistance` searches, or reduce squad size.
- Client-side: `soldierHeldItemRenderDistance` (0 hides held items) reduces render cost.

### How do I report/debug weird soldier behavior?

Enable debug: `/stevesarmy_debug all`, then inspect with `info state`, `info threats`,
`info suppression`, `info intel`, etc. Toggle individual logs under
`/stevesarmy_debug log ...`. See [Commands](Commands).
