# XA Banking — Group accounts

When `groupAccountsEnabled` is true, the bank's Group tab is available to verified XA Groups members. The account is shared by the group and stored separately from every member's personal account.

1. Join or create a group using XA Groups.
2. Approach a registered ATM and press F.
3. Select Group, then deposit or withdraw.

All verified group members can deposit and withdraw in this baseline; it does not restrict withdrawals to officers or leaders. The server rechecks membership for every transaction. If a member leaves or is removed, group access is revoked.

The account uses a persistent, per-generation bank key stored with the group. Reusing an old tag for a newly created group does not inherit the deleted group's balance. The legacy Groups `bankMoney` value is not migrated or used by the new banking account.

Group account files are stored under `GroupAccounts/`. Keep group JSON/backups and banking data together when restoring. Never duplicate the persistent bank key across groups, and do not delete recovery files when a group disbands.

[XA Groups — Groups and teams](Groups-Groups-and-Teams) · [Banking configuration](Banking-Configuration)
