# Combat Lab

Combat Lab is DrakesTestLab's balance simulator. It answers questions like "is my bronze sword stronger than vanilla's?",
"how many players does a 1-star Troll need?" or "does my armour mod make the Plains too easy?" with real fights:
monsters use the game's own AI and attacks, and the player's side is played by a bot (or by you). Each setup is fought
many times, because Valheim rolls damage on every swing, and the report gives averages with honest error bars.

There are two ways to use it:

| | Live fights (Combat tab) | Simulator (scenario files) |
|---|---|---|
| Who plays you | you, or a bot you watch | a bot |
| Speed | normal (1x) | 1x to 4x, up to 4 fights side by side |
| Typical use | try a build by hand, PvP against Bjornita or Bjorn, check a monster feels right | measure win rates, kill times, players needed, compare mod versions |
| Results | the same report (`combat/results/latest.html`) | the same report, plus the difficulty database |

Everything lives in `BepInEx/config/DrakesTestLab/combat/`:

```
combat/
  loadouts/          gear sets (weapon, armour, food, skills)
  scenarios/         fights to run (who against what, how many times, which rules)
  baselines/         old result files every new report is compared with (optional)
  results/           latest.html, latest.json, run-<date>/, shots/
  difficulty-db.json the whole-game difficulty baseline
```

Shipped loadouts and scenarios are copied in on first use and never overwrite your edits. Delete a file to get the
shipped one back.

![A bot fights a Troll in the combat arena](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/combat-sim-troll.png)

Pages: **Combat Lab** (this page: the Combat tab, live fights, PvP, the report, the command line) ·
[[Combat Scenarios]] (write loadouts and scenarios: combat tests) · [[Difficulty Database]] (the shipped whole-game numbers).

---

## Live fights: the Combat tab

Press **F9**, open **Scenario > Combat**.

