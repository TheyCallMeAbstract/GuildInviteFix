# Changelog

## [2.0.5] - 2026-12-16

Minecraft 26.3 port.

### Changed
- Ported the released 2.0.4 sources to Minecraft 26.3 with Fabric Loader 0.20.1, Fabric API 0.169.4+26.3 and Loom 1.20.2
- Updated the LDLib2 Fabric 26.3 port dependency to
  `com.lowdragmc.ldlib2:ldlib2-fabric-26.3:26.3.2.46` by TysonTheEmber, resolved from his Maven repository
- Updated Fabric Language Kotlin to 1.14.4+kotlin.2.5.0
- Dropped Architectury API and YACL
- Bumped the Gradle wrapper to 9.9.4
- Documented credits and the verified artifact checksums in `CREDITS.md`

### Fixed
- Menu window input and fullscreen handling replaced the GLFW API Minecraft 26.3 removed: Esc/double-click detection now reads SDL key and mouse events, and popping the menu into its own window drops fullscreen through the new 26.3 window API

## [1.0.0] - 2026-07-31

### Added
- `/ginv` command with tab completion for batch guild invites
- `/glvl` command for level-based invites (SkyBlock only)
- `/gfreeze` command to pause/resume the invite queue
- Anti-detection throttling (220-720ms random delays)
- NPC filtering (names starting with `!`)
- SkyBlock instance detection via scoreboard
- Ported from Minecraft 1.21.11 version
