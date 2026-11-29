# Configuration

Every setting lives in `BepInEx/config/com.drakemods.testlab.cfg` (created on first launch). Changes hot-reload while the game runs, and most of them can also be changed from the **F9** toolbox. This page is generated from the mod's source, so the keys are exact.

## [Bootstrap]

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `true` | Auto-skip menu and load test world/character. Off leaves you at the normal main menu and does not deploy saves. |
| `Target` | `LocalWorld` | `LocalWorld` = the local test world. `Server` = join the dedicated test server (see the `[Connect]` section in the cfg, and [[Worlds and Save Modes]]). |
| `SkipIntro` | `true` | Try to skip intro logos when bootstrapping. |
| `FailOpenToMenu` | `true` | If fast boot fails, leave the main menu available. |

## [Save]

Save modes, templates and resets are explained in [[Worlds and Save Modes]]. To use a world you already built as the template, see [[BYO World|BYO World (Bring Your Own World)]].

| Key | Default | What it does |
|---|---|---|
| `Mode` | `EphemeralFresh` | `EphemeralFresh` = new world and character from the template every launch. `EphemeralReuse` = copy the template once, then keep it, under the same names as Fresh. `Persistent` = the same "copy once and keep" behaviour under separate names that Fresh never touches. |
| `EphemeralWorldName` | `TestLab` | Live world name for the two ephemeral modes. Fresh mode deletes any existing world with this name on every launch. |
| `EphemeralCharacterName` | `TestBjorn` | Live character file name for the two ephemeral modes. |
| `KeepWorld` | `false` | In `EphemeralFresh` only: do not delete and recopy the world on launch or reset. Has no effect in Reuse or Persistent. |
| `KeepCharacter` | `false` | In `EphemeralFresh` only: do not delete and recopy the character on launch or reset. Has no effect in Reuse or Persistent. |
| `FreshCharacter` | `true` | When a character is created, make a clean one instead of copying the template `.fch` (which can carry gear and skills). |
| `CharacterDisplayName` | `Bjorn` | In-game name of the freshly created test character. |
| `TemplateWorldFile` | `TestLab` | Template world name in `Assets/Presets/templates/`: a Valheim 1.0 world folder (preferred) or a legacy `.fwl` / `.db` pair. |
| `TemplateCharacterFile` | `MasterBjorn` | Template character basename in `Assets/Presets/templates/` (`.fch`). Used only when `FreshCharacter` is off. Falls back to `MasterBjorn` if the named file is missing. |
| `PersistentWorldName` | `TestWorldPersistent` | Live world name for Persistent mode. The world is copied from `TemplateWorldFile` when it is missing. |
| `PersistentCharacterName` | `BjornPersistent` | Live character file name for Persistent mode. |

## [Automation]

