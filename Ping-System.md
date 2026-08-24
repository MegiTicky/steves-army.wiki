[Home](Home) | [Previous](Controls) | [Next](Squads-and-Fire-Teams)

# Ping System

The ping wheel (hold middle mouse) is how you command your squad. There are **8 ping
types**. Each ping is sent with the currently active **fire-team scope** (ALL or a
specific team), so pings can be issued to the whole squad or one team.

The ping target is the world position you're aiming at (ignoring glass and
non-colliding vegetation, but keeping fences/rails as valid targets).

## Ping types

| Type | Translation | Color | What it does |
|------|-------------|-------|--------------|
| **Go To** | `ping.steves_army.go_to` | Green | All targeted soldiers move to the position, switch to **HOLD** mode at that spot, and clear their current cover. Movement is persistent (re-path while moving). |
| **Attack** | `ping.steves_army.attack` | Red | All targeted soldiers attack/advance on the position: they move from cover to cover toward the objective and engage enemies on the way. Sets HOLD mode at the objective. |
| **Threat Direction** | `ping.steves_army.threat_direction` | Orange | Marks an enemy bearing. Soldiers set their threat direction toward that position and treat it as a **forced target position** for a short time. |
| **Suppress Area** | `ping.steves_army.suppress_area` | Red | Soldiers lay down suppressive fire into a zone around the position for a duration (see below). |
| **Follow** | `ping.steves_army.follow` | Cyan | Squad switches to **FOLLOW** mode and all threat/cover data is cleared. |
| **Hold** | `ping.steves_army.hold` | Orange | Squad switches to **HOLD** mode at their current position and all threat data is cleared. |
| **Send** | `ping.steves_army.send` | Cyan | **One soldier** (the nearest available one) is sent to the position. Sets HOLD mode there and clears its cover. Used to dispatch a single soldier. |
| **Location** | `ping.steves_army.location` | Blue | Visual only — marks a point of interest for the team. No order is given. |

### How pings are routed (scope)

- A ping is delivered to the **squad's soldiers** (your owned soldiers), filtered by the
  active fire-team scope. If the scope is a specific team, only soldiers in that team
  receive the ping.
- If you have no squad, the ping falls back to **owned soldiers within 100 blocks**.
- **Send** picks the nearest *not-already-dispatched* soldier; if all are dispatched,
  it re-sends the nearest one.
- **Go To**, **Send**, and **Attack** also clear any stale Attack target before applying
  the new order.
- Pings are broadcast to **all players on your scoreboard team** (or everyone if you
  have no team) as world markers, except Follow/Hold which are order-only.

## Ping markers (visual)

- Pings render as **diamond markers** with a distance label and ping type text.
- Lifetime: ~7 seconds.
- Marker scale is distance-based: `2.0 / distance^0.3`, clamped to 0.5–2.0, times the
  client config `pingScale` (default 0.8).
- Pings are only shown within 1–256 blocks; outside that they are suppressed.
- Only pings in the same dimension as you render.

## Ping memory / timers (server-side)

These matter for how orders behave over time:

| Ping | Memory (from code) |
|------|--------------------|
| Go To / Send move target | 15 s (`PING_MOVE_MEMORY_MS`) — but Go To is *persistent* until reached |
| Threat Direction | 20 s (`PING_THREAT_MEMORY_MS`) |
| Forced target (from Threat Direction) | 10 s (`FORCED_TARGET_MEMORY_MS`) |
| Suppress Area | 10 s (`PING_SUPPRESS_MEMORY_MS`) |
| Attack | 60 s (`ATTACK_MEMORY_MS`) |

## Suppress Area details

- Sets a suppression target position for the squad.
- Soldiers without a target will suppress that area for a duration
  (4–10 seconds; `PING_SUPPRESS_MIN/MAX_DURATION_TICKS` = 80/200 ticks).
- The suppression zone radius used for aim-point spread is **15 blocks**
  (`SUPPRESSION_ZONE_RADIUS`).
- Soldiers fire bursts into the zone (see `08-cover-and-suppression.md`).

## Order priority (combat goal)

Targets are acquired in this priority order (from `SoldierCombatGoal`):

1. **Forced target** — from a **Threat Direction** ping (nearest entity within 20
   blocks with LOS).
2. **Ping threat** — from an enemy-spotted ping.
3. **Any LOS target** — highest hit probability.
4. **Threat-direction fallback** — entity closest to the primary threat direction.
5. **Last known position** — entity nearest the last known position (20-block radius).
6. **Closest entity** — nearest entity regardless of LOS.

This means a **Threat Direction** ping is the strongest way to tell a soldier "shoot
something over there".

## Move / attack behavior

- **Go To / Send:** soldiers navigate to the point, spreading out so they don't
  cluster (spacing logic assigns each soldier a lane/offset). On arrival the Go To
  order completes and the soldier holds.
- **Attack:** soldiers advance from cover to cover (see `07-combat-ai.md`), preferring
  cover along the objective direction, and fire at enemies they spot on the way.

## Related files (for reference)

- `ping/PingType.java` — the 8 enum values and colors
- `ping/PingManager.java`, `ping/Ping.java` — client marker lifetime/scale
- `network/PingMessage.java` — server routing, scope filtering, Send selection
- `entity/SoldierEntity.java` → `receivePing(...)` — exact per-type behavior

---

[Home](Home) | [Previous](Controls) | [Next](Squads-and-Fire-Teams)

