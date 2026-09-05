[Home](Home) | [Previous](Integrations) | [Next](Commands)

# Configuration

Config files are in the standard Forge config folder:

- Server config: `steves_army-server.toml`
- Client config: `steves_army-client.toml`

## Server config (`steves_army-server.toml`)

### `aim_quality`

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `baseAccuracy` | 0.75 | 0.1–1.0 | Max aim quality under ideal conditions (max hit probability). |
| `thresholdScale` | 0.35 | 0.0–1.0 | Fraction of target aim quality required before firing (auto/semi-auto). |
| `slowGunThresholdScale` | 0.60 | 0.0–1.0 | Same, for bolt-action/slow guns. |
| `buildRate` | 0.08 | 0.01–1.0 | Aim acquisition speed (lerp factor per tick). |
| `recoilScale` | 0.07 | 0.0–1.0 | Per-shot aim penalty from recoil. |
| `losDecayRate` | 0.15 | 0.0–0.5 | Aim decay/tick when target leaves line of sight. |
| `moveDecayRate` | 0.02 | 0.0–0.1 | Aim decay/tick while the soldier moves. |
| `targetMovePenalty` | 0.05 | 0.0–0.2 | Additional aim decay/tick when the target moves. |
| `switchReset` | 0.30 | 0.0–1.0 | Fraction of aim kept when switching targets. |
| `targetSwitchImprovement` | 0.2 | 0.0–1.0 | Min hit-prob improvement to justify switching targets. |
| `targetReevaluateInterval` | 20 | 5–100 | Ticks between target re-evaluation. |

### `friendly_fire`

| Option | Default | Description |
|--------|---------|-------------|
| `squadFriendlyFire` | true | Squad-friendly-fire protection for players/soldiers without a team. For team-based protection use `/team modify <team> friendlyfire false`. |

### `threat_system`

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `smoothBlendFactor` | 0.5 | 0.0–1.0 | Threat-direction smoothing (0.3 gradual … 0.7 responsive). |
| `smoothDecayTimeMs` | 60000 | 0–300000 | How long the smooth threat direction is remembered. |

### `targeting`

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `targetMonsters` | true | Boolean | Soldiers engage hostile mobs (zombies, skeletons, etc.). |
| `targetTargetEntities` | true | Boolean | Soldiers engage practice dummies. |
| `basicDetectionDistance` | 72.0 | 1.0–256.0 | Focused detection range for riflemen and enemy soldiers (blocks). |
| `machineGunnerDetectionDistance` | 96.0 | 1.0–256.0 | Focused detection range for machine gunners (blocks). |

### `spacing`

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `spacingDistance` | 3.0 | 1.0–10.0 | Minimum distance soldiers keep from each other while moving. |

### `explosion_suppression`

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `explosionSuppressionStrength` | 1.0 | 0.0–1.0 | Base suppression from an explosion at distance 0 with full exposure. |
| `explosionSuppressionRadius` | 24.0 | 1.0–64.0 | Max radius for explosion suppression. |
| `explosionShelterFloor` | 0.70 | 0.0–1.0 | Min exposure factor for soldiers in full cover vs blasts. |
| `explosionBurstWindowMs` | 250 | 50–2000 | Window for explosion burst damping. |
| `explosionBurstMultiplier` | 0.35 | 0.0–1.0 | Suppression multiplier for subsequent explosions in the burst window. |

### `grenades`

Controls autonomous soldier grenade behavior. Requires LesRaisins Tactical Equipments.

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `enabled` | true | Boolean | Allow soldiers to throw supported LesRaisins explosive grenades. |
| `personalCooldownTicks` | 600 | 0–12000 | Minimum ticks between one soldier's grenade throws (30 seconds). |
| `squadIntervalTicks` | 160 | 0–12000 | Minimum ticks between one squad's grenade throws (8 seconds). |
| `minRange` | 6.0 | 1.0–64.0 | Minimum distance for an autonomous grenade throw (blocks). |
| `maxRange` | 32.0 | 4.0–64.0 | Maximum configured distance for autonomous throws (blocks). |
| `safetyMargin` | 2.0 | 0.0–8.0 | Extra distance kept between blast candidates and friendlies (blocks). |
| `minThreatAccuracy` | 0.65 | 0.0–1.0 | Minimum remembered threat accuracy for throws at hidden targets. |
| `aimErrorScale` | 1.0 | 0.0–2.0 | Scales autonomous throw inaccuracy; 0 = deterministic aim. |
| `overthrowDistance` | 2.5 | 0.0–8.0 | Preferred horizontal distance beyond the target for landings (blocks). |
| `throwPowerScale` | 1.0 | 0.1–3.0 | Scales grenade launch speed. |

