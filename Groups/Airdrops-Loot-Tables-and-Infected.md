# Loot tables and infected

Open `LootTables.json` to adjust the contents of the crates.

The default airdrop types are:
- Base Building - ID: `building`, yellow smoke.
- Medical - ID: `medical`, green smoke.
- Military - ID: `military`, red smoke.

Each type has a name, smoke colour, selection weight and its own loot list. Higher weight means it is selected more often. A weight of 0 excludes that type from automatic selection.

Example item to add to a type's existing `loot` array:
```json
{
    "classname": "NailBox",
    "chance": 0.75,
    "minCount": 2,
    "maxCount": 5,
    "attachments": []
}
```

This has a 75% chance of spawning between 2 and 5 boxes of nails. A chance of 1.0 is a guaranteed spawn attempt. Use valid DayZ classnames and ensure the crate has enough cargo space. Attachments are also specified by classname.

**Infected**
In Settings.json:
- `infectedEnabled` - Enables infected guards.
- `infectedDefaultCount` - Default guards per crate (8).
- `infectedSpawnLeadSeconds` - How long before touchdown guards can spawn (15).
- `infectedMinRadius` - Minimum spawn distance from the crate.
- `maxActiveInfected` - Maximum active event-owned infected.

In each loot type:
- `infectedCount` - 0 uses the global default, -1 disables guards, a positive number overrides the default.
- `infectedRadius` - Outer spawn radius.
- `infected` - List of infected classnames to choose from.

[Back to XA Airdrops](Airdrops-Overview)
