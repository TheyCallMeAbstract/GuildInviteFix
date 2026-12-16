# GuildInviteFix

A client-side Fabric mod that batch-sends guild invites to multiple players at once.

## Requirements

- Minecraft **26.2**
- Fabric Loader **≥ 0.20.1**
- **Fabric API** (required)
- **LDLib2** (Fabric 26.2 port by [TysonTheEmber](https://git.tysontheember.dev/TysonTheEmber), required)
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

1. Install Fabric Loader for Minecraft 26.2.
2. Download the latest release JAR from [Releases](https://github.com/TheyCallMeAbstract/GuildInviteFix/releases).
3. Place the JAR in your `.minecraft/mods/` folder.
4. Also install in the same folder: **Fabric API**, **LDLib2** (Fabric 26.2 port), and **Fabric Language Kotlin**.

## Building from source

Requirements: **JDK 25**.

```bash
./gradlew build
```

LDLib2 resolves from the port author's public Maven repository, which needs no
credentials. See [CREDITS.md](CREDITS.md) for credits and the verified artifact checksum.

## Testing

Two layers:

- **JUnit (headless, runs with `./gradlew build`)** targets string parsing.
  Run alone with `./gradlew test`.
- **GUI suite (LDLib2 uitest scenarios)**
  Menu-open regression, tab structure.
  Control-flow over the mock invite route.
  Pop-out stability + re-dock.
  Column alignment, gap and symmetry checks & more...

```bash
# headless tests only
./gradlew test

# full GUI suite (launches a dev client, needs a display)
./gradlew runClient -PldTest=mod:guildinvitefix
```

The report and screenshots land in `build/reports/lduitest/`:
`report.json`, and one PNG per `.screenshot()` step, plus one for any failed step under
`screenshots/<scenario>/<step>_<label>.png`.
Optional flags: `-PldTestHeadless` (synthetic input, hidden window),
`-PldTestGuiScale=<n>`, `-PldTestWindow=<WxH>`, `-PldTestKeepOpen`.
Selection grammar: `all`, `<name>`, `a,b,c`, `group:guildinvitefix`,
`tag:ui`, `mod:guildinvitefix`, `regex:<pattern>`.


## Troubleshooting

- **`Could not find com.lowdragmc.ldlib2:ldlib2-fabric-26.2:<version>`**
  the version pinned in `gradle.properties` (`ldlib2_version`) is not
  available from the port author's Maven repository or `mavenLocal()`. Update
  `ldlib2_version`, or publish a local LDLib2 build.
- **`Selection '...' matched no scenarios`**  the run aborts before any
  screenshot is taken. Check the expression against the grammar above;
  `mod:<id>` matches the scenario's *package* (needs a `.guildinvitefix.`
  segment), `group:` matches the annotation group, and a bare term is an
  annotation name (`menu_open_regression`, …).

## License

This project is available under the CC0 1.0 license. See [LICENSE](LICENSE) for details.
