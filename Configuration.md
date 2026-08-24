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

| Option | Default | Description |
|--------|---------|-------------|
| `targetMonsters` | true | Soldiers engage hostile mobs (zombies, skeletons, etc.). |
| `targetTargetEntities` | true | Soldiers engage practice dummies (TargetEntity). |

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

### `valkyrienskies`

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | true | Enable VS2 compatibility (ship avoidance, recovery). |
| `autoTransport` | true | Auto-mount nearby FOLLOW soldiers to Create seats when the owner boards a ship. |
| `maxTransportedSoldiers` | 32 | 0–64 | Max soldiers auto-transported with one owner. |

### `performance`

| Option | Default | Description |
|--------|---------|-------------|
| `optimizationLevel` | 1 | 0=compatibility, 1=conservative, 2=balanced, 3=aggressive. Higher reuses perception/target data longer; final firing validation is always exact. |

## Client config (`steves_army-client.toml`)

### `rendering`

| Option | Default | Description |
|--------|---------|-------------|
| `soldierHeldItemRenderDistance` | 24.0 | Max distance to render held items on soldiers. 0 = hide all; -1 = disable the optimization (always render). |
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

## Related files

- `StevesArmyConfig.java` (server)
- `client/StevesArmyClientConfig.java` (client)

---

[Home](Home) | [Previous](Integrations) | [Next](Commands)

