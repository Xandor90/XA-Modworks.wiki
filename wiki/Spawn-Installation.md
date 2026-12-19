# XA Spawn — Installation

1. Install XA Spawn on the server and all clients. Use matching builds.
2. The source distribution contains two addons: `XASpawn.pbo` and `XASleepingBags.pbo`. If building from source, package both with their respective assets and sign them before deployment.
3. Copy the supplied public key into the dedicated server's `keys/` folder.
4. Add the mod folder to `-mod`, not only `-serverMod`. The client needs the UI and models.
5. Start the server once, then stop it to edit generated settings.
6. Add your Steam64 ID to `AdminSteam64` in `Spawns.json`. Restart and press F9 to access the admin menu.

XA Spawn v2.0.12's main addon declares base DayZ requirements rather than XA Groups or XA Core. Its permissions use a separate Steam64 whitelist in the documented build.

## Profile folder

```text
profiles/Xandor_Core/XASpawn/
```

The actual profile directory is defined by the server's `-profiles` argument.

| File / folder | Contents |
| --- | --- |
| Spawns.json | Spawn locations, admin list and global settings |
| Cooldowns.json | Persisted cooldowns |
| PendingDeaths.json | Confirmed post-death eligibility |
| FastTravel.json | Placed travel boards |
| backup/ | Last-good and temporary staging files |

Back up these files before updates. A fresh Spawns.json starts empty; the old legacy `$profile:XASpawn/Spawns.json` is not automatically copied. The legacy cooldown/death files can be migrated when the equivalent new files are missing. Review and manually migrate saved spawn data only if intended.

If using a supplied sleeping-bag economy XML example, merge the relevant type nodes into your server's existing economy files. Do not replace the entire mission file.

**Next:** [Spawn configuration](Spawn-Configuration)
