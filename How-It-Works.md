# How it works

Notes on the game mechanics behind the tool, written down because they were not obvious and are useful when testing your own mods. Everything here was read from the Valheim 1.0 code and confirmed in game.

## Fast boot and clean slate

How the three save modes choose names and when they recopy the template is in [[Worlds and Save Modes]]. The mechanics underneath:

- When the main menu loads, the mod deploys the template into `worlds_local` and Fast Boot starts the world. In the default `EphemeralFresh` mode that means deleting the live world folder (plus its caches and backups) and the live character, then recreating them. Only the configured test names are touched (defaults `TestLab` and `TestBjorn`). `EphemeralReuse` and `Persistent` copy the template only when that world is missing.
- Valheim 1.0 stores a world as a folder (`worlds_local/<Name>/_main.N.fwl2`, `.db2`, `.chunks`, chunk files). A stale folder wins over freshly copied legacy files, so a reset has to delete the folder.
- The game caches its scan of the save folders; the mod invalidates that cache after copying files.
- The template is a pre-generated world folder, so there is no world generation or location placement wait. A `_manifest.txt` in the template lists the exact files to copy, so leftovers from older bakes are never deployed. If the usual templates path is missing, the mod searches the plugin folder for a folder of that name that contains a `_main.*.fwl2` file.
- With `FreshCharacter` on (the default), the test character is created through the game's own profile API with no stored player data, so it spawns with the default new-character items only.
- If Fast Boot cannot load a custom-named world or character within 45 seconds, it tries the defaults (`TestLab` / `TestBjorn`) for another 20 seconds. If that also fails, the main menu comes back.

## Super stations

Crafting station level normally comes from nearby extensions. With *super stations* on, a patch on `CraftingStation.GetLevel` returns your chosen level and a patch on `CheckUsable` ignores the roof and fire rules. Turn them **off** to test the real rules.

## Cover and roofs ("this station requires cover")

`CraftingStation.CheckUsable` calls `Cover.GetCoverForPoint(roofCheckPoint)` and needs:

- `underRoof` true: a sphere cast straight up from the station's roof-check point hits something that is **not tagged `leaky`**, and
- `coverPercentage >= 0.7`: at least 70% of 17 rays (1 up, 8 sideways, 8 diagonal-up, 30 m) hit anything.

Wood **walls** (and, it appears, floors) are tagged `leaky` so players cannot roof a building with them: a house of flat wall panels reported `underRoof=False` with `cover=1.00`. Only real roof pieces count (Thatch Roof 26/45/67 degrees, tokens `$piece_woodroof26/45/67`). The test house uses `wood_roof_45`, aligned from the piece's snap points.

The player's own shelter (the Rested buff) uses the same call with a 0.8 threshold.

## Fire-powered stations

- **Cauldron and mead ketill** (`CraftingStation`): `m_haveFire` is true when the station's origin is inside a *Burning* effect area, which a lit fire pit, hearth or brazier provides. The station has to stand **in** the flames.
- **Cooking station / spit** (`CookingStation`): its fire-check points must be inside a Burning area.
- A fire's Burning area only registers once the fire has been lit and its child object has activated, so the test house spawns each fire pit first, waits for the area to appear, then aligns the station to it.
- Fuel is a float on the object's ZDO (`fuel`); *Refuel* writes the maximum, *Infinite fuel* repeats that every few seconds.

## No-build zones ("a mystical force in this area stops you")

`Location.IsInsideNoBuildLocation(point)` is true inside any location marked `m_noBuild` (the spawn temple, boss altars, ruins...), using the location's `m_noBuildRadiusOverride` or its full radius. The toolbox patches this: **Off** never blocks, **Scaled** multiplies each radius or forces one radius, **Vanilla** leaves it alone.

## Structural integrity

Valheim's `WearNTear` flag names are inverted: `m_noSupportWear = true` means the piece **is** checked for structural support (no support: collapse), and `m_noRoofWear = true` means it takes rain damage without a roof. Test pieces set both to `false` and get huge health so the house never collapses or rots.

## Fall damage

Falls under 4 m are free; beyond that damage scales to 100 at 20 m. The patch rescales the damage with your multiplier and a safe height: the larger of 4 m and about `2.2 x jumpMultiplier^2` when *auto-safe* is on (jump height grows with the square of the jump force), plus your extra metres. Feather-fall style modifiers still apply.

## Identity: two ids

The game has two notions of "you": the player object's id (the ward permitted list) and the character profile's id (`Piece.IsCreator`: ward owner, private chests, locks). *Play as* changes both. See [[Wards and Play As]].

## Finding prefabs

Prefab names are not always guessable. Pieces are better found by their display token (`Piece.m_name`, e.g. `$piece_woodroof45`). The Spawn and Inspect tabs and the **Dump piece data** button show real names, tags and sizes.

## Version differences worth knowing

The mod is compiled against Valheim 1.0-era stubs for CI, but some members changed in 1.0: `Terminal.TryRunCommand` gained parameters, `Piece.SetCreator` takes a platform id, `VisEquipment.SetHairItem` takes a name hash, `FileHelpers.FileSource` enum values differ. The mod binds these by name at runtime. If you write your own tooling, resolve enums by name and verify a built DLL against the live game assemblies.
