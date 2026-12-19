# Currencies

XA Core provides a shared registry of existing in-game currency items and their values. XA Banking and other compatible mods can read the registry instead of each defining the same denominations.

**File:** `profiles/Xandor_Core/XACore/Currencies.json`

## Default configuration

```json
{
    "version": 1,
    "enabled": true,
    "currencies": [
        {
            "classname": "MoneyRuble1",
            "value": 1
        },
        {
            "classname": "MoneyRuble5",
            "value": 5
        },
        {
            "classname": "MoneyRuble10",
            "value": 10
        },
        {
            "classname": "MoneyRuble50",
            "value": 50
        },
        {
            "classname": "MoneyRuble100",
            "value": 100
        }
    ]
}
```

## Settings

| Setting | Description |
| --- | --- |
| version | Configuration schema version; keep at 1 |
| enabled | Enables or disables currency recognition |
| classname | Existing item classname from DayZ or a loaded mod |
| value | Positive integer value of that item denomination |

## Adding a currency

Add a new object to the existing `currencies` array, for example:

```json
{
    "classname": "YourCurrencyClassname",
    "value": 500
}
```

Replace the example classname with an actual item classname installed on your server. Separate objects with commas, save and restart. The value is 500 per registered denomination; how a stack's quantity is counted is determined by the consuming mod.

Classnames must be nonempty and unique, including case-insensitive duplicates. Values must be positive integers. A misspelled classname may be accepted as a definition but will not identify the intended item. A duplicate or invalid value can disable the entire currency registry.

## What Core does not do

- It does not create physical currency items or install a money mod.
- It does not create player balances, bank accounts, ATM transactions or traders on its own.
- It does not automatically change Expansion Market or other economy systems. Those systems must integrate with this registry or be configured separately.

A consuming mod may check `IsCurrency(classname)` or read `GetCurrencyValue(classname)`. An unregistered item, disabled registry or invalid registry returns zero from the value lookup.

**Related:** [Developer API](Core-Developer-API)

**Related:** [XA Banking currency integration](Banking-Currencies)
