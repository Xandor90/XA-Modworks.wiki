# Aircraft and map markers

These settings can also be found in `Settings.json`.

**Aircraft**
- `altitude` - Target flight altitude above terrain at the drop point; terrain clearance can raise it.
- `planeSpeed` - Aircraft speed.
- `approachDistance` - Distance the aircraft starts from the release area.
- `exitDistance` - Distance the aircraft flies after the release area.
- `descentSpeed` - Crate descent speed.
- `driftMeters` - Maximum sideways drift during the drop.
- `viewDistance` - Client aircraft/airdrop visual range.

**Map markers**
- `mapMarkerEnabled` - Enables the XA Groups map markers.
- `mapMarkerRadius` - Default search radius for unconfigured drops.
- `mapMarkerColor` / `mapMarkerCircleColor` - Initial marker and circle colours.
- `mapMarkerDroppingColor` - Optional override for the dropping colour.
- `mapMarkerLandedColor` - Colour once the crate lands.
- `mapMarkerLootedColor` - Colour once all remaining landed crates are empty.
- `mapMarkerShowLooted` - Whether looted markers remain visible.
- `announcements` - Enables incoming and landed notifications. On the newer build, XA Core notifications must also be enabled.

The search circle uses the configured location's radius for configured drops, not the global marker radius.

[Back to XA Airdrops](Airdrops-Overview)
