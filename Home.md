# DrakesTestLab

A **QA bench for Valheim modders**. Launch the game and it skips the menus, wipes and recreates a throw-away test world and a brand-new character, drops you into a flat cleared arena beside a house full of crafting stations, and gives you a toolbox (**F9**) to bend the game's rules. Quit, relaunch, and everything is back to a clean slate.

![The test arena](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/arena-house.jpg)

## Pages

| Page | What is in it |
|---|---|
| [[Getting Started]] | Install, what happens on launch, hotkeys, resetting |
| [[Toolbox]] | Every tab of the F9 toolbox, button by button |
| [[Automation]] | Automated tests: suites per mod, steps, checks, test hooks for mod authors, unattended runs |
| [[Test Cases]] | The JSON test case format: every field, defaults, order of operations, shipped cases |
| [[Configuration]] | Every config key, its default and what it does |
| [[Wards and Play As]] | The ward test bench and playing as another player |
| [[How It Works]] | The game mechanics behind the tool: save handling, cover and roofs, fires, no-build zones, identity |
| [[Troubleshooting]] | Common problems and where to look |

## Safety

Your real worlds and characters are never touched. The test world is `TestLab` and the character `TestBjorn`; both live next to your real saves and are deleted and recreated on every launch (unless you turn on *Keep world* / *Keep character*).

## Links

- Hexium: https://valheim.hexium.gg/mods/DrakeMods/DrakesTestLab
- Source and issues: https://github.com/drakethos/DrakesTestLab
