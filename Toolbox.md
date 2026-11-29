# The toolbox (F9)

Press **F9** (config `[Dev] MenuKey`). The tabs are grouped down the left side: **Play** (World, Player, Spawn), **Scenario** (Rules, Cases, Combat, Wards), **Tests** (Tests, Record) and **Tools** (Inspect, Mods, Log, Session). The header shows what is going on (REC, Testing, Combat, Playing as ...). Drag the window by its header, resize it from the bottom-right corner, and use **Opacity** in the header to see the game through it (`[Dev] UiOpacity`). Scrolling the window no longer zooms the camera; `[Dev] UiScale` scales it. Most buttons run the same logic the console commands use, so they work with the dev commands the mod switches on for you.

![The lab window at 60% opacity](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/opacity-60.png)

While you record a test, answer a manual check or step through a test, a small **lab bar** at the top of the screen has the buttons and keys you need, so the big window can stay closed (see [[Recording Tests]]).

## World

![World tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-world.png)

- **Time of day:** slider and *Freeze time at slider value*; quick buttons Midnight, Dawn, Morning, Noon, Dusk; skip +1 hour / +6 hours / +1 day or sleep to morning.
- **Game speed:** slider, Pause / 1x / 3x.
- **Weather:** every environment the game has; *Automatic weather*; calm or storm wind.
- **Random events:** start any event, or stop the current one.
- **World keys and map:** *Unlock all pieces*, *Unlock all recipes*, set/remove/list/reset keys by name, explore or reset the map.

## Player

![Player tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-player.png)

- **Modes:** god, ghost (no aggro), fly, no build cost, creatures hostile, infinite stamina; heal, empty stomach, free-fly camera.
- **Kits:** builder kit, combat kit, clear inventory, reset character data.
- **Skills:** pick a skill, raise by a set amount, max it, or max all skills.
- **Teleport:** to X,Z (you land on the ground there), to world origin, save the current position and return to it.
- **Lab gear:** hand out the lab clipboard and glasses (also part of the starting kit, `[Gear] GiveOnSpawn`).

### Lab gear: glasses read, the clipboard writes

- **Lab glasses** (`Drake_LabGlasses`, utility slot, worn on your face): a readout card by the crosshair of anything in
  sight. Prefab, distance and position, ZDO id and owner, builder, health and support, creature level and faction,
  item quality / durability / crafter / custom data, chest contents, fuel, door and ward state, sign text, plant growth,
  the components on the object, the biome and height of bare ground. `[Gear] GlassesRange` (default 60 m).
- **Lab clipboard** (`Drake_Clipboard`, held): edits what you look at.
  - **Left click** copies its values: everything the object saves.
  - **Shift + left click** pastes the newest copy onto what you look at.
  - **Right click** opens the editor:
    - fields to change in place: health, max health, level, tamed and name, stack, quality, durability, variant,
      crafter, sign text, fuel, door state, ward on / off, picked, position and rotation;
    - a raw view of every saved (ZDO) value, with a filter, editable by type;
    - Copy values, Paste, Spawn another, Go there, Repair / Heal, Hurt 50%, Destroy.
  - **Copies** are kept on the clipboard (`config/DrakesTestLab/clipboard.json`): paste one onto another object, spawn a
    copy with the same values (a chest with the same contents, a creature with the same level), go there, or copy it as
    text.
- Test hooks: `testlab.gear.fields`, `testlab.gear.set` (`{"field": "health", "value": "10"}`), `testlab.gear.copy`,
  `testlab.gear.paste`, plus `give`, `equip`, `target`, `readout`, `note`, `menu`.

## Rules

(Called Lab before 0.3.)

![Rules tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-rules.png)

- **Crafting stations:** *super stations* on/off, level `-` / `+` / Max (7). With them on, every station is that level and ignores the roof and fire requirements.
- **Recipe and build cost:** multiplier slider with Free / Half / Normal / Double.
- **Carry weight:** set any value (e.g. 9999) or reset to vanilla.
- **Vitals:** pin max health, stamina and eitr; fill all; run speed and jump height multipliers.
- **Discovery:** discover everything, forget everything, or discover everything up to a biome (Meadows ... Ashlands: items, recipes and stations).
- **Test arena:** radius, find flat ground and build, flatten and build here, flatten only, go to arena, rebuild at the remembered spawn; plus the arena-only building rule.
- **Vanilla no-build zones:** Vanilla / Off / Scaled (multiplier or fixed radius). See [[How It Works]].
- **Fall damage:** multiplier, *auto-safe* (never hurt by a height you can jump) and extra safe metres.
- **Fire and fuel:** infinite fuel, refuel everything now, give wood / coal / resin.
- **Bosses:** per boss *Defeat* (world key + guardian power + trophy), *Undo*, *Hook in nearest stone*; defeat all or clear all boss keys.
- **Reset all test rules** returns every rule above to vanilla.

### Crafting helper

![Crafting helper](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/craft-helper.png)

A small panel appears beside the crafting window and the build menu: station level `+` / `-`, cost multiplier, and **Give materials for this** for the selected recipe or piece.

## Cases

Apply, auto-load and reset test cases. See [[Test Cases]].

