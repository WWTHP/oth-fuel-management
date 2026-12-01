# Project: FuelManagement

Project layer for `WWTHP/oth-fuel-management`. Game layer: [Over the Hill](../games/over-the-hill/README.md).

Every car has a fuel tank. Driving drains it, any **house** (a `Cabin` point of interest) or the **mechanic** (Gunther, the `Merchant` point of
interest) refills it, and **side jerry cans** (cosmetic) add range. Design goal: a trip from a house to a question
mark and back is relaxed; distant question marks need planning. When the tank runs dry the car
goes into **limp mode**, crawling worse than a car at maximum damage, until it reaches a house.
In multiplayer, a player can **siphon** fuel from another player's car parked right next to theirs.

Current version: `Mod.Version` in `FuelManagement/Mod.cs`. Settings: the settings hub tab **Fuel**
(F5); without the hub, menu key **F10**. Siphon key **F11** (hold). Settings in `MelonPreferences.cfg [FuelManagement]`. Each player's game owns only its
own tank. The only network traffic is siphoning (Fusion tag `"FUEL"` `0x4C455546`, protocol 1),
sent only to peers known to run the mod.

## Layout

| File | What |
| --- | --- |
| `Mod.cs` | lifecycle wiring |
| `Settings.cs` | all settings (range, tanks, refuel, limp) + the saved fuel level |
| `Car.cs` | finds the local car (`VehicleInput` with input authority), its `Rigidbody`, `CarDamageSystem`, and mounted `VehicleUpgradeObject` parts → extra-tank count |
| `Houses.cs` | scans `PointOfInterest`s: `Cabin`s (houses) and the `Merchant` (mechanic) are fuel stops, everything else counts as a question mark; calibrates the range |
| `Fuel.cs` | per-frame loop: burn by distance + climb, refuel near a house, low-fuel warnings, limp on/off, save |
| `Limp.cs` | limp mode via the game's own `DamageEffects` curves, made harsher by `Core/LimpTargets` |
| `Siphon.cs` | siphoning: request/answer between receiver and donor, hello/peer tracking |
| `Net.cs` | Fusion messaging, copied from `snippets/over-the-hill/FusionNet.cs.txt` (tag `FUEL`) |
| `Hud.cs` | bar gauge (level, km left, nearest house). No pop-up messages |
| `Menu.cs` | settings (`DrawBody` = hub tab "Fuel"; F10 window without the hub), Fill tank, reset; saves when closed / tab left |
| `HubTab.cs` | settings hub snippet (mod-template `snippets/generic/HubTab.cs.txt`) |
| `StockDial.cs` | default gauge: a clone of the game's own tilt dial (horizon frozen, car hidden) with a needle and TMP readout, placed to their right |
| `FuelDial.cs` | fallback dial drawn with IMGUI when the stock dial can't be cloned |
| `HudAnchor.cs` | finds the game's gauges on screen: the tilt dials (`ContextUIInclineIndicator`); else `CarHealthUI`, `ContextUIEngineRPMDisplay`, `ContextUIOdometerPanel` |
| `Core/HudLayout.cs` | gauge placement: centred `12 px` above the game's bottom-left gauge cluster, plus offsets |
| `Core/FuelTank.cs` | tank level, burn/refuel maths |
| `Core/RangeCalibration.cs` | range from the house/question-mark layout |
| `Core/Trip.cs` | per-frame distance/climb with teleport guard; extra-tank keyword matching |
| `Core/LimpTargets.cs` | limp speed limit (max-damage speed capped at `LimpMaxKmh`) and torque (× `LimpPower`) |
| `Core/SiphonWire.cs` | siphon packet format; strict parser for untrusted packets |
| `Core/SiphonMath.cs` | request size (room in tank) and grant (keeps the donor's reserve) |

## Design

### Consumption
Fuel is measured in **metres of flat-road range**. Each frame burns
`(distance + climb × ClimbCost) / range` of a tank. Downhill is free. Frame steps over 30 m
(respawn, fast travel) are ignored.

### Range
Default: a fixed `FixedRangeKm` (8 km) full tank (user preference after the first test).

Optional AutoRange (off by default):
For every question mark, take the straight-line distance to its nearest house. The
`AutoPercentile` (0.75) of those is a typical trip leg:

```
range = leg × 2 (there and back) × AutoWinding (1.5) × AutoComfort (1.6) × RangeScale
```

So a typical round trip uses ~60% of a tank. A question mark twice as far from any house as the
typical one needs ~125%: out of reach without jerry cans or a stop at another house on the way.
Clamped to 2–60 km. Before the map is measured, `FixedRangeKm` applies. The log prints the distance stats (`p50/p75/p95/max`) and the resulting range, so
tuning can start from real numbers.

### Extra tanks
Every mounted part whose `VehiclePartSO` name contains a `TankKeywords` keyword (`jerry,fuel,tank`)
adds `TankBonus` (+40%), up to `MaxExtraTanks` (2). Identical copies (one on each side) count separately. The game's assets contain
`Side_Jerry Cans` / `Side_Jerrycan`. **Unconfirmed in game** which name the mounted part
reports; the log lists every mounted part on change (`Mounted parts: [...]`).

### Refuel
Within `RefuelRadius` (40 m) of a house or the mechanic, moving under 4 m/s, the tank fills in `RefuelSeconds` (6 s).
Refuelling starts only below 97% (99% in 0.1.1), so idling at a full tank near a house doesn't flicker between
"refuelling" and "full" (0.1.0 logged "Tank full." 861 times in one session).

### Gauge
Default: a **clone of the game's own tilt dial** (`StockDial`). The 0.2.0 log listed the
dial's parts (`RollIndicator/Mask/{BlurredBackground, RotatingPart/{Terrain, Sky, GroundLine,
Car}, Border, Lines}`). The right-hand dial is instantiated under an inactive holder, and its
`ContextUIInclineIndicator` is removed before anything wakes, so the game never drives it. Then:
horizon level, car hidden, a white needle on the horizon centre (E left → F right over the top;
amber ≤ 25%, red ≤ 10% or LIMP), tick marks every 10% over the top (the stock `Lines` image only has side ticks, so it's hidden), `FUEL` in the upper half, and km left plus house distance or
state in the band, in the game's TMP font (taken from the RPM display). Siphon messages sit
above it. It's placed one dial-spacing right of the right-hand dial (or by the parent's layout
group), and shows and hides with it. The log line is `Fuel dial cloned from ...`. CrashGuard
stage `dial`.

The first attempt (0.2.0 test) drew a look-alike with IMGUI. The user found its text hard to
read and its style didn't match. It's kept as the fallback (`FuelDial`, text now 30% larger),
described below.

Fallback **dial** styled like the game's tilt dials (`ContextUIInclineIndicator`): dark
disc, white ticks every 10% (red below 15%), light-grey lower band. The needle sweeps over the top
half from E (left) to F (right). The band shows km left and the nearest house. The caption reads
`FUEL` (`FUEL +1` with a jerry can), or `LIMP` / `REFUEL` / `SIPHON` / `SIPHONED`. Same size as
the tilt dials, to their right, spaced like they are (`HudLayout.PlaceDial`). Drawn with IMGUI
from two generated textures, so no game assets are needed. On first sight of the tilt dials the log
lists their parts (`Tilt dial parts ...`: sprite names, colours, sizes), so a later version could
reuse the game's own sprites. `GaugeDial` off = the bar below.

Bar: drawn with IMGUI, centred just above the game's own car gauges, found from their
`RectTransform`s every 2 s (works at any resolution/HUD scale). `HudOffsetX/Y` nudge it.
With no gauges found (or `HudAlign` off) it sits bottom left. The log prints the found rects
(`HUD anchors [...] → cluster (...)`). No pop-up text: the gauge is the only indication.

### Limp mode
`CarDamageSystem` debuffs a damaged car by scaling `originalSpeedLimit` / `originalMaxTorque`
with its `DamageEffects` curves (`maxSpeedMultiplier`, `torqueMultiplier`). With an empty tank
the mod evaluates those curves at their worst end and writes the result into the vehicle's
`speedControl.speedLimit` (limiter on) and the engine torque field that matches
`originalMaxTorque` (`peakRpmTorque` or `torqueCapLimit`), every `LateUpdate` so it wins over the
game's own debuff update. The real damage value is never touched, so repairs, the health UI and
the multiplayer damage state are unaffected. On refuel the captured settings are restored and
`ApplyDriveabilityDebuffs()` re-applies real damage. Fallback multipliers
(`LimpFallbackSpeed` 0.35, `LimpFallbackTorque` 0.4) apply if the curves can't be read.
`accelerationMultiplier` isn't reproduced: what the game applies it to isn't visible from the stubs.

Since 0.2.0 it's harsher than maximum damage (user request): the speed limit is also capped at
`LimpMaxKmh` (10 km/h) and the torque multiplied by `LimpPower` (0.5). Both are F10 sliders and
apply immediately (targets are recomputed every frame). Very low power may make steep hills
impossible; the F10 "Fill tank" button is the escape hatch in single player.

### Siphoning (multiplayer)
Hold `SiphonKey` (F11) with your car stopped (< 2 m/s) within `SiphonRadius` (6 m, centre to
centre) of another player's car. Each tank exists only in its owner's game, so it's a
request/answer exchange, one request in flight at a time, every 0.5 s:

1. Receiver → `SiphonRequest(id, donor, receiver, amount)`: amount = `SiphonRate` (0.1 tank/s) ×
   0.5 s, limited to the room in its tank.
2. Donor checks: fuel system on and `AllowSiphon`; it sees the receiver's car within radius + 3 m
   (its own view, so a distant player can't drain it); gives at most what's above its
   `SiphonReserve` (15%). It subtracts that and answers `SiphonGive(id, …, amount, code)`.
3. Receiver adds exactly the given amount, so fuel is neither created nor lost. Unanswered
   requests stay creditable for 30 s. With no answer after 2.5 s the gauge says the other driver
   (and the host) need the mod, and it retries every 2.5 s.

Amounts are fractions of a tank (≤ 0.25 per packet). Packets go out via `Net.Broadcast` (on a
client: to the host, which relays to modded peers), naming donor and receiver; others ignore
them. A one-byte `Hello` announces the mod; the host replies so clients know it's modded.
The gauge shows `siphoning` / `being siphoned` and, while the key is held, a status line above it.

## Riskiest assumptions (check in the first in-game run)

1. Writing VPP `speedControl` / `engine` settings at runtime takes effect (the game's own debuffs
   do the same, but it's unconfirmed). Log: `Limp mode ON. speed limit ... → ...`. **Not yet
   exercised** (0.1.0 test never ran dry).
2. Fuel stops = `Cabin`s and the `Merchant` (since 0.3.2), question marks = all other POI types. Confirmed in 0.1.0 log:
   `Scenic=2, Generic=21, Cabin=6, Portal=1, ItemRecovery=1, Trail=3, Merchant=1` on the first map;
   nearest-house p50 389 m, p75 494 m, max 1069 m (auto range would be 2.4 km).
3. The jerry can part's name matches a keyword. Log: `Mounted parts: [...] → N extra tank part(s)`.
   0.1.0 test had no jerry cans mounted; part names look like `Side_Tool_Sledgehammer`, so
   `Side_Jerry...` is expected.
4. POIs stream in: the calibration grows as more are found, so the range can change early in a
   session (fuel is stored as a fraction, so the level doesn't jump).
5. The game's gauges are found and are the bottom-left cluster. Log: `HUD anchors [...]`.
6. Siphoning: `VehicleInput.Object.InputAuthority` identifies each car's driver on every peer
   (same approach as AbominableSnowman's `Cars.cs`), and remote car transforms are close enough
   to the true positions for a 6 m (+3 m slack) check.

## In-game test plan

1. Single player, start near a house: gauge shows 100% and `house 0.0 km`, centred above the
   game's gauges. Log has the POI line and `HUD anchors`.
2. Drive to a nearby question mark and back: expect roughly 40–70% used. Refuels at the house
   (log: `Refuelling at a house or the mechanic from N%.`, then `Tank full.` once). Same at the
   mechanic (Gunther).
3. Mount side jerry cans: gauge shows `+1 can` and more km.
4. Menu (F10) → Range scale 0.3, drive until empty: gauge shows LIMP, car crawls.
   Crawl to a house: refuels, limp off, speed back to normal (and still damaged if it was).
5. Limp: top speed ≈ 10 km/h; F10 limp sliders change it live. Log: `Limp mode ON ... cap 10 km/h`.
6. Multiplayer (host + one client, both modded): log shows `Multiplayer link ready.` and
   `Player N has the fuel mod`. Park side by side, hold F11 on the emptier car: gauge says
   `siphoning`, the other says `being siphoned`; the donor stops at 15%. Drive apart: stops.
   Turn off "Let other players siphon from me" on the donor: receiver sees "doesn't allow".
7. Multiplayer with a vanilla player: no errors on their side; holding F11 next to them says
   "no answer".
9. Dial: a third stock-looking dial right of the tilt dials; needle at F when full, red with
   LIMP when empty, readable km/house text. Hides with the stock dials (e.g. menus).
   Log: `Fuel dial cloned from RollIndicator ...` (no `Couldn't build the fuel dial` warning).
