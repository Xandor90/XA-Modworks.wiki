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

For XA Airdrops V0.2.26, use XA Core V1.3.9 and XA Groups V2.1.5 (build 51 or later), or compatible newer versions. Keep server and client mods up to date together.

**Related:** [XA Core installation](Core-Installation) · [XA Groups installation](Groups-Installation-and-Updates)
