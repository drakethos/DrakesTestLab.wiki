# Troubleshooting

Always check `BepInEx/LogOutput.log` (or the F9 **Log** tab) first. Lines from the mod are prefixed `[DrakesTestLab]`.

## The game stays on the main menu

- Look for `FastBoot` lines in the log (every few seconds while it waits). They say what is missing (world or character file, list not refreshed) and what the world folder contains. TestLab copies the shipped world once more by itself if it went missing; if it still cannot load, the main menu comes back with a message on screen.
- `Bootstrap Enabled = false` in `[Bootstrap]` turns the whole fast boot off.
- `FailOpenToMenu = true` (default) leaves the menu usable if fast boot fails.

## Loading takes a long time

The world should load from a ready-made folder in seconds. A long wait with location-placement messages means the world was regenerated: check that `Assets/Presets/templates/TestLab/` exists in the plugin folder and contains `_manifest.txt`. You can rebuild a blank one with **Session > Re-bake blank world template** (this overwrites the template with a brand-new empty world; it does not save the world you were playing in). See [[Worlds and Save Modes]].

## The house or stations are missing

- `[Arena] BuildHouse` must be `true`, and no `[Case] OnLoad` case may override `arena`.
- The log lists missing prefabs (`Test house: prefabs not found...`) and per-station cover results (`Station '...': underRoof=..., cover=...`).
- With *Keep world* on, the house is not rebuilt if one already exists.

## "Station requires a roof / is too exposed"

Turn super stations **off** to test the real rule and read the station cover lines in the log. See [[How It Works]].

## Cauldron, ketill or spit does not work

They need to be standing in a lit fire. Press **Lab > Refuel all fires now** (or enable *Infinite fuel*). Fires that were put out by rain under an open roof need refuelling and relighting.

## Cheats do nothing

Dev commands must be on (`[TestControls] AutoEnableDevCommands`, default on). The Player tab shows a warning and an *Enable dev commands* button when they are off.

## Test case did nothing

- Run it from **Cases > Apply** and read the status line under the list.
- A JSON syntax error is logged (`Case '...' could not be read`).
- Prefab names must be exact (`SwordBronze`, not `Bronze Sword`).
- Lists of objects (items, skills, spawns, wards) must be real JSON arrays of objects.

## Ward access looks half-and-half

You are probably on an old build that only changed one of your two ids. Update the mod; *Play as* changes both. See [[Wards and Play As]].

## The game "crashed" after a bake

**Re-bake blank world template** quits the game by itself when it is finished. Launch again. A dated copy of the bake is also written to `BepInEx/config/DrakesTestLab/baked/`.

## My custom world did not load

If you set `TemplateWorldFile` or `EphemeralWorldName` to a name of your own and Fast Boot cannot load it within 45 seconds, the mod copies and tries `TestLab` / `TestBjorn` instead. Look for `FastBoot` lines in the log. Check that the template folder exists under `Assets/Presets/templates/<name>/` and contains a `_main.*.fwl2` file. After a Gale or Hexium update the plugin folder is replaced, so a custom template you left there will be gone unless you kept a backup. The full setup steps are in [[BYO World|BYO World (Bring Your Own World)]].

## A world I care about disappeared

`EphemeralFresh` deletes whatever world is named `EphemeralWorldName` (default `TestLab`) on every launch. If you had a real world of that name, it is gone. Use a unique `EphemeralWorldName`, or keep long-term test work in `Persistent` mode under `TestWorldPersistent`.

## Friends cannot join

- `[Server] OpenToFriends` must be `true` and the world must have been (re)started after you set it (press Reset). The Session tab shows what was applied.
- If it says the server terms are not accepted: start the game normally once, choose Start Game, tick *Open server* and accept, then start the game again.
- A public listing needs a password of 5+ characters.
- Guests do not need DrakesTestLab; they need the same Valheim version and any mods that change the world.

## The Log tab is missing lines from a long debug run

The lab only keeps the last `[Logging] MaxLines` lines (default 1500) in a ring buffer; a debug run of many mods can write 50k–100k lines and overflow that in seconds. Raise `MaxLines` to 50000–100000 (up to 500000; about 0.5 KB of memory per line) in `com.drakemods.testlab.cfg` — it takes effect while the game is running. The Log tab only *draws* the newest `[Logging] UiLines` (default 600), even when more are kept; turn on a search or source filter to search the whole buffer, and use **Export log** to write every kept line to `config/DrakesTestLab/logs/log-<time>.txt`. `noErrors` and `log` checks also read this buffer, so a cap that is too small can drop the line you care about. Added in 0.8.2. See [[Configuration]].

## Reporting a bug

Open an issue at https://github.com/drakethos/DrakesTestLab/issues with your `BepInEx/LogOutput.log`, what you did, and which other mods you run.

## Clicks in the lab windows land a little off (Linux)

Fixed in the release after 0.8.2. It happened with the game in borderless fullscreen at a resolution below the screen's
(Settings > Graphics, e.g. 1280x696 on a 1366x768 laptop screen): the picture is stretched to fill the screen, and the
lab windows received the mouse unscaled, so a click landed off, more toward the bottom right. The game's own menus were
not affected. The lab windows now use the game's own pointer. If a click still lands off, set the game to your screen's
native resolution and tell us which window it was; `[Dev] LabWindowsUseGamePointer = false` turns the fix off to compare.
