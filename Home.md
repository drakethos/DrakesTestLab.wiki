# DrakesTestLab

A **QA bench for Valheim modders**. Launch the game and it skips the menus, wipes and recreates a throw-away test world and a brand-new character, drops you into a flat cleared arena beside a house full of crafting stations, and gives you a toolbox (**F9**) to bend the game's rules. Quit, relaunch, and everything is back to a clean slate.

Since 0.2.0 it also runs **automated tests** for your mod: JSON suites that set up the world, act like a player (craft, build, press keys, click windows, play as other players), check the results and write a report with screenshots, from the toolbox or unattended from the command line. Start with **[[Your First Test]]**.

Since 0.8 it also measures **balance**: the [[Combat Lab]] fights real monsters (and Bjornita or Bjorn in PvP) with bots or with you, many times over, and reports win rates, kill times and how many players a fight needs. A whole-game [[Difficulty Database]] ships with it.

![The test arena](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/arena-house.jpg)

## Pages

| Page | What is in it |
|---|---|
| [[Getting Started]] | Install, what happens on launch, hotkeys, resetting |
| [[Worlds and Save Modes]] | Fresh, Reuse and Persistent, resets, and how templates work |
| [[BYO World|BYO World (Bring Your Own World)]] | Step-by-step: use a world you already built as the TestLab template |
| [[Toolbox]] | Every tab of the F9 toolbox, button by button |
| [[Your First Test]] | Step by step: a suite, a test, another player, a test hook, the report, running it unattended |
| [[Automation]] | Reference for automated tests: suites, every step and check, functions, test hooks, command line, results |
| [[Combat Lab]] | Balance testing: fight monsters, Bjornita or Bjorn yourself, run the simulator, read the report |
| [[Combat Scenarios]] | Write combat tests: loadouts and scenarios, every key, speed and lanes, variants and baselines |
| [[Difficulty Database]] | The shipped whole-game numbers: win rates, kill times and players needed per creature |
| [[Recording Tests]] | Play a scenario once and save it as a test; the lab bar and its keys |
| [[AI Assistants]] | Let Claude, Cursor or a chat assistant write suites and test hooks for your mod |
| [[Test Cases]] | The JSON test case format: every field, defaults, order of operations, shipped cases |
| [[Configuration]] | Every config key, its default and what it does |
| [[Wards and Play As]] | The ward test bench and playing as another player |
| [[How It Works]] | The game mechanics behind the tool: save handling, cover and roofs, fires, no-build zones, identity |
| [[Troubleshooting]] | Common problems and where to look |

## Safety

Your other worlds and characters are not touched. The default test world is `TestLab` and the character `TestBjorn`; both live next to your real saves and, in the default `EphemeralFresh` mode, are deleted and recreated on every launch (unless you turn on *Keep world* / *Keep character*). Do not give a world you care about those names. See [[Worlds and Save Modes]] for the other modes, and [[BYO World|BYO World (Bring Your Own World)]] to use a world you already built as the template.

## Links

- Hexium: https://valheim.hexium.gg/mods/DrakeMods/DrakesTestLab
- Source and issues: https://github.com/drakethos/DrakesTestLab
