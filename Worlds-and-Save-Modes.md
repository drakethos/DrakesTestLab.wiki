# Worlds and Save Modes

DrakesTestLab does not generate a world when you launch. When the main menu loads, the mod copies a **template** world into Valheim's save folder (`worlds_local`) and **Fast Boot** loads it, skipping the Start Game screens.

Which world and character you get, and whether they are recopied every time, is decided by `[Save] Mode`. The default is a clean slate every launch. You can also keep a world around, keep a long-term test world under a separate name, or point the template at a world you built yourself.

## The three save modes

All three modes use the same template (`[Save] TemplateWorldFile`, default `TestLab`). What changes is the **live** world and character names, and **when** the template is copied.

| Mode | Live world / character | When is the template recopied? |
|---|---|---|
| `EphemeralFresh` (default) | `TestLab` / `TestBjorn` | Every launch and every reset |
| `EphemeralReuse` | `TestLab` / `TestBjorn` (same names as Fresh) | Only when that world or character is missing |
| `Persistent` | `TestWorldPersistent` / `BjornPersistent` | Only when that world or character is missing |

The live names can be changed with `EphemeralWorldName` / `EphemeralCharacterName`, or `PersistentWorldName` / `PersistentCharacterName`.

### Reuse versus Persistent

`EphemeralReuse` and `Persistent` behave the same way: the template is copied once, the first time the live world is missing, and your changes are kept after that.

The difference is the **save names**.

- **Reuse** uses the same world and character as Fresh (`TestLab` and `TestBjorn`). If you later switch to `EphemeralFresh` for a clean test, Fresh deletes those saves. Your Reuse work is gone.
- **Persistent** uses its own names (`TestWorldPersistent` and `BjornPersistent`). Fresh never touches them. You can switch to Fresh for a clean run and switch back, and the persistent world is still there.

### Which mode should I use?

- **`EphemeralFresh`** — everyday QA. Every launch and every reset is a clean copy of the template and a new character. This is the default, and what most people want.
- **`EphemeralReuse`** — you are building something in the throw-away world and do not want it wiped every launch, but you do not mind losing it if you switch back to Fresh.
- **`Persistent`** — a long-term test world you want to keep even while you still use Fresh for clean runs. Switch between the two freely.

## Keep world, keep character, and fresh characters

These are the Session tab startup toggles (also in `[Save]`).

**Keep world** (`KeepWorld`, default off) and **Keep character** (`KeepCharacter`, default off) only do anything in `EphemeralFresh`. When they are on, Fresh does not delete and recopy that save on launch or on reset. In `EphemeralReuse` and `Persistent` the world is already kept, so the toggles have no effect.

**Fresh character** (`FreshCharacter`, default on) controls *how* a character is created when one is needed (on a Fresh reset, or when the live character file is missing):

- On: a brand-new character is created through the game's own profile API, with no gear and no skills. The in-game name is `[Save] CharacterDisplayName` (default `Bjorn`). The file name is still `TestBjorn` (or whatever name the mode uses).
- Off: the mod copies `[Save] TemplateCharacterFile` (default `MasterBjorn.fch`) from the templates folder. If that file is missing, it falls back to `MasterBjorn.fch`.

A **relog** (the automation `relog` step: log out and load the same saves back in, to check that something persists) also skips the wipe, even in Fresh mode. The logout has just saved the world and character, and they are loaded again as they are.

## How a reset works

A reset does not restart the game or start another process. It logs you out to the main menu inside the running game; the menu then runs the usual deploy for the current mode, and Fast Boot loads the world again with every mod still loaded.

You can trigger it in any of these ways:

- **F9 > Session > Reset world + player**
- The console command `testlab.reset`
- Logging out of the game, while `[Menu] LogoutMeansReset` is on (it is on by default)

In `EphemeralFresh`, that deploy deletes the live world and character and copies the template again (unless a Keep toggle is on). In `EphemeralReuse` and `Persistent`, the existing saves are kept, so you return to the same world.

**Quitting the game deletes nothing.** Closing the window or pressing **Quit game** in the Session tab just exits. The next launch applies the current mode as usual (Fresh recopies; Reuse and Persistent keep what you left).

**Cases > Reset state now** is different: it clears rules, inventory, skills and so on *without* returning to the menu, and does not touch the world files.

## Templates

The shipped world is a pre-generated Valheim 1.0 world folder with seed `TestWorld`. It lives in the plugin folder:

```
BepInEx/plugins/<the DrakesTestLab folder>/Assets/Presets/templates/TestLab/
```

