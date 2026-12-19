# Territories and no-build zones

XA Groups includes group-owned flagpoles and optional territory restrictions, as well as dedicated no-build zones.

These settings govern basebuilding and deployment actions. They are not a general PvP damage or raid-protection system.

## Territory configuration

Server file: `$profile:XAGroups/Territories.json`.

Territory protection is disabled by default. Change `enabled` to 1 to turn it on.

| Setting | Default | Description |
| --- | --- | --- |
| enabled | 0 | Territory master toggle |
| territoryRadius | 80 | Radius in metres around a group flag |
| minimumTerritoryDistance | 160 | Minimum spacing between different groups' new flags |
| allowGroupMembers | 1 | Allow normal members to use their territory |
| allowGroupLeader | 1 | Allow leaders to use their territory |
| blockEnemyDeploying | 1 | Restrict enemy deployments |
| blockEnemyBuilding | 1 | Restrict enemy building |
| blockEnemyDismantling | 1 | Restrict enemy dismantling |
| requireGroupForFlagKit | 1 | Require a group before placing a flag kit |
| requireOwnTerritoryForBuilding | 0 | Require an owned flagged territory before basebuilding |
| blockLogoutInEnemyTerritory | 0 | Block the normal logout flow inside enemy territory |
| enemyTerritoryLogoutGraceDistance | 10 | Additional logout restriction distance in metres |
| adminBypass | 1 | Allow configured admin bypass |
| notifyBlocked | 1 | Notify players when an action is blocked |
| logBlockedActions | 1 | Log blocked actions |

Use 0 for disabled and 1 for enabled. The requirement for group membership when placing a flag kit is independent of the territory master switch. The logout option blocks the normal DayZ logout flow; it cannot prevent a player forcibly disconnecting.

Extra bypasses can be configured through `bypassSteamIds` and `bypassGroupIds`.

## Flagpoles

The following settings are in Config.json:

- `autoLinkGroupFlagOnBuild`: true — link a built flagpole to its group.
- `instantFlagBuildEnabled`: true — complete the flagpole when the kit is placed.
- `maxFlagPlotsPerGroup`: 2 — maximum owned flagpoles per group; 0 means unlimited.

## No-build zones

Open **Admin Centre > No-Build Zones** with an authorised staff account.

1. Choose or create a zone.
2. Set its position, name and radius.
3. Choose the restrictions, map visibility and colour.
4. Save the zone.

Zones are stored in `NoBuildZones.json`. The system allows separate deployment and basebuilding restrictions.

| Field | Purpose |
| --- | --- |
| enabled | Activate the zone |
| showOnMap | Display the zone on the map |
| radius | Zone radius in metres |
| blockDeploy | Block supported item deployment actions |
| blockBaseBuilding | Block supported basebuilding actions |
| adminBypass | Allow the admin bypass |
| warningText | Message shown when blocked |
| bypassSteamIds / bypassGroupIds | Explicit exclusions |

For third-party construction mods, test the exact building and deployment actions on your server before relying on a restriction.
