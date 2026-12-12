# Automated tests

DrakesTestLab can run tests for your mods by itself: set up the world, do things (spawn, interact, click buttons, press keys, call mod code), check the result, and write a report. Run them from **F9 > Tests**, one step at a time while you watch, or completely unattended on launch.

## Set up (first time)

1. Install DrakesTestLab in a **separate test profile** (Gale / r2modman) together with the mods you want to test. It resets its test world and character every launch, so never use your real profile.
2. Start the game once. DrakesTestLab boots into the test world and copies the example suites to `BepInEx/config/DrakesTestLab/suites/`.
3. Press **F9 > Tests** and click **Run suite** on `DrakesTestLab-SelfTest`. Everything should pass; this proves the runner works on your PC.
4. Make a folder for your mod next to it (copy `_TEMPLATE`), write `suite.json` and a first test, click **Reload**, then **Run**.
5. Open `results/latest.html` in a browser to see what happened (turn **Screenshots: Always** on for pictures of every test).
6. When it works, run it unattended: `tools/Run-TestLabSuites.ps1 -Suites YourSuite` (game closed), or after every build with `-p:RunTestLabSuites=true`.

To test rules that need the mod's internals (permissions, ownership), add [test hooks](#test-hooks-for-mod-authors) to the mod. An AI assistant can write the suite and hooks for you: see [[AI Assistants]].

## Suites

A **suite** is a folder per mod in `BepInEx/config/DrakesTestLab/suites/`:

```
suites/
  DrakesRenameIt/
    suite.json          which mods, config overrides, shared setup
    rename-paper.json   one test
    owner-locked.json
    _blocks/            reusable step blocks, one per file (subfolders are never read as tests)
    _functions/         the same for functions
  _lib/valheim.json     the shipped function library (craftAndCheck, equipAndCheck, spawnPiece, as)
  _Shared/              files several suites include (functions, config baseline)
  _TEMPLATE/            folders starting with _ are ignored (copy this one to start)
```

The mod ships `DrakesTestLab-SelfTest` (a quick check that the runner works), `DrakesTestLab-Meta` (about 40 tests that exercise every step and check against plain Valheim, plus negative tests proving a broken test is reported as failed: read them as worked examples) and `_TEMPLATE` (every step and check, with comments). Shipped files are copied into the config folder when missing; your edits are never overwritten.

Files are JSON with `//` and `/* */` comments and trailing commas allowed. Field names are not case-sensitive.

### suite.json

