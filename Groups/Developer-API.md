# Developer API V2

XA Groups exposes a scripting API for other DayZ mods. The V2 marker methods extend the existing API; the old read methods remain available in the existing class.

The following reference applies to the V2 interface included in XA Groups V2.1.5.

## API reference

```text
Compatibility
--------------
API V1 remains unchanged: XAGroups_API, XAGROUPS_API_V1, version 1.
V2 adds a separate class XAGroups_API_V2 and define XAGROUPS_API_V2.
GetAPIVersion() on the V2 class returns 2. Use the V1 class for reads and
existing events. Required CfgPatches addon: XAGroups (when mandatory).
V2 writes are available in trusted server-side 4_World or 5_Mission scripts.
Check IsAvailable() after the XA server has loaded groups and markers.
No player-facing RPC, new dependencies or configuration reset required.

Signatures (static methods of XAGroups_API_V2)
--------------------------------------------
int GetAPIVersion()
bool IsAvailable()

bool CreateServerMarker(string owner, string key, string name, vector pos,
    string icon = "flag", string color = "0xFFFFD200", bool show3D = false)
bool UpdateServerMarker(string owner, string key, string name, vector pos,
    string icon = "flag", string color = "0xFFFFD200", bool show3D = false,
    int ttlSeconds = -1)
bool DeleteServerMarker(string owner, string key)
bool CreateTemporaryMarker(string owner, string key, string name, vector pos,
    int ttlSeconds, string icon = "flag", string color = "0xFFFFD200",
    bool show3D = false)
bool DeleteTemporaryMarker(string owner, string key)

int CreateGroupMarker(string owner, string groupId, string name, vector pos,
    string icon = "flag", int color = 0xFFFFD200, int ttlSeconds = 0)
bool UpdateGroupMarker(string owner, string groupId, int markerId, string name,
    vector pos, string icon = "flag", int color = 0xFFFFD200)
bool DeleteGroupMarker(string owner, string groupId, int markerId)

Server marker behaviour
-----------------------
- Server markers are public runtime markers (map/minimap, optional 3D).
  They are NOT written to ServerMarkers.json, and do not survive restart.
  Recreate active markers from your own addon state after startup.
- owner and key identify the marker: use a unique addon name for owner, and
  a unique event ID for key. Each is case-sensitive, 1–64 ASCII characters,
  letters, numbers, underscores, dots or hyphens. No colon is allowed.
- Create returns false if the key already exists. Update returns false if
  absent. Delete returns false if absent. Temporary markers use the same
  namespace and update/delete methods. Do not retain client display IDs.
- TTL is in seconds (1–604800). Cleanup uses the existing five-second
  marker cleanup cycle. Update TTL -1 preserves the previous expiry;
  0 removes expiry, positive values reset the expiry from now.
- A marker may remain visible until the next cleanup tick. Up to 512 API
  server markers can be active at once. No new timer is created.
- Each changed server marker rebuilds the existing marker snapshot and
  broadcasts it. Identical updates avoid broadcasts. Do not update per frame.
- Server marker colors: exactly 0xAARRGGBB; existing renderer alpha rules apply.
- Server names: maximum 80 UTF-8 characters; empty names are icon-only.

Group marker behaviour
----------------------
- Use groupId from XAGroups_API.GetGroupId(player) or GetGroupIdBySteamId(sid).
- Create returns a positive marker ID, or 0 on failure. Save the group ID,
  owner and returned ID for later updates/deletion. Group markers persist
  in the existing group JSON; expiry uses the existing cleanup system.
- TTL 0 uses the server's configured group-marker lifetime (0 there means
  permanent). An explicit positive lifetime is limited to seven days.
  Update preserves expiry. Group marker colors are packed ARGB integers;
  writes force an opaque alpha. Group name lengths and counts follow config.
- API writes use an addon owner tag rather than a player Steam ID. Normal
  player rank-based deletion and admin moderation remain in effect. If a
  group is deleted or a marker removed/expired, later API edits fail.
- Creation and explicit deletion invoke existing V1 group marker events;
  their actor/creator field contains XAGroups:API:<owner> instead of Steam64.
  Updates use the existing marker sync RPC. No new wire format.
- Group saves reuse existing verified main/backup persistence. Failures
  return false/0 and attempt rollback; filesystem failures should be reviewed
  in server logs. Avoid frequent persistent group marker updates.

Shared constraints
------------------
Positions must be inside the map X/Z bounds and have finite bounded Y.
Supply the desired world height; this API does not snap to terrain.
Use known XA icon keys, e.g. flag, loot, target, danger, house, heli, car.
Writes only affect API-created markers in the specified namespace. This
is not an authentication boundary between trusted server mods: another
server script can supply the same owner name. Never pass unchecked client
RPC input through these methods. Addons remain responsible for authorizing
any player action that triggers a write. No group membership, ranks,
permissions, personal/team marker writes or persistent global marker edits
are exposed by V2.

Examples (inside an initialized server-side function)
----------------------------------------------------
#ifdef XAGROUPS_API_V2
if (XAGroups_API_V2.IsAvailable()) {
    XAGroups_API_V2.CreateTemporaryMarker("MyAirdrops", "drop_001",
        "Airdrop", dropPosition, 900, "loot", "0xFFFFD200", true);
    // Later, move or rename it (TTL preserved by default):
    XAGroups_API_V2.UpdateServerMarker("MyAirdrops", "drop_001",
        "Airdrop landed", landedPosition, "loot", "0xFFFFD200", true);
    // On event cleanup:
    XAGroups_API_V2.DeleteServerMarker("MyAirdrops", "drop_001");
}
#endif

#ifdef XAGROUPS_API_V2
if (XAGroups_API_V2.IsAvailable()) {
    string groupId = XAGroups_API.GetGroupId(player);
    int markerId = XAGroups_API_V2.CreateGroupMarker("MyQuests", groupId,
        "Quest objective", objectivePosition, "target", ARGB(255,255,200,0), 600);
    if (markerId > 0) {
        // Store groupId + markerId; later delete using the same owner.
    }
}
#endif

Testing status
--------------
Source/static checks only. Requires DayZ compilation and multiplayer
verification (join sync, marker CRUD, expiry, server restarts, group privacy,
existing V1 consumers, Expansion and CFTools compatibility) before release.
```
