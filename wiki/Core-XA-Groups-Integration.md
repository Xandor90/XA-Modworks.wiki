# XA Groups Integration

XA Groups can use XA Core as its shared permission provider. Use the matching version of XA Groups that supports Core permissions.

## Groups admin menu

Add staff to [Admins.json](Core-Admins-and-Permissions), assign the appropriate role and restart. For a restricted staff role, include `xa.groups.access` and the specific controls the staff member needs.

| Permission | Intended access |
| --- | --- |
| Groups.View | View group information |
| Groups.Edit | Edit groups |
| Groups.Delete | Delete groups |
| Players.View | View player information |
| Players.Teleport | Teleport to a player |
| Players.Bring | Bring a player to staff |
| Players.Heal | Heal players |
| ChatTags.View | View chat tags |
| ChatTags.Manage | Manage chat tags |
| Zones.View | View zones |
| Zones.Manage | Manage zones |
| Zones.Delete | Delete zones |
| Markers.View | View markers |
| Markers.Manage | Manage markers |
| Markers.Delete | Delete markers |
| Admins.View | View staff/admin information |
| Admins.Manage | Manage staff in the Groups integration |

These are the permission identifiers recognised by the Core Groups policy. The corresponding UI and actions are implemented by the compatible Groups mod, not Core itself.

### How Core interprets Groups roles

- `*` or `xa.groups.superadmin` grants the complete Groups permission set and the derived SuperAdmin role. The latter is not a global Core wildcard.
- For an explicitly granular role, only the configured known Groups permissions and implied view permissions are granted.
- Legacy `xa.admin.access` or `xa.groups.manage` without any explicit Groups access marker or granular grant receives the older broad Groups admin preset, excluding `Admins.Manage`.
- Adding `xa.groups.access` makes the Groups policy granular, even if a broad marker is also present. The access marker alone does not grant an actionable permission.
- Action permissions imply their corresponding view permission in the derived Groups policy. For instance, `Players.Heal` also grants `Players.View`.
- The legacy `xa.groups.admins.manage` marker can add staff management when used with a broad marker.

The general-purpose `HasPermission` API checks the configured grants exactly (or the global wildcard). Use `HasGroupsPermission` for derived Groups rules.

## Optional killfeed group tags

When a compatible XA Groups integration supplies the player's group tag, the graphical killfeed can show names such as `[XA] Karl`.

In `Killfeed.json`, use:

```json
"showGroupTags": true
```

Set it to `false` to hide tags. This is a property inside the existing file.

XA Core includes a tag hook, but its standalone implementation returns an empty tag. A compatible Groups build or separate integration addon must override it; the V1.3.9 Core source archive does not contain a separate Groups bridge PBO. Without one, names appear normally and Core still works.

**Related:** [Graphical Killfeed](Core-Graphical-Killfeed)

**Related:** [XA Groups admin centre](Groups-Admin-Centre-and-Permissions)
