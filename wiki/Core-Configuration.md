# Configuration

All persistent Core settings are server-side, in:

```text
profiles\Xandor_Core\XACore\
```

In DayZ scripts the equivalent path is `$profile:Xandor_Core/XACore`.

| File | Purpose | Guide |
| --- | --- | --- |
| `Admins.json` | Steam64 IDs, roles and permissions | [Admins & Permissions](Core-Admins-and-Permissions) |
| `Currencies.json` | Currency item classnames and values | [Currencies](Core-Currencies) |
| `Logs.json` | Player connection logs and shared module logging | [Logging](Core-Logging) |
| `Killfeed.json` | Graphical death feed and death logging | [Graphical Killfeed](Core-Graphical-Killfeed) |
| `notifications.json` | Unified notification policy (newer builds) | [Notifications](Core-Notifications) |

There is no general `core.json` in the documented source. Each system has its own file.

## Editing JSON

1. Stop the server.
2. Make a backup of the file.
3. Edit it using a plain text editor.
4. Check the JSON syntax and save.
5. Start the server and review the logs for errors.

Use the generated filenames exactly as shown, particularly on case-sensitive hosts.

- Use `true` or `false` for switches (the game's serializer may display similar switches as `1` or `0`).
- Strings and Steam64 IDs belong inside double quotes.
- Integer values are written without quotes.
- Do not use trailing commas or comments inside JSON.
- Keep `"version": 1` in the four versioned files. The notification file currently has no version property.

## Invalid or missing settings

| File | Missing | Invalid |
| --- | --- | --- |
| Admins.json | Generates default roles and ignored CHANGEME owner entry | Admin permission lookup is disabled; correct the file |
| Currencies.json | Generates default Ruble definitions | Currency lookup is disabled; correct the file |
| Killfeed.json | Generates defaults with visible feed disabled | Runtime defaults used with visible feed disabled |
| Logs.json | Generates default log switches | Runtime defaults used |
| notifications.json | Generates defaults, or copies a readable legacy Groups policy if present | Runtime defaults used; existing file preserved |

The server does not automatically repair an existing invalid file. Back it up and correct it, or rename it and restart to regenerate defaults. Restore any custom settings afterwards.

Configuration is loaded on server startup; restart after edits rather than relying on a hot reload.