![The Combat tab: fight a monster, with the difficulty database's verdict](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-combat.png)

**Fight it yourself**

1. Pick **A monster** or **A player (PvP)**.
   - Monster: choose a biome, click a creature (or type another one's prefab name), set its **stars** (0 to 2) and
     **how many**. **Bot teammates** (0 to 3) adds bot players in your gear beside you; pick how well they play.
     The line under it is the difficulty database's answer for that creature: how often a mid player of the biome
     wins alone, how fast, and how many players it needs.
   - Player: choose **Bjornita** or **Bjorn**, their **difficulty** (the bot that plays them, see below) and their
     **gear**: the same as yours, a biome preset, or any loadout.
2. **You**: *I play* (your keys and mouse) or a bot (to watch). **Your gear**: *Current gear* (what you have on, your
   skills and food), a biome preset (a mid player of that biome), or any loadout.
3. **Rules**: how many fights in a row, the time limit per fight, and the **player-count scaling** (see below).
4. **Start fight**. The window closes, you are taken to the combat arena, a 3 second countdown runs, then the foe
   comes. The red **COMBAT LAB** banner shows the fight time, both sides' health and the running tally.

![A live fight: you against Bjorn, the banner shows time, health and the tally](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/combat-live-you-vs-bjorn.png)

Each fight starts from the same state: you are reset, given the gear fresh, fed, healed, and put at the start spot.
A death is recorded, not played out (no tombstone; see `[Combat] SkipDeathReload`). When the session ends (all
fights done, **Stop**, or the stop key, F6 by default) the report is written and your own gear, skills and food are
given back.

![PvP against Bjornita, played by the veteran bot](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-combat-pvp.png)

![PvP in action: Bjornita (veteran bot) parries](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/combat-pvp-bjornita.png)

While a session runs, the tab shows its status, the tally and a **Stop** button:

![The Combat tab during a fight](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/combat-tab-running.png)

**Last result**: the tally, **Open report**, and **Rematch** (the same setup again).

**Save my gear as a loadout** writes what you carry and wear, your skills and your food to
`combat/loadouts/<name>.json`. Use it as Bjornita's gear, as your side in a scenario, or share it.

**Simulator: run scenarios** lists the scenario files; tick some and press Run. Long batches are better started from
the command line (below), where the game can close itself when done.

### Bots: the difficulty levels

| Bot | Plays like |
|---|---|
| `twig` | a new player: slow to react, rarely blocks, never rolls |
| `trained` | a button masher with a shield: blocks about half the hits, rolls a little |
| `fighter` | a decent player: parries, rolls, backs off to recover stamina, punishes staggers, makes human mistakes |
| `veteran` | a skilled player: fast, parries most attacks, few mistakes |
| `rogue` | a stealth build: sneaks up for a backstab, then hit and run with rolls instead of blocks |
| `you` | nobody: you play (live fights) |

The fighter and veteran bots read the foe's attack, parry with Valheim's own parry window, roll when blocking fails,
learn which attacks they cannot block, strafe between combos, and sometimes miss a swing or react late, like people
do. All bots use the game's own attack, block and dodge code, so a mod that changes those changes the bot's fight too.

### Player-count scaling

Valheim makes a monster tougher for every player within 200 m (more health and more damage). The lab controls it:

| Setting | What the monster scales for |
|---|---|
| **Auto** (default) | the players really fighting it: you plus your bot teammates. Side-by-side lanes count 1 each. PvP: 1. |
| **Vanilla** | whatever the game counts itself: every player nearby, as in normal play (lanes then make every monster a group monster) |
| **Off** | always one player: a solo-strength monster even when a team fights it |
| **As 2 / 3 / 4** (any number in a scenario) | that many players, whoever fights it: one player against a 3-player Troll |

In a scenario file this is `"playerScaling": "auto" | "vanilla" | "off" | 3`.

---

## The report

`combat/results/latest.html` (and `run-<date>/combat.html`), plus `latest.json` for scripts.

- **Win rate and time to kill**: rows are loadouts, columns foes; each cell shows wins, the 95% range, the median
  kill time and the verdict colour when there is a band.
- **How many can they fight at once / players needed**: calibration and team climbs.
- **Compare variants**: bars with 95% intervals; "clear change" only when the intervals do not overlap.
- **Sampled fights**: one typical fight per cell, hit by hit (time, attacker, raw and final damage by type, blocks,
  parries, backstabs, health after).

Every result records the mods and versions loaded, so two reports from different setups are never mixed silently.
A report is saved after every finished cell, so a crash keeps what ran.

---

## Command line and scripts

```
valheim.exe -testlab-combat example-troll-solo,example-fast-lanes
valheim.exe -testlab-combat "game-plains-*" -testlab-combat-runs 10
```

| Switch | Meaning |
|---|---|
| `-testlab-combat <names>` | run scenarios: names separated by commas, `all`, or prefixes ending in `*`. The game closes when done: exit 0 fine, 1 a far-off balance flag, 3 nothing ran. |
| `-testlab-combat-runs N` | override every scenario's `runs` |
| `-testlab-combat-check` | only check that every item, meal and creature named exists; no fights |
| `-testlab-combat-dump` | write the game's combat numbers (weapons, armour, creatures) to `combat/gamedata.json` |
| `-testlab-stay` | keep the game open afterwards |

The runner scripts take the same: `Run-TestLabSuites.ps1 -Combat example-troll-solo -Runs 10`,
`run_testlab_suites.py --combat example-troll-solo --runs 10 [--combat-check] [--combat-dump]`. In hot mode, put
the scenario list in `config/DrakesTestLab/requests/combat.txt`.

### Config (`[Combat]`)

| Key | Default | Meaning |
|---|---|---|
| `ArenaRadius` | 26 | radius of the flat, cleared, staked fighting ground (20 to 30) |
| `TimeScale` | 1 | game clock during fights (1 to 4); a scenario's `timeScale` overrides it |
| `Lean` | false | draw nothing during fights |
| `AutoRuns` | true | stop a cell early once its numbers are settled |
| `TierSkills` | meadows=1 ... deepnorth=75 | skill level per tier for loadouts without skills |
| `SkillPerQuality` | 5 | weapon skill points per weapon quality above or below 2 |
| `MaxFightSeconds` | 300 | real-time cap per fight |
| `MaxRunMinutes` | 240 | real-time cap per run (0 = none) |
| `SkipDeathReload` | true | record deaths instead of playing them out |

---

## Limits

- Melee only: bows, staffs and magic are not played by the bots yet.
- Bosses are not in the database.
- Stars above 2 need a creature level mod; not supported yet.
- Results are statistical: the same scenario twice gives close, not identical, numbers.
- Mods that set things up only at world start (new items, ServerSync settings) may need a restart between variants.
