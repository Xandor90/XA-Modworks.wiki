# Signal flares

Signal flares allow players to call in an airdrop.

To enable them, change these values in `Settings.json`:
```json
"signalFlares": 1,
"flareCooldownSeconds": 900,
"flareType": "medical"
```

- `signalFlares` - 1 enables the feature, 0 disables it.
- `flareCooldownSeconds` - Server-wide cooldown after a successful flare request (900 = 15 minutes).
- `flareType` - Loot category called in by the flare (building, medical, military or a custom type ID).

**Flare classname:** `XA_AirdropFlare`

Add this classname to your trader or loot economy if you want players to obtain it. A standard road flare will not call an airdrop.

Players ignite the flare in a suitable outdoor area. The mod checks the landing area and active drop limits. A successful request sends the usual airdrop announcement if announcements are enabled. Igniting the flare consumes its request even if it is rejected.

Signal flares are separate from the automatic scheduler and only request normal airdrops.

[Back to XA Airdrops](Airdrops-Overview)
