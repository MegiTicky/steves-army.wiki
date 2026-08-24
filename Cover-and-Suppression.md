[Home](Home) | [Previous](Combat-AI) | [Next](Respawn-and-Revival)

# Cover and Suppression

## Cover system

Soldiers evaluate the world for **cover positions** and use them tactically. This is
the heart of the mod's "soldiers actually fight like soldiers" behavior.

### Cover types

Cover is classified by the total height of the covering geometry (stacked collision
shapes). The enum is `NONE / CONCEALMENT / HALF / FULL`:

| Type | Height (blocks) | Soldier behavior |
|------|-----------------|------------------|
| **None** | 0 | No protection |
| **Concealment** | > 0, < 0.8 | Visual only; bullets can pass |
| **Half** | 0.8 – 1.6 | Must crouch; can shoot over while crouched |
| **Full** | ≥ 1.6 | Complete protection; must peek/slide out to shoot |

Block rules:

- Only **solid** blocks count toward cover height.
- Excluded entirely (never valid cover): iron bars, glass (all kinds), fences, fence
  gates, and blocks in the `steves_army:transparent_penetrable` block tag.
- Full-collision solid blocks (stone, iron, etc.) provide real protection. Short
  blocks (e.g. a slab) only provide low/concealment-level cover.

### Cover states

A soldier's cover state machine:

```
NO_COVER → SEEKING_COVER → IN_COVER → (SUPPRESSED_IN_COVER) → REPOSITIONING
```

- Soldiers **seek cover** when: they are suppressed, low on health, or have an active
  threat.
- **CQB mode** and close-range fights override cover-seeking (soldiers fight instead).
- **One soldier per cover:** cover positions are reserved
  (`MAX_RESERVATIONS_PER_COVER = 1`); reservations expire after 30 s.
- Soldiers **reposition** when:
  - They've peeked 4+ times from the same cover (quality penalty).
  - The cover has no viable firing angle (`nonPeekable`).
  - They're being flanked or repeatedly suppressed (see suppression).
  - They take damage while hidden (the cover is compromised).

### Cover search

- Search radius: **12 blocks** around the soldier (or owner/hold position), max 50
  cover points.
- Each candidate is scored by **quality** (raycast-based protection from the threat's
  position), plus **threat-awareness** scoring, squad dispersion (cover within 4 blocks
  of a squadmate is heavily penalized), and formation position.
- To switch cover, a new candidate must beat the current cover by **20%** — or by
  **35%** during an Attack order when the candidate is behind the soldier relative to
  the objective — unless the current cover is degraded.
- Failed/navigable-to cover gets **blacklisted** with a reason
  (PATH_FAILED, STUCK_SEEKING, STUCK_REPOSITIONING) and cleared after 15 s.

### Peeking

- In **full cover**, soldiers slide to an adjacent peek position, shoot, and return.
- In **half cover**, they crouch/uncrouch to shoot over.
- Peeking is timed and randomized (min 2 s between peeks, etc.) so behavior looks
  natural.
- If suppressed while peeking, they duck back and wait.

### Posture / crawling

- In low cover soldiers use the **crouch/swim pose** (low-crouch, prone).
- They can **crawl** along protected routes between cover positions.
- Movement is handled by a custom move controller that slides them to peek positions.

## Suppression

Suppression is a "pinning down" mechanic. Being shot at reduces a soldier's combat
effectiveness and keeps them behind cover.

### How suppression builds

Suppression comes from:

- **Incoming fire** from an enemy (non-friendly).
- **Near misses** — bullets passing within **3 blocks** of a soldier.
- **Explosions** — within 24 blocks, strength 0–1 by distance/exposure; even soldiers
  in full cover get at least 70% of blast suppression (`explosionShelterFloor`).
- **Suppressive fire** from other soldiers (friendly or enemy).

### Effects of suppression

- Suppressed soldiers **stay pinned behind cover** and don't move out.
- Their **combat effectiveness drops** (they hold fire while pinned).
- Suppression **decays** over time, faster while in cover
  (`decayMultiplier = 2.0` in cover).
- Heavy/continuous suppression triggers repositioning:
  - After ~3 suppression episodes at the same cover, a reposition is requested.
  - ~8 s of continuous suppression forces an immediate reposition even while pinned.

### Suppression fire (soldiers suppressing enemies)

When a soldier **loses line of sight** to its target, it can **suppress** the last
known position instead of doing nothing:

- Assigned per-threat through the squad (only one soldier suppresses a given threat at
  a time).
- Range: up to **128 blocks** (`SUPPRESSION_MAX_RANGE`); uses a 2-block LOS tolerance.
- Duration: **5–8 s** (`SUPPRESSION_MIN/MAX_DURATION_TICKS` = 100/160).
- Fires **bursts of 3 shots** with a **0.8 s** cooldown between bursts.
- Shots are spread randomly around the target position to "hose down" the area.

### Suppress Area ping

- Suppresses a **zone** (radius 15 blocks) around the ping for 4–10 s.
- Soldiers aim at random points in the zone (area denial).
- See `05-ping-system.md`.

### Machine guns

- Machine guns are especially effective at pinning enemies down (higher sustained
  fire → more suppression applied to targets).

## Related files

- `combat/cover/CoverFinder.java`, `CoverQualityEvaluator.java`, `CoverType.java`
- `combat/cover/CoverBehaviorManager.java`, `CoverReservationManager.java`
- `combat/cover/SuppressionTracker.java`, `IncomingFireHandler.java`
- `entity/ai/CoverTacticalGoal.java`, `entity/ai/PeekController.java`
- `entity/ai/CoverPositionController.java`

---

[Home](Home) | [Previous](Combat-AI) | [Next](Respawn-and-Revival)

