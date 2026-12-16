# GuildInviteFix

A client-side Fabric mod that batch-sends guild invites to multiple players at once.

## Requirements

- Minecraft **26.2**
- Fabric Loader **≥ 0.20.1**
- **Fabric API** (required)
- **LDLib2** — unofficial Fabric 26.2 port by [TysonTheEmber](https://git.tysontheember.dev/TysonTheEmber), version **≥ 26.2.2.46** (required)
- **Fabric Language Kotlin** (required)

## Usage

```
/ginv [player1] [player2] [player3] ...
```

Invite specific players by name. Supports tab completion from the tab list.
Your own name is always excluded from invites and tab-completion suggestions.

```
/glvl <level>
```

Invite all players in the tab list with a guild level **≥** the given threshold.
Requires being in a SkyBlock instance. Players without a level (NPCs) are skipped.
The last level you used is remembered as the default in the menu.

```
/gfreeze
```

Toggle freeze on the invite queue. When frozen, no invites are sent but new targets are still queued.
Run again to resume sending. The mod **starts frozen**: no invites are sent
until you resume, either by pressing **STOP/RESUME INVITES** in the menu or by
running `/gfreeze`. Turn on **Keep queue running** in the Settings tab to start
running instead and let the queue continue across menu close and world changes.

```
/gmenu
```

Open the in-game menu (LDLib2 UI) as a popup over the HUD, with three tabs:

- **Control** state banner (RUNNING/STOPPED + pending), the big
  **STOP/RESUME INVITES** toggle, queue by name(s) (queued names are also
  recorded for the Lists tab), queue by guild level
  (the level is remembered across menu opens; live tab-range caption inside
  SkyBlock; disabled outside), and the
  current-target list with per-row remove, per-player invite count/last-invite
  age and **Clear**
- **Settings** sectioned into **Invites** (invite delay range in ms with an
  **Apply** button, plus a **Keep queue running** switch that starts the queue
  running and keeps it going across menu close and world changes), **Filtering**
  (whitelist only plus a configurable **Blacklist duration** default 7 days;
  whitelist entries are always permanent) and **Appearance** (the menu theme
  picker)
- **Lists** whitelist/blacklist management with a player-name search box
  plus a **LVL ▾** popover holding an inclusive min/max range (each field
  optional; blank = unset) and a **Clear** action; the range is remembered
  across menu opens, the filter applies live, and an unknown-level player is
  excluded whenever a bound is set. Each row shows
  the player's head, name and guild level badge (colored like the server
  renders it) immediately after the name, with three borderless icon buttons
  a whitelist page, a blacklist page and a lightning bolt to remove/unqueue
  (active whitelist/blacklist show a green/red border); a fully filtered-out list
  shows **"No players match."**


## Installation

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) for Minecraft **26.2** and create a Fabric 26.2 profile.
2. Download **Fabric API** from [Modrinth](https://modrinth.com/mod/fabric-api) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/fabric-api).
3. Download **Fabric Language Kotlin** from [Modrinth](https://modrinth.com/mod/fabric-language-kotlin) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/fabric-language-kotlin).
4. Download `ldlib2-fabric-26.2-26.2.2.46.jar` (or a newer 26.2 build) from the unofficial [LDLib2 releases](https://git.tysontheember.dev/TysonTheEmber/LDLib2/releases) page.
5. Download `guildinvitefix-2.0.5.jar` from [GitHub Releases](https://github.com/TheyCallMeAbstract/GuildInviteFix/releases).
6. Place all four mod JARs in your `.minecraft/mods/` folder and launch the Fabric 26.2 profile.

## Building from source

Requirements: **JDK 25**.

```bash
./gradlew build
```

LDLib2 resolves from the port author's public Maven repository, which needs no
credentials. See [CREDITS.md](CREDITS.md) for credits and artifact verification.

## Troubleshooting

- **`Could not find com.lowdragmc.ldlib2:ldlib2-fabric-26.2:<version>`**
  the version pinned in `gradle.properties` (`ldlib2_version`) is not
  available from the port author's Maven repository or `mavenLocal()`. Update
  `ldlib2_version`, or publish a local LDLib2 build.

## License

This project is available under the CC0 1.0 license. See [LICENSE](LICENSE) for details.
