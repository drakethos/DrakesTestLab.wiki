# Configuration

Every setting lives in `BepInEx/config/com.drakemods.testlab.cfg` (created on first launch). Changes hot-reload while the game runs, and most of them can also be changed from the **F9** toolbox. This page is generated from the mod's source, so the keys are exact.

## [Bootstrap]

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `true` | Auto-skip menu and load test world/character. |
| `SkipIntro` | `true` | Try to skip intro logos when bootstrapping. |
| `FailOpenToMenu` | `true` | If fast boot fails, leave the main menu available. |

## [Save]

| Key | Default | What it does |
|---|---|---|
| `Mode` | `EphemeralFresh` | EphemeralFresh = new world + character every launch. EphemeralReuse = copy templates once, then keep them. Persistent = separate persistent world/character names. |
| `EphemeralWorldName` | `TestLab` | World file basename copied into worlds_local for ephemeral modes (e.g. NACHO_WORLD). Empty = TestLab. |
| `EphemeralCharacterName` | `TestBjorn` | Character file basename copied into characters_local for ephemeral modes (e.g. NACHO_TEST_BOI). Empty = TestBjorn. |
| `KeepWorld` | `false` | On = do not reset the test world between launches (or on Reset): whatever you built stays. Off = a fresh world every launch. |
| `KeepCharacter` | `false` | On = do not reset the test character between launches: inventory, skills and position stay. Off = a fresh character every launch. |
| `FreshCharacter` | `true` | Create a brand-new clean character on every reset instead of copying the template .fch (which carries gear/skills). |
| `CharacterDisplayName` | `Bjorn` | In-game name of the freshly created test character. |
| `TemplateWorldFile` | `TestLab` | Template world name in Assets/Presets/templates/: a Valheim 1.0 world folder (preferred) or a legacy .fwl/.db pair. Empty = TestLab. |
| `TemplateCharacterFile` | `MasterBjorn` | Template character basename in Assets/Presets/templates/ (.fch). Empty = MasterBjorn. Falls back if missing. |
| `PersistentWorldName` | `TestWorldPersistent` | World file basename copied from TemplateWorldFile for Persistent mode. Empty = TestWorldPersistent. |
| `PersistentCharacterName` | `BjornPersistent` | Character file basename copied from TemplateCharacterFile for Persistent mode. Empty = BjornPersistent. |

## [Server]

| Key | Default | What it does |
|---|---|---|
| `OpenToFriends` | `false` | Share the test world: friends can join through Steam (Friends list > Join game) while you play. Off = single player. Applied when the world starts (use Reset to apply). The server terms must have been accepted once in the normal Start Game screen. |
| `PublicListing` | `false` | List the world in the community server browser. Needs a password of 5+ characters (a default is used if ServerPassword is shorter). |
| `Crossplay` | `false` | Allow crossplay (PlayFab) joiners. Needs a PlayFab login and uses join codes instead of the Steam friends list. |
| `ServerPassword` | `(empty)` | Password guests must enter. Empty = none (fine for friends-only). Must be 5+ characters if PublicListing is on. |

## [Rules]

| Key | Default | What it does |
|---|---|---|
| `NoBuildZones` | `Off` | Vanilla = keep the game's no-build zones around the spawn temple/altars. Off = build anywhere. Scaled = use NoBuildScale / NoBuildRadius. |
| `NoBuildScale` | `1` | Scaled mode: multiplier for every no-build zone radius (0.5 half, 2 double). |
| `NoBuildRadius` | `0` | Scaled mode: if above 0, every no-build zone uses exactly this radius (metres). |
| `FallDamageMultiplier` | `1` | 1 = vanilla fall damage, 0 = none. |
| `FallAutoSafe` | `true` | With a raised jump multiplier, falls up to the height you can jump do no damage. |

## [Arena]

| Key | Default | What it does |
|---|---|---|
| `Placement` | `Spawn` | Spawn = level and clear the area around where you spawn (standing stones kept). FindFlat = search for naturally flat meadow and teleport there. |
| `Radius` | `40` | Radius of the levelled, cleared test area in metres. |
| `KeepRadius` | `20` | Spawn mode: nothing within this many metres of the spawn point is removed (keeps the spawn standing stones). |
| `ClearRocks` | `true` | Also remove boulders and mineable rocks from the test area (outside KeepRadius). |
| `BuildHouse` | `true` | Build the test house with all crafting stations in the arena. |
| `HouseOffsetX` | `0` | Spawn mode: east/west offset of the test house from the spawn point. |
| `HouseOffsetZ` | `26` | Spawn mode: north/south offset of the test house from the spawn point. |
| `AutoBuild` | `true` | On load (when no OnLoad case is set): build the test arena and house the way Placement says (levelled spawn area, or a flat-ground search). |

## [Case]

| Key | Default | What it does |
|---|---|---|
| `ResetFirst` | `true` | Reset the test state (rules, modes, inventory, skills, discovery, boss keys, wards, identity, time) before applying a test case, so cases never stack on each other. |
| `OnLoad` | `(empty)` | Name (no .json) of a test case in config/DrakesTestLab/cases to apply on every world load. |

## [Dev]

| Key | Default | What it does |
|---|---|---|
| `OverlayKey` | `F10` | Key to toggle the compact info overlay (Unity KeyCode name). |
| `ShowOverlay` | `false` | Show the compact info overlay (FPS, position, biome, time). |
| `UiScale` | `1` | Toolbox UI scale. |
| `HotReloadEnabled` | `true` | Watch cfg file and reload on save. |
| `HotReloadDebounceMs` | `500` | Debounce ms for cfg file watcher. |
| `MenuKey` | `F9` | Key to open test control panel (Unity KeyCode name). |
| `ValheimExePath` | `(empty)` | Optional full path to valheim.exe for hard reset. |
| `PanelWritesConfig` | `true` | Panel toggles write back to cfg file. |
| `SaveBeforeRestart` | `true` | Flush world save before hard reset. |

## [Menu]

| Key | Default | What it does |
|---|---|---|
| `HijackLogout` | `true` | Intercept logout-to-main-menu. |
| `LogoutMeansReset` | `true` | Vanilla logout triggers hard reset instead of FejdStartup. |
| `ShowMenuOnLogout` | `false` | Open test panel on logout instead of immediate reset. |

## [TestControls]

| Key | Default | What it does |
|---|---|---|
| `AutoEnableDevCommands` | `true` | Run devcommands on local host. |
| `AutoEnableDebugMode` | `true` | Run debugmode on local host. |
| `CreaturesHostile` | `false` | When false, suppress monster aggro. |
| `ApplyOnWorldReady` | `true` | Apply controls after local player exists. |

## [Spawn]

| Key | Default | What it does |
|---|---|---|
| `StartTimeOfDay` | `0.5` | Freeze the world clock at this fraction of the day on load (0 midnight, 0.5 noon). -1 = leave the clock running. |
| `OverridePosition` | `false` | Teleport local player after spawn. |
| `PositionX` | `0` | Spawn X. |
| `PositionY` | `30` | Spawn Y. |
| `PositionZ` | `0` | Spawn Z. |

## [Player]

| Key | Default | What it does |
|---|---|---|
| `GodMode` | `false` | Enable god mode on local player. |
| `SkillLevels` | `(empty)` | Skills e.g. run:10,jump:5 |
| `StartingItems` | `(empty)` | Items e.g. Hammer:1,Wood:50 (inventory only). |
