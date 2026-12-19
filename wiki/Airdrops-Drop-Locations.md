# Drop locations and no-drop zones

Open `Locations.json` to configure the areas where airdrops are allowed to land.

Example:
```json
{
    "version": 1,
    "locations": [
        {
            "name": "Northwest Airfield",
            "position": [4500.0, 0.0, 10350.0],
            "radius": 250.0
        }
    ],
    "noDropZones": [
        {
            "name": "Example Safe Zone",
            "position": [5000.0, 0.0, 5000.0],
            "radius": 300.0
        }
    ]
}
```

- `position` uses X, Y, Z coordinates. Y can be left at 0.
- `radius` is the area in which the crate can randomly land. A radius of 0 is an exact point and supports one crate per flight.
- `noDropZones` prevents drops in the listed areas.

Chernarus generates 16 default locations on a fresh setup. Other maps require their own coordinates.

**Random drops across the map**
In Settings.json, set `requireConfiguredLocations` to 0 and empty the `locations` array in Locations.json.

If locations are still listed, the mod will continue to use them. With the setting at 1 and no normal locations configured, normal automatic drops will not occur.

The mod checks water, terrain, obstacles and no-drop zones before accepting a landing. If it cannot find a valid location, the automatic scheduler tries again later.

[Back to XA Airdrops](Airdrops-Overview)
