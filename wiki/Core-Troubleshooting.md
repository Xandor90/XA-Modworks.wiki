# Troubleshooting

## The configuration files have not appeared

- Check that the server reached mission initialisation and Core is loaded.
- Find the directory actually passed to `-profiles` and look inside `Xandor_Core/XACore`.
- Confirm the server process can create and write files in the profile directory.
- Check server script logs for compile errors and the Core startup log.

## I added my Steam ID but cannot access the Groups admin menu

- Use the correct 17-digit Steam64 ID and an existing role.
- Check that Admins.json is valid, enabled and has no duplicate real IDs or role names.
- A plain Moderator role does not have any Groups admin grants by default; use GroupsModerator or a custom granular role.
- Check the exact requested permissions in [XA Groups Integration](Core-XA-Groups-Integration).
- Restart and reconnect. Verify the Groups build supports and uses Core permissions.

If configuration validation fails, review the Core Errors log. Resetting the whole server profile is unnecessary.

## Currency items are not recognised

Check the installed item classname, positive value, enabled switch and duplicate definitions. Remember that Core is a registry: the physical items and transaction behaviour must come from the game or a compatible mod.

## Killfeed is not visible

First check `Killfeed.json`. The HUD is disabled by default even though death logging is enabled.

Then verify the relevant death category is enabled, client and server Core builds match, and the mod is in the client-loaded list. Restart, reconnect and test a supported player-death event on a staging server. If logs are written but no HUD shows, check client logs for the graphical killfeed layout message.

## Weapon icons or models are missing

- Ensure the client's PBO contains `GUI/XAGraphicalKillfeedRow.layout` and the `GUI/DeathIcons` directory.
- Confirm the weapon/item mod is installed client-side.
- Remove old or duplicate Core builds and repack if using source.
- Unknown or missing damage attribution can result in a cause graphic or text instead of a weapon model.

## AI kills are labelled Unknown or AI

Recognised AI is detected at runtime. Some AI implementations do not provide an individual name or identifiable source. Verify the AI build and load order, and capture the reproduction and script logs. Do not add a direct Expansion Navigation dependency simply to resolve Core's AI detection.

## Group tags are missing

Enable `showGroupTags` and verify that your installed Groups integration implements the Core tag hook. The standalone mod intentionally has no tag provider.

## Notifications are missing, doubled or still using another layout

- Check `notifications.json` and confirm both `enabled` and `vanillaReplacement` are true when you want XA's shared replacement.
- Confirm client and server builds match, load CF/Expansion first when installed, and remove any obsolete optional notification PBO.
- In the client script log, look for:
  - `[XACore Notifications] V1.3.9 exclusive replacement started` (version varies by build)
  - `XA card renderer ready`
  - `Exclusive popup event attached`
  - `Server policy received`
- A routing line may mention `Shared CF/Expansion intake intercepted`, `Shared popup event redirected to XA` or `Native UI path intercepted`.
- If a layout fails, ensure the GUI notification assets are included in the packed mod. The exclusive replacement does not automatically fall back to native cards.
- Unrelated mods using independent popup systems may need dedicated integration. Disable `vanillaReplacement` and restart as a compatibility test.

## Reporting an issue

Please include:

- XA Core version and whether it is Workshop or a source draft.
- DayZ server/client version, affected optional mods and exact load order.
- Relevant server RPT/script log and client script log, including the first error.
- The relevant JSON file with private IDs or sensitive information removed.
- Steps to reproduce the issue and the expected result.
- A screenshot for visual/HUD issues where useful.

The current wiki was checked against source code; it does not certify that every combination of mods or every death cause has been tested in a live server.
