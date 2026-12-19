# Manual airdrops and admin commands

Open `AdminCommand.json` in the server profile.

**Launch a normal military drop**
```json
{
    "version": 1,
    "command": "launch",
    "type": "military",
    "position": [4500.0, 0.0, 10350.0],
    "flightId": 0
}
```

When the coordinates match a configured location's centre, the crate lands at a random valid point within that zone. Other coordinates request a normal drop near that point.

**Launch a contaminated airdrop**
Enable contaminated drops first, then use `"command": "launchcontaminated"` and the centre coordinates of a location from ContaminatedZones.json.

**Other commands**
- `list` - Lists active flight IDs in the server script log.
- `remove` - Removes the flight with the supplied `flightId`.
- `reload` - Reloads the configuration files without restarting.

The command file is checked roughly every five seconds and is cleared after the request is read. Submit one command at a time.

**If a drop does not appear**
- Check the mod is enabled and there are suitable landing locations.
- Check minimum player requirements for automatic drops and active flight/crate limits.
- Check the server script log and confirm valid JSON.
- If notifications are missing on the newer build, check `announcements` and the XA Core `notifications.json` enabled setting.

Test your configuration on a test server before enabling it on a live server.

[Back to XA Airdrops](Airdrops-Overview)