| Field | Meaning |
|---|---|
| `name`, `description` | Shown in the Tests tab |
| `requireMods` | `[{ "guid": "...", "minVersion": "1.2.0" }]`. The suite is skipped, with the reason shown, if a mod is missing or older |
| `configOverrides` | `[{ "guid", "section", "key", "value" }]`. Set on that mod's live config before the suite runs, restored afterwards |
| `setup` | Shared starting state for every test, in the [[Test Cases]] format (items, skills, wards, playAs, bosses, rules, time...) |
| `resetBetweenTests` | Default `true`: reset inventory, skills, discovery, boss keys, wards, identity and rules before each test |
| `tests` | Optional explicit order of test file names; otherwise alphabetical |
| `blocks`, `functions` | Reusable steps, called with a `use` step or (functions) by name. See [Blocks](#blocks-shared-steps) and [Functions](#functions) |
| `include` | A path or list of paths to files (or block folders) to pull in. See [Include](#include) |

### A test file

| Field | Meaning |
|---|---|
| `name`, `description` | Shown in the Tests tab |
| `setup` | Extra starting state for this test (test-case format), applied after the suite setup |
| `steps` | What the runner does, in order. A step that cannot be done fails the test straight away |
| `asserts` | What must be true at the end. Every one is checked and reported |
| `manualOnly` | `true` = skipped in unattended runs (for tests with a `checkpoint`) |
| `expectFailure` | A negative test: `true` = the test passes only if it fails; a text = it must fail with a reason containing that text (e.g. `"timed out"`). Use it to prove your checks really catch a problem |
| `timeout` | Seconds for this test (default `[Automation] TestTimeout`) |

Example:

```json
{
  "name": "chest-opens",
  "steps": [
    { "do": "spawn", "prefab": "piece_chest_wood", "dz": 2.5, "owner": "me", "as": "chest" },
    { "do": "face", "target": "chest" },
    { "do": "interact", "target": "chest" },
    { "do": "wait", "until": { "check": "uiVisible", "name": "InventoryGui" }, "timeout": 5 },
    { "do": "closeUi" }
  ],
  "asserts": [
    { "check": "owner", "target": "chest", "expect": "me" },
    { "check": "noErrors" }
  ]
}
```

## Blocks (shared steps)

When several tests repeat the same steps, put them in a **block** and call it with a `use` step. Blocks live in `suite.json` under `"blocks"`, in the suite's `_blocks/` folder (one file per block, named after the file), or in an included file.

```json
"blocks": {
  "writePage": {
    "params": { "desc": null, "blanks": 1 },
    "steps": [
      { "do": "give", "prefab": "Drakes_PieceOfPaper", "count": "{{blanks}}" },
      { "do": "hook", "name": "renameit.edit", "args": { "prefab": "Drakes_PieceOfPaper", "op": "name", "text": "{{text}}" }, "expect": true, "stop": true },
      { "if": "{{desc}}", "do": "hook", "name": "renameit.edit", "args": { "prefab": "Drakes_Paper_Written", "op": "desc", "text": "{{desc}}" }, "expect": true }
    ]
  }
}
```

In a test:

```json
{ "do": "use", "block": "writePage", "args": { "text": "Shared Page", "desc": "Hello" } }
{ "do": "use", "block": "writePage", "text": "Private Page" }
```

- **`{{name}}`** is replaced by the argument in every string of the block. A string that is only `"{{name}}"` keeps the argument's type, so `"count": "{{blanks}}"` stays a number.
- **`params`** gives defaults. A param with no default is required: leaving it out fails the test with "block 'writePage' needs "text"". A `null` default makes it optional: empty inside text, and a key that is only `"{{name}}"` is left out (an optional `label`, `by`...).
- **`"if"`** on any step drops it when the value is false, 0, empty or null. Mostly used as `"if": "{{someParam}}"`.
- Args can be given in `"args"` or straight on the `use` step.
- Blocks can use other blocks (passing their params on with `"{{name}}"`), up to 10 deep.
- Blocks are expanded when the suites load, so the step log and the report show the real steps, each marked `block=writePage`. An unknown block name or a missing argument shows as "could not read the test" with the reason.
- A file in `_blocks/` is `{ "params": {...}, "steps": [...] }`, a bare `[ steps ]` array, or `{ "blocks": { ... } }` with several.
- The same name in several places: `suite.json` wins over `_blocks/`, which wins over included files.

## Functions

A **function** is a repeatable step with parameters, its own actions and its own checks. Library-style: define it once (often in an included file) and call it from any test like a built-in step.

```json
"functions": {
  "craftAndCheck": {
    "params": [ "prefab", { "count": 1 } ],
    "actions": [
      { "do": "give", "materialsFor": "{{prefab}}", "count": "{{count}}" },
      { "do": "craft", "prefab": "{{prefab}}", "count": "{{count}}", "free": false }
    ],
    "asserts": [
      { "check": "hasItem", "prefab": "{{prefab}}", "count": "{{count}}", "label": "crafted {{prefab}}" }
    ]
  }
}
```

Three ways to call it:

```json
"craftAndCheck(\"Hammer\", 2)"
{ "do": "craftAndCheck", "prefab": "Hammer", "count": 2 }
{ "do": "use", "block": "craftAndCheck", "args": { "prefab": "Hammer", "count": 2 } }
```

- **`params`** as a list sets the order of the short form's arguments: a plain name is required, `{ "name": default }` is optional. (The object form `{ "name": default }` from blocks works too.)
- **`actions`** (or `steps`) run first, then each **`assert`** runs as a check step labelled `craftAndCheck: crafted Hammer`, so the report says which function failed. A failed check fails the test but the steps go on, unless it has `"stop": true`.
- Functions and blocks share one list: `"functions"` and `"blocks"` are the same thing under two names, and `_functions/` works like `_blocks/`.
- A **built-in step name always wins**. A function named like a built-in step can only be called with `use`.
- A param can carry a list of steps: a step that is just `"{{steps}}"` puts them in its place. That is how `as` runs steps as someone else.
- A test file can bring its own `functions` and `include` a library itself (only functions and blocks are taken from a test's include).

### The shipped library

`suites/_lib/valheim.json` is copied in with DrakesTestLab (it is not a suite). Add `"include": "_lib/valheim.json"` to suite.json:

| Function | Does |
|---|---|
| `craftAndCheck(prefab, count = 1)` | Gives the recipe's materials, crafts at real cost through the game, checks the item arrived |
| `equipAndCheck(prefab)` | Gives the item, equips it, checks it is equipped |
| `spawnPiece(prefab, owner = "me", tag = "piece", dz = 3)` | Places a piece owned by someone, tagged for later steps, and checks the owner |
| `as(who, steps)` | `{ "do": "as", "who": "Bob", "steps": [ ... ] }` runs the steps as Bob, then switches back to you |

Keep your own functions in another file (the shipped one is only copied when it is missing).

## Include

`"include"` in suite.json pulls other files in, so related suites (a mod and its manual suite, or several mods that work together) share one baseline and one set of blocks.

```json
{
  "name": "DrakesRenameIt-Manual",
  "include": [ "../DrakesRenameIt/_shared/baseline.json", "../DrakesRenameIt/_blocks" ]
}
```

- Paths are relative to the file that includes them, otherwise to the `suites` folder (`"_Shared/drakemods.json"`).
- An included **file** can hold `requireMods`, `configOverrides`, `setup`, `blocks` and its own `include`. An included **folder** is read like a `_blocks/` folder.
- The suite's own values win: its `configOverrides` replace an included entry for the same mod, section and key; its `setup` is layered on top of included setups field by field; a `requireMods` entry for the same guid replaces the included one.
- Each file is read once per suite, so loops and shared includes are harmless.
- When you copy a suite into the profile, copy its `_blocks/`, `_functions/`, `_shared/` and any `suites/_Shared/` files it includes too.

## Targets and positions

- **Targets:** a name you gave something with `"as"` (e.g. `"chest"`), otherwise the nearest object of that prefab within 80 m.
- **Positions:** `x`/`z` (world), or `dx`/`dz` relative to the player (`dz` = metres in front, `dx` = metres to the right).
- **People:** `me`, `Alice`, `Amy`, `Bob`, `Carol`, any name (gets a stable made-up id), or `Name:12345`.

Everything a test spawns is removed when it ends, unless the step says `"keep": true`.

## Steps

| Step | Fields | Does |
|---|---|---|
| `teleport` | `x`/`z`, `dx`/`dz`, or `to` (+ `distance`); `yaw` | Moves you (and with `yaw`, turns you to face that way). Short hops are instant; long ones use the game teleport |
| `face` | `target` or `x`/`z`, `dx`/`dz`; optional tilt: `up` / `down` / `dy` (metres above or below the point), `left` / `right` (metres sideways), `pitch` (degrees, + looks up), `yawOffset` (degrees, + turns right), `y` (an absolute aim height with `x`/`z`) | Turns you and your view towards it. With no tilt option the view stays level, as before. With one, the view tilts like the mouse, third-person camera included, and the aim is held a few frames while the camera settles. With only `pitch` (no target) it tilts where you already face: `{ "do": "face", "pitch": 30 }` |
| `wait` | `seconds`, or `until` (a check) + `timeout` | Waits; with `until`, fails if the check never becomes true |
| `spawn` | `prefab`, position, `count`, `level`, `yaw`, `owner`, `as`, `keep`; wards: `enabled`, `permitted`, `radius` | Places objects, building pieces (with an owner), creatures or wards |
| `give` | `prefab`, `count`, `quality`, `equip`, `crafter`; or `materialsFor` (+ `count`, `quality`) | Adds items to the inventory. Without `crafter` they are unowned, like loot. `materialsFor` gives what an item's recipe (or a building piece) costs; with `craft` `"free": false` that is a real-cost craft |
| `craft` | `prefab`, `count`, `by` (craft as Alice, Bob...), `free` (default true; false = needs the materials), `station` (a placed crafting station's tag or prefab: craft at it as if its window were open; its roof / fire requirement is waived for that craft) | Crafts through the game's own crafting code, so the item has a **real crafter / owner**. Use this whenever ownership matters. A real-cost craft (`"free": false`) of a recipe that needs a station also needs `station` |
| `place` | `prefab`, `dz` (default 2.5), `dx`, `yaw`, `free` (default true; false = needs materials and the station), `tool` (default Hammer), `holdTool`, `as`, `keep` | Builds a piece the way a player does: equips the build tool, the piece must be in its build menu and enabled, you become the creator; the tool is put away afterwards |
| `drop` | `prefab`, `index`/`match`, `dz` (default 1.5), `as`, `keep` | Drops an inventory stack on the ground in front of you (not auto-picked up), tagged for later steps |
| `clearInventory` | | Unequips and empties the inventory |
| `playAs` | `who`, `look` | Become another player (see [[Wards and Play As]]); `me` switches back |
| `console` | `command` | Runs a console command |
| `case` | `name` | Applies a test case from the cases folder |
| `use` | `block`, `args` (or args straight on the step) | Runs a [block](#blocks-shared-steps) or [function](#functions) in its place. Functions can also be called by name |
| `setConfig` | `values`: `{ "Section/Key": value, ... }`, or `section`, `key`, `value`; `guid` defaults to the suite's first required mod | Changes config **for this test only** (put back when the test ends) |
| `interact` | `target`, `alt`, `hold`, `asPlayer` (press E through the player's own path, as a real key press) | Uses the object, as if you pressed E on it. The game's answer becomes `lastResult`. Some pieces answer `true` even when a ward refuses (a chest does), so check the outcome (`uiVisible`, `containerHas`) rather than `lastResult` |
| `click` | `button`, `nth` (0 = first) | Clicks a visible button (or flips a toggle) found by object name, label text or path. Rich text tags are ignored when matching; `nth` picks one of several UI Toolkit elements with the same label (an up arrow on every row); a disabled button fails the step, as a player could not click it. Works on Unity UI windows (the game, Jotunn) and UI Toolkit windows; in UI Toolkit anything clickable by its text also works (a DrakeModsLibs switch row, a card) |
| `toggle` | `name`, `value` | Sets a toggle |
| `type` | `field`, `text`, `submit` | Types into a text field (found by its title or name). `"field": "*"` = the text box that just opened: the game's own prompt (signs, portals) or the topmost UI Toolkit window. `"submit": true` confirms the game's prompt (its OK / Enter), so a sign saves its text |
| `pressKey` | `button` (game button: `Use`, `Inventory`, `Jump`, `Attack`...) or `key` (Unity key name), `frames`, `down`, `input` | A fake key press the game reads as real input. By default it reads as pressed on the first frame and held for `frames` more, in both Unity's `Input` and the game's `ZInput`. `"down": false` makes it **held-only**: held the whole time, the key-down flag never set (a key already down when a check starts), which catches code that only acts on key-down or assumes held means down. `"input": "unity"` or `"game"` reaches one input path only (buttons are always the game's). `testlab.keyProbe.start` / `.read` count what each input reported |
| `holdKey` | `key` (`Shift`, `Ctrl`, `Alt`, `LeftShift`, `F1`... or `Ctrl+Alt`), `on` (default true) | Holds keys down until released (`releaseKeys`) or the test ends. The game and mods read them as really held |
| `releaseKeys` | | Lets go of every held key |
| `itemClick` | `prefab`, `index`/`match`, `button` (`right` default, `left`), `mods` (`Shift`, `Ctrl+Alt`...) | Opens the inventory and clicks that slot with the keys held, like a player (e.g. Shift + right-click opens a mod's item menu) |
| `uiHover` / `uiRelease` | `icon` (item prefab: the slot that draws its icon), or `text`, `name`, `x`/`y`, `fx`/`fy`; `until` (text to wait for; every match is tried in turn), `nth`, `where`, `wait` (default 1), `hold` (default true) | Rests the game's own virtual mouse on a piece of UI, so tooltips and hover states open. No operating-system mouse moves, nobody has to be at the PC. `uiRelease` parks it. Read the tooltip afterwards with `screenText` |
| `lookAt` | `target`, `distance` (default 2), `timeout` | Walks up to the target (`distance` metres from its position, standing on the floor there) and aims the crosshair at it, then waits until the game hovers it steadily (or, for walls and floors, the crosshair is on it). If something blocks the view it tries the other sides. Takes the same tilt options as `face` (`up`, `down`, `dy`, `left`, `right`, `pitch`, `yawOffset`); with any of them it does not wait for a hover, it holds that view a few frames and finishes, e.g. `{ "do": "lookAt", "target": "tree", "up": 1.5 }` aims 1.5 m up the trunk |
| `setLanguage` | `language` (e.g. `Spanish`) | Switches the game language for this test; switched back when it ends |
| `closeUi` | | Closes the inventory, text input and game menu |
| `invoke` | `method` (`Namespace.Type.Method`), `args` | Calls a static method; its return value becomes `lastResult` |
| `hook` | `name`, `args`, `as`; optional `expect` / `contains` / `notContains` / `regex`, `label`, `stop` | Calls a **test hook** a mod exposes (below). With a compare field the answer is also recorded as a check |
| `check` | `check` + that check's fields, `label`, `stop`, `screenshot` | A check in the middle of the steps. A failed check fails the test, but the steps go on unless `"stop": true` |
| `store` | `target`, `prefab`, `count` (default the whole stack), `index` / `match` | Puts a stack from your inventory into a chest or other container, like dragging it in (custom data and crafter come along) |
| `take` | `target`, `prefab`, `count` (default all) | Takes items out of a container into your inventory, like dragging them out |
| `destroy` | `target` | Removes an object |
| `reset` | | The test-state reset |
| `relog` | `timeout` (default 180 s) | Persistence check: saves, logs out to the main menu and loads the **same** world and character back in (no game restart, nothing reset). Tagged objects are found again afterwards. Give the test a `timeout` of a few minutes |
| `checkpoint` | `message` | Pauses and asks the tester Pass / Fail (recorded as a check; skipped unattended) |
| `screenshot` | `name`, `clean` | Saves a screenshot into the results folder. `"clean": true` leaves the lab's "Testing ..." banner out of that picture (for docs) |
| `log` | `message` | Adds a line to the report |
| `peerJoin` | `name` (default Bjornita: `[Automation] Player2`), position (default 3 m to your right), `as` (tag for her character), `puppet` (default true: a character in the world), `proxy` (default true: her client answers), `latency`, `drop` | Connects a [virtual player](#virtual-players-a-second-client) |
| `peerLeave` | `name` (or `"*"` = all) | Disconnects her the way a leaving client does; her character is removed |
| `peerMove` | `peer`, position or `to` | Moves her (and where the server thinks she is) |
| `peerRpc` | `peer`, `method`, `args` + `types` (`int`, `uint`, `long`, `float`, `double`, `bool`, `string`, `byte`, `zdoid`); `target` (an object: sent to its owner) or `to` (`server`, `everybody`, a player); `sender` (forge the sender id: `host`, a player, a number); `wait` | Sends an RPC from her client. `"@Name"` in `args` is that player's id. Without `types`, whole numbers are int and `@Name` is long |
| `peerOwn` | `peer` (`me` = back to you), `target` | Gives an object to her, as if her client had claimed it |
| `peerSet` | `peer`, `target`, `key`, `value`, `type` (`string`, `int`, `long`, `float`, `bool`), `keepOwner` | Her client writes a value on the object (she takes it over first unless `keepOwner`) |
| `peerClear` | `peer` (default all) | Forgets what she has received so far |
| `peerMirror` | `peer`, `on` (default true), `face` (`same` / `me` / degrees), `equipment` (default true) | Her character copies yours every frame: pose, emotes, gear, facing and mod data on your player, plus your animation triggers through her connection. See [Animations](#animations-what-each-client-sees) |
| `peerPose` | `peer`, `bool` / `float` / `int` (`{ "param": value }`), `trigger` / `triggers`, `speed`, `clear` | Her animator values, written the way her client syncs them |
| `peerEquip` | `peer`, `right`, `left`, `rightBack`, `leftBack`, `chest`, `legs`, `helmet`, `shoulder`, `utility`, `trinket` (`""` empties a slot) | Items in her hands and armour slots |
| `peerEmote` | `peer`, `emote` (`wave`, `sit`, `point`, ...) or `stop` | Her emote |
| `chat` | `text` | **You** type into chat and press Enter: plain text, `/s`, `/w`, `/say`, an emote (`/wave`), or any mod's own command |
| `peerChat` | `peer`, `text` | **She** types: plain text (say), `/s` `/shout`, `/w` `/whisper`, `/say`, or an emote |
| `peerPing` | `peer`, position or `to` | Her map ping |
| `chatClear` | | Forgets the chat record and what virtual players received |
| `pvp`, `peerPvp` | `on` / `peer`, `on` | Your PvP / hers |
| `attack` | `target` (her name, a tag), `weapon` (give and equip first), `secondary`, `finish` (default true; `false` returns mid-swing), `wait` | **You** attack with the game's attack code; the hit goes to the target's client |
| `peerAttack` | `peer`, `target` (default `me`), `weapon` (its damage) or `damage` + `type` (`slash`, `blunt`, `pierce`, `fire`, ...), `ignorePvp` | **She** hits: the RPC_Damage her client's attack sends |
| `peerHealth` | `peer`, `health`, `max` | Her health (brings a downed player 2 back) |

## Checks (asserts)

| Check | Fields | Passes when |
|---|---|---|
| `hasItem` | `prefab`, `count` (at least, default 1), `quality`, `data` `{ key: value or "*" }`, `crafter` (`me`, `Alice`, `Name:123`, or `none` = unowned) | You carry it (custom data covers mods that store data on items) |
| `noItem` | `prefab` | You don't carry it |
| `equipped` | `prefab` | It is equipped |
| `globalKey` | `key`, `expect` | The world key is set (or not) |
| `objectNear` | `target`, `radius`, position, `count` or `expect` | Objects are (or are not) nearby |
| `owner` | `target`, `expect` | The building piece's creator is that person |
| `zdo` | `target`, `key`, compare, `default` (value when the key was never saved) | A saved value on the object matches |
| `uiVisible` | `name`, `expect`, `exact` | A window is open: `InventoryGui`, `Menu`, `TextInput`, `Console`, `Map`, `Store`, or any object, button or text. Text matches if it *contains* `name`; add `"exact": true` to match whole labels only (use it for "this tab is not there" checks: `Shop` would otherwise match `Workshop`) |
| `uiText` | `name`, compare | A text on screen matches |
| `logContains` | `text`, `source`, `expect` | The log has a matching line since the test started |
| `noErrors` | `source` (optional) | No errors in the log since the test started (from that mod, or anyone) |
| `config` | `guid`, `section`, `key`, compare | A mod's config value matches |
| `skill` | `name`, `min` / `max` / `expect` | Skill level in range |
| `stat` | `name` (`health`, `maxHealth`, `stamina`, `maxStamina`, `eitr`, `weight`, `carryWeight`), range | Value in range |
| `position` | `x`/`z` or `target`, `radius` | You are near it |
| `guardianPower` | compare | Your guardian power matches |
| `wardAccess` | `expect` | The game's ward access check at your position |
| `lastResult` | compare | The last `invoke` / `hook` result matches |
| `hook` | `name`, `args`, compare (optional) | A test hook returns the expected value, or anything truthy |
| `message` | `contains`, `kind` (`Center`, `TopLeft`, `Card` (DrakeModsLibs message cards), `Unlock`, `Tutorial`), `expect` | A message was shown on screen since the test started (e.g. "You are not allowed") |
| `unlockShown` | `contains`, `expect` | A "new recipe / item / station" pop-up came up, even while pop-ups are hidden |
| `hoverText` | `target`, compare | The object's hover text (what you see when you look at it) matches |
| `containerHas` | `target`, `prefab` (optional), `count` (at least) or `expect` | A chest or other container holds it |
| `uiEnabled` | `name`, `expect` | A button / toggle / field can be used right now (not greyed out) |
| `hovering` | `target`, `expect` | The game is hovering that object (what the crosshair is on) |
| `peerReceived` | `peer`, `method`, `target` (optional), `args` + `types` (`"*"` = any), `count` (at least, default 1), `max` | The server sent her that RPC. `"max": 0` = it must not have arrived |
| `peerConnected` | `peer`, `expect` | She is (still) connected |
| `zdoOwner` | `target`, `expect` (`me`, a virtual player's name, `none`) | Which client owns the object right now (not who built it: that is `owner`) |
| `peerAnim` | `peer`, then `param` + `expect` / `min` / `max`, or `state` (+ `layer`), or `clip` (text in the playing clip's name); `expect: false` inverts state / clip | What her animator is really doing. The detail always lists the clips playing, so a failing check tells you the real names |
| `chatSeen` | `from` (`me`, her name, `any`), `type` (`say`, `shout`, `whisper`, `ping`, `any`), `contains`, `count` / `max` | A chat line reached **your** chat |
| `peerHeard` | `peer`, then the same fields | A chat line reached **her** |
| `emote` | `who` (`me` or her name), `expect` (an emote, or `none`) | Who is doing which emote |
| `pvp` | `who`, `expect` | Whose PvP is on |
| `health` | `who`, then `expect` / `min` / `max` (HP), or `hurt` (true / false), or `downed` (player 2 reached 0 HP) | Health after a fight |
| `crosshair` | compare | The text shown at the crosshair matches: the game's hover text, or a UI Toolkit hover panel that replaces it (DrakeModsLibs' world hover). If it can lag a moment, wait for it: `{ "do": "wait", "until": { "check": "crosshair", "contains": "Workbench" }, "timeout": 3 }` |
| `screenText` | compare, `under` | Every text the UI shows right now (TextMeshPro, Text and UI Toolkit, rich text removed). `under` limits it to objects whose path contains that text. Use after `uiHover` to read a tooltip |

**Compare** fields: `expect` (equals, not case-sensitive; numbers compared as numbers), `contains`, `notContains`, `regex` (the answer matches a pattern), `min`, `max`.

Messages, unlock pop-ups and tutorials are recorded even when they are hidden, so a test can check them without them cluttering the screen.

`uiVisible`, `uiText`, `uiEnabled`, `click`, `toggle` and `type` look in Unity UI first (the game and Jotunn menus) and then in UI Toolkit windows. Jotunn is not needed: its menus are ordinary Unity UI.

`wait` with `until` doubles as a check in the middle of the steps (it fails the test if the condition never comes true).

## Virtual players (a second client)

Some bugs only show up with two players: who owns an object, what one client sends another, what a modified client could try. A **virtual player** gets you close without a second game. **Bjornita** (test player 2) or anyone else connects to the test world like a real client. She joins through the game's own connection code, has a character in the world, owns objects and sends and receives RPCs.

```json
{ "do": "peerJoin" },                                         // Bjornita (the [Automation] Player2 setting), 3 m to your right
{ "do": "peerJoin", "name": "Bob", "dx": -2, "dz": 3 },
{ "do": "peerRpc", "target": "chest", "method": "RPC_RequestOpen", "args": [ "@Bjornita" ], "types": [ "long" ] },
{ "do": "check", "check": "peerReceived", "method": "RPC_OpenResponse", "types": [ "bool" ], "args": [ true ] },
{ "do": "check", "check": "zdoOwner", "target": "chest", "expect": "Bjornita" },
{ "do": "peerLeave" }
```

**What she does like a real second client:**
- **Connects** through ZNet's own peer setup. She is on the player list and counts as connected, so objects she owns stay hers while she is near them, and come back to you when she leaves.
- **Has a character.** A remote-player character on a ZDO she owns, with her player id, name and look. Mods that tie a sender to their character see her.
- **Sends RPCs** with `peerRpc`. They arrive on the server exactly as a client's would, aimed at an object's owner or at the server, a player or everybody. She can also **lie**:
  - a forged player id in the arguments (`"@me"`);
  - a forged sender id (`"sender": "host"`).
  That is how you test what a modified client could try.
- **Receives RPCs.** Everything the server sends her is kept for `peerReceived`.
- **Answers like her own client (proxy, on by default).** An RPC sent to her for an object she owns runs through the same mod code, as the owner, with her character as the local player. Her replies leave through her connection. So round trips complete:
  - you press E on her chest and her client lets you in (and hands you the chest);
  - Bob asks for a menu she holds and her client tells him she is using it.
  `"proxy": false` keeps her silent, so you only record what she was sent.
- **Writes object data** with `peerSet`, as her client does after changing something it owns. A mod that writes a name or a flag straight onto an object is tested with this.
- **Lag and loss:** `"latency": 0.2` (seconds each way) and `"drop": 0.1` (share of packages lost) on `peerJoin` test a mod's retry logic.

### Animations: what each client sees

Other players see your pose because your client keeps writing it into your character (the animator values the game
syncs, your equipment) and sends animation triggers. A virtual player has no client of her own running, so the lab
writes them for her:

- **Your animation, as she sees it.** `peerMirror` makes her copy your character every frame. Swing, shoot or emote, and
  her character plays what a second client would render. A mod animation that only plays on its own client (never
  synced) does not show on her either, which is exactly the multiplayer bug to catch.
- **Her animation, as you see it.** `peerEquip`, `peerPose` and `peerEmote` drive her directly.

```json
{ "do": "peerJoin", "name": "Bjornita", "dx": 2, "dz": 0, "as": "bjornita" },
{ "do": "peerMirror", "peer": "Bjornita" },
{ "do": "give", "prefab": "ArrowWood", "count": 20 },
{ "do": "attack", "target": "target", "weapon": "Bow", "finish": false, "wait": 0.4 },
{ "do": "check", "check": "peerAnim", "peer": "Bjornita", "clip": "Bow", "label": "she shows my bow shot" },
{ "do": "peerEmote", "peer": "Bjornita", "emote": "wave" },
{ "do": "check", "check": "peerAnim", "peer": "Bjornita", "clip": "Wave" }
```

Shipped examples: **DrakesTestLab-Animations** (A-01 emotes, A-02 weapons in hand and a shield block, A-03 your club swing
and bow shot through the mirror) and **DrakesTestLab-Pose**. Copy a test and swap in your own weapon, emote or animator
parameters. Weapons that must be loaded first (crossbows) need their reload done before `attack`.

### Chat, emotes and pings

`chat` types into your chat exactly like pressing Enter, so `/s`, `/w`, emotes and any mod's own chat commands run as
they would for a player. `peerChat` makes her say (`hello`), shout (`/s`), whisper (`/w`) or emote (`/wave`) through
the same messages a real client sends; `peerPing` pings the map. `chatSeen` checks what reached your chat and
`peerHeard` what reached hers. Example: **DrakesTestLab-Chat**.

### PvP

`pvp` and `peerPvp` toggle each side. `attack` swings your real weapon at her (the game's own melee or ranged checks
decide whether it lands); `peerAttack` has her hit you or anything else with a weapon's damage or given numbers. Her
character applies the game's PvP rule as her own client would, so with PvP off on either side nothing lands. If her
health reaches 0 she is **downed**: her death is recorded (`"downed": true`) rather than played out, because it would
run on your game. `peerHealth` brings her back. Example: **DrakesTestLab-Pvp**.

**What she cannot do:** run her *own* copy of the mods. There is one copy of each mod, its settings and its state, shared with your game, so per-client state (her open windows, her local config, a mod's own chat command typed by her) is not separate. Network timing is simulated, not real. Use her for early detection, and keep a real two-player check for releases.

Everything about virtual players is cleaned up when a test ends. The server's permitted list (whitelist) lets them in.

**By hand:** F9 > Wards > *Player 2* connects, brings over or disconnects Bjornita while you play.

## Test hooks (for mod authors)

A test hook is a function your mod exposes so tests can set up special states or ask questions the generic checks cannot: "spawn a paper already written by Bjorn", "can the current player rename this?", "how many locks does this chest have?". **Your mod does not need DrakesTestLab** (no reference, no dependency) for either way.

**1. Attribute (recommended).** Declare your own tiny attribute class named `TestHookAttribute` (DrakesTestLab finds it by name) and put it on static methods:

```csharp
// anywhere in your mod
[AttributeUsage(AttributeTargets.Method)]
internal sealed class TestHookAttribute : Attribute
{
    public TestHookAttribute(string name) => Name = name;
    public string Name { get; }
}

internal static class RenameItTestHooks
{
    [TestHook("renameit.spawnPaper")]
    private static GameObject SpawnPaper(string text, string owner, Vector3 position)
    {
        // place a paper with this text, owned by 'owner', and return it
    }

    [TestHook("renameit.canRename")]
    private static bool CanRename(GameObject target, Player player) => /* your real permission check */;
}
```

**2. Registration.** Call `DrakesTestLab.TestHooks.Register("name", args => ...)`, directly or through reflection if you want a soft dependency. Args arrive as parsed JSON (strings, doubles, bools, lists, dictionaries).

**Parameters** are filled by name from the step's `args`:

| Parameter type | Filled with |
|---|---|
| `string`, numbers, `bool`, enums | The arg of the same name, converted |
| `GameObject` | The object for a tag (`"as"`) or prefab name in that arg |
| `Vector3` | `x`/`z` or `dx`/`dz` from the args (default 3 m in front of you) |
| `Player` | The local player |
| `Dictionary<string, object>` | All args |
| optional parameters | Their default when the arg is missing |

The return value becomes `lastResult`; a returned `GameObject` can be tagged with `"as"`. Throw an exception to fail the step with your message.

Using them:

```json
{ "do": "hook", "name": "renameit.spawnPaper", "args": { "text": "Hello", "owner": "Bjorn", "dz": 2 }, "as": "paper" },
{ "do": "playAs", "who": "Bob" },
{ "check": "hook", "name": "renameit.canRename", "args": { "target": "paper" }, "expect": false }
```

Hooks without a name in the attribute are called `<plugin GUID>.<MethodName>`. **F9 > Tests** lists every hook it found. DrakesTestLab registers `testlab.echo`, `testlab.inventoryCount` and `testlab.keyHeld` (`key`: is that key held as the game sees it, e.g. after `holdKey`). Since 0.8.2 it also registers `testlab.logLinesKept`, `testlab.logCapacity` and `testlab.logSpam` (`count`: write that many lines through the lab's own log, default 1000), used by the lab's own suites.

## Running

**F9 > Tests:**

- **Run all**, **Run suite**, **Run** (one test), **Re-run failed**, **Stop** (`F6`).
- **Step mode:** waits for **Next step** (`F7`) before every step, so you can watch and debug.
- **Delay between steps:** slow a run down to watch it.
- **Repeat (times)** (added in 0.8.2): run the chosen test, suite or everything this many times in the same game, to hunt flaky tests and leaks. The field starts at `[Automation] RepeatCount` (default 1 = once). A value that is not a whole number from 1 to 1000 falls back to the config. There is no checkbox for stop-on-failure; that follows `[Automation] RepeatStopOnFailure`, and the hint under the field shows the current setting.
- Each test shows PASS / FAIL / SKIP, the reason, and **Details** (every check and the step log).
- Tests run with the toolbox closed so the game takes input; a status bar shows progress. A `checkpoint` reopens the toolbox for your answer.

**UI picker:** turn it on in the Tests tab, close the toolbox, hover any game button or window and press `F8`. Its name goes to the clipboard, ready for a `click` step or a `uiVisible` check.

## Unattended runs

Set in `com.drakemods.testlab.cfg`:

```ini
[Automation]
RunOnLaunch = all          # or DrakesRenameIt,LockSmith (suite folder names)
QuitWhenDone = true        # quit with exit code 0 (all passed) or 1 (something failed)
StepDelay = 0
```

Or pass them on the command line instead (nothing in the config changes):

| Switch | Meaning |
|---|---|
| `-testlab-run all` or `-testlab-run "SuiteA,SuiteB"` | Run these suites once the test world is up. Quits when done unless `-testlab-stay` |
| `-testlab-stay` | Keep the game open after the run |
| `-testlab-quit` | Quit when done (also for `RunOnLaunch` from the config) |
| `-testlab-delay 0.5` | Seconds between steps |
| `-testlab-screenshots always` | `off`, `failures` or `always` (proof of every test) |
| `-testlab-repeat N` | Run the whole plan N times in this game (1–1000). Added in 0.8.2. If the switch is omitted, or N is not a whole number of 1 or more, `[Automation] RepeatCount` is used (default 1) |
| `-testlab-repeat-stop` | Stop the repeat run at the first failed test (same as `[Automation] RepeatStopOnFailure`) |

Start the game normally: it loads the test world, runs the suites, writes the results and quits. Manual-only tests are skipped and checkpoints are recorded as skipped. A script or a scheduled task can launch the game and read the results. The mod itself never starts programs.

## From the command line (no clicking)

`tools/Run-TestLabSuites.ps1` in the DrakesTestLab repository runs suites without touching the game yourself:

```powershell
.\tools\Run-TestLabSuites.ps1                                  # every suite, Gale profile drakeTest
.\tools\Run-TestLabSuites.ps1 -Suites "DrakesRenameIt,LockSmith"
.\tools\Run-TestLabSuites.ps1 -Suites "LockSmith/L-02,LockSmith-Net/N-04"   # single tests: start of the test name or file name
.\tools\Run-TestLabSuites.ps1 -ProfilePath "$env:APPDATA\r2modmanPlus-local\Valheim\profiles\drakeTest"
.\tools\Run-TestLabSuites.ps1 -Stay -StepDelay 0.5            # watch it, leave the game open
.\tools\Run-TestLabSuites.ps1 -Suites DrakesRenameIt -Screenshots Always   # proof screenshots of every test
.\tools\Run-TestLabSuites.ps1 -Suites "MyMod/flaky-test" -Repeat 20 -RepeatStop   # run that test 20 times, stop at the first failure
```

The same flags on the Python runner (`tools/run_testlab_suites.py`): `--repeat 20 --repeat-stop`. `-Repeat 0` / `--repeat 0` (the scripts' default) does not pass `-testlab-repeat`, so the game uses `[Automation] RepeatCount`. The scripts do not pass a repeat switch on a combat run (`-Combat` / `--combat`); combat has its own `-testlab-combat-runs`.

It starts Valheim through Steam with that mod profile and the `-testlab-run` switches (your config is not touched), waits, prints the results and exits with **0** (all passed), **1** (a test failed), **2** (could not start: profile missing, or the game is already running) or **3** (timed out / no results). It never stops a game you started yourself.

**Suites live in the mod's repository** (`Tests/suites/<Suite>/`, plus `Tests/gen_*.py` if the suite is generated). DrakeMods builds copy them into each test profile's `config/DrakesTestLab/suites/` after every local deploy (regenerating first), so the in-house test profile always has the current tests. `Tests/` is never packaged into the mod; turn the copy off with `-p:DeployTestLabSuites=false`.

**The big test (DrakeMods):** `DrakesWorkshop\scripts\Test-All.ps1` builds DrakesTestLab and every mod with a `Tests\suites` folder (DrakesWorkshop mods and LockSmith), then runs all their automated suites in one game launch, with screenshots, and exits 0 / 1 / 2 / 3 like the runner. `-Mods A,B` picks mods, `-SkipBuild` re-runs what is deployed, `-IncludeManual` adds the manual suites (attended). Use it as a build job when you want a full regression.

**After every build (DrakeMods suite):** builds can also run a mod's suite as soon as it is deployed, and fail the build when a test fails:

```powershell
dotnet msbuild DrakesRenameIt.csproj -p:RunTestLabSuites=true                      # suite named after the mod
dotnet msbuild DrakesRenameIt.csproj -p:RunTestLabSuites=true -p:TestLabSuites=all
```

**One game at a time (DrakeMods):** when several people or agents launch tests on one PC, `DrakesWorkshop\scripts\Valheim-Queue.ps1` keeps a first-come-first-served line. `Run-TestLabSuites.ps1`, `Test-All.ps1` and LockSmith's `Run-WardPasses.ps1` wait their turn by themselves (`-Priority` goes next, `-NoQueue` skips the line). For quick checks after a change, run single tests rather than whole suites.

Requirements: Steam running and a desktop session on the PC (Valheim needs a GPU), so it runs on your machine, not on GitHub's servers.

## Results

Everything goes to `BepInEx/config/DrakesTestLab/results/` in the profile (Gale: `%APPDATA%\com.kesomannen.gale\valheim\profiles\<profile>\BepInEx\config\DrakesTestLab\results`). **F9 > Tests > Last run** shows the path with a copy button.

- **`latest.html`**: open it in any browser. Every test with PASS / FAIL, each check, the step log and the screenshots; failed tests open first, and a box shows only failures. `report-<date>.html` keeps each run.
- `latest.json` and `results-<date>.json`: the same for scripts (status, reason, time, checks, steps, screenshot paths).
- `latest.md`: a short table.
- `run-<date>/`: that run's screenshots. PNGs are about 2 MB each, so only the newest `[Automation] KeepRuns` (default 5) runs are kept.

On a repeat run (added in 0.8.2), each result is labelled `iteration x/N`. `latest.html`, `latest.md` and `latest.json` also add an aggregate table: passed / failed / skipped per test, with flaky tests marked (passed in some iterations and failed in others). `latest.json` has a `repeat` block and `iteration` / `iterations` on each test. The count is fixed when the run starts, so a relog or session-reset test cannot make it loop forever. Between iterations the lab drops config overrides, virtual players, held keys and a pending manual check, then waits for the world; if the world does not come back within 180 s the run stops with a failed `Repeat` result.

### Screenshots (proof mode)

`[Automation] Screenshots` (also on the Tests tab, or `-testlab-screenshots`):

| Mode | Saves |
|---|---|
| `Off` | nothing |
| `Failures` (default) | the end state of each failed test |
| `Always` | the end state of **every** test, as proof it ran and what it looked like |

Pictures are taken before the test cleans up, so they show what the test built. A `screenshot` step or `"screenshot": true` on a `check` step adds more pictures mid-test. All of them appear in `latest.html`.

## Quiet switches

Building the test house discovers every station, which normally floods the screen with "new recipe" pop-ups. **F9 > Lab > Noise** and `[Rules]` in the config:

| Setting | Default | Does |
|---|---|---|
| `HideUnlockPopups` | on | Hides the "new recipe / item / station" pop-ups (still recorded for `unlockShown`) |
| `HideTutorials` | on | Hides the raven tutorials (still recorded for `message`) |
| `AutoDiscovery` | on | Off = picking items up no longer teaches recipes; only the toolbox and cases discover things |

A test case or a suite `setup` can set them per test: `"hideUnlockPopups": 0` shows the pop-ups, `"autoDiscovery": 0` turns discovery off (`-1` or left out = keep the current setting). To test that a pickup teaches a recipe, leave the pop-ups hidden and check with `unlockShown`.

## Writing tests with an AI assistant

The DrakesTestLab repository has an `ai/` folder for handing test writing to Claude, Cursor or a chat assistant:

- `ai/TESTLAB-AUTHORING.md`: the whole format, every step and check, how to write test hooks, and the workflow. Give it to any assistant.
- `ai/claude-skill/drakestestlab-tests/`: a Claude Code skill. Copy the folder into your project's `.claude/skills/` (or `~/.claude/skills/`).
- `ai/cursor/drakestestlab-tests.mdc`: a Cursor rule. Copy it into `.cursor/rules/`.
- `ai/CHAT-PROMPT.md`: a prompt to paste into ChatGPT / Claude.ai together with the guide and your mod's config.

See [[AI Assistants]] for the details.

## Tips

- Prefer `teleport` and direct steps over walking: they are exact every time.
- Make owned items with `craft` (and `"by": "Alice"`), not `give`: the game sets the owner exactly as for a player.
- Use `case` files for complex starting states several tests share, and [functions](#functions) for steps several tests repeat.
- Use `wait` + `until` instead of fixed waits wherever something takes a moment.
- Add `{ "check": "noErrors", "source": "YourMod" }` to every test: it catches most regressions for free.
- Keep suite `setup` small and put test-specific state in each test's `setup`.
- When a game or mod update renames a button, use the UI picker to find the new name.
- To hunt a flaky test, set **Repeat (times)** to 20 on F9 > Tests, or run `.\tools\Run-TestLabSuites.ps1 -Suites "YourSuite/TheTest" -Repeat 20 -RepeatStop`. `-RepeatStop` / `[Automation] RepeatStopOnFailure` ends the run at the first failure. The report's aggregate table marks tests that both passed and failed.
- A debug run of many mods can write 50k–100k log lines. Raise `[Logging] MaxLines` (see [[Configuration]]) and use **Export log** on the Log tab; the tab itself only draws `[Logging] UiLines` (default 600).
