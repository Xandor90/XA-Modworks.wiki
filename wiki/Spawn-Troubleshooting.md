# XA Spawn — Troubleshooting

| Problem | Check |
| --- | --- |
| F9 does not open | Real Steam64 is in AdminSteam64; compatible client/server PBOs are loaded. |
| No public destinations | Locations exist, are enabled and sync successfully. Fresh configuration is empty. |
| Bag does not show | Both PBOs are installed; the bag is deployed and owned by the player. |
| Bag will not spawn | Check bag cooldown, safe space and ownership. |
| No fast travel | A registered board is nearby, public destination exists and cooldown allows it. |
| Duplicate/stale UI | Remove outdated copies and check client/server versions. |

For v2.0.12 bag safety failures, look for `[XASpawn][BAGSAFE212]` in the server log. Centre probe reasons: 1 no floor, 2 water, 3 slope, 4 another player, 5 colliding object.

Keep `backup/Spawns.lastgood.json`; an existing invalid live file may recover from that backup in memory. Do not blindly remove pending staging files or reset persistent cooldowns to troubleshoot.

Test with a normal non-admin player on open ground, a raised floor and near other players or walls. Provide the server and client logs, mod versions and exact reproduction when reporting a problem. The v2.0.12 source was statically checked, not validated in a live DayZ session.
