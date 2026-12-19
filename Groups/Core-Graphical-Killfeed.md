# Graphical Killfeed

XA Core includes a graphical killfeed in the top-right corner of the screen. It shows the killer or cause, victim, weapon or death icon, and distance when available. It uses native item previews for identifiable weapons and compact dedicated graphics for other causes.

**The graphical feed is off by default.** Server owners choose whether to enable it. No manually maintained weapon icon/classname list is required.

**File:** `profiles/Xandor_Core/XACore/Killfeed.json`

## Default configuration

```json
{
    "version": 1,
    "enabled": false,
    "displayDuration": 8,
    "maxEntries": 5,
    "showWeapon": true,
    "showDistance": true,
    "showPlayerKills": true,
    "showAIKills": true,
    "showGroupTags": true,
    "showInfectedKills": true,
    "showAnimalKills": true,
    "showOtherDeaths": true,
    "logging": true
}
```

## Enabling the killfeed

Stop the server, change `"enabled": false` to `"enabled": true`, save and restart. Make sure players load the same compatible XA Core build.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| version | 1 | Schema version |
| enabled | false | Enables the on-screen graphical feed |
| displayDuration | 8 | Seconds a row remains visible; runtime range 1–60 |
| maxEntries | 5 | Maximum rows; runtime range 1–5 |
| showWeapon | true | Displays available weapon models and weapon information |
| showDistance | true | Displays estimated attacker-to-victim distance in metres when available |
| showPlayerKills | true | Shows player-caused deaths |
| showAIKills | true | Shows recognised AI-caused deaths |
| showGroupTags | true | Prepends group tags when supplied by a compatible integration |
| showInfectedKills | true | Shows infected-caused deaths |
| showAnimalKills | true | Shows animal-caused deaths |
| showOtherDeaths | true | Shows environmental and other causes, including unknown causes |
| logging | true | Records detected deaths independently of HUD visibility |

The mod clamps out-of-range duration/row values in memory rather than rewriting the JSON file.

## Supported death types

| Category | Examples of the displayed cause |
| --- | --- |
| Player combat | Fists, melee, ranged weapon |
| AI combat | AI or recognised AI display name, weapon when detected |
| Traps and explosives | Trap, grenade, explosion; attacker when reliably identified |
| Vehicle | Vehicle impact |
| Environmental | Starvation, bleeding, drowning, fall damage |
| Suicide | Suicide; weapon/item when identified |
| Creatures | Infected, animals |
| Unknown | Unknown cause if the game does not supply enough attribution |

On-screen examples (illustrative text descriptions, not screenshots):

```text
[XA] Alex       [weapon model]     [ABC] Jordan
                   85m
AI              [weapon model]           Jordan
Infected       [infected icon]           Jordan
Fall damage      [fall icon]             Jordan
```

Group tags require [compatible XA Groups integration](Core-XA-Groups-Integration). The feed describes player victims; it is not a general feed of every animal, infected or NPC killed on the server.

## Weapon and AI detection

Core checks the damage source and recent matching hit information rather than simply guessing from the attacker's current weapon. Eligible item classnames are rendered through DayZ's native item preview on the client. If the item cannot be displayed, Core uses an available cause graphic or text fallback. Modded weapons must be present on clients.

The source includes runtime detection of DayZ AI and Expansion AI without compiling directly against optional Expansion AI classes. AI names and source attribution depend on what the installed AI mod provides. A trap owner, disconnected attacker, modded damage effect or delayed death is not always identifiable. The corresponding entry may show the cause rather than a killer; these are not guaranteed forensic records.

## Recommended presets

- **Death logging only:** `enabled: false`, `logging: true`.
- **Player and AI combat only:** enable the feed; keep player and AI kills true; set infected, animal and other deaths false. Actor-attributed explosives may still be part of combat.
- **No weapon model or distance:** enable the feed; set `showWeapon` and `showDistance` to false.
- **Completely off:** set both `enabled` and `logging` to false.

Edit these properties in the existing valid JSON, with quoted keys. The presets above are shorthand, not complete JSON files.

**Related:** [Logging](Core-Logging) · [Troubleshooting](Core-Troubleshooting)
