# General settings

Open `Settings.json`. All times are in seconds and distances are in metres.

**Automatic airdrops**
- `enabled` - Enables the airdrop system.
- `automatic` - Enables scheduled airdrops.
- `firstDropSeconds` - Delay before the first automatic drop (600 = 10 minutes).
- `minIntervalSeconds` - Minimum time between automatic launches (1800 = 30 minutes).
- `maxIntervalSeconds` - Maximum time between automatic launches (3600 = 60 minutes).
- `minPlayers` - Minimum online players for scheduled drops (default 2).
- `maxActiveFlights` - Maximum simultaneous flights (default 2).
- `maxActiveCrates` - Maximum active crates (default 8).
- `cratesPerFlight` - Crates released by each flight (1-4).
- `crateSpacing` - Spacing between crate releases (default 35m).

**Crates and smoke**
- `crateLifetimeSeconds` - Time before a landed crate is removed (1800 = 30 minutes).
- `smokeSeconds` - How long landing smoke lasts (900 = 15 minutes). Set to 0 to disable.
- `smokeScale` - Smoke scale/density setting.
- `smokeViewDistance` - Maximum client smoke activation range.
- `minSeparation` - Minimum landing separation from other active airdrops (default 150m).

[Back to XA Airdrops](Airdrops-Overview)
