# Installation and updates

## Requirements

XA Groups requires **DAYZ-XAMODS-CORE**. Install both mods on the server and make sure clients load both.

Expansion is not required for XA Groups to run. If using compatible CF/Expansion mods, load their dependencies before XA Core and XA Groups.

## Installing

1. Download XA Core and XA Groups from the Steam Workshop.
2. Install both mod folders in your DayZ server directory.
3. Copy the supplied public keys into your server's `keys` folder.
4. Add both mods to your startup parameters, with Core before Groups.

Example (use your actual installed folder names):
```text
-mod="@XACore;@XAGroups"
```

5. Start the server once to create the configuration files.
6. Stop the server before making changes to JSON files.
7. Restart the server and connect using both mods.

The Groups configuration is stored in `$profile:XAGroups`. Core uses `$profile:Xandor_Core/XACore`. The real location depends on the server's `-profiles` parameter.

## Updating

- Stop the server and back up the entire Groups profile folder and Core configuration.
- Update both mods to compatible versions on the server and clients.
- Keep your existing configuration and group data. Do not delete the folder to generate new settings unless you intend to reset them.
- Restart, check the script logs and test the main features before reopening the server.

See [Server configuration](Groups-Server-Configuration) for files to keep, and [Troubleshooting](Groups-Troubleshooting) if the server fails to start.

**Related:** [XA Core installation](Core-Installation)
