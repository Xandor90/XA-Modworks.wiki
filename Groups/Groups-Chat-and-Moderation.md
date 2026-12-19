# Chat and moderation

## Channels

Open text chat and press Tab to switch channels.

- **Global** — server-wide XA chat.
- **Group** — private to your group.
- **Team** — private to your team.
- **Direct** — DayZ's native proximity text chat.

Unavailable channels are skipped. Global, Group and Team text messages are handled by XA Groups rather than simply being forwarded to vanilla chat.

## Changing chat colours

Server file: `$profile:XAGroups/chat.json`.

Change the existing colour fields using six-character RGB hex values, without a leading #.

| Setting | Default | What it changes |
| --- | --- | --- |
| chatColorNickGlobal | 4FA3FF | Global chat colour |
| chatColorNickGroup | 45C46B | Group chat colour |
| chatColorNickTeam | E7C74A | Team chat colour |
| chatColorNickDirect | FFFFFF | Direct chat colour |
| chatColorTag | 71B7B0 | Default group tag colour |
| chatColorAdmin | F07575 | Admin colour |
| chatColorSystem | FF5555 | System messages |
| chatColorText | EFF2F4 | General text/fallback colour |

The existing channel colour fields control both the player name and message. Custom staff prefixes and group tag colours are separate.

For example, to make global chat white, change the existing line:
```json
"chatColorNickGlobal": "FFFFFF"
```
No additional whole-line setting is needed. Stop the server before editing and restart afterward.

## Chat history and limits

| Setting | Default | Purpose |
| --- | --- | --- |
| chatGlobalEnabled | true | Allow Global chat |
| chatGroupEnabled | true | Allow Group chat |
| teamChatEnabled | true | Allow Team chat |
| chatMaxLength | 2000 | Maximum message length |
| chatCooldownMs | 1000 | Cooldown between messages, in milliseconds |
| chatBufferSize | 50 | Server history buffer limit |
| chatHistoryMinutes | 20 | History age limit in minutes |
| chatHistoryOnJoin | true | Send history to new/reconnecting players |
| chatFadeSeconds | 30 | HUD message display duration |
| chatFadeOutSeconds | 3 | Fade-out time |

Set `chatHistoryOnJoin` to `false` to stop sending old messages to players when they join. Current-session chat still works.

## Tags and prefixes

Open **Admin Centre > Chat Tags** to manage custom staff/player prefixes and group tag colours.

- `chatShowGroupTags` — display group tags.
- `chatShowStaffPrefixes` — display staff prefixes.
- `chatPrefixes` — custom prefix definitions, including Steam64 IDs, labels and colours.

A chat prefix is cosmetic; it does not grant admin permissions. Players can also hide tags locally.

## Muting a player

1. Press F10 and open **Players** in the Admin Centre.
2. Select an online player.
3. Choose **MUTE 10M**, **MUTE 1H**, **MUTE PERM** or **UNMUTE**.

Staff need both `Players.View` and `ChatTags.Manage`. An admin cannot mute themselves; only a SuperAdmin can mute another SuperAdmin.

Mutes block outgoing XA Global, Group and Team chat. They do not block voice, vanilla Direct chat or messages handled by another mod. Temporary mutes continue to expire during a server restart.

Mutes are saved in `ChatMutes.json` and backed up in `Backups/ChatMutes.json`. Admin actions are logged in `actions.log`.

To unmute an offline player, stop the server, back up ChatMutes.json and remove only that player's record from the main file. Restart the server.
