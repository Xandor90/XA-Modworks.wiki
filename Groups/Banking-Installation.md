# XA Banking — Installation

1. Install XA Groups and its required XA Core build, then install XA Banking on clients and server.
2. The v0.2.11 banking addon requires XAGroups and XABankMoney. The source package includes both Banking and BankMoney addon directories; their PBOs must be packaged correctly and signed if building from source.
3. Install supplied public keys on the dedicated server. Load the mod via `-mod`, not only `-serverMod`. Use the same versions on the clients and server.
4. Start once to generate the configuration and then stop the server.
5. Configure ATM positions before opening the server to players.
6. Test deposit, withdrawal, transfer and persistence with disposable player accounts.

Check for other mods defining the same MoneyRuble item classnames before running the included currency addon. Asset redistribution permissions are not established by this guide.

## Location

```text
profiles/Xandor_Core/XABanking/
```

Preserve Accounts, GroupAccounts, Backup and the matching XA Groups data when updating. This is a persistent game economy; deleting profiles resets account data and may award starting balances again.

[Banking configuration](Banking-Configuration) · [XA Groups installation](Groups-Installation-and-Updates) · [XA Core installation](Core-Installation)
