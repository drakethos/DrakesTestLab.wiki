# Getting Started

## Install

Install **DrakesTestLab** from Hexium with your mod manager (Gale, r2modman). It needs only **BepInEx Pack for Valheim**; the manager installs it for you. There is no Jotunn or other library dependency, and no other DrakeMods mod is needed.

It is a developer tool. Use a separate mod profile for testing, with the mod you are developing plus DrakesTestLab.

## What happens on launch

1. The main menu is skipped (no intro either).
2. In the default `EphemeralFresh` mode, the old `TestLab` world and `TestBjorn` character are deleted, then recreated: the world is copied from a ready-made template (no world generation wait) and the character is created brand new (no gear, no skills). Other modes keep the world; see [[Worlds and Save Modes]].
3. The game loads straight into the world.
4. The **arena** is built: the area around your spawn is cleared of trees, bushes and rocks (the spawn standing stones stay) and levelled flat, and a roofed house is built beside it with every crafting station, fire pits under the cauldron, mead ketill and cooking spit, a chest, a bed and a hearth.
5. If `[Case] OnLoad` names a test case, it is applied.

![The house](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/fire-stations.jpg)

## Automated tests

To test your mod automatically, follow [[Your First Test]]. Hotkeys for test runs: `F6` stop, `F7` next step (step mode), `F8` copy a UI element's name (UI picker).

## Hotkeys

| Key | Does |
|---|---|
| **F9** | Open or close the toolbox (`[Dev] MenuKey`) |
| **F10** | Toggle the info overlay: FPS, position, biome, time, health (`[Dev] OverlayKey`) |
| **Esc** | Close the toolbox |

## Resetting

- **Session > Reset world + player** returns to the main menu inside the running game and loads the world again, with every mod still loaded. In the default Fresh mode that is a new copy of the template and a new character. The mod never starts or relaunches another process.
- Logging out of the game triggers the same reset (`[Menu] LogoutMeansReset`). Quitting the game deletes nothing; the next launch applies the current mode.
- To keep what you built or your inventory across a Fresh restart, turn on **Keep world** and/or **Keep character** in the Session tab (config `[Save] KeepWorld`, `KeepCharacter`). Those toggles only apply in `EphemeralFresh`.
- **Cases > Reset state now** clears rules, modes, inventory, skills, discovery, boss keys, test wards, play-as identity and time/weather *without* returning to the menu, and does not touch the world files.
- The full picture (the three save modes, custom templates, and making your own resetting world) is in [[Worlds and Save Modes]].

## Letting friends join

The game logs straight into the world, skipping the Start Game screen where you would normally tick *Open server*, so the mod fills those choices in for you from the `[Server]` config (also in **F9 > Session > Multiplayer**). They are applied when the world starts, so change them and press **Reset**.

| Setting | Effect |
|---|---|
| `OpenToFriends` | Friends can join through Steam (Friends list > Join game). Default **off** (single player). |
| `PublicListing` | List the world in the community server browser. Needs a password of 5+ characters; `testlab` is used if yours is shorter. |
| `Crossplay` | Allow crossplay joiners (PlayFab, join codes instead of the Steam friends list). |
| `ServerPassword` | Password guests must enter. Empty = none, fine for friends-only. |

Good to know:

- The game asks you to accept its server terms the first time you open a server. That has to be done once by you, through the normal main menu (Start Game, tick *Open server*). Until then the mod leaves the world closed and says so in the log and in the Session tab.
- **Guests do not need DrakesTestLab.** Nothing it does is synced over the network. They need the same Valheim version, and the same mods only for mods that add or change content in the world. **Copy mod + version list for guests** in the Session tab puts your list on the clipboard.
- The Session tab shows what was applied this launch and who is online. Cheats and the toolbox stay host-only.
- With *Keep world* off the world is rebuilt on every launch, so guests are dropped on a reset; ask them to rejoin.

## Save modes and your own world

The default mode, `EphemeralFresh`, gives you a clean copy of the shipped `TestLab` world every launch. `EphemeralReuse` copies that template once and keeps your changes, under the same `TestLab` / `TestBjorn` names — so switching back to Fresh will wipe them. `Persistent` does the same "copy once and keep" behaviour under separate names (`TestWorldPersistent` / `BjornPersistent`) that Fresh never touches.

You can also copy a world you built into the templates folder and set `TemplateWorldFile` to its name, so Fresh launches reset to *your* setup. **Re-bake blank world template** generates a brand-new empty world (seed `TestWorld`) and overwrites the template; it is not a snapshot of the world you were just playing in.

Details, config, commands, and a warning about updates replacing custom templates: [[Worlds and Save Modes]].

## Next

- [[Worlds and Save Modes]] for Fresh, Reuse and Persistent, templates, and a custom resetting world
- [[Toolbox]] for what the F9 window can do
- [[Test Cases]] to set up a scenario with one click
