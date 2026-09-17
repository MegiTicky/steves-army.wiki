[Home](Home) | [Previous](Squads-and-Fire-Teams) | [Next](Cover-and-Suppression)

# Combat AI

This page explains how soldiers see enemies, aim, choose targets, and fight.
A companion page, [Cover and Suppression](Cover-and-Suppression), covers cover and
suppression.

## Detection (no x-ray)

Soldiers only "see" what they have **line of sight** to. Detection is a point system
per target:

- **Focused arc:** role-based range within ±45° of where the soldier is looking.
  Riflemen and enemy soldiers reach **72 blocks** (`basicDetectionDistance`);
  machine gunners reach **96 blocks** (`machineGunnerDetectionDistance`).
  - Base accumulation: **12.0 points/tick**.
- **Peripheral arc:** within 32 blocks, within ±90° (excluding focused).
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

- Soldiers in a squad **share threat intel**.
- If a squadmate recently reported a target, an observer gets a **50-point floor**
  while the target stays within 2 blocks of the reported position.
- Threats are remembered for ~30 s.

### Gunshot cues

Enemies detect shooters from gunfire too (TaCZ):

- **Muzzle flash:** adds points for enemies within the 180° peripheral arc with line
  of sight, falling off with distance.
- **Sound:** adds points in all directions; solid cover halves it.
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

- Soldiers aim down sights before firing.
- Combat firing requires `adsProgress >= 0.8`.
- Soldiers can fire on the move at reduced ADS threshold (`0.40`) with movement decay.

### Firing prone

- Soldiers may drop **prone** (low-crouch / swim pose) to stabilize long-range shots
  (≥16 blocks) or high-recoil guns. Prone grants an aim build multiplier and recoil
  reduction, at the cost of mobility.

### Prone / crawling behavior

- Soldiers use a custom low-crouch or swim pose when behind low cover.
- They can **crawl** along protected routes between cover positions.
- A custom movement controller slides soldiers to peek positions.
- TaCZ crawl/prone operations are used when available; entity pose is synchronized
  to the client.

## Grenade system

When **LesRaisins Tactical Equipments** is installed and `grenades.enabled` is true,
soldiers autonomously throw explosive grenades from their general inventory slots.

### Supported grenades

Soldiers use the generic `lrtactical:throwable` item with an NBT `ThrowableId` of
either `lrtactical:m67` (M67 fragmentation) or `lrtactical:rgn` (RGN offensive).

### How grenades work

- **Arc-based targeting:** Throws are planned using an arc search against live targets
  and shared squad threat intel. Soldiers can lob grenades at hidden or last-known
  enemy positions.
- **Safety checks:** Candidates are checked so grenades land clear of friendly soldiers
  (configurable safety margin, default 2.0 blocks).
- **Cooldowns:**
  - Personal cooldown: 600 ticks (30 seconds) between throws by one soldier.
  - Squad interval: 160 ticks (8 seconds) between throws by any soldier in the squad.
- **Range:** Min 6.0 blocks, max 32.0 blocks (configurable). Actual physical range is
  also limited by launch speed and bounce behavior.
- **Inaccuracy:** Configurable via `aimErrorScale` (default 1.0). Set to 0 for
  deterministic aiming.
- **Overthrow:** Landings are offset ~2.5 blocks beyond the target to clear near-side
  cover.

### Grenade command

- `/stevesarmy grenade <soldier> <target>` — force a grenade throw and report the
  result. Checks availability, range, safety, trajectory, and tactical eligibility.

See [Configuration](Configuration) for all grenade config options.

## Smoke deployment

When a fire team on an **attack objective** stays HEAVILY suppressed (fire-team
suppression past the heavy threshold) for 3 seconds, one member carrying a smoke
grenade autonomously deploys a **smoke screen**:

- Requires LesRaisins Tactical Equipments, `grenades.enabled`, and `smoke.enabled`
  (all default true). The grenade is an `lrtactical:throwable` with
  `ThrowableId=lrtactical:smoke_grenade` carried in general slots.
- Up to 3 grenades per screen (`grenadesPerScreen`), thrown by different members,
  spread perpendicular to the team-to-enemy line; the screen lands on the enemy
  position by default (`screenFraction = 1.0`).
- While the screen is active (15 s), the pinned team **may advance through it** and
  the team's suppression falls 5x faster.
- One deployment per fire team per 30 seconds.

## Dynamic firing gate

