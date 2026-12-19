# XA Spawn — Configuration

**File:** `profiles/Xandor_Core/XASpawn/Spawns.json`

## Fresh configuration
```json
{
    "Version": 5,
    "NextId": 1,
    "DefaultSpawnId": "",
    "AdminSteam64": [],
    "Locations": [],
    "EnableSafePlacement": true,
    "SafeSearchRadius": 12.0,
    "SafeSearchStep": 3.0,
    "MinPlayerDistance": 8.0,
    "MaxTerrainHeightDelta": 6.0,
    "MinGroundNormalY": 0.82,
    "EnableSpawnProtection": true,
    "SpawnProtectionSeconds": 8,
    "EnableSleepingBags": true,
    "MaxSleepingBagsPerPlayer": 1,
    "SleepingBagCooldownSeconds": 1200,
    "SleepingBagSpawnRadius": 5.0,
    "AllowSleepingBagPickup": true
}
```

| Setting | Meaning |
| --- | --- |
| Version | Schema version; keep at 5 |
| NextId | Next public spawn ID allocated by the service |
| DefaultSpawnId | Hidden fallback location ID; empty until configured |
| AdminSteam64 | List of authorised staff Steam64 IDs |
| Locations | Public spawn definitions; empty on first generation |
| EnableSafePlacement | Enables validated safe-placement logic |
| SafeSearchRadius / SafeSearchStep | Public safety-search distance and step, metres |
| MinPlayerDistance | Public player-separation distance, metres |
| MaxTerrainHeightDelta / MinGroundNormalY | Public terrain safety constraints |
| EnableSpawnProtection / SpawnProtectionSeconds | Temporary spawn protection and duration |
| EnableSleepingBags | Allows personal sleeping bag spawns |
| MaxSleepingBagsPerPlayer | Deployed bags per player |
| SleepingBagCooldownSeconds | Bag cooldown in seconds |
| SleepingBagSpawnRadius | Search radius around a deployed bag, metres |
| AllowSleepingBagPickup | Allows the owner to pick up a deployed bag |

A public location has a stable string ID, name, description, X/Y/Z position, heading, enabled switch, cooldown in seconds, radius and IsSleepingBag flag. Prefer creating locations in the [admin menu](Spawn-Admin-Menu) to avoid duplicate IDs or bad coordinates.

A cooldown of zero disables the location's cooldown. A radius of zero requests the centre, subject to safe placement. The default ID is not a selectable public entry.

Stop the server before editing JSON. Keep the existing location IDs and backups; changing IDs can affect stored cooldowns.
