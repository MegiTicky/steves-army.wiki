[Home](Home) | [Previous](Integrations) | [Next](Commands)

# Configuration

Config files are in the standard Forge config folder:

- Server config: `steves_army-server.toml`
- Client config: `steves_army-client.toml`

## Server config (`steves_army-server.toml`)

### Optional soldier chunk loading (0.6.0)

Under `soldier_chunk_loading`, `enabled` defaults to `false`. When enabled, qualifying loaded friendly and enemy soldiers near a non-spectator player remain active beyond normal ticking distance. `distance` defaults to 256 blocks and accepts 16–1024. Tracking distance follows this setting. This does not discover soldiers in already-unloaded chunks and can increase server load.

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

### `dynamic_firing`

The dynamic firing gate (see [Combat AI](Combat-AI)).

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `dynamicFiringEnabled` | true | Boolean | Master switch: firing personalities, variable bursts, suppression-driven aim, miss-streak ratchet. False = exact legacy fixed pacing. |
| `personalityStrength` | 0.6 | 0.0–1.0 | How strongly a soldier's per-engagement personality skews pacing (burst 0.8–1.3x, gap 0.8–1.25x, threshold 0.9–1.1x, cadence 0.9–1.15x, build 0.85–1.2x). |
| `suppressedFireMode` | SPRAY | SPRAY/HOLD | Reaction of a pressured soldier returning fire: SPRAY lowers the aim gate (shoot back sooner, less accurately); HOLD raises it (button up). |
| `suppressionThresholdRelief` | 0.35 | 0.0–1.0 | SPRAY: aim-gate reduction at full suppression. |
| `suppressionThresholdTighten` | 0.40 | 0.0–1.0 | HOLD: aim-gate increase at full suppression. |
| `suppressionSigmaScale` | 2.0 | 0.0–5.0 | How much shot dispersion widens at full suppression. |
| `fireteamBlend` | 0.5 | 0.0–1.0 | How much fireteam-level suppression feeds the individual's firing state (effective = max(individual, blend × team)). |
| `dutySuppressionFactor` | 0.3 | 0.0–1.0 | Fraction of suppression shake accepted while firing under SUPPRESSIVE discipline. |
| `missStreakStep` | 0.12 | 0.0–0.5 | Aim-gate increase per ineffective burst (target took no damage). |
| `missStreakCap` | 4 | 0–8 | Maximum counted ineffective bursts. |
| `missStreakRecoveryScale` | 0.5 | 0.0–2.0 | Extra burst recovery time per ineffective burst. |
| `missStreakDecayTicks` | 100 | 20–600 | Ticks without shooting for one streak step to cool off. |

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
| `spacingDistance` | 3.0 | 1.0–10.0 | Separation used while moving and selecting defensive positions, including prone firing lanes. |

### `explosion_suppression`

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `explosionSuppressionStrength` | 1.0 | 0.0–1.0 | Base suppression from an explosion at distance 0 with full exposure. |
| `explosionSuppressionRadius` | 24.0 | 1.0–64.0 | Max radius for explosion suppression. |
| `explosionShelterFloor` | 0.70 | 0.0–1.0 | Min exposure factor for soldiers in full cover vs blasts. |
| `explosionBurstWindowMs` | 250 | 50–2000 | Window for explosion burst damping. |
| `explosionBurstMultiplier` | 0.35 | 0.0–1.0 | Suppression multiplier for subsequent explosions in the burst window. |

### `fireteam_suppression`

