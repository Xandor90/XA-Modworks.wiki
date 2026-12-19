# Rules and community

## Server rules

The rules page can be opened from the XA Groups menu. Server owners can set up their own rules in:
```text
$profile:XAGroups/Rules.json
```

Example:
```json
{
  "rulesPageEnabled": true,
  "rulesPageTitle": "SERVER RULES",
  "rulesSections": [
    {
      "title": "General Rules",
      "description": "",
      "rules": [
        "Respect other players and staff.",
        "Cheating and exploiting are not allowed."
      ]
    },
    {
      "title": "Base Building",
      "description": "",
      "rules": [
        "Do not block roads or traders."
      ]
    }
  ]
}
```

Add as many sections as your server needs. Keep each rule in its own string. The examples above are only placeholders for your own server rules.

## Community panel

Community panel settings are in `Config.json`.

- `communityPanelEnabled` — show or hide the panel.
- `communityLogoPath` — in-game texture path for your logo.
- `communityLinks` — links for Discord, websites and other community pages.

Example entry in the existing communityLinks array:
```json
{
  "enabled": 1,
  "label": "Discord",
  "description": "Join our community",
  "url": "https://discord.gg/YOUR_INVITE"
}
```

Replace the example URL with your own working link. If changing the logo, make sure the specified texture is included in a mod loaded by the clients.

Stop the server before editing and restart to apply changes.
