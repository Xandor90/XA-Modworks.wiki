# XA Banking — Installation

1. Install XA Groups and its required XA Core build, then install XA Banking on clients and server.
2. Make sure both XABanking and XABankMoney are loaded, along with XA Groups.
3. Install supplied public keys on the dedicated server. Load the mod via `-mod`, not only `-serverMod`. Use the same versions on the clients and server.
4. Start once to generate the configuration and then stop the server.
5. Configure ATM positions before opening the server to players.
6. Test deposit, withdrawal, transfer and persistence with disposable player accounts.

Check for other mods using the same MoneyRuble classnames before installing the currency addon.

## Location

```text
profiles/Xandor_Core/XABanking/
```

Preserve Accounts, GroupAccounts, Backup and the matching XA Groups data when updating. This is a persistent game economy; deleting profiles resets account data and may award starting balances again.

[Banking configuration](Banking-Configuration) · [XA Groups installation](Groups-Installation-and-Updates) · [XA Core installation](Core-Installation)
