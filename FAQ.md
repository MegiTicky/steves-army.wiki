[Home](Home) | [Previous](Commands)

# FAQ

## Getting started

### How do I get soldiers?

Two ways:
1. **Recruit Item** (`steves_army:recruit_item`) — right-click a block face.
2. **Soldier Spawn Egg** (`steves_army:soldier_spawn_egg`) — right-click a block.

Both create a soldier owned by you and add it to your squad. See `02-getting-started.md`.

### Why is my soldier not shooting?

- Soldiers are **melee-only without TaCZ**. Install TaCZ 1.1.0+ and give them a gun.
- The gun must be in the soldier's **main-hand slot** (only guns fit there).
- Give them **ammo** in their general inventory slots; they reload from their own ammo.
- They need **line of sight** and enough aim time to fire.
- Check config `targetMonsters`/`targetTargetEntities` are not disabled for your target.

### How do I open a soldier's inventory?

Shift + right-click the soldier, or press `K` and click the chest icon (within
20 blocks). See `03-entities-and-items.md`.

### Why is my soldier just standing there?

- If it's in **HOLD** mode, it stays near its hold point. Switch to **FOLLOW** with the
  Follow ping, or send a Go To / Attack ping.
- If it's **suppressed**, it stays pinned behind cover until suppression decays.
- If it's **seeking cover**, it will move once it finds cover.
- If no threats, soldiers may idle/stroll (in FOLLOW or when far from HOLD).

## Controls

### How do I command my squad?

Hold **middle mouse** to open the ping wheel, then move the mouse to a sector and
release. See `04-controls.md` and `05-ping-system.md`.

### The fire team wheel doesn't open.

It's **disabled by default** (`enableFireTeamWheel = false`). Enable it in the client
config `steves_army-client.toml` under `controls`, or just use the cycle key
(`` ` ``). See `11-configuration.md`.

### What does the `H` key do?

It prints a debug readout to chat: nearby owned soldiers, their mode, distance, current
target, and whether they have a gun. It does **not** enable the fancy HUD overlays —
those come from `/stevesarmy_debug`. See `04-controls.md` and `12-commands.md`.

## Combat

### How do soldiers detect enemies? Is it cheaty?

No. Detection is **line-of-sight only**, with a point system and sight arcs (focused
96 blocks, peripheral 32 blocks). No x-ray. See `07-combat-ai.md`.

### Why are my soldiers dying to suppression?

Suppression pins soldiers behind cover. Keep them behind solid cover (full blocks),
avoid open fields, and don't order attacks through open ground. Machine guns pin harder.
See `08-cover-and-suppression.md`.

### Can my soldiers hurt me or each other?

No, by default. `squadFriendlyFire` is true, and `FriendlyFireChecker` stops soldiers
from shooting friendlies in the aim cone. For scoreboard-team setups use
`/team modify <team> friendlyfire false`. See `06-squads-and-fire-teams.md`.

## Squads & teams

### How many fire teams can I have?

Up to 4 (Alpha, Bravo, Charlie, Delta). Set the count in the Squad Command screen
(`K`) with `-` / `+`. See `06-squads-and-fire-teams.md`.

### How do I only command part of my squad?

Set the fire-team scope (`` ` `` to cycle, or the fire team wheel) then send a ping —
it only affects that team. See `05-ping-system.md`.

### How do I name or address a squad?

Use a callsign. Create one with `/stevesarmy squad create <callsign>`, then address
it with `/stevesarmy squad order <callsign> ...`. Callsigns start with a lowercase
letter, may contain lowercase letters, digits, `_`, or `-`, and are at most 16
characters. Example: `/stevesarmy squad order alpha attack 100 64 100`.

### What orders can I issue by callsign?

`/stevesarmy squad order` supports `goto`/`go_to`, `send`, `attack`, `threat`,
`suppress`, `hold`, and `follow`. `hold` can receive a position, and `follow` can
receive a player. These orders target the named squad rather than the current
fire-team scope.

### How do I configure support resupply?

Open the Squad Command screen with `K` and use the **Resupply** tab. It controls
ammo and healing thresholds and whether support soldiers resupply ammunition or
healing supplies. Values change in increments of 5.

### Can I get a soldier back from far away / another dimension?

Yes — **Recall** from the Squad Command screen. It teleports the soldier to a safe spot
near you, even across dimensions, and works for unloaded chunks (may take a moment).
See `06-squads-and-fire-teams.md`.

### How do I permanently remove a soldier?

**Dismiss** it from the Squad Command screen (barrier button). See
`06-squads-and-fire-teams.md`.

## Respawn

### I died and respawned somewhere unexpected.

You respawned **as your nearest living soldier** (respawn-as-squadmate). This is a
feature: you keep the soldier's equipment. If you have no living soldiers, you respawn
normally. See `09-respawn-and-revival.md`.

## Integrations

### Do I need TaCZ / VS2 / PlayerRevive?

No — all optional. Without TaCZ soldiers are melee-only; without VS2 no ship transport;
without PlayerRevive no downed-revival. See `10-integrations.md`.

### My soldiers aren't boarding my ship.

- Check VS2 is installed and config `valkyrienskies.enabled` + `autoTransport` are true.
- Soldiers must be in **FOLLOW** mode and near the owner.
- The ship needs **Create seats**.
- Max auto-transported soldiers defaults to 32.
- You can manually seat soldiers with `/stevesarmy transport seat`. See `10-integrations.md`
  and `12-commands.md`.

## Performance / bugs

### My game lags with many soldiers.

- Lower `performance.optimizationLevel` (0–3) in `steves_army-server.toml`.
- Disable `targetMonsters`/`targetTargetEntities` if unneeded.
- Reduce `spacing.spacingDistance` searches, or reduce squad size.
- Client-side: `soldierHeldItemRenderDistance` (0 hides held items) reduces render cost.

### How do I report/debug weird soldier behavior?

Enable debug: `/stevesarmy_debug all`, then inspect with `info state`, `info threats`,
`info suppression`, `info intel`, etc. Toggle individual logs under
`/stevesarmy_debug log ...`. See `12-commands.md`.

## Quick reference

| Question | File |
|----------|------|
| What is this mod? | `01-overview.md` |
| Install / first soldier | `02-getting-started.md` |
| Entities, items, inventory | `03-entities-and-items.md` |
| Controls & wheels | `04-controls.md` |
| Ping types | `05-ping-system.md` |
| Squads, teams, recall | `06-squads-and-fire-teams.md` |
| Combat AI | `07-combat-ai.md` |
| Cover & suppression | `08-cover-and-suppression.md` |
| Respawn & revival | `09-respawn-and-revival.md` |
| Integrations | `10-integrations.md` |
| Config | `11-configuration.md` |
| Commands | `12-commands.md` |

---

[Home](Home) | [Previous](Commands)

