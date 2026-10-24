# Test cases (JSON)

A test case is a small JSON file that sets the whole test session up in one go: world, arena, rules, player, inventory, wards, spawns. Instead of clicking through the toolbox every time, you describe the scenario once and apply it with one button, or have the game apply it automatically on every launch. Claude (or any editor) can write them for you.

![Cases tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-cases.png)

## Where they live and how to apply them

- Folder: `BepInEx/config/DrakesTestLab/cases/` (**F9 > Cases > Copy folder path** copies it).
- The mod ships eight cases and copies any that are missing into that folder. Your edits are never overwritten.
- **Apply:** F9 > Cases > *Apply* next to the case.
- **Auto-load:** *Auto-load* in the same row, or set `[Case] OnLoad = <file name without .json>` in the config. It is applied on every world load, after the arena is built.
- **Reset state first:** the Cases tab has a checkbox (config `[Case] ResetFirst`, default **on**). When on, applying a case first clears the test state so cases never stack on each other: rules, modes (god, ghost, fly, no-cost, hostile), inventory and worn gear, skills and discovery, boss keys, test wards, play-as identity, time freeze, weather and game speed. The arena and house stay. A case can override this with `"reset": 0` (never) or `"reset": 1` (always). **Reset state now** does the same on demand.

Every field is optional: **a case only changes what it names**. Anything you leave out keeps its current value (after the optional reset).

## File format

Plain JSON. The mod uses its own small reader, so you can also use `// line` and `/* block */` comments and trailing commas. Field names are not case-sensitive. A field the mod does not know is reported in `BepInEx/LogOutput.log` as `Case '<name>': unknown field '...' (ignored)`, and a loaded case logs a summary line (`Loaded case 'x': 10 items, 3 skills, ...`), so a typo is easy to spot. Syntax errors show in the Cases tab and the log with the line and column.

## Value conventions

| Convention | Meaning |
|---|---|
| tri-state `int` | `-1` leave alone (default), `0` off, `1` on |
| `float` marked `-1` | leave alone (default). `0` is a real value (for example cost multiplier `0` = free) |
| empty string `""` | leave alone |
| names for people | `"me"`, `"Alice"`, `"Amy"`, `"Bob"`, `"Carol"`, any other name (gets a stable made-up id), or `"Name:12345"` to choose the id |
| prefab names | the game's prefab names, e.g. `Hammer`, `SwordBronze`, `ArmorBronzeChest`, `Boar`. Use the Spawn or Inspect tab to find and copy them |

## Minimal example

```json
{
  "name": "my-first-case",
  "description": "Noon, god mode, a hammer and some wood.",
  "timeOfDay": 0.5,
  "freezeTime": 1,
  "god": 1,
  "items": [
    { "prefab": "Hammer", "count": 1, "quality": 1, "equip": false },
    { "prefab": "Wood", "count": 200, "quality": 1, "equip": false }
  ]
}
```

## Field reference

### Top level

| Field | Type | Default | Meaning |
|---|---|---|---|
| `name` | string | `""` | Display name (the file name is what the list shows) |
| `description` | string | `""` | Shown under the case in the Cases tab |
| `reset` | int | `-1` | `-1` follow the Cases-tab "reset first" setting, `0` never, `1` always |

### World

| Field | Type | Default | Meaning |
|---|---|---|---|
| `timeOfDay` | float | `-1` | `0` midnight, `0.5` noon, `0.25` dawn, `0.75` dusk |
| `freezeTime` | int | `-1` | `1` hold the clock at `timeOfDay`, `0` let it run |
| `weather` | string | `""` | An environment name such as `Clear`, `Rain`, `Snow`, `Misty`, `ThunderStorm` (see the World tab for the full list), or `auto` |
| `globalKeys` | string[] | `[]` | World keys to set (`AllPiecesUnlocked`, `AllRecipesUnlocked`, `defeated_eikthyr`, ...) |
| `removeKeys` | string[] | `[]` | World keys to remove |