Fire-team-level suppression tracking (see [Squads and Fire Teams](Squads-and-Fire-Teams)).

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `enabled` | true | Boolean | Enable fireteam-level suppression tracking (slow EMA of member suppression). |
| `riseRate` | 0.01 | 0.0001–1.0 | EMA rise rate per tick (~11s to 90% of target). |
| `fallRate` | 0.002 | 0.0001–1.0 | EMA fall rate per tick (~25s half-life). |
| `suppressionImpulse` | 0.08 | 0.0–1.0 | Instant impulse per member newly suppressed. |
| `casualtyBump` | 0.35 | 0.0–1.0 | One-time bump when a fireteam member dies. |
| `incomingPressureDecay` | 0.97 | 0.8–1.0 | Per-tick decay multiplier for incoming fire pressure. |
| `superiorityDampening` | 0.7 | 0.0–1.0 | How much fire superiority dampens suppression rise. |
| `suppressionThreshold` | 0.30 | 0.0–1.0 | Team level for the SUPPRESSED state. |
| `heavyThreshold` | 0.60 | 0.0–1.0 | Team level for the HEAVY state. |
| `peekBlockThreshold` | 0.45 | 0.0–1.0 | Team level at which HOLD pressured peeks are hard-blocked. |
| `holdNotifyTicks` | 120 | 0–10000 | Ticks HEAVY must be sustained before a chat alert. |
| `notifyCooldownTicks` | 600 | 0–100000 | Cooldown between chat alerts. |

### `tactical_coordination`

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `recoverySafetyPeekMs` | 2000 | 0–20000 | Safety window after team suppression recovery before peeks resume. |
| `coverSoftFactor` | 0.5 | 0.0–1.0 | How strongly team suppression softens cover-seeking. |
| `coverWaitTimeoutTicks` | 120 | 0–1000 | Ticks a team-suppressed soldier waits before forcing action. |
| `fireteamHeavyHoldReposition` | true | Boolean | Allow a HEAVY-held team to reposition after a sustained hold. |
| `groupCohesionBandBlocks` | 8.0 | 1.0–64.0 | Cohesion band distance between teams. |
| `groupAheadDwellMult` | 1.6 | 1.0–5.0 | Dwell multiplier for teams ahead of the squad. |
| `groupBehindDwellMult` | 0.6 | 0.2–1.0 | Dwell multiplier for trailing teams. |

### `smoke`

Autonomous smoke-screen deployment for heavily suppressed attacking fireteams
(requires LesRaisins Tactical Equipments and `grenades.enabled`; see [Combat AI](Combat-AI)).

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `enabled` | true | Boolean | Allow suppressed attacking fireteams to deploy a LesRaisins smoke screen. |
| `triggerHoldTicks` | 60 | 0–1200 | How long a fireteam must stay heavily suppressed during an attack before smoke (3 s). |
| `fireteamCooldownTicks` | 600 | 0–24000 | Minimum ticks between smoke deployments by one fireteam (30 s). |
| `screenFraction` | 1.0 | 0.1–1.0 | Where the screen lands on the team→enemy line (1.0 = on the enemy). |
| `advanceUnderSmoke` | true | Boolean | The pinned team may advance through its own smoke screen. |
| `screenDurationTicks` | 300 | 40–1200 | How long the screen keeps enabling the advance (15 s). |
| `grenadesPerScreen` | 3 | 1–6 | Smoke grenades per deployment, from different members. |
| `fallRateMultiplier` | 5.0 | 1.0–20.0 | Multiplier on the team suppression fall rate while the screen is up. |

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

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `enabled` | true | Boolean | Enable VS2 compatibility (ship avoidance, recovery). |
| `autoTransport` | true | Boolean | Auto-mount nearby FOLLOW soldiers to Create seats when the owner boards a ship. |
| `maxTransportedSoldiers` | 32 | 0–64 | Max soldiers auto-transported with one owner. |
| `dismountReboardDelay` | 100 | 0–1200 | Ticks a soldier refuses auto re-boarding after a manual dismount (wheel Dismount or `transport release`). |

### `vehicleCrew`

