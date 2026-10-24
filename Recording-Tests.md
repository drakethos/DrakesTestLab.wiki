# Recording tests

Instead of writing a test by hand, play it once: the recorder turns what you do into test steps and saves them as a test you can
edit and run like any other.

## Record

1. Open the lab (**F9**) > **Tests > Record**.
2. Leave **Start from the game as it is now** on: the test gets a setup (a saved case) with your dials, inventory, the buildings
   around you, the mod settings you changed and where you stand, so it starts exactly where you did.
3. Press **Record**. The lab closes and the **lab bar** appears at the top of the screen.
4. Play the scenario. Every action becomes a step.
5. Add checks as you go (below), then **Stop & save** on the bar and save the test into a suite.

The saved file is ordinary JSON (`config/DrakesTestLab/suites/<Suite>/<test>.json`): rename tags, delete steps, add checks by hand.

![The lab bar while recording](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/feature-recording-in-game.png)

![The recorded steps in the Record tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/feature-recorded-steps.png)

![With the lab window open the bar moves to the bottom](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/lab-bar-with-window.png)

## What becomes a step

| You do | Step |
|---|---|
| Craft at a station or from the inventory | `craft` (real cost, at the station you used, unless no-cost mode is on) |
| Build with the hammer | `place` (position and turn relative to where you stand), the new piece tagged `chest1`, `door1`... |
| Press E / Shift+E / hold E on something | `interact` on its tag (something you built while recording) or its prefab (the nearest one) |
| Right-click an inventory slot (with Shift / Ctrl / Alt held) | `itemClick` |
| Drop a stack | `drop` |
| Move items into or out of an open chest | `store` / `take`, worked out when the chest closes |
| Close the inventory or a chest | `closeUi` |
| Type on a sign / name a portal and confirm | `type` with `"field": "*"` and `"submit": true` |
| Run a console command | `console` |
| Click a button in a mod's window (UI Toolkit) or the game's own windows | `click` on the button's text |
| Change a mod setting | `setConfig` (dragging a slider is one step) |
| Play as someone, give items, spawn a test ward, apply a case, reset (from the lab) | `playAs`, `give`, `spawn`, `case`, `reset` |
| Walk somewhere before an action | `teleport` with `x`, `z` and `yaw`, added only when you moved |

## Checks

| Key | Button | Adds |
|---|---|---|
| **F7** | Check what I look at | for the thing under the crosshair: its hover text, who built it, what a chest holds |
| **Shift+F7** | Check my inventory | `hasItem` for everything you carry (count, and who made it) |
| **Ctrl+F7** | Screenshot | a `screenshot` step (the image goes into the report) |
| **Alt+F7** | Pause / Resume | nothing is recorded while paused |
| | Stop & save | stops and opens the Record tab to save |

The bar's buttons can also be clicked whenever the cursor is free: open the inventory, or press **F9** (the bar moves to the bottom of the screen, above the lab window, and keeps recording). In the Record tab you can add a check that a
text is on screen and a note for the report, and remove steps you did by accident.

## Replaying

A recorded test is a normal test: run it from the Tests tab, in a suite run, or unattended. Its setup puts you back where you
started (a short move is instant; a far one waits for the teleport to land). The suite file the recorder creates requires the
DrakesTestLab version you recorded with.

## Manual checks use the bar too

![A manual check on the lab bar](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/feature-manual-check-bar.png)

When a manual test reaches a `checkpoint`, the question shows on the lab bar with **Pass (F7)** and **Fail (Shift+F7)**, and the game
stays in view. In step mode the bar shows **Next step (F7)** and **Stop tests (F6)**. All keys are in `[Automation]`
([[Configuration]]); a key can have modifiers, like `Shift+F7`.
