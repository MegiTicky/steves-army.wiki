[Home](Home) | [Previous](Squads-and-Fire-Teams) | [Next](Cover-and-Suppression)

# Combat AI

This file explains how soldiers see enemies, aim, choose targets, and fight.
A companion file, `08-cover-and-suppression.md`, covers cover and suppression.

## Detection (no x-ray)

Soldiers only "see" what they have **line of sight** to. Detection is a point system
per target:

- **Focused arc:** within 96 blocks, within ±45° of where the soldier is looking
  (`FOCUSED_RANGE=96.0`, `FOCUSED_ARC_DEGREES=90.0`).
  - Base accumulation: **12.0 points/tick**.
- **Peripheral arc:** within 32 blocks, within ±90° (excluding focused)
  (`PERIPHERAL_RANGE=32.0`, `PERIPHERAL_ARC_DEGREES=180.0`).
  - Base accumulation: **3.0 points/tick**.
- **Detection threshold:** a target is *detected* at **80 points**.
- **Decay:** when a target is out of line of sight, points decay **3.0/tick**.
- **First contact bonus:** +20 points when a focused target is first seen.
- Points are clamped to 0–200.

### Detection rate factors

The base rate is multiplied by:

| Factor | Range | Notes |
|--------|-------|-------|
| Distance | 0–1+ | 1.0 at 16 blocks, drops quadratically beyond |
| Exposure | 0–1 | Percentage of the target's body visible |
| Movement | 0.3–1.5 | Sprint=1.5, walk=1.0, sneak=0.3, still=0.7 |
| Brightness | 0.3–1.0 | `0.3 + 0.7 * sqrt(light/15)` |

### Shared squad intel

- Soldiers in a squad **share threat intel** (`SquadThreatIntel`).
- If a squadmate recently reported a target, an observer gets a **50-point floor**
  while the target stays within 2 blocks of the reported position.
- Threats are remembered for ~30 s (`THREAT_MEMORY_TICKS = 600`).

### Gunshot cues

Enemies detect shooters from gunfire too (TaCZ):

- **Muzzle flash:** adds up to `35 * (1 - (distance/64)^2)` points for enemies within
  the 180° peripheral arc with line of sight.
- **Sound:** adds up to `25 * (1 - (distance/range)^2)` in all directions; solid cover
  halves it, smoke does not affect it.
- **Silenced** weapons reduce both cues to 25% strength and shrink the sound range
  (min 8 blocks).

## Aim quality

Soldiers don't instantly hit. They build **aim quality** toward a target value, then
fire when it crosses a threshold.

- **Base accuracy:** `baseAccuracy = 0.75` (config) — the max hit probability under
  ideal conditions.
- **Target aim quality** = base accuracy × distance factor × movement factor × exposure
  factor.
- **Shot threshold:** `max(0.15, targetAimQuality * thresholdScale)`. Default
  `thresholdScale = 0.35`; **bolt-action/slow guns** use `slowGunThresholdScale = 0.60`
  (they wait longer since each shot matters).
- **Aim build rate:** 0.08/tick (about 2 s to reach the target).
- **Recoil:** each shot reduces aim quality by `(pitch + yaw) * recoilScale`
  (default 0.07). Sustained fire degrades accuracy.
- **Decay:** aim drops when the target leaves line of sight (0.15/tick), when the
  soldier moves (0.02/tick), and when the target moves (0.05/tick).
- **Target switching:** switching targets keeps 30% of current aim quality
  (`switchReset = 0.30`), and a new target must be at least **20% better** to justify
  switching (`targetSwitchImprovement = 0.2`).

### ADS / aiming

- Soldiers aim down sights before firing (`GunIntegration.aim`).
- Combat firing requires `adsProgress >= 0.8`.
- Soldiers can fire on the move at reduced ADS threshold (`0.40`) with movement decay.

### Firing prone

- Soldiers may drop **prone** (low-crouch / swim pose) to stabilize long-range shots
  (≥16 blocks) or high-recoil guns. Prone grants an aim build multiplier and recoil
  reduction, at the cost of mobility.

## Target selection

Priority order (see `05-ping-system.md`):

1. Forced target (Threat Direction ping)
2. Ping threat (enemy-spotted ping)
3. Any LOS target — highest hit probability
4. Threat-direction fallback
5. Last known position (20-block radius)
6. Closest entity

## Combat behavior loop

- Soldiers acquire a target → move to a good firing position (cover/peek) → aim → fire.
- **Line of sight lost:** they may switch to **suppression fire** at the last known
  position (see `08-cover-and-suppression.md`).
- **Bullet path blocked:** if the path stays blocked too long, they switch targets.
- **Reload:** when the magazine is empty, soldiers reload from their own inventory,
  preferring to do so behind cover.
- **Heal:** below 50% HP they use healing items (see `03-entities-and-items.md`).

## Attack movement (Attack ping)

When ordered to **Attack**:

- Soldiers advance from cover to cover along the objective direction.
- They search for cover in a corridor toward the objective (24 blocks forward, 6 wide,
  later widening).
- They spread out to avoid clustering and keep pushing toward the objective.
- On arrival they hold and engage enemies from cover.

## Melee fallback (no TaCZ)

Without TaCZ, `hasGun=false`, range 3.0, melee attack damage 3.0.

## Config that affects combat

See `11-configuration.md` for all options. Key ones:

- `targetMonsters` (default true) — soldiers engage hostile mobs.
- `targetTargetEntities` (default true) — soldiers engage practice dummies.
- `squadFriendlyFire` (default true) — friendly-fire protection.
- `aim_quality.*` — accuracy tuning.
- `targeting.targetSwitchImprovement`, `targetReevaluateInterval`.
- `spacing.spacingDistance` (default 3.0) — minimum distance soldiers keep from each
  other while moving.

## Related files

- `combat/DetectionSystem.java`
- `combat/AimAccuracyManager.java`
- `combat/ExposureCalculator.java`
- `combat/FriendlyFireChecker.java`
- `entity/ai/SoldierCombatGoal.java`
- `combat/SquadThreatIntel.java`

---

[Home](Home) | [Previous](Squads-and-Fire-Teams) | [Next](Cover-and-Suppression)

