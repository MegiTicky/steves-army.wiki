[Home](Home) | [Previous](Garrison-and-Defense) | [Next](FAQ)

# Vehicles, Crew, and Armor

How soldiers interact with vehicles (Valkyrien Skies ships): the **vehicle wheel**
orders, the **Vehicle Crew** role with its manned stations, **mount handles**, and the
**armor doctrine** that governs how a squad reacts to enemy-crewed vehicles with its
**Anti-Tank** hunter.

## The vehicle wheel

The vehicle wheel is a second page of the ping wheel:

1. **Hold middle mouse** to open the ping wheel.
2. While holding, press the **cycle button** (default **right mouse**, client config
   `vehicleWheelCycleButton`) to flip to the vehicle page.
3. Pick a sector and release:
   - **MOUNT** — targeted soldiers board the targeted ship (prefer handle-linked
     seats; falls back to any free Create seat).
   - **DISMOUNT** — soldiers leave the ship, exiting at the mount handle when one is
     linked, with a short grace period before ship-extraction moves them to safe
     ground.
   - **MOUNT_CREW** — seat **Vehicle Crew** soldiers (see below).
4. The center dead zone cancels; orders respect the active fire-team scope.

The vehicle page can be disabled with the client config `enableVehicleWheel`.
Manual seating is also available via `/stevesarmy transport seat` and the
**Crew Assign Stick** (`steves_army:crew_assign_stick`): right-click selects owned
crew soldiers, shift-click a ship block seats them (6-block reach).

Soldiers refuse automatic re-boarding for a few seconds after a manual dismount
(`valkyrienskies.dismountReboardDelay`), and handle dismounts grant a short grace
period at the handle before ship-extraction relocates the soldier
(`vehicleMountHandles.dismountGraceTicks`).

## Vehicle Crew role

`steves_army:vehicle_crew` (enemy: `steves_army:enemy_vehicle_crew`).

- An unseated crew soldier behaves like a normal infantryman.
- It teleports to the nearest **free Create seat** on a VS2 ship (search radius 64
  blocks by default) and stays seated.
- While seated it mans a **Tallyho hull MG or periscope** within 16 blocks of its
  seat (requires the Tallyho mod): the station fires with **limited turret traverse**
  (3 deg/tick by default — the gun tracks instead of snapping) and **sustained-fire
  bloom** instead of recoil (short bursts stay accurate, long sprays degrade).
- A crewed hull MG also **suppresses last-known enemy positions** up to 128 blocks
  when no target is visible.
- Crewed optics have their own focused detection range (96 blocks by default),
  independent of infantry detection.
- Without Tallyho, crew soldiers seat and stay only. Requires VS2 for the role.
- Create with the Vehicle Crew Spawn Egg or the **Crew** entry in the role dropdown
  (conversion forces HOLD mode). Both friendly and enemy variants exist.

## Mount handles (VS Analog Warfare)

If the **VS Analog Warfare** (VAW) mod is present, its vehicle mount handles integrate
with the wheel orders (reflection-based, no hard dependency):

- **MOUNT** prefers the handle's linked seats, creating the seat entity if needed.
- **DISMOUNT** lets soldiers out **at the handle** instead of wherever they sat, and
  remembers the handle for the return trip.

Ships or seats without handle links fall back to plain free-seat behavior.

## Armor doctrine

Soldiers treat **enemy-crewed vehicles** as shared hard-target contacts
(`armorDoctrine.enabled`, default true):

- **Detection:** a vehicle is spotted via a crewed Tallyho turret, or via **crewed
  occupancy** (enemy vehicle-crew soldiers or anyone riding a seat aboard — no
  Tallyho needed). Detection is instant inside 48 blocks. Infantry merely standing on
  a hull never triggers a contact.
- Vehicle contacts **never change normal infantry behavior** — cover, peeking,
  posture, and navigation are unaffected. The doctrine only decides *who shoots the
  vehicle and how*.
- **The armor hunter:** only an **Anti-Tank-role soldier carrying an AT gun** (item id
  matching `atGunIdPatterns`: `rpg`, `rocket`, `launcher` — e.g. `tacz:rpg7`) is
  designated the squad's hunter. A rifleman who picks up a launcher does not hunt.
- The hunter stows the launcher and fights with its normal gun; the launcher is
  raised only while a **vehicle contact owns the engagement** or on a **heavy-fire
  suppress ping** (shelling the cover blocks around the pinged position — live
  vehicle contacts outrank the ping). The launcher is **never fired at infantry**.
- The hunter engages hull surfaces up to **96 blocks** with the ordinary direct-fire
  pipeline and keeps a **launcher-ammo reserve** so rockets are not wasted.
- **Squad reaction:** with AT support, riflemen **suppress the vehicle** (keep the
  crew buttoned); without AT support the squad uses an **avoid-and-displace**
  doctrine. `doctrineOverride` (AUTO / NO_AT / FORCE_AT) forces a branch for testing.

Enemy variants: `steves_army:enemy_anti_tank` hunts player vehicles through the same
vehicle branch and is hostile to everything except other enemy soldiers. Its spawn
egg auto-equips a `tacz:rpg7` plus an AK47 sidearm when TaCZ is present.

## Config summary

See [Configuration](Configuration) for full tables: `vehicleCrew`,
`vehicleMountHandles`, `armorDoctrine`, `valkyrienskies` (auto-transport + dismount
re-board delay), and the client `controls.enableVehicleWheel` /
`vehicleWheelCycleButton`.

## Debugging

- `/stevesarmy_debug armor off|minimal|verbose` — armor-doctrine logging and the
  doctrine debug renderer.
- `/stevesarmy_debug render crew` — vehicle crew seat/station debug.
- `/stevesarmy transport inspect <pos>` — list a ship's seats and passengers.
