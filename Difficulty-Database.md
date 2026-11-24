# Difficulty Database



`combat/difficulty-db.json` answers, for every creature of every biome at 0, 1 and 2 stars: how does a mid player of
that biome do alone (win rate, kill time, damage taken, per weapon build), and how many such players does it take to
win at least half the time. The Combat tab shows it under the monster picker.

The shipped file has 96 rows: 82 from real fights and 14 filled in by a model fitted to those fights. Each row says
which (`"source": "fought"` or `"model"`).

How it was made (it takes hours, so it ships ready):
1. **Calibration**: every creature fought by the tier's builds (sword, axe, mace, spear, atgeir, stealth knife) in
   3 lanes at 3x: `-testlab-combat "cal-*"`.
2. **Model** (`tools/combat_predict.py`): win chance from how long the player lasts against how long the kill takes,
   with each creature's measured star effect, fitted to the calibration.
3. **Spot-checks**: 36 random weapon x quality x star combinations the model had never seen were fought; it predicted
   34 of them.
4. **Team effect**, fitted on the fought team climbs. Extra players help much less than Valheim's health and damage
   scaling suggests: a second or third player adds about a sixth of what the scaling would predict.
5. **Build** (`tools/combat_build_db.py`): fought cells win; the model fills the rest.

Your own `"difficulty": true` scenarios (the `game-*` climbs) write rows into your copy of the database; a row you
fought replaces the shipped one, the others stay.

Read the numbers as difficulty levels: a cell has about 8 fights, so 4 of 8 means "somewhere around 20% to 80%". For a
small balance change, run your own scenario with 30 or more fights.

## Reading a row

```json
"blackforest/Troll/0": {
  "biome": "blackforest", "foe": "Troll", "stars": 0, "health": 600,
  "loadout": "cal-blackforest-sword", "bot": "fighter",
  "source": "fought",
  "playersNeeded": 3, "playersNeededSource": "fought", "teamTried": 4, "needWin": 0.5,
  "solo": { "runs": 8, "wins": 3, "winRate": 0.375, "ttk": 30.6, "damageTakenPct": 91.8 },
  "teams": [ { "size": 1, "wins": 3, "runs": 8, "fell": 0.62 }, { "size": 2, "wins": 3, "runs": 8, "fell": 1.25 }, { "size": 3, "wins": 6, "runs": 8, "fell": 1 } ],
  "builds": { "atgeir": { "win": 0.75, "ttk": 27.2, "runs": 8, "source": "fought" }, "sword": { ... }, ... }
}
```

- `solo`: the mid player alone. `ttk` is the average kill time of the wins, `damageTakenPct` the damage taken as a
  share of max health.
- `teams`: each team size tried, its wins and how many of the team fell on average.
- `playersNeeded`: the smallest team that wins at least `needWin` of its fights; 0 means even `teamTried` players do not.
- `builds`: each weapon build of the tier against this creature (`fought` or `model`).
- The top-level `model` block holds the fitted constants (`k`, `kTeam`, `healthPerPlayer`, `damagePerPlayer`); keep it when you edit the file.

## Players needed (mid player of the biome, from the shipped file)

| | 0 stars | 1 star |
|---|---|---|
| Troll | 3 | more than 4 |
| Morgen | 2 | more than 4 |
| Goblin Brute | 2 | more than 4 |
| Stone Golem | 1 | more than 4 |
| Lox | 1 | more than 4 |
| Abomination | 1 | more than 4 |
| Seeker Brute | 1 | more than 4 |

## Rebuilding

Only needed when the game or your setup changes what fights look like (a big game patch, a mod that changes combat
everywhere). It takes hours of game time:

1. `-testlab-combat "cal-*"` in a clean profile (no other combat mods), and `-testlab-combat-dump`.
2. `python3 tools/combat_predict.py` and `python3 tools/combat_build_db.py` (in the source repo) to rebuild the file.
3. Or just run the `game-*` scenarios for the biomes you care about: each writes its own row into your copy.
