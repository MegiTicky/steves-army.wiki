[Home](Home) | [Previous](Respawn-and-Revival) | [Next](Configuration)

# Integrations

Steve's Army works standalone, but several mods add optional features. All integrations
are detected at runtime via reflection — they are **never required**.

## TaCZ — Timeless and Classic Guns

- **Version range:** 1.1.0+
- **What it adds:** firearms for soldiers.

Without TaCZ, soldiers are melee-only (range 3.0, attack damage 3.0). With TaCZ:

- Soldiers use **TaCZ weapons** in their main-hand slot (the slot only accepts guns).
- Full gun mechanics: **aiming/ADS**, **recoil**, **magazine management**, **manual
  bolting** (bolt-action), **drawing**.
- **Ammo is consumed from the soldier's own inventory** (the 20 general slots of the
  26-slot soldier inventory). When the magazine is empty, soldiers auto-reload.
- **Aim quality** governs accuracy (see `07-combat-ai.md`).
- **Gunshot cues** (muzzle flash + sound) help enemies detect shooters; silenced
  weapons reduce this (see `07-combat-ai.md`).
- Machine guns pin enemies down effectively (suppression).

### How TaCZ is accessed

The mod uses a reflection-based `GunIntegration` facade. If TaCZ classes are present,
the reflection handler is used; otherwise a melee fallback handler is used. This is why
TaCZ is optional.

## Valkyrien Skies 2

- **Version range:** 2.3.0-beta.5+
- **What it adds:** ships and ship transport for soldiers.

### Features

- **Ship avoidance:** soldiers avoid Valkyrien Skies ships while pathfinding and
  teleport away if they become entangled.
- **Auto-transport:** when you board a ship, nearby **FOLLOW**-mode soldiers
  automatically board and **sit in Create seats** on the ship.
  - Limited to `VS2_MAX_TRANSPORTED_SOLDIERS` (default **32**).
  - Transported soldiers don't navigate, seek cover, or fight while on the ship.
  - Config: `valkyrienskies.enabled` (default true), `valkyrienskies.autoTransport`
    (default true), `valkyrienskies.maxTransportedSoldiers` (default 32).
- **Command-driven transport:** the `/stevesarmy transport` command can seat/release
  individual soldiers (see `12-commands.md`).

### Create integration

- Soldiers mount **Create seats** (`com.simibubi.create...SeatBlock`/`SeatEntity`) as
  part of VS2 transport.
- Only explicit seat mounts are allowed (unsolicited vanilla mounts are blocked via a
  mixin/event handler).
- **Create Interactive** is also detected for ship-to-contraption seat lookup.

### Transport state

- Each soldier tracks transport state (anchor, owner, ship id, seat position).
- HOLD-mode soldiers stay seated regardless of owner state.
- FOLLOW-mode soldiers release when the owner is no longer on the ship.

## PlayerRevive

- **Version range:** 2.0+
- **What it adds:** downed-player revival by soldiers.

- When a player is downed/bleeding, **friendly soldiers within 3 blocks** add revive
  progress every 5 ticks (each soldier adds one player's worth of progress).
- See `09-respawn-and-revival.md` for details and the interplay with respawn-as-squadmate.

## Create

- Not a hard dependency, but **used for seats** in VS2 transport.
- `Create` seat blocks are required for soldiers to sit on ships.

## Summary table

| Mod | Optional | Version range | Feature |
|-----|----------|---------------|---------|
| TaCZ | Yes | 1.1.0+ | Firearms, gunplay, ammo |
| Valkyrien Skies 2 | Yes | 2.3.0-beta.5+ | Ship transport, avoidance |
| PlayerRevive | Yes | 2.0+ | Soldier-assisted revival |
| Create | Yes (used with VS2) | — | Seats for soldiers on ships |

## Related files

- `combat/GunIntegration.java`
- `compat/VS2Compat.java`
- `compat/PlayerReviveCompat.java`
- `command/TransportCommand.java`

---

[Home](Home) | [Previous](Respawn-and-Revival) | [Next](Configuration)