**Save the current setup as a case:** set the dials, fill your bag, build what you need, then save it all as a case. Tick what to include: world (time, weather, keys, bosses), rules, modes, who you play as, where you stand, inventory (with who made each item and its custom data), skills, wards and buildings around you (chests with their contents, signs with their text; the lab's own arena and house are left out) and the mod settings you changed. **Copy JSON** puts it on the clipboard instead.

![Cases tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-cases.png)

## Combat

Fight a monster, Bjornita or Bjorn yourself, run the balance simulator, and look a monster up in the difficulty database. Full guide: [[Combat Lab]].

![Combat tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-combat.png)

- **Fight it yourself:** *A monster* (biome, creature, stars 0 to 2, how many, bot teammates and how well they play; the line below shows the [[Difficulty Database]]'s verdict) or *A player (PvP)* (Bjornita or Bjorn, their difficulty: twig, trained, fighter, veteran or rogue, and their gear: the same as yours, a biome preset or any loadout).
- **You:** *I play* or a bot (to watch), and your gear: *Current gear* (given back when the session ends), a biome preset or any loadout.
- **Rules:** fights in a row, time limit, player-count scaling (Auto, Vanilla, Off, As 2/3/4). **Start fight** closes the window, takes you to the combat arena and counts down from 3.
- **Last result:** the tally, *Open report*, *Copy report path*, *Rematch*.
- **Save my gear as a loadout:** writes `combat/loadouts/<name>.json` from what you carry and wear, your skills and your food.
- **Simulator: run scenarios:** filter, tick, set the runs, run. While a session runs the tab shows its status and a **Stop** button.

![The Combat tab during a fight](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/combat-tab-running.png)

## Wards

The ward test bench and *Play as*. See [[Wards and Play As]].

## Spawn

![Spawn tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-spawn.png)

Quick creature buttons, plus search across creatures, items, pieces or everything. Choose amount, creature level and item quality, then **Spawn in front of me**, **Give to inventory** or **Copy name**. Clean-up buttons kill or tame nearby creatures and remove dropped items.

## Inspect

![Inspect tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-inspect.png)

Your position, biome, health, stamina, weight and the world's object count. Under *Looking at* it shows the object in your crosshair: prefab name, components, ZDO id and owner, creature or structure health. Buttons: copy the prefab name, send it to the Spawn tab, or destroy it. **Dump piece data** writes a report of roof, wall, floor, beam and pole pieces (collider tags, sizes, slope) to `config/DrakesTestLab/piece-dump.txt`.

## Mods

Every loaded plugin with its version and GUID (copy button), and **Reload all mod configs**, **Copy config folder path**, **Copy BepInEx log path**.

## Log

![Log tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-log.png)

The BepInEx log live. Filter by errors, warnings and info, by source (each mod is its own source, so a mod's errors are one click away) and by text. With a search or source filter on, the whole kept buffer is searched; the window still draws at most `[Logging] UiLines` (default 600) so a big buffer does not slow it down. Click a line to copy it. The tab title shows the error count. **Export log** (added in 0.8.2) writes every kept line (not just what is drawn, and ignoring the tab's filters) to `config/DrakesTestLab/logs/log-<time>.txt`. How many lines are kept is `[Logging] MaxLines` (default 1500, range 100–500000); both settings can be changed while the game runs. See [[Configuration]].

## Session

![Session tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-session.png)

The top of the tab shows the active save mode, the live world and character names, and which template they came from.

**Reset world + player** returns to the menu and runs the usual deploy for the current mode (a fresh copy in `EphemeralFresh`; the same world in Reuse and Persistent). **Save world now** and **Quit game** do what they say; quitting deletes nothing. **Re-bake blank world template** generates a brand-new empty world (seed `TestWorld`), overwrites the template, and quits — it is not a snapshot of the world you were just playing in.

Startup toggles: keep world / keep character (these only apply in `EphemeralFresh`), new characters start clean, dev commands, debug mode, skip intro, info overlay. UI scale, and a console box that runs any Valheim console command (including `testlab.reset` and `testlab.savemode`).

The three save modes, custom templates, and how to make your own resetting world are in [[Worlds and Save Modes]].

## Record

![Record tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-record.png)

Record what you do as a test: **Record**, play, add checks (F7 / Shift+F7 / Ctrl+F7 on the lab bar), stop and save into a suite. The steps list lets you remove anything you did by accident. See [[Recording Tests]].

## Tests

![Tests tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-tests.png)

Runs the automated test suites (see [[Your First Test]] and [[Automation]]).

- **Run all**, **Re-run failed**, **Reload** (re-reads the suite files and the test hooks mods expose), **Stop** (`F6`).
- **Step mode:** waits for **Next step** (`F7`) before every step. **Delay between steps** slows a run down to watch it.
- **Repeat (times)** (added in 0.8.2): run the chosen test, suite or everything this many times in the same game. Defaults to `[Automation] RepeatCount` (1 = once). Stop-on-failure follows `[Automation] RepeatStopOnFailure`. See [[Automation]].
- **Screenshots:** Off / Failures / Always (proof of every test's end state).
- **Suites:** each with its required mods (or why it is skipped) and **Run suite**; each test with **Run** and **Details** (every check and the step log).
- **Last run:** the summary and the path of `results/latest.html` (copy button).
- **UI picker:** hover any game button or window with the toolbox closed and press `F8` to copy its name for a `click` step or `uiVisible` check.
- **Test hooks from mods** and the names of every step and check.
- When a manual test reaches a `checkpoint`, the question shows on the lab bar with Pass (`F7`) and Fail (`Shift+F7`); the game stays in view.
