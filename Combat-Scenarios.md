# Combat Scenarios

How to write combat tests: loadouts (the gear) and scenarios (the fight). For the in-game tab and the report see
[[Combat Lab]]; for the shipped numbers, [[Difficulty Database]].

## Your first combat test, step by step

1. **Pick or make the gear.** Open the game, put on the gear you want to test (or give it with **Spawn**), eat, then
   **F9 > Combat > Save my gear as a loadout**, name it `my-sword`. Or copy a shipped loadout file and edit it.
2. **Write the scenario.** Create `BepInEx/config/DrakesTestLab/combat/scenarios/my-sword-vs-troll.json`:

   ```json
   {
     "name": "my-sword-vs-troll",
     "runs": 20,
     "timeout": 120,
     "bot": "fighter",
     "gear": { "loadout": "my-sword" },
     "foes": { "prefab": "Troll" },
     "band": { "winMin": 0.4, "winMax": 0.8 }
   }
   ```
3. **Check the names** without fighting: `valheim.exe -testlab-combat my-sword-vs-troll -testlab-combat-check`
   (a misspelled item, meal or creature is listed and the scenario is skipped).
4. **Run it**: tick it in **Combat > Simulator** and press Run, or `-testlab-combat my-sword-vs-troll` (the game closes
   when done; exit code 1 when a cell is far outside its band).
5. **Read** `combat/results/latest.html`. Not sure the difference is real? Raise `runs`; the report says "no clear
   difference" until the 95% intervals separate.
6. **Compare with vanilla**: run the same scenario with your mod disabled, copy that `latest.json` to
   `combat/baselines/vanilla.json`, enable your mod and run again. The report lines the two up.
7. **Go faster** once you trust it: `"lanes": 3, "timeScale": 3` (validated; see the Speed section).

Regular mod tests (does my mod *work*: craft, build, click, multiplayer) are suites: see [[Your First Test]] and
[[Automation]]. Combat scenarios measure *balance*. Both run from the same toolbox and the same command line.

---

## Loadouts

A loadout is the gear side's kit: `combat/loadouts/<name>.json`.

```json
{
  "name": "my-iron-build",
  "tier": "swamp",
  "items": [
    { "prefab": "SwordIron", "quality": 2 },
    { "prefab": "ShieldBanded", "quality": 2 },
    { "prefab": "ArmorIronChest", "quality": 2 },
    { "prefab": "ArmorIronLegs", "quality": 2 },
    { "prefab": "HelmetIron", "quality": 2 },
    { "prefab": "MeadHealthMedium", "count": 3, "equip": false }
  ],
  "meals": [ "Sausages", "TurnipStew", "BlackSoup" ],
  "skills": { "Swords": 30, "Blocking": 25 }
}
```

| Key | Meaning |
|---|---|
| `items` | prefab names. `quality` 1 to 4, `count` for stacks, `equip: false` to only carry it. A plain string is one item, equipped. |
| `meals` | up to 3 food prefabs, eaten fresh before every fight. Health, stamina, regen and food decay then come from the game's own food code. |
| `food` | named food profiles instead: `{ "health": [..meals..], "balanced": [..] }` or fixed numbers `{ "tank": { "health": 150, "stamina": 80 } }`. A scenario picks them with `"food": ["health", "balanced"]`. |
| `skills` | skill name to level (`Swords`, `Axes`, `Clubs`, `Spears`, `Polearms`, `Knives`, `Blocking`, `Sneak`, `Run`, `Jump`...). |
| `tier` | used when `skills` is empty: every skill starts at the tier's level (`[Combat] TierSkills`: meadows 1, blackforest 15, swamp 25, mountain 35, plains 45, mistlands 55, ashlands 65), and the weapon skill and Blocking move 5 per weapon quality above or below 2. |
| `maxHealth`, `maxStamina` | fixed numbers instead of meals (older style). |

Shipped loadouts:
- `game-<biome>-mid`: the difficulty database's player, a mid player of each biome (quality 2 gear of the tier, its meals, tier skills).
- `cal-<biome>-<weapon>`: the calibration builds (sword, axe, mace, spear, atgeir, a stealth knife build...), some at other qualities (`-q1` to `-q4`).
- `bronze-*`, `iron-*`, `mb-*`: weapon baselines of those tiers.

A loadout that cannot fully equip voids the fight (nothing is recorded) rather than counting as a loss.

---

## Scenarios

A scenario is one experiment: `combat/scenarios/<name>.json`. The smallest one:

```json
{ "name": "troll-test", "gear": { "loadout": "game-blackforest-mid" }, "foes": { "prefab": "Troll" } }
```

That runs 20 fights of the `trained` bot against a Troll at normal speed. Everything else is optional.

### Who fights

| Key | Meaning |
|---|---|
| `gear.loadout` | the player's loadout (required) |
| `bot` | who plays the player: `twig`, `trained` (default), `fighter`, `veteran`, `rogue`, `you` |
| `foes` | one foe `{ "prefab": "Troll", "stars": 1, "count": 2, "distance": 12 }` or a list of them |
| `pvp` | instead of foes: `{ "loadout": "game-plains-mid", "bot": "veteran", "name": "Bjornita" }` (`name` Bjornita or Bjorn) |
| `team` | team fight: `2` (that size), or a climb `{ "from": 1, "to": 4, "needWin": 0.5 }`: sizes go up until a team wins at least `needWin` of its fights. The report says "players needed". |
| `allyBot` | the teammates' bot (default: the scenario's `bot`) |
| `calibrate` | how many foes at once: `{ "from": 2, "to": 8, "step": 1, "stopBelow": 0.2, "capacityAt": 0.5 }`. The report says "can handle N". |
| `opener` | `"sneak"`: foes start facing away and unaware, so a stealth build can open with a backstab |

