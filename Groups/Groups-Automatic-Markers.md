# Automatic markers

Automatic markers allow the server to display supported spawned objects on the map and, optionally, in the world. This is useful for event crates and objects added by other mods.

Server file:
```text
$profile:XAGroups/AutoMarkers.json
```

## Example

The following example uses the NoP Locked Crate classname. It requires the mod that actually provides that object.

```json
{
  "version": 1,
  "enabled": 1,
  "automaticMarkers": [
    {
      "itemnames": ["NoP_LockedCrate"],
      "markerIcon": "NoP_Missions/Data/Icons/Crate.paa",
      "markerName": "Locked Crate",
      "yOffset": 1.0,
      "updateIntervalSeconds": 1.0,
      "display3D": 1,
      "displayMap": 1,
      "displayGPS": 1,
      "hideFromMarkerList": 0,
      "markerColor": {
        "a": 255,
        "r": 255,
        "g": 0,
        "b": 0
      },
      "radius": 0.0,
      "radiusColor": {
        "a": 255,
        "r": 255,
        "g": 255,
        "b": 255
      }
    }
  ]
}
```

## Settings

| Field | Description |
| --- | --- |
| itemnames | Classnames to track |
| markerIcon | XA icon key or available texture path |
| markerName | Display name |
| yOffset | Vertical offset in metres |
| updateIntervalSeconds | Position update frequency |
| display3D | Show in the world |
| displayMap | Show on the main map |
| displayGPS | Show on minimap/GPS |
| hideFromMarkerList | Hide the entry from the marker list |
| markerColor | Alpha and RGB values, 0–255 |
| radius | Optional circle radius in metres |
| radiusColor | Alpha and RGB for the radius |

Use 1 to enable an option and 0 to disable it. Place additional entries in the automaticMarkers array.

The tracker works with supported ItemBase objects. It adds markers for matching registered objects and removes the markers when the objects go away. Do not use very short update intervals for large numbers of tracked objects. Custom icon assets must be available to clients.