The vehicle crew role (requires VS2; Tallyho adds the stations; see [Vehicles, Crew, and Armor](Vehicles-Crew-and-Armor)).

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `enabled` | true | Boolean | Enable the vehicle crew role. |
| `seatSearchRadius` | 64.0 | 4.0–256.0 | How far an unseated crew soldier looks for a free Create seat (teleports to it). |
| `stationReach` | 16.0 | 2.0–64.0 | How far a seated crew soldier may man a hull MG / periscope from its seat. |
| `detectionDistance` | 96.0 | 16.0–512.0 | Focused detection distance for crewed optics, independent of infantry detection. |
| `traverseSpeedDegPerTick` | 3.0 | 0.5–30.0 | Max turret/optic rotation speed (deg/tick); tracking takes time. |
| `bloomPerShot` | 0.06 | 0.0–1.0 | Sustained-fire bloom added per shot (replaces recoil for a stabilized mount). |
| `bloomMax` | 1.0 | 0.0–3.0 | Max bloom; final sigma is multiplied by (1 + bloom). |
| `bloomDecayPerTick` | 0.02 | 0.0–1.0 | Bloom lost per tick while not firing. |
| `dutyScanInterval` | 20 | 5–200 | Ticks between scans for a free station while seated. |
| `seatScanInterval` | 40 | 5–400 | Ticks between scans for a free seat while unseated. |
| `suppressionEnabled` | true | Boolean | Hull MG crews suppress last-known enemy positions when no target is visible. |
| `suppressionRange` | 128.0 | 16.0–256.0 | Max distance of a last-known position a hull MG will suppress. |

### `vehicleMountHandles`

VS Analog Warfare mount-handle links (reflection-based; see [Vehicles, Crew, and Armor](Vehicles-Crew-and-Armor)).

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | true | Wheel MOUNT prefers handle-linked seats (creating them when needed); wheel DISMOUNT exits at the handle. |
| `dismountGraceTicks` | 100 | Ticks a soldier may stand at a mount handle inside the ship after a handle dismount before ship-extraction moves it to safe ground. |

### `armorDoctrine`

Vehicle detection and the anti-tank role (see [Vehicles, Crew, and Armor](Vehicles-Crew-and-Armor)).

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `enabled` | true | Boolean | Soldiers detect enemy-crewed vehicles as shared hard-target contacts; vehicle contacts never change infantry cover/peeking/navigation behavior. |
| `detectionDistance` | 48.0 | 8.0–256.0 | Range at which an actively crewed enemy vehicle turret is noticed (instant inside). |
| `engagementMaxRange` | 96.0 | 8.0–256.0 | Max range at which the designated armor hunter opens fire on a vehicle. |
| `atGunIdPatterns` | [rpg, rocket, launcher] | string list | Gun-ID substrings that count as anti-armor weapons (e.g. `tacz:rpg7`). Only an ANTI-TANK-role soldier carrying one is the squad's hunter. |
| `doctrineOverride` | AUTO | AUTO/NO_AT/FORCE_AT | Force the reaction branch for testing. |
| `occupancyVehicleDetection` | true | Boolean | Detect ships as enemy vehicles when enemy CREW are aboard (vehicle-crew-role soldiers or seat riders). Infantry standing on a hull never triggers a contact. Works without Tallyho. |

### `skins`

| Option | Default | Description |
|--------|---------|-------------|
| `randomizeOnSpawn` | false | Give newly spawned soldiers a random skin from `<game dir>/stevesarmy/skins/*.png` (vanilla player-skin format). |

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

### Wheel controls and fireteam HUD (0.6.0)

Client settings provide HOLD (default) and CLICK wheel interaction modes. CLICK opens on a press, confirms with left-click, cancels with Escape or the opener button, and uses right-click to change command/vehicle pages. The optional fire-team wheel remains disabled by default. The compact fireteam HUD has configurable detail toggles for its squad/order, progress, arrival estimate and suppression information.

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
| `enableVehicleWheel` | true | Enable the vehicle wheel page (MOUNT / DISMOUNT / MOUNT_CREW) reachable from the ping wheel. |
| `vehicleWheelCycleButton` | RIGHT | Mouse button that switches wheel pages while a wheel is open. |

## Notes

- Config is loaded by Forge at startup; server config changes typically require a
  restart or a config reload.
- Most gameplay defaults are tuned for "believable" soldiers (not aimbots).
- `optimizationLevel` affects CPU usage vs. perception freshness; level 0 keeps old
  target-query behavior.
- `asyncPathfindingEnabled` enables bounded-worker A* searches for soldier navigation,
  reducing main-thread path computation. Increase `asyncPathfindingThreads` for large
  squads on multi-core systems.
