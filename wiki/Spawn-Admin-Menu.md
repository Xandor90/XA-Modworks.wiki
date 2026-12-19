# XA Spawn — Admin menu and public spawns

## Grant access

Add your actual 17-digit Steam64 ID inside the existing `AdminSteam64` array of Spawns.json. Keep it as a quoted string. Restart and reconnect.

Press **F9** to open the staff menu. A fresh profile grants access to nobody.

## Create and edit a location

1. Use the public spawn editor to add a spawn at your current position or select a position on the map.
2. Set its name, description, enabled state, radius and cooldown.
3. Save the location and review the map position.
4. Test with a non-admin after a confirmed death/respawn.

The admin map editor supports map-based creation, including double-click creation in supported UI builds. The editor can move, duplicate, toggle or remove saved locations. The location cooldown edited in minutes by the UI is stored in seconds in JSON. A configured hidden default is used when the chooser closes, if eligible and safe.

Use the BAGS and board management sections for personal sleeping bags and persisted travel boards. Removing public spawn points is not the same as removing a sleeping bag.

## Player usage

The chooser is intended to open once after a confirmed death and respawn, not on every login. Select an available destination and confirm spawn. The server validates the location, cooldown and landing safety.
