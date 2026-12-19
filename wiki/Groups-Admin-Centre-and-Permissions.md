# Admin centre and permissions

Staff can open the Admin Centre with **F10**, or use the Admin button in the XA map/menu when available.

## Setting up administrators

XA Core is the recommended place to manage staff permissions:

```text
$profile:Xandor_Core/XACore/Admins.json
```

Stop the server before editing. The file contains a list of roles and a list of staff Steam64 IDs assigned to those roles.

For the owner, replace the generated CHANGEME entry with the owner's actual Steam64 ID, keeping the Owner role. Owner has the wildcard permission `*`.

Example of a restricted chat moderator role (add it to the existing roles array):

```json
{
  "name": "ChatModerator",
  "permissions": [
    "xa.groups.access",
    "Players.View",
    "ChatTags.Manage"
  ]
}
```

Add the matching entry to the existing admins array, replacing the example Steam64 with the actual one:

```json
{
  "steam64": "76561198000000000",
  "role": "ChatModerator"
}
```

Save, restart and reconnect. Do not overwrite your other roles or administrators.

The existing Groups-specific `$profile:XAGroups/admins.json` remains supported. Local Groups permissions can be combined with Core grants. Avoid maintaining conflicting staff accounts in both files.

## Available permissions

| Permission | Access |
| --- | --- |
| xa.groups.access | Explicit granular Groups access (pair with action permissions) |
| xa.groups.superadmin | Full XA Groups administrator access |
| Groups.View | View group details |
| Groups.Edit | Edit groups |
| Groups.Delete | Delete groups |
| Players.View | View players |
| Players.Teleport | Teleport to players / permitted map teleport |
| Players.Bring | Bring players |
| Players.Heal | Heal players |
| ChatTags.View | View chat tags |
| ChatTags.Manage | Manage chat tags and, with Players.View, mutes |
| Zones.View | View zone tools |
| Zones.Manage | Manage zones |
| Zones.Delete | Delete zones |
| Markers.View | View server marker tools |
| Markers.Manage | Manage server markers and legend |
| Markers.Delete | Delete server markers |
| Admins.View | View staff accounts |
| Admins.Manage | Manage eligible local staff accounts |

Give staff only the permissions they need. The Core wildcard grants full access, so reserve it for trusted owners.

A role with only `xa.moderator.access` is not automatically a Groups administrator. Use explicit Groups grants for restricted access. Older broad Core admin permissions remain supported for compatibility.

## Admin Centre pages

- Overview — server group information.
- Groups — view, edit or delete groups where permitted.
- Players — player information, teleport, bring, heal and chat mute controls.
- Chat Tags — manage custom prefixes and colours.
- No-Build Zones — manage restricted building areas.
- Territories — inspect and manage territory configuration.
- Server Markers — create and manage shared map markers.
- Map Legend — manage available legend entries.
- Staff Accounts — manage authorised Groups staff accounts.

The interface only displays controls available to the connected staff member. Server-side checks still apply to every protected action.

For chat moderation, see [Chat and moderation](Groups-Chat-and-Moderation#muting-a-player).

**Related:** [XA Core roles and permission examples](Core-Admins-and-Permissions)
