[Home](Home) | [Previous](Ping-System) | [Next](Combat-AI)

# Squads, Modes, Formations, Fire Teams, Discipline, Recall & Dismiss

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

Each squad can have a persistent **callsign**, which is its named identifier for
commands and scripted spawning. Callsigns are stored with squad data and survive
world saves.

- The first character must be a lowercase letter (`a-z`).
- The remaining characters may be lowercase letters, digits, underscores, or hyphens.
- Callsigns are limited to 16 characters.
- Lookup is case-insensitive because callsigns are normalized to lowercase. The
  display form may preserve the casing entered when the callsign was created or renamed.
- Examples: `alpha`, `first-platoon`, `team_delta`, and `a1`.

Use `/stevesarmy squad create <callsign>` to create a named squad and
`/stevesarmy squad order <callsign> ...` to address it directly. Spawn commands
can assign a soldier with `squad <callsign>`; `squad -` means no named squad.
The Squad Command screen also displays the active squad callsign and provides
the callsign management/sub-grouping controls.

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
  **5 blocks**.

## Fire teams

Split your squad into up to **4 maneuver teams**: **Alpha, Bravo, Charlie, Delta** (plus the
special **ALL** scope). There is also a dedicated **GARRISON** fire team for defensive
soldiers. Fire-team assignments are persisted per leader.

The GARRISON team holds soldiers that are stationary defenders. They are never part of
the Alpha/Bravo/Charlie/Delta maneuver teams and ignore all pings. See
[Garrison and Defense](Garrison-and-Defense).

### Managing teams

- **Squad Command screen (`K`)**:
  - `-` / `+` changes the number of active teams (1–4).
  - **Rebalance** redistributes all your loaded soldiers across the active teams by
    **weapon type** (each exact main-hand item type spread evenly) and by **position**
    (members of a team kept close together).
  - Each soldier row has a **fire-team dropdown** (the team badge on the row) that
    assigns that single soldier to another active team.
- **Fire team scope** determines which soldiers receive pings:
  - Cycle with `` ` `` (grave) — ALL → A → B → C → D, and `Ctrl + `` ` `` resets to ALL.
  - Or use the fire team wheel (`P` / Ctrl + middle mouse, if enabled).
- **New soldiers** spawn into your currently selected spawn team (default Alpha).
  Garrison-role soldiers are always assigned to the GARRISON team.

### Team display

- Soldiers display a name prefix like `[A] Pvt. Smith`.
- Garrison soldiers display a `[GAR]` prefix.
- The Squad Command screen shows each soldier's team badge.
- Fire-team scoped pings only affect that team's soldiers.

## Squad activity system

Each fire team tracks its current **activity** (GO_TO, ATTACK, SEND, SUPPRESS_AREA,
THREAT_DIRECTION, or HOLD). Activities are synced to the owner's client and rendered
as persistent world-space overlays.

Unlike transient ping markers (which last ~7 seconds), activity markers persist until
the order completes:
- Movement and attack orders clear when all captured recipients reach their objective.
- HOLD remains until replaced.
- Threat and suppression activities follow their normal memory windows.

The command-line order system addresses squads by callsign and supports `goto`
(`go_to` alias), `send`, `attack`, `threat`, `suppress`, `hold`, and `follow`.
These are the same high-level activities available from the ping system, but can
be directed at a named squad rather than the current fire-team scope. `hold` may
take a position; `follow` may take a player target.

## Fire-team suppression

Beyond each soldier's individual suppression, the mod tracks a **fire-team
suppression level** — a slow average of its members' suppression, casualties, and
incoming fire:

- The team level rises as members become suppressed or die, and falls slowly (faster
  while the team lays down effective fire, or when the team's **smoke screen** is up).
- Past the **suppressed threshold** (default 0.30) the team is SUPPRESSED; past the
  **heavy threshold** (default 0.60) it is HEAVY.
- While suppressed, pressured peeks are restricted; past the peek-block threshold
  (0.45) HOLD soldiers stop peeking entirely.
- A **HEAVY** team holds and stops advancing; a chat alert notifies you, and after a
  sustained hold the team is allowed to reposition. This is also the trigger for the
  team's autonomous **smoke deployment** (see [Combat AI](Combat-AI)).
- Group cohesion bands keep nearby teams' behavior aligned (teams ahead of the squad
  wait longer, trailing teams wait less).
- Tuning lives in the `fireteam_suppression` and `tactical_coordination` config
  sections (see [Configuration](Configuration)).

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
  if they have no team). If the owner is on a real scoreboard team, soldiers join that
  team instead.
- Enemies go to team `steves_army_enemy`.
- Soldiers will not target their owner, soldiers with the same owner, or players/soldiers
  on the same (or an allied) team:
  - Soldiers won't target their owner.
  - Soldiers won't target other soldiers with the same owner.
  - Soldiers won't target players/soldiers on allied teams.
  - Before firing, a soldier checks a cone around the aim point for friendlies within
    25 blocks and holds fire if one is in the way.
- Config `squadFriendlyFire` (default **true**) enables squad-friendly-fire protection
  for players/soldiers without a team. For team-based protection use
  `/team modify <team> friendlyfire false`.

### Making different players' soldiers friendly (co-op)

Each player with no scoreboard team is automatically placed on a **private** team
named `steves_army_friendly_<yourUUID>`, and their soldiers follow them onto it.
Because of this, soldiers owned by two *different, online* players are already
friendly to each other by default and will not fight — but each soldier **will still
target the other owner player**, and that default friendliness stops applying when
either owner is offline.

To make two players fully allied — their soldiers *and* the players themselves
protected, regardless of who is online — put both players on **one** scoreboard team:

```
/team add <name>
/team join <name> <playerA> <playerB>
```

Soldiers automatically switch to their owner's real scoreboard team within a few
ticks, so both players' soldiers then treat each other's team as friendly and will
not fire on either owner. Team-based friendliness does not depend on either owner
being online.

Caveats:

- Putting the two owners on **two different** real teams makes their soldiers
  **hostile** to each other — Minecraft 1.20.1 has no cross-team alliance concept,
  and the private-team friendliness rule no longer applies.
- A **Team Garrison** is friendly only to members of its *own* scoreboard team; it
  does not use the private-team rule.
