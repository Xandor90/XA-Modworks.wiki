# XA Core

XA Core (DAYZ-XAMODS-CORE) is the shared framework behind the XA DayZ mods. It gives server owners a single place to manage staff permissions, item-based currency values, server logs, graphical killfeed and notifications.

**Steam Workshop:** [DAYZ-XAMODS-CORE](https://steamcommunity.com/sharedfiles/filedetails/?id=3849073818)

## Getting started

- [Installation](Core-Installation) — install the mod and generate your configuration.
- [Configuration](Core-Configuration) — find and edit the server-side JSON files.
- [Admins & Permissions](Core-Admins-and-Permissions) — add administrators and define custom roles.
- [XA Groups Integration](Core-XA-Groups-Integration) — Groups admin permissions and optional group tags in the killfeed.
- [Currencies](Core-Currencies) — register currency item classnames and their values.
- [Logging](Core-Logging) — connection logs, admin audits, death logs and module logs.
- [Graphical Killfeed](Core-Graphical-Killfeed) — enable the feed and configure death categories.
- [Notifications](Core-Notifications) — unified XA notification cards and vanilla replacement.
- [Developer API](Core-Developer-API) — integrate other DayZ mods with XA Core.
- [Troubleshooting](Core-Troubleshooting) — fixes and information to provide when reporting a problem.

## At a glance

| Feature | Fresh configuration |
| --- | --- |
| Admin permissions | Enabled; no real Steam account authorised until configured |
| Currency definitions | Enabled; five Ruble denominations |
| Connection and module logging | Enabled |
| Graphical killfeed | Disabled; server owners can enable it |
| Death logging | Enabled independently of the visible killfeed |
| Unified notifications | Enabled in builds with the notification system |

XA Core does not require XA Groups to run. Other XA mods can use Core as a dependency.

> **Documentation version:** This guide was prepared against the saved XA Core V1.3.9 source draft, including the notification changes from V1.3.7–V1.3.9. Older Workshop builds may not include every documented feature. Check your installed version; the draft is not represented here as a tested or published release.
