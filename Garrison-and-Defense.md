[Home](Home) | [Previous](Commands) | [Next](Vehicles-Crew-and-Armor)

# Garrison and Defense

Garrison soldiers are a specialized defensive role that holds fixed positions instead
of maneuvering with the squad. There are two types: **player-owned Garrison Soldiers**
and **team-owned Team Garrisons**.

## Garrison Soldier (`steves_army:garrison_soldier`)

A player-owned stationary defender.

### Behavior

- **Starts in HOLD mode** automatically on spawn.
- **Auto-establishes a defense position** at its spawn point (saved as `DefendPosition`
  in NBT).
- **Ignores all pings** — does not respond to Go To, Attack, Threat Direction,
  Suppress, Follow, Hold, or Send.
- **Defends a small radius** around its post.
- **Uses cover and combat** like normal soldiers — it seeks cover, aims, fires, reloads,
  and heals.
- **Cannot follow you** — it stays at its post even if you move away.
- **Registered in your squad** and appears in the Squad Command screen.
- **Uses FireTeam.GARRISON** — never part of Alpha/Bravo/Charlie/Delta.

### Creating a garrison

1. **Garrison Spawn Egg** (`steves_army:garrison_spawn_egg`) — right-click a block.
2. **Command:** `/stevesarmy spawn garrison <owner> <position> [yaw] [pitch] [loadout_nbt]`
3. **Role conversion:** Open any soldier's inventory screen (`K` → chest) and click the
   **Garrison** button at the top. This converts the soldier while preserving inventory,
   owner, squad, mode, and team state. Conversion is blocked while the soldier is
   riding, recalling, or pending as a respawn target.

### Converting back

Open the garrison's inventory screen and click the **Rifle** (or other role) button.
This restores the soldier to a maneuver role with FOLLOW mode and an active fire team.

### Command Stick

The **Command Stick** (`steves_army:command_stick`) is designed for managing garrison
soldiers:

- **Right-click** (not sneaking): aims at a garrison within 64 blocks and within a
  10-degree view cone, toggling its selection state.
- **Sneak + right-click**: moves all selected garrisons to the targeted block position.
- Only targets soldiers that are owned garrisons. Team garrisons are excluded (no owner).

The **Creative Command Stick** provides broader selection for any soldier type.

## Team Garrison (`steves_army:team_garrison`)

A scoreboard-team-owned stationary defender with no player owner.

### Behavior

A team garrison inherits all garrison behaviors (stationary defense, ping immunity,
cover, combat). Additional characteristics:

- **No player owner** — has no owner UUID.
- **Scoreboard-team ownership** — friendly to members of its scoreboard team. It does
  not use the private `steves_army_friendly_<uuid>` friendliness rule.
- **Infinite reserve ammunition** — never runs out of ammo.
- **Not in any player's squad** — does not appear in the Squad Command screen.
- **Not in the recall pipeline** — cannot be recalled by any player.

### Creating a team garrison

1. **Team Garrison Spawn Egg** (`steves_army:team_garrison_spawn_egg`) — right-click a
   block. If the spawning player belongs to a scoreboard team, the garrison joins that
   team. Otherwise the team name is taken from the egg's copied data.
2. **Command:** `/stevesarmy spawn team_garrison <team> <position> [yaw] [pitch] [loadout_nbt]`
   — the `<team>` argument is the scoreboard team name (a single word, no spaces).

### Persistence

The team name is stored in entity NBT under `TeamName` and is restored on load. Pick
Block on a team garrison produces a Team Garrison Spawn Egg with the team name preserved.

## FireTeam.GARRISON

The `GARRISON` fire team is a special team category:

- Short label: `GAR` (displayed as `[GAR]` prefix on soldier names).
- Garrison soldiers are **always** assigned to this team.
- They are **never** part of Alpha/Bravo/Charlie/Delta maneuver teams.
- They are **excluded from rebalance** — the Rebalance function in the Squad Command
  screen does not move garrisons out of the GARRISON team.
- They are **excluded from ping delivery** — the ping routing system skips soldiers
  on `FireTeam.GARRISON`.
- The Squad Command screen has a **Garrison tab** that filters the list to show only
  garrison-role soldiers, with **To Garrison** / **To Squad** conversion buttons.

## Squad Command screen — Garrison tab

The `K` screen includes a dedicated tab for garrison management:

- The tab shows only soldiers whose fire team is `GARRISON`.
- The **To Garrison** button converts the currently selected scope's soldiers to the
  garrison role.
- The **To Squad** button converts garrison soldiers back to a maneuver role.
- Conversion is available from any tab that is not already `ALL` or `GARRISON`.

## Limitations

- Garrisons **do not follow** the player or maneuver with the squad.
- Garrisons **ignore all pings** — they fight autonomously at their post.
- Garrisons **cannot be recalled** in the normal sense (they are stationary by design).
- Team garrisons are **invisible** to the Squad Command screen — they have no player
  owner.
- Team garrisons have **infinite ammo** and do not need to be resupplied.

## Use cases

- **Base defense:** Place garrisons at key entry points to guard your base.
- **Checkpoint defense:** Set up garrisons along roads or paths.
- **Team vs team:** Use team garrisons for automatic base defense in scoreboard-team
  scenarios. Note that team garrisons are friendly only to their own scoreboard team.
- **Combined arms:** Mix garrisons with maneuvering riflemen/machine gunners for a
  defense-in-depth strategy.
