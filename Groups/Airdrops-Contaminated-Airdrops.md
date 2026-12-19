# Contaminated airdrops

Open `ContaminatedZones.json`. This is disabled by default.

Set `enabled` to 1 to enable it. The file has its own `locations` array, using the same format as normal drop locations.

- `weight` - Selection weight compared to normal airdrops (normal weight is 1).
- `gasSettings.radius` - Actual gas radius around each landed crate (default 100m).
- `posHeight` / `negHeight` - Vertical reach of the gas above and below its centre.
- `innerPartDist` / `outerOffset` - Particle distribution and visual bleed.

The generated file also contains the native particle and player-effect settings. Leave those at their defaults unless you know what you want to change.

**Weight examples (when both pools are available)**
- 0.25 = 20% selection chance.
- 1.0 = 50% selection chance.
- 3.0 = 75% selection chance.
- 0 = No automatic contaminated drops.

These are selection chances, not guaranteed percentages of successful landings.

The gas activates when the crate lands, and is removed when the crate is removed. Players need NBC protection. Infected can also be affected by the gas. No-drop zones are checked for gas overlap.

Chernarus has two example gas locations on a fresh setup, Elektrozavodsk and Northwest Airfield. On other maps, add your own locations.

[Back to XA Airdrops](Airdrops-Overview)
