# Changelog

## [2.0.5-26.2] - 2026-12-16

Minecraft 26.2 port.

### Changed
- Ported the released 2.0.4 sources to Minecraft 26.2 with Fabric Loader 0.20.1, Fabric API 0.161.2+26.2 and Loom 1.20.2
- Replaced the `ldlib2-Architectury` GitHub-release dependency with the LDLib2 Fabric 26.2 port
  (`com.lowdragmc.ldlib2:ldlib2-fabric-26.2:26.2.2.46`) by TysonTheEmber, resolved from his Maven repository
- Updated Fabric Language Kotlin to 1.14.4+kotlin.2.5.0
- Dropped Architectury API and YACL
- Bumped the Gradle wrapper to 9.9.4
- Documented credits and the verified artifact checksums in `CREDITS.md`

### Fixed
- Menu opening and closing now use the Minecraft 26.2 screen API

## [1.0.0] - 2026-07-31

### Added
- `/ginv` command with tab completion for batch guild invites
- `/glvl` command for level-based invites (SkyBlock only)
- `/gfreeze` command to pause/resume the invite queue
- Anti-detection throttling (220-720ms random delays)
- NPC filtering (names starting with `!`)
- SkyBlock instance detection via scoreboard
- Ported from Minecraft 1.21.11 version
