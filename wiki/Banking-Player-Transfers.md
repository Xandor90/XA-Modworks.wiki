# XA Banking — Player transfers

Player-to-player transfers debit one player's personal bank balance and credit another online player's personal balance.

1. Open a registered ATM and select the Transfer tab.
2. Choose an online recipient, enter a positive whole amount and click Send money.
3. Review the recipient and amount, then confirm the transfer.
4. Check the status message and account balance.

The receiving player does not need to be at an ATM. A short ID suffix can distinguish duplicate names. The account limits, sufficient funds, online recipient and ATM session are validated on the server. Group funds, carried cash and offline recipients are not supported by this transfer path.

Disable the feature by setting `playerTransfersEnabled` false in the existing banking.json.

## Transfer recovery

A pending transfer journal records both original balances/revisions and the amount before updates. Both account saves must be verified before the journal is removed. If a transfer cannot be verified or the journal remains, banking can lock globally to protect the game economy.

Stop the server and copy the entire profile before investigating. Compare both accounts, backups, any pending candidates, journal and transaction logs. Reconcile to a consistent pair of balances; never blindly repeat a debit/credit or delete the journal to bypass the lock.

[Logging and troubleshooting](Banking-Troubleshooting)
