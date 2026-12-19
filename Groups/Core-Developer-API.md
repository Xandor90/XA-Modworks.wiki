# Developer API

XA Core exposes shared methods for compatible DayZ mods. Use the public interfaces rather than editing Core's internal RPCs, runtime maps or notification events.

## Dependency

For a mod that directly calls Core classes, include `XACore` in its CfgPatches requiredAddons alongside its own existing requirements:

```cpp
requiredAddons[] = {"DZ_Data", "DZ_Scripts", "XACore"};
```

The notification-enabled build exposes the preprocessor define `XACORE_NOTIFICATION_API_V1`. If making an optional integration that must compile without Core, guard direct references appropriately or isolate them in a separate integration addon; an unconditional requiredAddons entry is a hard dependency.

## Permission and currency API

The following methods are available on the server-side `XACore.Get()` instance. Always check that the instance exists.

| Method | Return | Purpose |
| --- | --- | --- |
| `IsAdmin(identity)` | bool | Whether identity is assigned a valid enabled Core role |
| `GetAdminRole(identity)` | string | Configured role name, or empty string |
| `HasPermission(identity, permission)` | bool | Checks an exact configured permission or wildcard |
| `Authorize(identity, permission, action)` | bool | Checks the permission and records an audit; fails if logging fails |
| `GetGroupsRole(identity)` | string | Derived Groups role, or empty string |
| `HasGroupsPermission(identity, permission)` | bool | Checks a derived Groups permission |
| `IsCurrency(className)` | bool | Whether the classname has a positive registered value |
| `GetCurrencyValue(className)` | int | Returns denomination or zero |
| `Log(moduleName, message)` | bool | Writes enabled shared module log entry; returns success |

Here, `identity` refers to a server-resolved `PlayerIdentity`. Other arguments are strings.

### Authorising a custom staff action

```c
// Server-side example inside the handler for an actual admin action.
XACore core = XACore.Get();
if (!core || !core.Authorize(identity, "xa.admin.access", "Example admin action"))
    return;

// Perform the validated action here.
```

Validate the caller and target on the server. Do not trust a client-supplied Steam ID or client-side menu visibility as proof of permission. For a Groups action, use the Groups-specific permission API where implied/legacy grants need to apply; generic Authorize does not expand the Groups policy.

### Reading a currency value

```c
XACore core = XACore.Get();
int value = 0;
if (core)
    value = core.GetCurrencyValue("MoneyRuble50");
```

### Writing a module log

```c
XACore core = XACore.Get();
if (core)
    core.Log("XA Example", "An example server event occurred.");
```

Module names are written as content inside the shared Modules log, not used as arbitrary filenames.

## Notification API V1

Available in the newer notification-enabled Core source. Use `XACore_NotificationAPI`.

### Local client notification

```c
XACore_NotificationAPI.Show("XA Airdrops", "An airdrop is approaching.");
```

### Send to one player from the server

```c
if (player && player.GetIdentity())
    XACore_NotificationAPI.Send(player.GetIdentity(), "XA Banking", "Deposit complete.", XACore_NotificationAPI.KIND_SUCCESS);
```

### Broadcast to all clients from the server

```c
XACore_NotificationAPI.Broadcast("Server", "Restart in five minutes.", XACore_NotificationAPI.KIND_WARNING);
```

### Public methods

```c
static bool Show(string title, string message = "", int kind = 0, string iconPath = "")
static bool Send(PlayerIdentity recipient, string title, string message = "", int kind = 0, string iconPath = "")
static bool Broadcast(string title, string message = "", int kind = 0, string iconPath = "")
static bool ShowGroup(string title, string message = "", int kind = 0, string iconPath = "")
```

| Kind | Constant |
| --- | --- |
| 0 | KIND_INFO |
| 1 | KIND_SUCCESS |
| 2 | KIND_WARNING |
| 3 | KIND_INVITATION |

- `Show` requires an active local gameplay mission.
- `Send` and `Broadcast` require a multiplayer server. `Send` rejects a null recipient rather than broadcasting implicitly.
- `ShowGroup` is for Groups-origin local notices; the group/invite switches apply. General modules normally use Show, Send or Broadcast.
- The optional icon path can reference a valid PAA, EDDS or DayZ imageset icon. If omitted, the renderer selects an icon.
- API limits: title 256 UTF-8 characters, body 1,200 UTF-8 characters and icon path length 256. The display has more restrictive visual bounds.
- Return values indicate acceptance or dispatch, not that a player has seen a notification. Disabled settings, invalid input or queue overflow can prevent delivery.
- Do not send internal notification policy RPCs directly or expose client-issued broadcast requests.

## Group tag hook

The standalone Core player class implements `string XAGetKillfeedGroupTag()` with an empty result. A compatible Groups integration can override it to return the verified server-side tag for the player, with Core's `showGroupTags` switch deciding whether to prepend the tag.

Examples here describe the V1.3.9 source interface. Compile against the exact Core release you target and test your integration on a DayZ staging server.