![A team of three against a Troll](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/combat-team-troll.png)

### How many, how long

| Key | Default | Meaning |
|---|---|---|
| `runs` | 20 | fights per cell (with `autoRuns`, the cap) |
| `autoRuns` | `[Combat] AutoRuns` (on) | stop early once the numbers are settled: at least 3 fights, the win rate known to within 30 points (or 5 unanimous fights), and the fight time and damage taken known to within 10% |
| `timeout` | 60 | fight time limit in seconds; a fight that reaches it is a timeout |
| `stall` | 15 | seconds without any damage before the fighters are moved to a fresh spot (`unsticks` times, default 2); after that the fight is "stalled". 0 = off. |
| `seed` | 1 | the bots' random seed (results are statistical, not repeatable fight for fight) |
| `foeEndHealth`, `gearEndHealth` | 0 | end a fight early when the foes' (or the player's) health falls to this fraction |
| `countdown` | 0 | seconds of countdown before the foes come |

Stalled and timed-out fights are not wins or losses: they are reported, and left out of the win rate.

### Speed: clock and lanes

| Key | Default | Meaning |
|---|---|---|
| `timeScale` | `[Combat] TimeScale` (1) | game clock speed, 1 to 4. Everything (damage rolls, AI, the bot) runs on game time. |
| `lanes` | 1 | fights side by side (up to 4), each in its own zone of the arena with its own foes; one fight gives that many results |
| `lanes` (a list) | | mixed lanes: `[ { "loadout": "...", "bot": "...", "foes": ..., "label": "..." }, ... ]`; each setup gets its own result row, setups rotate between lanes every fight |
| `laneLock` | true | each lane's foes only target their own lane's player |
| `laneKeep` | true | fighters that leave their zone are put back in it |
| `lean` | `[Combat] Lean` | draw nothing during fights (faster on a small GPU) |

**Validated speed-ups.** Against normal play (one fight at a time, 1x), **3 lanes at 3x** matched on win rate, kill
time and time to die for Greydwarf Elite and Troll. Damage taken reads about 3% low in lanes and about 11% low at 3x,
so treat damage-taken numbers from fast runs as slightly optimistic. Faster clocks depend on frame rate (the
validation ran at about 40 fps); on a slow PC use 2x. Lanes work because the lab tells the game each lane is one
player (see player-count scaling): with `"playerScaling": "vanilla"` every lane's monster would scale for all lanes.

### Rules (raw-data switches, all off by default = real Valheim)

| Key | Meaning |
|---|---|
| `playerScaling` | `auto`, `vanilla`, `off`, or a number (see [[Combat Lab]]) |
| `fearless` | foes never flee |
| `aggro` | foes hunt the player at once, even passive ones |
| `noStagger` | `none`, `foes`, `gear` or `all` |
| `noKnockback` | no knockback |
| `foeDamage`, `gearDamage` | multipliers on what each side deals |
| `attack` | `primary` (default), `secondary`, `mix` (alternate), `mix:every3`, `mix:4s`; a list runs each |
| `food` | food profile names from the loadout; a list runs each |

### Comparing: variants, bands, baselines

- **Variants** run the same fights with config changes, in the same game:

  ```json
  "variants": [ "vanilla",
    { "name": "double-damage", "configOverrides": [ { "guid": "com.example.mymod", "section": "Balance", "key": "DamageMultiplier", "value": "2" } ] } ]
  ```

  The report's **Compare variants** view counts a change only when the 95% intervals do not overlap.
- **Bands** say what you expect: `"band": { "winMin": 0.6, "winMax": 0.95, "ttkMin": 8, "ttkMax": 25 }`. Each cell
  gets a verdict, colour and symbol: normal (green, check), slightly off (yellow, `+` too strong / `-` too weak; within
  10 win points or 25% of the time bound), far off (red, `++` / `--`). Far-off cells make the run exit with code 1.
- **Baselines**: copy a clean run's `combat.json` into `combat/baselines/<name>.json`. Every later report lines its
  cells up against the baseline's matching cells (as a variant called `baseline: <name>`). Use it to compare a mod
  against vanilla, which cannot run in the same game.

### Pictures

`"screenshots": [ { "at": 5, "name": "my-fight", "tab": "Combat", "clean": true, "run": 1 } ]` saves
`combat/results/shots/my-fight.png` 5 seconds into fight 1 (`run: 0` = every fight, numbered). `tab` opens the
toolbox on that tab for the picture; `clean` hides the banner.

### Examples that ship

| Scenario | Shows |
|---|---|
| `example-troll-solo` | the basics: a mid Black Forest player vs a Troll |
| `example-troll-players-needed` | a team climb 1 to 4 |
| `example-troll-scaled-for-3` | one player vs a Troll scaled for 3 |
| `example-team-no-scaling` | three players vs a solo-strength Troll |
| `example-fast-lanes` | 3 lanes at 3x |
| `example-mixed-lanes` | sword, axe and mace side by side |
| `example-bot-skill` | twig, fighter and veteran side by side |
| `example-band` | a balance band and its verdict |
| `example-horde` | how many Greydwarfs at once |
| `example-variants` | a config variant (edit the guid to your mod's) |
| `pvp-plains-vs-bjornita-<bot>` | PvP presets: Bjornita at every difficulty |
| `pvp-mistlands-vs-bjorn-plains` | PvP across tiers |
| `game-<biome>-<foe>-<n>star` | the difficulty database's climbs |
| `cal-<biome>-<foe>-<attack>` | the calibration fights the model is built from |
