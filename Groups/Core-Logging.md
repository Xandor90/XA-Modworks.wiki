# Logging

XA Core stores its server logs in:

```text
profiles/Xandor_Core/XACore/Logs/
```

**Configuration file:** `profiles/Xandor_Core/XACore/Logs.json`

## Default configuration

```json
{
    "version": 1,
    "playerConnections": true,
    "customLogs": true,
    "mirrorToScriptLog": false
}
```

| Setting | Default | Description |
| --- | --- | --- |
| version | 1 | Schema version |
| playerConnections | true | Records player connect, reconnect and disconnect events |
| customLogs | true | Allows other mods to send messages through the shared module log API |
| mirrorToScriptLog | false | Also prints Core log messages to the server script log when enabled; errors are printed regardless |

## Log files

Files are created when their category is written. Each uses the date in its filename, for example:

| Filename | Contents |
| --- | --- |
| `Core_2026-12-19.log` | Core startup, admin and currency readiness |
| `Players_2026-12-19.log` | Player connection events |
| `Admins_2026-12-19.log` | Allow/deny records from actions using Core's `Authorize` API |
| `Modules_2026-12-19.log` | Messages from integrated modules using `Log` |
| `Killfeed_2026-12-19.log` | Detected player deaths when death logging is enabled |
| `Errors_2026-12-19.log` | Configuration and internal Core errors |

Example log lines (illustrative):

```text
2026-12-19 18:00:00 [Core] START admins=ready currencies=ready
2026-12-19 18:01:00 [Players] CONNECT account=example name=ExamplePlayer
2026-12-19 18:02:00 [Modules] [XA Banking] Example module event
```

Admin auditing records the result, actor ID, permission and action for calls made through `Authorize`. Access checks alone do not automatically create an audit line. Core's connection and audit logs may use the game's account identifier rather than the plain Steam64 ID in Admins.json.

## Killfeed logging

Death logging is controlled separately by `Killfeed.json`:

```json
"logging": true
```

You can keep death logs without showing the on-screen killfeed by leaving `enabled` false. Death visibility switches affect the HUD, not the independent log. Distance and tag settings can affect the data recorded.

## Maintenance

Logs append to a new date-specific filename when the date changes. Core does not implement a retention or automatic deletion policy in this source. Archive or remove old logs periodically according to your server policy. Restrict access to logs containing player names and identifiers.

If the logs are missing, confirm the active profile path, server start-up, feature switch and filesystem write access. Failed log writes are reported in the script log. An action checked through `Authorize` fails if Core cannot write its audit record.
