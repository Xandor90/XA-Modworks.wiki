# Troubleshooting

## The server will not start

- Check that XA Core is installed and loaded before XA Groups.
- Verify that the server and client mods are on compatible versions.
- Check for duplicate or outdated PBOs in your mod directories.
- Review the server RPT and script logs for the first error mentioning XA Groups or XA Core.

## The Admin Centre will not open

- Check that adminMenuEnabled is true in Config.json.
- Verify the correct Steam64 and role in Core's Admins.json.
- Make sure the role has actual Groups permissions; a generic moderator role is not enough.
- Restart and reconnect after editing files.
- If the account uses the local Groups admins.json, check that it is enabled and correctly configured.

## Chat colour has not changed

Edit the server's chat.json rather than Config.json or the player's HUD file. Use the existing chatColorNickGlobal, chatColorNickGroup or chatColorNickTeam field with a six-digit colour. Restart the server. Check whether a local colour override is active.

## Players are receiving old chat on join

Set chatHistoryOnJoin to false in chat.json and restart. This controls replay to joining players, not messages sent after joining.

## Offline players still appear in the HUD

Open XA Settings, disable Show offline members, save the setting and verify that the server and clients use the same current build.

## Markers or HUD elements are missing

- Check the player's local settings and native keybinds (K, B, Ctrl + H).
- Check that the server permits the relevant feature.
- Verify the marker type and that the player is in the correct group/team.
- If using custom icons, verify that clients have the required texture.

## Notifications

Update XA Core and XA Groups together. Check Core's notifications.json. XA's replacement uses the shared notification route; notifications rendered independently by another mod may require separate compatibility.

## Something is still not working

When reporting a problem, include:

- XA Groups and XA Core versions.
- Server RPT/script error and the relevant config (remove private information).
- A description of what you did and what happened.
- Any other mods involved and screenshots, where helpful.

Back up your profile before attempting repairs. Do not wipe a working group database to troubleshoot a UI issue.
