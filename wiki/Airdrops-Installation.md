# XA Airdrops — Installation and configuration

XA Airdrops supports timed supply drops, custom loot tables, infected guards, signal flares and optional contaminated airdrops.

**Installation**
- Install XA Core, XA Groups and XA Airdrops on the server and clients.
- Start the server once to generate the configuration files.
- All files are located in `profiles/Xandor_Core/XAAirdrops/`.

**Configuration files**
- `Settings.json` - General airdrop settings.
- `Locations.json` - Normal drop locations and no-drop zones.
- `LootTables.json` - Loot categories, items and infected.
- `ContaminatedZones.json` - Contaminated drop locations and gas settings.
- `AdminCommand.json` - Manual airdrop commands.

Existing configuration files are not overwritten on startup. Back them up before making changes and restart the server or use the reload command.

For the v0.2.26 draft, use XA Core v1.3.9 or a compatible newer build and XA Groups Draft 51 or a compatible newer build. Keep the matching mod versions on both the server and clients.

**Related:** [XA Core installation](Core-Installation) · [XA Groups installation](Groups-Installation-and-Updates)
