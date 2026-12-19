# XA Banking — Currencies

Banking uses a registry of physical note/bundle classnames and their values for deposits and withdrawals.

The `useCoreCurrencies` setting prefers the shared Core file, and `includeBuiltInCurrencies` adds any missing bundled money types in memory. Explicit configured values take precedence. The fallback file is `profiles/Xandor_Core/XABanking/currencies.json`.

> **Linux servers:** XA Banking V0.2.11 looks for `XACore/currencies.json`, while XA Core V1.3.9 creates `XACore/Currencies.json`. File names are case-sensitive on most Linux hosts. If the Core file is not found, use the Banking currency file with matching values.

## Included denominations

The banking package's example registry contains these values:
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
            "classname": "MoneyRuble3",
            "value": 3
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
            "classname": "MoneyRuble25",
            "value": 25
        },
        {
            "classname": "MoneyRuble50",
            "value": 50
        },
        {
            "classname": "MoneyRuble100",
            "value": 100
        },
        {
            "classname": "MoneyRuble200",
            "value": 200
        },
        {
            "classname": "MoneyRuble500",
            "value": 500
        },
        {
            "classname": "MoneyRuble1000",
            "value": 1000
        },
        {
            "classname": "MoneyRuble2500",
            "value": 2500
        },
        {
            "classname": "MoneyRuble5000",
            "value": 5000
        }
    ]
}
```

The included notes/bundles are stackable; face value applies per unit. To use only your explicit definitions, disable `includeBuiltInCurrencies`. Ensure currency classnames exist client/server and avoid loading competing addons defining the same classes.

Deposits require an exact currency amount. Some note combinations may not be accepted; try a smaller amount or different denominations. Make sure you have enough inventory space when withdrawing.

[XA Core currency configuration](Core-Currencies)
