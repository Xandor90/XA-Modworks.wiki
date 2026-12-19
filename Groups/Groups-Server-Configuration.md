# Server configuration

The server generates its files under `$profile:XAGroups`.

If your startup line uses `-profiles=profiles`, this will normally be the server's `profiles/XAGroups/` folder.

## Files and folders

| File / folder | Contents |
| --- | --- |
| Config.json | Main group, team, marker, HUD and community settings |
| chat.json | Channels, colours, prefixes and chat history |
| Rules.json | In-game server rules |
| Territories.json | Flag-based territory restrictions |
| NoBuildZones.json | No-build zones created by staff |
| ServerMarkers.json | Saved server markers |
| AutoMarkers.json | Automatic object marker rules |
| admins.json | Optional Groups-specific staff accounts |
| ChatMutes.json | Active and stored XA chat mutes |
| GroupIndex.json | Index of saved groups |
| Groups/ | Persistent group data |
| PersonalMarkers/ | Saved solo personal markers |
| Backups/ | Recovery copies of supported files and data |
| actions.log | Admin and moderation audit log |

**Do not delete GroupIndex.json, Groups/ or PersonalMarkers/ when changing settings.** Back up the entire folder first.

The following tables list common settings and their defaults for V2.1.5. Edit only the relevant values in your existing file, rather than replacing the full generated config.

## Group and team settings

| Setting | Default | Description |
| --- | --- | --- |
| maxGroupSize | 10 | Maximum members |
| maxGroupTagLength | 5 | Maximum tag length |
| maxTeamSize | 6 | Maximum members in each team |
| team1Enabled / team2Enabled / team3Enabled | true | Available teams |
| team1Name / team2Name / team3Name | Team 1 / Team 2 / Team 3 | Team names |
| teamLeadersEnabled | true | Assign team leaders |
| teamPingsEnabled | true | Team tactical pings |
| teamMarkersEnabled | true | Team markers |
| groupInviteRange | 0 | Invite range, metres; 0 = anywhere |
| inviteTimeoutSeconds | 30 | Invite expiry |
| inviteCooldownSeconds | 5 | Delay between invites |
| transferLeaderEnabled | true | Allow leadership transfer |

Team chat itself is configured in chat.json.

## Rank permissions

Ranks use numbers 0 = Recruit, 1 = Member, 2 = Officer, 3 = Leader.

| Config.json field | Default |
| --- | --- |
| defaultMemberRank | 1 |
| permissionInviteMinRank | 2 |
| permissionKickMinRank | 2 |
| permissionPromoteMinRank | 3 |
| permissionDemoteMinRank | 3 |
| permissionCreateMarkerMinRank | 0 |
| permissionDeleteAnyMarkerMinRank | 2 |
| permissionChangeTeamMinRank | 0 |
| permissionDeleteGroupMinRank | 3 |
| permissionManageTeamsMinRank | 2 |
| permissionAssignTeamLeaderMinRank | 2 |

## Group level limits

Set `groupLevelLimitsEnabled` to true to use the entries in `groupLevelLimits`. Each entry defines a level, member limit, team size and marker limit. The highest configured level at or below the group's level is used.

Example entry (inside the existing array):
```json
{
  "level": 1,
  "members": 12,
  "teamSize": 6,
  "markers": 25
}
```

## Marker settings

| Setting | Default | Description |
| --- | --- | --- |
| maxGroupMarkers | 20 | Group marker limit |
| maxTeamMarkers | 12 | Team marker limit |
| maxPersonalMarkers | 10 | Personal marker limit |
| groupMarkerLifetimeSeconds | 0 | Group marker expiry |
| teamMarkerLifetimeSeconds | 0 | Team marker expiry |
| personalMarkerLifetimeSeconds | 0 | Personal marker expiry |
| markerMaxDist | 1000 | World marker distance, metres |
| markerNameMaxLen | 18 | Marker name length |
| markerPlaceMaxDist | 100000 | Maximum placement distance, metres |
| pingLifetimeMs | 30000 | Tactical ping lifetime, milliseconds |
| deathMarkerLifetimeSec | 300 | Death marker lifetime, seconds |

A marker lifetime of 0 means no automatic expiry.

## HUD and general settings

- `showGroupHud` — group HUD availability.
- `showPlayerName`, `showPlayerHealth`, `showPlayerDistance` — member information.
- `showInvitePlayerDistance` — distance column in the invite picker.
- `showMiniMap` — minimap availability.
- `positionSyncInterval` — position update interval in seconds (default 0.5).
- `autoSaveInterval` — group data autosave interval in seconds (default 300).
- `adminMenuEnabled` — enable the in-game Admin Centre.
- `debugMode` — enable extra diagnostic logging.

Avoid unnecessarily short sync/autosave intervals, especially on busy servers.

## XA Core notifications

Notification settings now belong to Core, in:
```text
$profile:Xandor_Core/XACore/notifications.json
```
Default file:
```json
{
  "enabled": true,
  "groupAlerts": true,
  "inviteAlerts": true,
  "vanillaReplacement": true,
  "durationSeconds": 4
}
```
The replacement covers vanilla notifications and compatible notifications that use the shared notification system, including supported Expansion notifications. Independent notification widgets from other mods may not be replaced.

If upgrading from an older Groups notification config, Core can migrate it when its own config does not yet exist.