8. Other mods (WombatGD, AbominableSnowman) still sync: the receive hook chains (log
   `chained after another mod's hook` on whichever loads last).

## Changelog

| Version | Date | Change |
| --- | --- | --- |
| 0.3.2 | 2026-11-30 | The mechanic (Gunther, the `Merchant` point of interest) fills the tank like a house, and counts as a fuel stop for the nearest-stop distance and the auto range. Before, only houses refuelled and the mechanic counted as a question mark. |
| 0.3.1 | 2026-11-30 | Multiplayer: joining players were kicked ~10 s after spawning since the 2026-11-30 game update. The network hook passed only the game's message types 1 and 2 to the game and dropped the new room-code message (3); it now passes everything except other mods' tags. |
| 0.3.0 | 2026-11-17 | Menu is a tab in the settings hub (F5); F10 only opens it when the hub isn't installed. Laid out in sections (tank, gauge, empty tank, siphon) with a Reset defaults; settings save when the menu closes instead of on every slider move. |
| 0.2.3 | 2026-11-17 | Every mounted extra-tank part counts (a can on each side = +2), still capped at `MaxExtraTanks` (2). Before, identical names counted once. |
| 0.2.2 | 2026-11-16 | Fuel dial: own tick scale over the top (every 10%, majors at E/½/F, red at 0–10%) replacing the stock side-only `Lines`; FUEL caption moved off the horizon. 0.2.1 test: clone worked (font NunitoSans-Bold SDF, no layout group). |
| 0.2.1 | 2026-11-16 | Fuel dial is now a clone of the game's own tilt dial (needle, TMP text); the drawn dial is only a fallback. 0.2.0 test: tilt-dial anchor found, limp ON/OFF worked (2.8 m/s, torque 43–48), multiplayer hook chained cleanly; drawn dial hard to read / off-style. |
| 0.2.0 | 2026-11-16 | Limp mode harsher (10 km/h cap, half max-damage power, F10 sliders). Multiplayer siphoning (hold F11 next to another car). Gauge anchored on the tilt dials (0.1.1 test at 3440x1440: no anchor matched, health UI is a full-screen container, RPM display is bottom right; hand-tuned offsets reset once via `HudLayoutVersion`). Refuel restarts below 97%. Dial gauge styled like the stock dials (bar still available). 0.1.1 test confirmed limp works: max damage = speed x0.50, torque x0.80 (9.5 → 4.8 m/s, 121 → 97). **Needs in-game testing, incl. 2-player MP.** |
| 0.1.1 | 2026-11-15 | No pop-up messages; gauge centred above the game's gauges (+ offsets); fixed 8 km range by default; fix refuel/full flicker and log spam. |
| 0.1.0 | 2026-11-15 | First version: tank, consumption, house refuel, jerry can bonus, auto range, limp mode, gauge, F10 menu. **Needs in-game testing.** |
