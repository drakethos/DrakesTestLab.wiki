# BYO World (Bring Your Own World)

Use a world you already built as the TestLab template. In `EphemeralFresh` mode, every launch and every reset is a clean copy of *your* setup, not the shipped blank `TestLab` world.

This is the step-by-step. Save modes themselves are explained in [[Worlds and Save Modes]].

## 1. Locate your world folder

Valheim 1.0 saves a world as a folder:

```
%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\worlds_local\<World>\
```

Open that folder. It **must** contain a `_main.*.fwl2` file (for example `_main.1.fwl2`). That is how the mod recognises a playable world template. You should also see companions such as `_main.1.db2`, `_main.1.chunks`, chunk files and, often, minimap caches.

If the folder is missing, look next to it in `worlds` (the older save location). If you only have loose `<World>.fwl` and `<World>.db` files, see [Troubleshooting](#7-troubleshooting) below.

Leave the original where it is. You will copy it in step 3, not move it.

## 2. Find the DrakesTestLab plugin folder

The template has to live inside the installed mod folder, next to the shipped `TestLab` world.

**If you use Gale:** in Gale, choose **File > Open profile folder**. That opens the active profile. From there go to:

```
BepInEx/plugins/<Author-Name>/
```

The DrakesTestLab package is usually the folder named `DrakeMods-DrakesTestLab`. Open the folder that contains `DrakesTestLab.dll` and `Assets/Presets/templates/`.

**If you are not using Gale:** find the folder that contains `DrakesTestLab.dll`. The templates directory is `Assets/Presets/templates/` inside that same folder.

The shipped world is already there:

```
Assets/Presets/templates/TestLab/
```

Do not overwrite `TestLab` unless you intend to replace the shipped template. Use a new name for yours.

## 3. Copy your world into the templates folder

Copy the whole world folder from step 1 into the templates directory, and give the copy the name you will put in the config (this example uses `MyLab`):

```
BepInEx/plugins/<Author-Name>/Assets/Presets/templates/MyLab/
```

After the copy, `MyLab` itself should contain `_main.*.fwl2` (and the other world files) **in that folder**, not in a subfolder. The mod copies files only; **subfolders are never copied**.

### Optional `_manifest.txt`

You can add a `_manifest.txt` in `MyLab` listing the exact file names to copy, one name per line (for example `_main.1.fwl2`). If that file is present, only the names in it are deployed. If it is absent, every file in the folder is copied. `_manifest.txt` itself is never copied into the live world.

A manifest is optional. Skip it unless you need to keep leftover files in the template folder from being deployed.

## 4. Point the config at your world

Edit `BepInEx/config/com.drakemods.testlab.cfg` in the same profile (from the profile folder, that is next to `plugins`). Under `[Save]`, set `TemplateWorldFile` to the folder name from step 3, pick a mode, and give the *live* world a name that will not collide with a world you care about.

```ini
[Save]
Mode = EphemeralFresh
TemplateWorldFile = MyLab
EphemeralWorldName = MyLabLive
```

- **`TemplateWorldFile`** is the *source* folder under `templates/` (`MyLab`).
- **`EphemeralWorldName`** is the *live* copy in `worlds_local` that the game actually loads. In `EphemeralFresh`, that live world is deleted and recopied on every launch and every reset.

Set `EphemeralWorldName` to something of your own (here, `MyLabLive`). Do not leave it as `TestLab` if you have a real world named `TestLab`, and **do not set it to the same name as the original world you copied**. Fresh would delete that original.

### Which mode to pick

| Mode | When to use it with a BYO world |
|---|---|
| `EphemeralFresh` (default) | You want a clean copy of your template every launch and every reset. This is the usual BYO setup. |
| `EphemeralReuse` | Copy your template once, then keep whatever you build on top. The live names are the ephemeral ones (`MyLabLive` / `TestBjorn` with the example above). Switching back to Fresh will wipe that live world. |
| `Persistent` | Same "copy once and keep" behaviour, but under separate names (`PersistentWorldName` / `PersistentCharacterName`, defaults `TestWorldPersistent` / `BjornPersistent`). Fresh never touches those, so you can still run clean Fresh tests and come back to this world. |

`Persistent` uses `PersistentWorldName` for the live world, not `EphemeralWorldName`. You can leave `EphemeralWorldName` set anyway; it is only used in the two ephemeral modes.

## 5. Restart or reset

Save the cfg file. Then either:

- restart the game, or
- if you are already in the lab, press **F9 > Session > Reset world + player**

Fast Boot should load the live world copied from your template.

## 6. Verify

Open the F5 console (or the command box at the bottom of **F9 > Session**) and run:

```
testlab.savemode
```

You should see a line like:

```
DrakesTestLab Mode=EphemeralFresh world=MyLabLive char=TestBjorn templates=MyLab/MasterBjorn
```

`templates=` starts with your `TemplateWorldFile` (`MyLab`). `world=` is the live name (`MyLabLive`). The Session tab shows the same mode, world and template at the top.

## Using it with Reuse or Persistent

The copy in step 3 is the same for every mode. Only the cfg changes.

**Reuse** — keep playing in the live copy, without it being wiped every launch:

```ini
[Save]
Mode = EphemeralReuse
TemplateWorldFile = MyLab
EphemeralWorldName = MyLabLive
```

The template is copied only when `MyLabLive` is missing. To throw it away and start from the template again, delete that live world (or run `testlab.clearephemeral` while this mode is active) and relaunch.

**Persistent** — a long-term BYO world that Fresh will not wipe:

```ini
[Save]
Mode = Persistent
TemplateWorldFile = MyLab
```

The live world defaults to `TestWorldPersistent`. The template is copied only when that world is missing. Switch to `EphemeralFresh` for a clean test whenever you want; this world stays.

## Optional: your own character template

By default a brand-new clean character is created (`FreshCharacter = true`). To start from a character you prepared:

1. Copy the `.fch` from `%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\characters_local\` into the same templates folder, for example as `MyHero.fch` (next to `MyLab`, not inside it).
2. Set:

```ini
[Save]
FreshCharacter = false
TemplateCharacterFile = MyHero
```

If `MyHero.fch` is missing, the mod falls back to the shipped `MasterBjorn.fch`.

## Back up the template

Custom templates that live in the plugin folder are **replaced when Gale or Hexium updates the mod**. The whole plugin folder is swapped for the new package, so `MyLab` will disappear unless you have a copy somewhere else (Documents, a backup drive, or similar). Keep a backup of `MyLab` (and your `.fch`, if you use one), and copy it back after an update.

Re-baking a blank template writes an archive under `BepInEx/config/DrakesTestLab/baked/`. That archive is only created by a re-bake; the mod does not load BYO templates from there. **Re-bake blank world template** generates a brand-new empty world and would overwrite `MyLab` if `TemplateWorldFile` still points at it. Do not use it to snapshot your BYO world.

## 7. Troubleshooting

- **The game loads the shipped `TestLab` instead of yours.** If Fast Boot cannot load your configured world or character within about 45 seconds, it copies and tries `TestLab` / `TestBjorn` instead, and waits another 20 seconds. Look for `FastBoot` lines in `BepInEx/LogOutput.log`. Check that `templates/MyLab/` exists and contains a `_main.*.fwl2` file, and that `testlab.savemode` shows `templates=MyLab/...`.
- **The live world looks incomplete.** Subfolders inside the template are never copied. The `_main.*.fwl2` file and the other world files must sit directly in `templates/MyLab/`.
- **Loading takes minutes, with location-placement messages.** That usually means the mod could not find a world-folder template and fell back to a legacy `.fwl` / `.db` pair. A first load from those files rebuilds the world and the minimap and can take a few minutes. Prefer a Valheim 1.0 folder that contains `_main.*.fwl2`.
- **Your template vanished after an update.** The plugin folder was replaced. Copy `MyLab` back from your backup (see [Back up the template](#back-up-the-template)).
- **A world you care about disappeared.** `EphemeralFresh` deletes whatever world is named `EphemeralWorldName` (default `TestLab`) on every launch. Use a unique live name, as in step 4.
- **The templates folder was not where you expected.** If `Assets/Presets/templates/` is missing (for example a manager flattened the zip), the mod searches the whole plugin folder for a folder named after `TemplateWorldFile` that contains a `_main.*.fwl2` file.

More on modes, resets and the dedicated server: [[Worlds and Save Modes]].
