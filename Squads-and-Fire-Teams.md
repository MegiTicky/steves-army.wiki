[Home](Home) | [Previous](Ping-System) | [Next](Combat-AI)

# Squads and Fire Teams

## Squads

A **squad** is a group of soldiers owned by one player (the leader). Squads are
persisted in world data (`steves_army_squads`).

- A player is the **leader** of at most one squad.
- Creating a squad happens automatically when you recruit a soldier or use a soldier
  spawn egg.
- Squad state saved includes: leader, members, mode, CQB flag, formation, and shared
  threat intel.
- When a soldier dies or is dismissed it is removed from the squad.

### Squad callsigns

Each squad can have a persistent **callsign**, used as its named identifier for
commands and scripted spawning. Callsigns are stored with squad data and survive
world saves.

- The first character must be a lowercase letter (`a-z`).
- Remaining characters may be lowercase letters, digits, underscores, or hyphens.
- Callsigns are limited to 16 characters.
- Lookup is normalized to lowercase; the display form may preserve entered casing.
- Examples: `alpha`, `first-platoon`, `team_delta`, and `a1`.

Use `/stevesarmy squad create <callsign>` to create a named squad and
`/stevesarmy squad order <callsign> ...` to address it directly.

### Squad modes

| Mode | Behavior |
|------|----------|
| **FOLLOW** | Soldiers follow the owner. When the owner is far (>15 blocks) they path toward them, staying within ~10 blocks. They still seek cover near the owner when threatened. |
| **HOLD** | Soldiers hold a position (set when the mode is chosen). They stay near the hold point and seek cover around it. |

- Switch modes with the **Follow** / **Hold** pings (hold middle mouse).
- In FOLLOW mode, soldiers will not follow if they are seeking cover or suppressed.
- HOLD stores the position at the moment the mode is set (or at the ping target).

## Formations

Formations affect how soldiers position and which cover they prefer. Set via the
**formation wheel** (`G`).

| Formation | Color | Effect |
|-----------|-------|--------|
| **None** | White | No formation behavior (default). |
| **Line** | Green | Soldiers spread horizontally in a line. |
| **Wedge** | Blue | V-shaped formation, forward-oriented. |
| **Column** | Orange | Single-file column. |
| **CQB** | Red | **Close-quarters mode** — a toggle, not a spatial formation. Overrides cover seeking; soldiers fight at close range. |

Notes:
- The formation wheel sends a formation for None/Line/Wedge/Column, but toggles
  **CQB mode** for the CQB sector.
- CQB mode is squad-wide; the chat message says "CQB Mode: ON/OFF".
- In CQB, soldiers prefer not to seek cover and engage targets within
  **5 blocks** (`CQB_RANGE`).

## Fire teams

Split your squad into up to **4 teams**: **Alpha, Bravo, Charlie, Delta** (plus the
special **ALL** scope). Fire-team assignments are persisted per leader.

### Managing teams

- **Squad Command screen (`K`)**:
  - `-` / `+` changes the number of active teams (1–4).
  - **Rebalance** redistributes all your loaded soldiers across the active teams by
    **weapon type** (each exact main-hand item type spread evenly) and by **position**
    (members of a team kept close together).
- **Fire team scope** determines which soldiers receive pings:
  - Cycle with `` ` `` (grave) — ALL → A → B → C → D, and `Ctrl + `` ` `` resets to ALL.
  - Or use the fire team wheel (`P` / Ctrl + middle mouse, if enabled).
- **New soldiers** spawn into your currently selected spawn team (default Alpha).

### Team display

- Soldiers display a name prefix like `[A] Pvt. Smith`.
- The Squad Command screen shows each soldier's team badge.
- Fire-team scoped pings only affect that team's soldiers.

The Squad Command screen shows the active squad callsign and provides callsign
grouping/actions. The command-line order system supports `goto`/`go_to`, `send`,
`attack`, `threat`, `suppress`, `hold`, and `follow` by callsign. Spawn commands
accept `squad <callsign>`; use `squad -` for no named squad.

## Fire discipline

Fire discipline changes when soldiers are allowed to fire. Set per-soldier or squad-wide
via the Squad Command screen (`K`).

| Discipline | Abbreviation | Meaning |
|-----------|--------------|---------|
| **Standard** | STD | Normal behavior. |
| **Conserve** | CON | More careful with ammunition/fire rate. |
| **Suppressive** | SUP | More willing to lay down suppressive fire. |

The screen's discipline buttons apply the discipline to **every soldier in the list**
at once.

## Recall

The **recall** action brings a soldier to you safely.

- Initiated from the Squad Command screen (ender pearl button) or programmatically.
- Takes ~4 seconds (80 ticks) to complete; the UI shows a countdown.
- Teleports the soldier to a **safe position near you** (avoids lava, fire, cactus,
  magma, powder snow, water, enemies within 10 blocks, and unsafe terrain).
- Works **across dimensions** — the soldier is transferred to your dimension.
- Sets the soldier to **FOLLOW** mode on arrival and clears its target.
- Recall also works for soldiers in **unloaded chunks** (the mod force-loads the source
  chunk for up to 100 ticks to find the soldier; if it can't, recall fails with a
  message). Recall tickets are transient and never survive a server restart.
- Recall is cancelled if the soldier takes damage.

## Dismiss

- **Dismiss** permanently removes a soldier (barrier button in the Squad Command
  screen).
- Dismissal is not treated as a death: the soldier is discarded, removed from fire-team
  and squad data, and the registry marks it dismissed so it won't respawn from a stray
  spawn egg.
- The dismissed soldier's UUID is remembered so re-adding the same entity is prevented.

## Friendly fire and teams

- Soldiers are added to scoreboard team `steves_army_friendly_<yourUUID>` (players too,
  if they have no team).
- Enemies go to team `steves_army_enemy`.
- `canAttack` and `FriendlyFireChecker` prevent soldiers from shooting their owner or
  squadmates:
  - Soldiers won't target their owner.
  - Soldiers won't target other soldiers with the same owner.
  - Soldiers won't target players/soldiers on allied teams.
  - Before firing, a soldier checks a cone around the aim point for friendlies within
    25 blocks and holds fire if one is in the way.
- Config `squadFriendlyFire` (default **true**) enables squad-friendly-fire protection
  for players/soldiers without a team. For team-based protection use
  `/team modify <team> friendlyfire false`.

## Related files

- `squad/SquadManager.java`, `squad/SquadData.java` — persistence
- `squad/FireTeamAssignment.java` — team storage + rebalance algorithm
- `squad/FormationMessage.java`, `squad/CQBToggleMessage.java` — wheels
- `combat/RecallHelper.java`, `combat/RecallRequestManager.java` — recall
- `network/DismissSoldierPacket.java` — dismiss
- `network/SquadStatusSyncPacket.java` — the screen's data

---

[Home](Home) | [Previous](Ping-System) | [Next](Combat-AI)

