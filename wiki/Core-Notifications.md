# Notifications

The unified notification system in newer XA Core builds gives compatible XA modules and supported shared notification calls a consistent on-screen card design. Cards appear at the top-left with an icon, title, message and coloured side accent.

**File:** `profiles/Xandor_Core/XACore/notifications.json`

## Default configuration

```json
{
    "enabled": true,
    "groupAlerts": true,
    "inviteAlerts": true,
    "vanillaReplacement": true,
    "durationSeconds": 4
}
```

| Setting | Default | Description |
| --- | --- | --- |
| enabled | true | Enables XA notification cards |
| groupAlerts | true | Allows ordinary Groups-origin notifications |
| inviteAlerts | true | Allows Groups-origin invitation notifications |
| vanillaReplacement | true | Routes supported shared DayZ/CF/Expansion popups into XA cards |
| durationSeconds | 4 | Card duration in seconds; runtime range 2–10 |

This file deliberately has no `version` field in the current schema. Settings are loaded on server startup and sent to clients for the session.

## Disable vanilla replacement only

Set `"vanillaReplacement": false` and restart. XA API notifications can still appear, but the original shared popup system is restored once the client receives the policy.

## Disable XA notifications entirely

Set `"enabled": false` and restart. The separate graphical killfeed is unaffected. Turning off Groups or invitation alerts does not disable general XA module notifications.

## Migrating from existing Groups notifications

On first startup, if the Core file does not exist, Core attempts to load the old `$profile:XAGroups/notifications.json`. If readable, the settings are carried over, with duration constrained to the supported range. The original file is not deleted. If the Core file already exists, that file takes priority and migration does not overwrite it.

## Compatibility and behaviour

- Ordinary shared DayZ/CF/Expansion notices are intended to retain their sender's title and message while using XA cards.
- Since V1.3.8, the enabled replacement deliberately takes exclusive ownership of the shared popup event. Other listeners tied to that event may need compatibility changes, including mods that use it for non-visual behaviour.
- COT notices that use the shared system can also be restyled; separate third-party UIs that bypass shared notification intake are not necessarily covered.
- Up to three cards can be displayed at a time. Up to 24 pending notices are queued; on overflow the oldest pending notice is discarded.
- Cards can be queued while the layout initialises or menus are open. Body text is limited to five wrapped lines. The layout retries and uses an XA panel fallback for missing textures.
- While shared replacement is enabled, a failed XA layout does not automatically bring back the original popup renderer. A persistent asset problem can therefore mean no visible popup until fixed.

For V1.3.8+ source builds, remove the obsolete optional Expansion notification PBO and use matching client/server Core builds. The exact CF/Expansion/COT combination should be tested on a staging server.

**Related:** [Developer API](Core-Developer-API) · [Troubleshooting](Core-Troubleshooting)

**Related:** [XA Airdrops settings](Airdrops-General-Settings) and [XA Groups player settings](Groups-Player-Settings)
