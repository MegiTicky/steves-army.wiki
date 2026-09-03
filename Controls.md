[Home](Home) | [Previous](Entities-and-Items) | [Next](Ping-System)

# Controls

All keybinds are configurable under **Options → Controls → Key Binds**, category
**"Steve's Army"**. Defaults below.

## Keybinds (defaults)

| Key | Action | Notes |
|-----|--------|-------|
| Middle mouse (hold) | **Ping wheel** | Radial command wheel. Quick-tap does nothing (vanilla pick-block works). |
| `G` | **Formation wheel** | Squad formation / CQB selector. Hold to open, release to select. |
| `K` | **Squad command screen** | Toggles the soldier management screen. |
| `P` | **Fire team wheel** | Only active if the client config `enableFireTeamWheel` is true. Also `Ctrl + middle mouse`. |
| `` ` `` (grave) | **Cycle fire team** | Cycles the active fire-team scope (ALL → A → B → C → D). With `Ctrl`, resets to ALL. |
| `H` | **Debug info** | Sends a debug message: lists nearby owned soldiers, their squad mode, distance, target, and whether they have a gun. |

> Fire team wheel caveat: the wheel is disabled by default
> (`enableFireTeamWheel = false`). The cycle key (`` ` ``) always works. When the wheel
> is enabled, `Ctrl + middle mouse` opens the fire team wheel and the ping wheel yields
> to it while Ctrl is held.

## Ping wheel (middle mouse)

- Hold middle mouse to open a radial wheel with **8 ping types** (see `05-ping-system.md`).
- Move the mouse in a direction to highlight a ping, release to confirm.
- If you release within 150ms (a quick tap), **no ping is sent** and vanilla
  pick-block still works.
- The ping target is the block/point you're looking at. Glass and non-colliding
  vegetation are ignored (the ray passes through); thin collidable blocks like fences
  and rails are valid targets.
- Pings are **rate-limited** server side.
- Each ping records the fire-team **scope** currently active, so a ping can affect only
  one fire team (see `05-ping-system.md`).
- Pings appear as world-space markers with distance and a label, shared with players
  on your scoreboard team. Markers live ~7 seconds.

## Formation wheel (`G`)

- Hold `G` to open a 5-sector wheel: **None, Line, Wedge, Column, CQB**.
- Releasing on **None/Line/Wedge/Column** sets the squad formation (sent to the server).
- Releasing on **CQB** toggles **CQB (close-quarters) mode** on/off for your whole
  squad instead of setting a formation.
- A chat message confirms the change (e.g. "Squad formation set to Wedge" /
  "CQB Mode: ON").
- Formation affects how soldiers position relative to each other and which cover they
  prefer. See `06-squads-and-fire-teams.md`.

## Fire team wheel (`P` or Ctrl + middle mouse)

- Only when `enableFireTeamWheel` (client config) is on.
- The wheel has `teamCount + 1` sectors: **ALL** plus each active team.
- Selecting a team sets the **fire-team scope** for pings.
- The center (no direction) keeps the current scope.

## Squad command screen (`K`)

Lists every owned soldier (even unloaded ones, shown as "unloaded"). Each row shows:

- Health bar and %
- Fire team badge (`[A] [B] [C] [D]`)
- Name
- Equipped gun name
- Ammo count (`◆N`)
- Distance (green ≤ 20, yellow ≤ 40, red beyond)
- Fire discipline (`STD`/`CON`/`SUP`)
- Three action buttons per soldier:
  - **Chest** — open the soldier's inventory (only if loaded and within 20 blocks)
  - **Ender pearl** — recall the soldier (takes ~4s; only if not already recalling)
  - **Barrier** — dismiss the soldier permanently

Footer controls:

- **Discipline buttons:** Standard / Conserve / Suppress — applied to the whole squad
  at once.
- **Fire teams:** `-`/`+` to set the number of active teams (1–4), and **Rebalance**
  to redistribute soldiers across teams by weapon type and position.

The screen header shows the squad callsign and the **CallSign** tab provides
callsign-based grouping/actions. The **Resupply** tab configures support-soldier
resupply: ammo threshold, healing threshold, resupply-to ammo, and resupply-to
heals. Threshold values are adjusted in increments of 5.

The screen refreshes live (`ClientSquadData` synced from the server).

## Soldier inventory screen

Opened via shift + right-click on a soldier, or the chest button in the Squad Command
screen. See `03-entities-and-items.md` for the layout.

## Debug HUD overlay

The `H` key prints per-soldier debug info to chat (not a persistent HUD). The persistent
**cover HUD overlay** (top-3 cover candidates per soldier) and world-space debug
renderers (cover points, peek candidates, target lines, etc.) are enabled through the
`/stevesarmy_debug` command, not by `H`. See `12-commands.md`.

## Rendering note

- By default the full TaCZ third-person gun model is only rendered within
  `soldierHeldItemRenderDistance` (24 blocks) to save render cost (client config).
- Soldiers' name tags render only for the owner and allied teams.

---

[Home](Home) | [Previous](Entities-and-Items) | [Next](Ping-System)

