# XA Spawn — Sleeping bags

**Item classname:** `xa_sleepingbag`

A player can deploy an owned personal sleeping bag and select it from the spawn menu after death. It is not a public spawn or fast-travel destination.

1. Obtain a bag through the configured server economy.
2. Place the bag with the native placement hologram. Choose valid ground or a supported floor and confirm placement.
3. After dying and respawning, choose the personal sleeping-bag entry and use **SPAWN HERE**.
4. The owner can pack the bag if pickup is enabled.

Default global values in Spawns.json:
```json
{
    "EnableSleepingBags": true,
    "MaxSleepingBagsPerPlayer": 1,
    "SleepingBagCooldownSeconds": 1200,
    "SleepingBagSpawnRadius": 5.0,
    "AllowSleepingBagPickup": true
}
```

The example shows only the relevant fields; merge them into the existing file.

The admin BAGS section manages deployed bags and their settings. It is available to whitelisted staff. The server validates ownership independently of client menu visibility.

## Sleeping-bag safe-position hotfix (v2.0.12)

Personal bag spawning searches a supported standing floor near the bag, including raised building floors, rather than always selecting the terrain below. It uses a 2 m player-separation requirement for bags instead of the default 8 m public requirement, tests nearby positions within the configured bag radius, and retains safety and ownership checks.

If no valid standing position is found, the server refuses the request rather than teleporting unsafely. See [Troubleshooting](Spawn-Troubleshooting) for the diagnostic code.