| Key | Default | What it does |
|---|---|---|
| `RunOnLaunch` | `(empty)` | Run automated test suites by themselves once the world is ready: empty = off, all = every suite, or suite folder names separated by commas. |
| `QuitWhenDone` | `true` | After a RunOnLaunch run, quit the game with exit code 0 (all passed) or 1 (something failed). Results are in config/DrakesTestLab/results. |
| `RepeatCount` | `1` | Run a test, a suite or all suites this many times in the same game (1 = once). Range 1–1000. Overridden for one run by the **Repeat (times)** field on F9 > Tests, or by `-testlab-repeat N` on launch. Added in 0.8.2. |
| `RepeatStopOnFailure` | `false` | With a repeat count above 1: stop the whole repeat run at the first failed test (the report keeps everything done so far). `-testlab-repeat-stop` also turns this on. Added in 0.8.2. |
| `StepDelay` | `0.25` | Pause in seconds between test steps (0 = as fast as possible; raise it to watch). |
| `Screenshots` | `Failures` | Screenshots saved with the results: Off, Failures (a test that failed), or Always (proof of every test's end state). Off Failures Always |
| `KeepRuns` | `5` | How many runs' screenshot folders (results/run-<date>) to keep; older ones are deleted when a run starts. 0 = keep all. |
| `TestTimeout` | `120` | Seconds a single test may take before it fails (a test can set its own \"timeout\"). |
| `PickerKey` | `F8` | With the UI picker on, this key copies the name of the game button or window under the mouse. |
| `NextStepKey` | `F7` | In step mode, run the next test step. |
| `StopTestsKey` | `F6` | Stop the running tests. |
| `RecorderCheckKey` | `F7` | While recording a test: add checks for what the crosshair is on. Keys can have modifiers: `Shift+F7`, `Ctrl+F7`, `Alt+F7`. |
| `RecorderInventoryKey` | `Shift+F7` | While recording: add checks for everything you carry. |
| `RecorderScreenshotKey` | `Ctrl+F7` | While recording: add a screenshot step. |
| `RecorderPauseKey` | `Alt+F7` | While recording: pause / resume. |
| `ManualPassKey` | `F7` | At a manual check (checkpoint): it passed. |
| `ManualFailKey` | `Shift+F7` | At a manual check (checkpoint): it failed. |

How a repeat count is chosen for one run, and what the reports show, is in [[Automation#running]].

## [Logging]

Added in 0.8.2. The lab keeps a ring buffer of BepInEx (and forwarded Unity) log lines for the F9 **Log** tab, for `noErrors` / `log` checks, and for **Export log**. When the buffer is full the newest lines win, and a full buffer costs nothing per new line. Raising `MaxLines` uses about 0.5 KB of memory per line. Both keys can be changed while the game runs (the cfg file or the F1 config manager).

| Key | Default | Range | What it does |
|---|---|---|---|
| `MaxLines` | `1500` | 100–500000 | How many log lines the lab keeps. 1500 is the old fixed size; raise it for a debug run of many mods (50k–100k lines is typical). |
| `UiLines` | `600` | 50–3000 | How many of the newest kept lines the Log tab draws. Separate from `MaxLines` so a big buffer does not slow the window. With a search or source filter on, the whole buffer is searched and the newest matches (up to `UiLines`) are drawn. **Export log** still writes every kept line to `config/DrakesTestLab/logs/log-<time>.txt`. |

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
| `HideUnlockPopups` | `true` | Hide the 'New crafting recipe / item / station' pop-ups (noise when the test house is built). Tests can still check them with unlockShown. |
| `HideTutorials` | `true` | Hide the raven (Hugin) tutorial pop-ups. Tests can still check them with the message check. |
| `AutoDiscovery` | `true` | Off = picking items up no longer teaches materials and recipes; only the toolbox and test cases discover things. |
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
| `UiOpacity` | `1` | How solid the lab window's panels are (0.3 to 1; lower = see the game through it). Text stays readable. Also a slider in the window header. |
| `HotReloadEnabled` | `true` | Watch cfg file and reload on save. |
| `HotReloadDebounceMs` | `500` | Debounce ms for cfg file watcher. |
| `MenuKey` | `F9` | Key to open test control panel (Unity KeyCode name). |
| `PanelWritesConfig` | `true` | Panel toggles write back to cfg file. |

## [Menu]

| Key | Default | What it does |
|---|---|---|
| `HijackLogout` | `true` | Intercept logout-to-main-menu. |
| `LogoutMeansReset` | `true` | A vanilla logout triggers the same reset as **Session > Reset world + player**. Quitting the game deletes nothing. |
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

## [Combat]

Combat Lab settings; see [[Combat Lab]]. A scenario's own keys (`timeScale`, `lean`, `autoRuns`) override them.

| Key | Default | What it does |
|---|---|---|
| `ArenaRadius` | `26` | Radius in metres of the flat, cleared fighting ground and its ring of unbreakable stakes (20 to 30). |
| `TimeScale` | `1` | Game clock speed during fights (1 to 4). 3 lanes at 3x is validated against normal play; damage taken then reads about 11% low. |
| `Lean` | `false` | Draw nothing while fights run (cameras off, no vsync or frame cap, no shadows), so a small GPU spends its time on the simulation. |
| `AutoRuns` | `true` | Stop a cell early once its numbers are settled (at least 3 fights; win rate within 30 points or 5 unanimous fights; fight time and damage taken within 10%). The scenario's `runs` is then the cap. |
| `TierSkills` | `meadows=1, bronze=15, blackforest=15, iron=25, swamp=25, silver=35, mountain=35, blackmetal=45, plains=45, mistlands=55, ashlands=65, deepnorth=75` | Starting level of every skill for a loadout that names no skills, by its tier. |
| `SkillPerQuality` | `5` | Weapon skill and Blocking points per weapon quality above or below 2. |
| `MaxFightSeconds` | `300` | Hard cap in real seconds for one fight (live fights get at least their time limit plus 30 s). |
| `MaxRunMinutes` | `240` | Hard cap in real minutes for a whole combat run; the report so far is written (0 = no cap). |
| `SkipDeathReload` | `true` | Record the player's death and carry on (healed, put back) instead of playing it out. Off to test real deaths and respawns. |
