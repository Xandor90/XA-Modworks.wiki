# Admins & Permissions

XA Core manages staff accounts and their roles using Steam64 IDs. Mods that integrate with Core can use the same permission system instead of maintaining separate staff lists.

**File:** `profiles/Xandor_Core/XACore/Admins.json`

## Default configuration

```json
{
    "version": 1,
    "enabled": true,
    "roles": [
        {
            "name": "Owner",
            "permissions": ["*"]
        },
        {
            "name": "Admin",
            "permissions": [
                "xa.admin.access",
                "xa.groups.access",
                "Groups.View",
                "Groups.Edit",
                "Groups.Delete",
                "Players.View",
                "Players.Teleport",
                "Players.Bring",
                "Players.Heal",
                "ChatTags.View",
                "ChatTags.Manage",
                "Zones.View",
                "Zones.Manage",
                "Zones.Delete",
                "Markers.View",
                "Markers.Manage",
                "Markers.Delete",
                "Admins.View"
            ]
        },
        {
            "name": "Moderator",
            "permissions": ["xa.moderator.access"]
        },
        {
            "name": "GroupsModerator",
            "permissions": [
                "xa.moderator.access",
                "xa.groups.access",
                "Groups.View",
                "Players.View",
                "Players.Teleport",
                "Players.Bring",
                "Players.Heal"
            ]
        }
    ],
    "admins": [
        {
            "steam64": "CHANGEME",
            "role": "Owner"
        }
    ]
}
```

## Adding your first admin

1. Stop the server and open `Admins.json`.
2. Find the `CHANGEME` entry in the `admins` array.
3. Replace it with your own 17-digit Steam64 ID. Keep the quotes.
4. Leave the role as `Owner` if you need full permissions.
5. Save the file, restart and reconnect.

The generated `CHANGEME` entry does not grant access to anyone.

## Adding more staff

Keep the existing `roles` list and replace the `admins` array with your real accounts, for example:

```json
{
    "admins": [
        { "steam64": "76561198000000001", "role": "Owner" },
        { "steam64": "76561198000000002", "role": "Admin" },
        { "steam64": "76561198000000003", "role": "GroupsModerator" }
    ]
}
```

These IDs are illustrative only. Replace them with the correct IDs before use. This snippet is only the `admins` section; do not overwrite the entire file with it.

| Role | Default access |
| --- | --- |
| Owner | All nonempty Core permissions via `*`; full Groups policy |
| Admin | General admin permission and most Groups controls, excluding `Admins.Manage` |
| Moderator | General moderator permission; no Groups admin permissions by default |
| GroupsModerator | Group/player viewing and teleport, bring and heal controls |

## Custom roles

Add another object inside the existing `roles` array. For example, a read-only Groups support role:

```json
{
    "name": "GroupsSupport",
    "permissions": [
        "xa.groups.access",
        "Groups.View",
        "Players.View",
        "Zones.View",
        "Markers.View"
    ]
}
```

Then assign a staff member to `GroupsSupport` in the `admins` array.

Role and permission names are case-sensitive. Each account can have one role. Keep role names unique, give each real account a unique Steam64 ID, and make sure assigned roles exist. Invalid entries can disable permission lookup for the entire file.

`"enabled": false` disables the Core permission system. Removing an account from the array revokes its Core permissions after a restart. Neither change necessarily revokes permissions granted by another independent admin mod.

Only assign `*` to trusted owners. XA Core permissions do not automatically grant access to vanilla RCon or unrelated admin tools.

**Next:** [XA Groups Integration](Core-XA-Groups-Integration) for the complete Groups permission list.