Notes:
- `personalCooldownTicks = 600` = 30 seconds between one soldier's throws.
- `squadIntervalTicks = 160` = 8 seconds between any soldier in the squad throwing.
- `maxRange` is the configured autonomous range. Actual physical range is also limited
  by launch speed and bounce behavior.
- The `/stevesarmy grenade` command uses physical range rather than the max-range setting.
- `aimErrorScale = 0.0` restores deterministic aiming.

### `valkyrienskies`

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | true | Enable VS2 compatibility (ship avoidance, recovery). |
| `autoTransport` | true | Auto-mount nearby FOLLOW soldiers to Create seats when the owner boards a ship. |
| `maxTransportedSoldiers` | 32 | Max soldiers auto-transported with one owner. |

### `performance`

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `optimizationLevel` | 3 | 0–3 | 0=compatibility, 1=conservative, 2=balanced, 3=aggressive. Higher reuses perception/target data longer; final firing validation is always exact. |
| `retryPolicyEnabled` | true | Boolean | Enable tactical retry suppression, emergency cover admission, and queue aging. |
| `perceptionFrameEnabled` | true | Boolean | Enable same-tick reuse of target, smoke, and visibility perception. |
| `pureEvaluatorShadowEnabled` | false | Boolean | Run the pure cover evaluator in shadow mode for normal cover searches. |
| `asyncCoverShadowEnabled` | false | Boolean | Run normal rifleman cover evaluation on a bounded worker in read-only shadow mode. |
| `asyncCoverPilotEnabled` | true | Boolean | Use bounded-worker selection for routine normal rifleman cover. |
| `asyncPathfindingEnabled` | true | Boolean | Enable bounded-worker soldier A* path searches. |
| `asyncPathfindingThreads` | 2 | 1–8 | Maximum worker threads for soldier path searches. |
| `asyncPathfindingQueueCapacity` | 16 | 1–128 | Maximum queued path searches before synchronous fallback. |
| `asyncPathfindingMaxPendingTicks` | 40 | 5–200 | Maximum time a soldier waits for an asynchronous path. |
| `exactPathValidationLimit` | 16 | 1–50 | Maximum exact navigation paths tested during one cover search. |
| `coverSearchFailureRetryTicks` | 20 | 1–200 | Delay before retrying an unchanged failed non-emergency cover search. |

## Client config (`steves_army-client.toml`)

### `rendering`

| Option | Default | Description |
|--------|---------|-------------|
| `soldierHeldItemRenderDistance` | 24.0 | Max distance to render held items on soldiers. 0 = hide all; -1 = disable the optimization (always render). |
| `showOwnedSoldierGlow` | true | Show the glowing outline on soldiers owned by the local player. |
| `showFriendlySoldierNameTags` | true | Show name tags for owned and allied soldiers. |
| `pingScale` | 0.8 | Global scale factor for ping icons and text. |
| `enemyContactPingBaselineSize` | 2.0 | Screen-space diameter (px) of enemy contact diamonds at 96+ blocks. |
| `enemyContactPingHeightOffset` | 0.5 | World-space height offset (blocks) above enemy heads for contact diamonds. |

### `controls`

| Option | Default | Description |
|--------|---------|-------------|
| `enableFireTeamWheel` | false | Enable the fire-team selector wheel (`P` / Ctrl + middle mouse). When disabled, use the cycle key (`` ` ``) instead. |

## Notes

- Config is loaded by Forge at startup; server config changes typically require a
  restart or a config reload.
- Most gameplay defaults are tuned for "believable" soldiers (not aimbots).
- `optimizationLevel` affects CPU usage vs. perception freshness; level 0 keeps old
  target-query behavior.
- `asyncPathfindingEnabled` enables bounded-worker A* searches for soldier navigation,
  reducing main-thread path computation. Increase `asyncPathfindingThreads` for large
  squads on multi-core systems.