Firing pacing is not fixed — each engagement rolls a **firing personality**
(aggression + steadiness) that skews burst length (0.8–1.3x), burst gap, aim
threshold, cadence, and aim build rate. On top of that:

- **Suppressed reaction** (`suppressedFireMode`): `SPRAY` (default) lowers the aim
  gate so a pinned soldier shoots back sooner and less accurately; `HOLD` raises it
  so the soldier buttons up instead.
- **Miss-streak ratchet:** a burst that deals no damage raises the soldier's aim
  gate (up to 4 steps) and doubles target re-evaluation — the soldier demands a
  better solution instead of hammering the same shot. The streak cools off at
  1 step per 5 seconds without firing.
- **Fire discipline interplay:** CONSERVE raises the aim gate; SUPPRESSIVE lowers it
  and accepts only 30% of suppression dispersion shake. Machine gunners fire 12-shot
  suppressive bursts vs 6 for riflemen.
- **Fire-team blend:** the effective suppression driving a soldier's gate is
  `max(individual, 0.5 × fireteam level)`.
- Master switch `dynamicFiringEnabled` (default true); `personalityStrength`
  (default 0.6) scales the personality bias; off = exact legacy fixed pacing.

## Sidearm and AT weapon swap

- A soldier carrying a **sidearm** (gun in slot 4, rendered on the back) swaps
  weapons automatically: if its primary runs dry while it is actively fighting in
  the open (not in cover), it **draws the sidearm instead of reloading**, then swaps
  back once in cover or the fight ends (30-tick minimum hold, 100-tick re-arm
  lockout to prevent flicker).
- **Anti-Tank soldiers** swap between their normal gun and the launcher: the
  launcher is raised only while a vehicle contact owns the engagement or during a
  heavy-fire suppress ping, and is never fired at infantry.

## Hazard avoidance

Soldiers treat **fire, soul fire, lava, magma blocks, and barbed wire** (the
`steves_army:hazard_blocks` block tag, datapack-overridable) as impassable: the
pathfinder blocks hazardous positions, and cover candidates adjacent to hazards are
rejected.

## Hole rescue

Soldiers can become trapped in holes or inaccessible terrain. A rescue behavior
detects when a soldier is stuck and attempts to pathfind it out of the situation.
This prevents soldiers from getting permanently stuck in terrain after pathfinding
failures.

## Target selection

Priority order (see [Ping System](Ping-System)):

1. Forced target (Threat Direction ping)
2. Ping threat (enemy-spotted ping)
3. Any LOS target — highest hit probability
4. Threat-direction fallback
5. Last known position (20-block radius)
6. Closest entity

## Combat behavior loop

- Soldiers acquire a target → move to a good firing position (cover/peek) → aim → fire.
- **Line of sight lost:** they may switch to **suppression fire** at the last known
  position (see [Cover and Suppression](Cover-and-Suppression)).
- **Bullet path blocked:** if the path stays blocked too long, they switch targets.
- **Reload:** when the magazine is empty, soldiers reload from their own inventory,
  preferring to do so behind cover.
- **Heal:** below 50% HP they use healing items (see [Entities and Items](Entities-and-Items)).

## Attack movement (Attack ping)

When ordered to **Attack**:

- Soldiers advance from cover to cover along the objective direction.
- They search for cover in a corridor toward the objective (24 blocks forward, 6 wide,
  later widening).
- They spread out to avoid clustering and keep pushing toward the objective.
- On arrival they hold and engage enemies from cover.

## Melee fallback (no TaCZ)

Without TaCZ, soldiers have no firearms: range 3.0, melee attack damage 3.0.

## Config that affects combat

See [Configuration](Configuration) for all options. Key ones:

- `targetMonsters` (default true) — soldiers engage hostile mobs.
- `targetTargetEntities` (default true) — soldiers engage practice dummies.
- `squadFriendlyFire` (default true) — friendly-fire protection.
- `aim_quality.*` — accuracy tuning.
- `targeting.targetSwitchImprovement`, `targetReevaluateInterval`.
- `spacing.spacingDistance` (default 3.0) — minimum distance soldiers keep from each
  other while moving.
- `grenades.*` — grenade behavior (see above and [Configuration](Configuration)).
- `targeting.basicDetectionDistance` (default 72.0) — focused detection range for
  riflemen and enemy soldiers.
- `targeting.machineGunnerDetectionDistance` (default 96.0) — focused detection range
  for machine gunners.