### Arena and movement

| Field | Type | Default | Meaning |
|---|---|---|---|
| `arena` | string | `""` | `build` follows `[Arena] Placement` in the config (default: level and clear the area around spawn, keep the standing stones, build the house beside it). `spawn` and `findflat` force a mode. `here` levels and builds at your feet. |
| `arenaRadius` | float | `40` | Radius of the levelled, cleared area |
| `buildRule` | string | `""` | The arena-only building rule: `off`, `onlyInside` (the mystical force blocks building outside the arena), `blockInside` |
| `teleportX`, `teleportZ` | float | `-9999` | Set **both** to teleport to world coordinates; you land on the ground there |

### Player modes (tri-state)

`god`, `ghost`, `fly`, `noCost`, `hostile` (creatures hostile), `infiniteStamina`.

### Vitals and movement

| Field | Type | Default | Meaning |
|---|---|---|---|
| `health`, `stamina`, `eitr` | float | `-1` | Current value |
| `maxHealth`, `maxStamina`, `maxEitr` | float | `-1` | Maximum, pinned (food and gear no longer change it) |
| `carryWeight` | float | `-1` | Maximum carry weight, e.g. `9999` |
| `runSpeedMultiplier`, `jumpMultiplier` | float | `-1` | Movement multipliers |

### Rules

| Field | Type | Default | Meaning |
|---|---|---|---|
| `noBuild` | string | `""` | The game's "mystical force" no-build zones (spawn temple, altars, ruins): `vanilla`, `off` (build anywhere) or `scaled` |
| `noBuildScale` | float | `-1` | With `scaled`: multiply every zone radius (`0.5` half, `2` double) |
| `noBuildRadius` | float | `-1` | With `scaled`: force every zone to exactly this radius in metres |
| `fallDamageMultiplier` | float | `-1` | `0` no fall damage, `1` vanilla |
| `fallAutoSafe` | int | `-1` | `1`: with a raised `jumpMultiplier`, falls up to the height you can jump never hurt |
| `fallSafeExtra` | float | `-1` | Extra metres of fall that never hurt |
| `stationLevel` | int | `-1` | `0` vanilla. Above 0: every crafting station is that level and ignores roof and fire needs |
| `costMultiplier` | float | `-1` | Ingredient cost multiplier for recipes and pieces; `0` is free |

### Knowledge and progression

| Field | Type | Default | Meaning |
|---|---|---|---|
| `discover` | string | `""` | `all`, `none` (forget everything), or `tier:N`: `0` Meadows, `1` Black Forest, `2` Swamp, `3` Mountain, `4` Plains, `5` Mistlands, `6` Ashlands |
| `bosses` | string[] | `[]` | Mark bosses defeated: `Eikthyr`, `The Elder`, `Bonemass`, `Moder`, `Yagluth`, `The Queen`, `Fader`, or `all` (keys only). A named boss sets its world key, makes its guardian power active and gives its trophy |

### Fires

| Field | Type | Default | Meaning |
|---|---|---|---|
| `refuel` | bool | `false` | Top up every fire and fuel station once |
| `infiniteFuel` | int | `-1` | `1` keep them all topped up |

### Identity and wards

| Field | Type | Default | Meaning |
|---|---|---|---|
| `playAs` | string | `""` | Become another player (name and id, so ward and chest ownership see you as them): `Alice`, `Amy`, `Bob`, `Carol`, any name, `Name:12345`, or `me` to switch back |
| `playAsLook` | bool | `true` | Also change model, hair and colours for the built-in names |
| `wards` | object[] | `[]` | Test wards to place. See below |

Ward object:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `dx` | float | `0` | Metres to your right (negative = left) |
| `dz` | float | `8` | Metres in front of you |
| `owner` | string | `"me"` | Who owns the ward (names as above) |
| `enabled` | bool | `false` | Wards start **off** so you can stage the scenario; set `true` for an active ward |
| `permitted` | string[] | `[]` | Players on the permitted list |
| `radius` | float | `-1` | Ward radius in metres; `-1` keeps the ward's own |

