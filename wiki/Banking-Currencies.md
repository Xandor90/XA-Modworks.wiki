# XA Banking — Currencies

Banking uses a registry of physical note/bundle classnames and their values for deposits and withdrawals.

The `useCoreCurrencies` setting prefers the shared Core file, and `includeBuiltInCurrencies` adds any missing bundled money types in memory. Explicit configured values take precedence. The fallback file is `profiles/Xandor_Core/XABanking/currencies.json`.

> Compatibility note: the v0.2.11 Banking source looks for the lowercase path `XACore/currencies.json`, whereas the documented Core v1.3.9 source generates `XACore/Currencies.json`. This typically resolves on case-insensitive hosts; on a case-sensitive filesystem verify the exact lookup and use the Banking fallback with matching definitions if necessary. Do not maintain conflicting values in two registries.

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

Deposits use an exact cash-matching algorithm. The source notes that greedy denomination selection may reject some valid combinations; try smaller notes or amounts. Withdrawal also requires sufficient inventory space.

[XA Core currency configuration](Core-Currencies)
