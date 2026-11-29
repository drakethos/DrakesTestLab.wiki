# Your first test

> This page is about tests that check your mod **works**. To measure **balance** (win rates, kill times, players needed), see [[Combat Scenarios]].

A step-by-step walkthrough: from nothing to an automated test for your mod that runs by itself and writes a report with
screenshots. Takes about 15 minutes. The full reference is [[Automation]].

The example tests a made-up mod `com.me.signmod` that lets players rename signs, but every step works for any mod.

## 1. Set up a test profile

1. In Gale or r2modman make a **new profile** (e.g. `drakeTest`). DrakesTestLab wipes its test world and character on every launch, so never use your real profile.
2. Install **DrakesTestLab** and the mod you want to test.
3. Start the game. It skips the menus and drops you into the test world next to a house.
4. Press **F9 > Tests** and click **Run suite** next to `DrakesTestLab-SelfTest`. Everything should pass (one test is manual-only and is skipped). This proves the runner works on your PC.

Where things are (Gale: `%APPDATA%\com.kesomannen.gale\valheim\profiles\drakeTest\BepInEx\config\DrakesTestLab\`):

```
suites/       your test suites (one folder per mod)
cases/        reusable starting states
results/      latest.html report, latest.json, screenshots
```

## 2. Make a suite

Copy `suites/_TEMPLATE` to `suites/SignMod`. Folders starting with `_` are ignored, yours is not. Edit `suites/SignMod/suite.json`:

```json
{
  "name": "SignMod",
  "description": "Renaming signs: who may, and what is shown.",
  "requireMods": [ { "guid": "com.me.signmod", "minVersion": "1.0.0" } ],
  "configOverrides": [
    { "guid": "com.me.signmod", "section": "General", "key": "OwnerOnly", "value": "true" }
  ],
  "setup": { "timeOfDay": 0.5, "freezeTime": 1, "god": 1, "noBuild": "off" },
  "resetBetweenTests": true
}
```

- `requireMods`: the suite is skipped (with the reason shown) when the mod is missing.
- `configOverrides`: the settings every test starts from. List **every** setting your tests depend on, so a player's own config cannot change the result. They are put back afterwards.
- `setup`: midday, time frozen, god mode, building allowed. Anything from [[Test Cases]] works here.

Delete the template's `example-test.json`.

## 3. Write a test

Make `suites/SignMod/01-owner-builds-sign.json`:

```json
{
  "name": "01 owner builds a sign",
  "steps": [
    { "do": "place", "prefab": "sign", "dz": 2.5, "as": "sign" },
    { "do": "check", "check": "owner", "target": "sign", "expect": "me", "label": "I built it, I own it" },
    { "do": "lookAt", "target": "sign" },
    { "do": "check", "check": "hoverText", "target": "sign", "contains": "Sign", "label": "the hover shows its name" },
    { "do": "screenshot", "name": "my-sign" }
  ],
  "asserts": [
    { "check": "noErrors", "source": "SignMod" }
  ]
}
```

What happens: `place` builds the sign with the hammer like a player (you become its owner), `lookAt` aims the crosshair
at it, the checks read the result, and `noErrors` fails the test if your mod logged an error.

In game: **F9 > Tests > Reload**, then **Run** next to the test. The status bar shows each step. Click **Details** to see every check.

## 4. Another player

Most mod rules are about *who* may do something. `playAs` turns you into another player (Alice, Bob, Carol, any name):
ownership, wards and permissions follow.

```json
{
  "name": "02 a stranger cannot use it",
  "steps": [
    { "do": "playAs", "who": "Alice" },
    { "do": "place", "prefab": "sign", "dz": 2.5, "as": "sign" },
    { "do": "spawn", "prefab": "guard_stone", "dz": -2, "owner": "Alice", "enabled": true, "radius": 15 },
    { "do": "playAs", "who": "Bob" },
    { "do": "check", "check": "wardAccess", "expect": false, "label": "Bob has no ward access" },
    { "do": "interact", "target": "sign" },
    { "do": "check", "check": "uiVisible", "name": "TextInput", "expect": false, "label": "Bob cannot edit Alice's sign" },
    { "do": "closeUi" },
    { "do": "playAs", "who": "me" }
  ],
  "asserts": [ { "check": "noErrors", "source": "SignMod" } ]
}
```

`interact` is pressing E on it for real; `uiVisible` checks whether the edit box opened.

## 5. Reach your mod's rules with a test hook

Some rules cannot be seen from outside ("may Bob rename this?"). A **test hook** is a static method your mod marks so tests
can call it. Your mod needs **no reference** to DrakesTestLab: declare your own attribute with this name and it is found.
Without DrakesTestLab installed, nothing ever calls it.

```csharp
[AttributeUsage(AttributeTargets.Method)]
internal sealed class TestHookAttribute : Attribute
{
    public TestHookAttribute(string name) => Name = name;
    public string Name { get; }
}

internal static class SignModTestHooks
{
    // call your REAL permission check, the same one your UI uses
    [TestHook("signmod.canRename")]
    static bool CanRename(GameObject target) => SignPermissions.CanRename(target, Player.m_localPlayer);
}
```

Use it from a test (the `target` argument is filled with the tagged object):

```json
{ "do": "hook", "name": "signmod.canRename", "args": { "target": "sign" }, "expect": false, "label": "Bob may not rename it" }
```

**F9 > Tests** lists every hook it found. More on parameters and return values: [[Automation#test-hooks-for-mod-authors]].

## 6. Read the report

Open `results/latest.html` in a browser: every test with PASS / FAIL, each check with what it saw, the step log, and the
screenshots. Turn **Screenshots: Always** on in the Tests tab to get a picture of every test's end state as proof.
`latest.json` has the same for scripts.

## 7. Run it without touching the game

With the game closed, from the DrakesTestLab repository:

```powershell
.\tools\Run-TestLabSuites.ps1 -Suites SignMod -Screenshots Always
```

It starts Valheim through Steam with the profile, runs the suite, quits, prints the results and exits with **0** (all
passed) or **1** (something failed): ready for a build job. `-Attended` runs manual suites (you answer their prompts).
To run a test 20 times and stop at the first failure (added in 0.8.2): `-Repeat 20 -RepeatStop` (Python: `--repeat 20 --repeat-stop`). See [[Automation]].

## Tips that save time

- **Ownership matters? Craft or place it.** `craft` uses the game's crafting code (real crafter, `"by": "Alice"` for someone else) and `place` the hammer. `give` makes unowned items, like loot.
- **The host is an admin.** In single player you count as a server admin. If your mod lets admins bypass rules, switch that off in `configOverrides`, or every "denied" test passes for the wrong reason.
- **Repeat yourself? Make a function.** Steps several tests share go in a function with parameters and asserts ([[Automation#functions]]), and suites can `include` a shared library.
- **Changed a setting in one test?** `setConfig` changes last for that test only.
- **Persistence:** `relog` logs out and loads the same world back in, like a player checking their changes were saved.
- **Keep suites in your mod's repository** (`Tests/suites/`) and copy them into the profile to run; they are never part of your mod's release.
- **Let an AI write the first draft:** [[AI Assistants]].
