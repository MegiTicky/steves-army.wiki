[Home](Home) | [Previous](Cover-and-Suppression) | [Next](Integrations)

# Respawn and Revival

## Respawn as a squadmate

When you die with living soldiers in your squad, you don't necessarily respawn at your
bed/spawn — you respawn **as your nearest living soldier** instead.

### How it works

1. You die.
2. The mod looks up your squad and finds your **living soldiers**.
3. The **nearest** living soldier is chosen as your respawn target.
4. A short **camera transition** plays (the camera moves toward the soldier over
   ~40 ticks; the player is teleported near the soldier at tick 10).
5. On respawn, you spawn at the soldier's position, facing the same direction.

### What you get

- Your health is restored to 20 and food to 20.
- **The soldier's equipment is transferred to you**:
  - The soldier's main-hand gun goes into your hotbar (selected slot).
  - The soldier's armor is equipped on you.
  - Other items go into your inventory (dropped if full).
  - If the gun is a TaCZ weapon, it's initialized for you (magazine refilled).
- **The soldier is consumed**: removed from your squad and discarded from the world.

### Edge cases

- If you have **no living soldiers**, you respawn normally.
- If your chosen soldier **dies while you're on the death screen**, the mod switches to
  another living soldier (or respawns you normally with a message).
- If the respawn soldier is lost entirely, you get a normal respawn.
- PlayerRevive bleeding is respected (see below) — the respawn decision is deferred
  while you're downed.

## Soldier-assisted revival (PlayerRevive)

If the **PlayerRevive** mod is installed:

- When you're **downed/bleeding**, nearby friendly soldiers within **3 blocks** will
  help you.
- Every 5 ticks, each nearby soldier adds revive progress
  (`progressPerSoldier × number of soldiers`).
- Multiple soldiers revive you faster.
- If you bleed out or give up, the soldier-respawn logic above takes over.

## Related files

- `respawn/PlayerDeathHandler.java`
- `respawn/SoldierRespawnManager.java`
- `respawn/RespawnCameraController.java`
- `respawn/RespawnTickHandler.java`
- `compat/PlayerReviveCompat.java`

---

[Home](Home) | [Previous](Cover-and-Suppression) | [Next](Integrations)