A Valheim 1.0 world is a folder of `_main.N.fwl2`, `.db2`, `.chunks`, chunk files and minimap caches. A `_manifest.txt` inside the template lists exactly which files to copy, so leftovers from an older bake are never deployed. If there is no `_manifest.txt`, every file in the folder is copied. Subfolders are never copied.

The character template is `MasterBjorn.fch` in the same `templates` folder. It is only used when `FreshCharacter` is off.

If the usual path is missing (for example a mod manager flattened the zip), the mod searches the whole plugin folder for a folder named after `TemplateWorldFile` (default `TestLab`) that contains a `_main.*.fwl2` file, and uses that folder's parent as the templates directory.

You can also ship a **legacy** template as a `.fwl` / `.db` pair directly in the templates folder (for example `MyLab.fwl` and `MyLab.db`). The first load then rebuilds locations and the minimap, which can take a few minutes. A world folder is the better option.

## Make your own resetting world

You can point the mod at a world you built, so every Fresh launch and reset gives you a clean copy of *your* setup.

1. Build a world in normal Valheim (or in Reuse / Persistent) until it looks the way you want. Valheim saves it at:

   `%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\worlds_local\<WorldName>\`

2. Copy that whole folder into the mod's templates directory, and give the copy the name you will put in the config (here, `MyLab`):

   `BepInEx/plugins/<the DrakesTestLab folder>/Assets/Presets/templates/MyLab/`

   A `_manifest.txt` is optional. Without one, every file in the folder is copied. Subfolders are never copied, so keep the world files in the folder itself.

3. In `BepInEx/config/com.drakemods.testlab.cfg`:

   ```ini
   [Save]
   Mode = EphemeralFresh
   TemplateWorldFile = MyLab
   ```

   Use `Mode = EphemeralReuse` instead if you want the template copied once and then kept. To keep Fresh from using the live name `TestLab` (see [Warnings](#warnings) below), set `EphemeralWorldName` to something of your own as well.

4. Restart the game, or press **Reset world + player**. From then on, Fresh launches and resets are a fresh copy of `MyLab`.

### Your own character template

By default a brand-new clean character is created. To start from a character you prepared instead:

1. Copy the `.fch` from `%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\characters_local\` into the templates folder, for example as `MyHero.fch`.
2. Set:

   ```ini
   [Save]
   FreshCharacter = false
   TemplateCharacterFile = MyHero
   ```

### Keep a backup of custom templates

Custom templates that live in the plugin folder are **replaced when Gale or Hexium updates the mod**. The whole plugin folder is swapped for the new package, so `MyLab` will disappear unless you have a copy somewhere else (Documents, a backup drive, or similar). Keep a backup, and copy it back after an update.

Re-baking a blank template (below) writes an archive under `BepInEx/config/DrakesTestLab/baked/`. That archive is only created by a re-bake; the mod does not load templates from there on its own.

## Re-bake blank world template

**F9 > Session > Re-bake blank world template** does **not** snapshot the world you are playing in.

It asks the game to generate a **brand-new blank world** (seed `TestWorld`), waits until that world has finished loading, saves it, and overwrites the template named by `TemplateWorldFile` (default `TestLab`). A dated copy is also written to `BepInEx/config/DrakesTestLab/baked/`. The game then quits; launch again to use the new template.

If `TemplateWorldFile` points at a custom template, a re-bake will overwrite that custom template with a blank world. Use this when the shipped blank template is missing or you intentionally want a fresh empty one.

## Config reference

All of these live in `BepInEx/config/com.drakemods.testlab.cfg`. Changes can also be made from **F9 > Session** when the setting has a toggle there. The complete list is on [[Configuration]].

### [Save]

| Key | Default | What it does |
|---|---|---|
| `Mode` | `EphemeralFresh` | `EphemeralFresh`, `EphemeralReuse`, or `Persistent`. See [the three save modes](#the-three-save-modes). |
| `EphemeralWorldName` | `TestLab` | Live world name for the two ephemeral modes. |
| `EphemeralCharacterName` | `TestBjorn` | Live character file name for the two ephemeral modes. |
| `PersistentWorldName` | `TestWorldPersistent` | Live world name for Persistent mode. |
| `PersistentCharacterName` | `BjornPersistent` | Live character file name for Persistent mode. |
| `TemplateWorldFile` | `TestLab` | Template world in `Assets/Presets/templates/`: a Valheim 1.0 world folder (preferred) or a legacy `.fwl` / `.db` pair. |
| `TemplateCharacterFile` | `MasterBjorn` | Template character basename in the templates folder (`.fch`). Used only when `FreshCharacter` is off. Falls back to `MasterBjorn` if the named file is missing. |
| `KeepWorld` | `false` | In `EphemeralFresh` only: do not delete and recopy the world on launch or reset. |
| `KeepCharacter` | `false` | In `EphemeralFresh` only: do not delete and recopy the character on launch or reset. |
| `FreshCharacter` | `true` | When a character is created, make a clean one instead of copying the template `.fch`. |
| `CharacterDisplayName` | `Bjorn` | In-game name of a freshly created test character. |

### [Bootstrap]

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `true` | Auto-skip the menu and load the test world and character. Off leaves you at the normal main menu and does not deploy saves. |
| `Target` | `LocalWorld` | `LocalWorld` = the local test world described on this page. `Server` = join the dedicated test server instead (see [Dedicated server](#dedicated-server)). |
| `SkipIntro` | `true` | Try to skip intro logos when bootstrapping. |

### [Menu]

| Key | Default | What it does |
|---|---|---|
| `HijackLogout` | `true` | Intercept logout-to-main-menu so the settings below can run. |
| `LogoutMeansReset` | `true` | A vanilla logout triggers the same reset as **Reset world + player**. |
| `ShowMenuOnLogout` | `false` | Open the F9 toolbox on logout instead of resetting immediately. |

### Example config

Clean slate every launch (the defaults):

```ini
[Save]
Mode = EphemeralFresh
```

A long-term test world that Fresh will not wipe:

```ini
[Save]
Mode = Persistent
```

Your own world, recopied on every Fresh launch and reset:

```ini
[Save]
Mode = EphemeralFresh
TemplateWorldFile = MyLab
EphemeralWorldName = MyLabLive
```

Your own character template:

```ini
[Save]
FreshCharacter = false
TemplateCharacterFile = MyHero
```

Join a dedicated test server instead of a local world:

```ini
[Bootstrap]
Target = Server
```

## Console commands

Type these in the F5 console, or in the command box at the bottom of **F9 > Session**.

| Command | What it does |
|---|---|
| `testlab.savemode` | Prints the active mode, live world and character names, and the template names. |
| `testlab.reset` | The same reset as **Session > Reset world + player**: back to the menu, then the usual deploy for the current mode. |
| `testlab.clearephemeral` | Deletes the world and character the **current** mode is using. The next launch (or the next deploy that recopies) will copy the template again if the world is missing. |
| `testlab.clearpersistent` | Deletes the Persistent mode world and character, but only if `[Save] Mode` is currently `Persistent`. Otherwise it does nothing and says you are not in Persistent mode. |

`testlab.help` lists every `testlab.*` command.

## Warnings

- **Fresh deletes any existing world with the ephemeral name.** In `EphemeralFresh`, every launch and every reset deletes the world named `EphemeralWorldName` (default `TestLab`) and the character named `EphemeralCharacterName` (default `TestBjorn`), including a real world you made yourself under that name. Do not give a world you care about those names, or set `EphemeralWorldName` to something unique.
- **A custom-named world that fails to load is replaced by the defaults.** If Fast Boot cannot load your configured world or character within 45 seconds, it copies and tries `TestLab` / `TestBjorn` instead, and waits another 20 seconds. If that also fails, the main menu comes back. Look for `FastBoot` lines in `BepInEx/LogOutput.log`.

## Dedicated server

The local save modes on this page apply to the **client** plugin when `[Bootstrap] Target = LocalWorld` (the default). To test on a dedicated server, install **DrakesTestLabServer** on the server (never on a game client) and set the client to join it:

```ini
[Bootstrap]
Target = Server
```

In that mode the client does not deploy a local world. It creates a fresh character (`[Connect] Character`, default `TestBjorn`) on every launch and joins the address in `[Connect]`.

The server plugin has its own world settings, in `BepInEx/config/com.drakemods.testlab.server.cfg`:

| Key | Default | What it does |
|---|---|---|
| `[World] Mode` | `FreshEveryStart` | `FreshEveryStart` = replace the server's world with a clean lab world on every start. `CreateIfMissing` = copy the lab world only when the server has none, then keep what the server saves. `Off` = never touch the world. |
| `[World] WorldName` | (empty) | World to replace. Empty = the server's own `-world` name (or `Dedicated`). |
| `[World] KeepBackups` | `3` | How many replaced worlds to keep in `testlab_world_backups` next to the save folders. `0` = keep none. |

The server copies its lab world from `Assets/LabWorld` inside the server plugin folder (the same shipped `TestLab` world, packaged under a different name). **Do not point `FreshEveryStart` at a world you care about.** See the [DrakesTestLabServer readme](https://github.com/drakethos/DrakesTestLab/blob/main/server/README.md) for setup.
