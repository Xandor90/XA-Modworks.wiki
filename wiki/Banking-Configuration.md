# XA Banking — Configuration and ATMs

**File:** `profiles/Xandor_Core/XABanking/banking.json`

## Default v0.2.11 configuration
```json
{
    "version": 1,
    "enabled": true,
    "currencyLabel": "RUB",
    "useCoreCurrencies": true,
    "maxBalance": 10000000,
    "maxTransaction": 50000,
    "interactionDistance": 3.0,
    "atms": [
        {
            "classname": "XA_ATM",
            "position": [
                0.0,
                0.0,
                0.0
            ],
            "rotation": [
                0.0,
                0.0,
                0.0
            ]
        }
    ],
    "startingMoney": 0,
    "groupAccountsEnabled": true,
    "includeBuiltInCurrencies": true,
    "playerTransfersEnabled": true
}
```

| Setting | Meaning |
| --- | --- |
| version | Configuration schema; keep at 1 |
| enabled | Enables banking service |
| currencyLabel | Display label for balances |
| useCoreCurrencies | Prefer the Core currency definition file when present |
| includeBuiltInCurrencies | Append missing included denominations to the registry in memory |
| maxBalance | Maximum balance per account |
| maxTransaction | Maximum amount of one transaction |
| interactionDistance | Maximum ATM interaction range in metres |
| startingMoney | Initial personal balance, granted once on account creation |
| groupAccountsEnabled | Enables the verified group-account feature |
| playerTransfersEnabled | Enables personal bank-to-bank transfers |
| atms | List of registered ATM placements |

Banking validates the balance/transaction limits and requires an interaction distance from 1 to 5 metres. Starting money must be between zero and the balance cap.

## Place ATMs

The generated ATM example uses classname `XA_ATM` with zero position and rotation. It is a skipped placeholder, not a placed ATM. Replace the position with genuine X/Y/Z coordinates from your map.

Add one object per ATM to the existing atms array:
```json
{
    "classname": "XA_ATM",
    "position": [
        7500.0,
        12.0,
        7500.0
    ],
    "rotation": [
        90.0,
        0.0,
        0.0
    ]
}
```

These are illustrative coordinates only; replace them with a verified location and orientation on your map. Do not replace your existing ATM entries when adding one.

Older files may use `orientation` instead of `rotation`. A nonzero rotation takes precedence; a zero rotation with a legacy orientation can still use the legacy value. Remove the legacy field if you specifically want zero rotation.

Restart after changes and verify that the ATM has spawned. A player approaches the terminal and presses F to open the banking menu.
