# XA Banking — Personal accounts

Personal accounts are associated with the authenticated player's Steam64 ID.

1. Approach a registered ATM and press F.
2. Select the Personal account tab.
3. Enter the amount and deposit carried cash or withdraw from your balance.
4. Check the displayed status and balance before leaving.

The server checks the account, cash, limits and interaction session. Starting money is awarded only when a new account is first created, including creation on first incoming transfer, and is saved immediately. It is not awarded again on respawn or normal reconnect.

Personal account files are in `Accounts/<Steam64>.json` with recovery copies in Backup. Never edit live account files while the server is running; the service uses an account cache.

Group balances are separate. See [Group accounts](Banking-Group-Accounts) and [Player transfers](Banking-Player-Transfers).

Test persistence and cash/account behaviour on a private staging server. JSON account saves and game inventory persistence are not a single crash-atomic transaction in this build; interruptions may require reconciliation.
