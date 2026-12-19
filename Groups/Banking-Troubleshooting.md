# XA Banking — Logging and troubleshooting

| Server file | Purpose |
| --- | --- |
| banking.json | Bank settings and ATM placements |
| currencies.json | Fallback currency registry |
| Accounts/ | Personal account balances |
| GroupAccounts/ | Shared account balances |
| Backup/ | Personal and group recovery copies |
| transactions.log | Transaction audit entries |
| transfer.pending.json | Transfer recovery journal, if present |

If F does not open the ATM, verify the client/server addon versions, ATM placement, action prompt and distance. In script logs, look for `ATM access requested`, `ATM open response sent`, and the corresponding client response/menu initialization. Capture the reason if the server refuses access.

If the Group tab is missing, verify that group accounts are enabled and the server recognises current group membership. If the Transfer tab is missing, verify the enabled setting and UI assets. Check that the selected currency definitions are valid if cash is not recognised.

If an account or transfer is blocked by a recovery file, stop the server, back up the full profile and reconcile saved data before removing any pending marker. Never reset account folders to work around an error.

The V0.2.10+ recovery path distinguishes a specific verified initial-account save from ambiguous later saves; do not assume all pending entries are harmless.

For bug reports, include the exact Core, Groups and Banking versions, both script logs, relevant configuration and a reproducible test case, with private player identifiers removed where appropriate.

The source package describes source-level checks, not complete live engine or crash testing. Test failure and recovery paths on a disposable staging server before updating a valuable in-game economy.