### Inventory, skills and creatures

| Field | Type | Default | Meaning |
|---|---|---|---|
| `clearInventory` | bool | `false` | Empty the inventory first (the reset already does this when on) |
| `items` | object[] | `[]` | Items to give (below) |
| `skills` | object[] | `[]` | Skills to raise (below) |
| `spawns` | object[] | `[]` | Creatures to spawn (below) |
| `pieces` | object[] | `[]` | A saved build: building pieces placed around you (below) |
| `configs` | object[] | `[]` | Mod settings to set: `{ "guid", "section", "key", "value" }`. Inside a test they are put back when the test ends |
| `commands` | string[] | `[]` | Raw Valheim console commands, run last |

Item object: `prefab`, `count` (default `1`), `quality` (default `1`), `equip` (default `false`; `true` wears or wields it), `crafter` (`me`, `Alice`, any name or `Name:12345`; empty = unowned, like loot), `data` (custom item data mods keep on the item: `[ { "key": "...", "value": "..." } ]`).

Piece object: `prefab`, `dx` (right), `dy` (up), `dz` (ahead, default `3`) relative to where you stand and face, `yaw` (degrees, relative to your facing), `owner` (default `me`), `items` (a chest's contents, item objects) and `text` (a sign's text). Pieces a case built are removed by the test-state reset, so builds never stack up.

You do not have to write these by hand: **Cases > Save the current setup as a case** writes a case from the game as it is ([[Toolbox]]).

![Save the current setup as a case](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/feature-saved-case.png)

Skill object: `name` (e.g. `Swords`, `Blocking`, `Bows`, `Run`, `Jump`, `Crafting`) and `level` (default `100`); the skill is **raised by** that amount.

Spawn object: `prefab`, `count` (`1`), `level` (`1`; creature star level), `dx` (`0`), `dz` (`6`), `tamed` (`false`).

## Order of operations

1. Optional state reset
2. Rules (no-build, fall damage, station level, cost, carry weight, speed, infinite stamina)
3. Arena and teleport, then the arena building rule
4. World (time, weather, world keys)
5. Player modes
6. Discovery
7. Bosses, then fire fuel
8. Inventory (clear, items) and skills
9. Vitals (set late so food and gear recalculation cannot undo them)
10. Identity (`playAs`), then wards
11. Creature spawns, then raw `commands`

## Shipped cases

| File | What it sets up |
|---|---|
| `ward-amy-owner` | Amy's ward ON 10 m ahead (you are a stranger) and a second Amy ward listing you as permitted. Hammer, materials and worn bronze gear. |
| `play-as-amy` | You become Amy and stand beside her ward (you are the owner). Switch to Bob in F9 > Wards to see the stranger view. |
| `builder-sandbox` | Creative building: everything unlocked, free building and crafting, huge carry weight, frozen daylight, god mode, tools and materials. |
| `bronze-age-start` | A typical early-mid game character with bronze gear worn, Black Forest discovered, two bosses done. Vanilla rules. |
| `boss-progress-all` | Late-game world state: all bosses defeated, everything discovered, god mode. |
| `vanilla-baseline` | Everything back to normal Valheim rules and an empty inventory, for checking your mod in a normal game. |
| `smithing-test` | Level 7 stations, free crafting, materials, a bronze sword, boars to hunt. |
| `combat-dummies` | Hostile greydwarfs and a troll at night, no god mode. |

## Tips

- Keep one small case per thing you test, and give it a clear `description`: it is shown in the Cases tab.
- Use `vanilla-baseline` before and after a test of your own mod to make sure it behaves in a normal game.
- A case that sets `"reset": 0` stacks on whatever is already active, which is handy for layering a small tweak on a big setup.
- If a prefab name is wrong the mod logs a warning in `BepInEx/LogOutput.log` (and in the F9 **Log** tab) and carries on.
