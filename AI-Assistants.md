# AI assistants

DrakesTestLab tests are plain JSON and test hooks are a few lines of C#, so an AI assistant can write most of a suite for you.
The `ai/` folder in the DrakesTestLab repository has everything it needs.

## What to give it

1. `ai/TESTLAB-AUTHORING.md`: the reference (format, steps, checks, hooks, workflow, pitfalls).
2. Your mod: its config bindings, the code for its rules (permissions, ownership), and any test sheet you already use.

## Claude Code (skill)

Copy `ai/claude-skill/drakestestlab-tests/` into your mod's `.claude/skills/` (or `~/.claude/skills/` for all projects).
Then ask: *"write a DrakesTestLab suite for this mod from my test sheet"*. The skill reads the guide, writes the hooks and
tests, and can run them with `tools/Run-TestLabSuites.ps1` and read `results/latest.json` itself.

## Cursor (rule)

Copy `ai/cursor/drakestestlab-tests.mdc` into `.cursor/rules/` and `TESTLAB-AUTHORING.md` into the project (e.g. `docs/`).
The rule applies when you edit suite JSON or `*TestHooks.cs`.

## Any chat (copy-paste)

Open `ai/CHAT-PROMPT.md`, fill in your mod's details, paste it into the chat and attach `TESTLAB-AUTHORING.md` plus your
config file. Ask for each file as its own code block.

## Review what it writes

- Hooks must call the mod's **real** methods (the same ones the UI uses). A hook that copies the rule tests nothing.
- Owned items should come from `craft`, other players from `playAs`.
- The suite baseline (`configOverrides`) should set every setting the tests rely on.
- Ask for a coverage table (Auto / Manual / Gap) so you know what still needs a person.

A complete real example: Drake's RenameIt keeps its suites in `Tests/suites/` (49 automated tests, a manual suite, and
`Tests/COVERAGE.md` mapping its test sheet).

## If your assistant cannot open GitHub

Since 0.4.6 the mod copies `TESTLAB-AUTHORING.md` and `CHAT-PROMPT.md` to `BepInEx/config/DrakesTestLab/docs/`, so you can attach them from disk. Many assistants cannot open normal github.com pages but can read the raw text:

- https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/ai/TESTLAB-AUTHORING.md
- https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/ai/CHAT-PROMPT.md

If it still cannot, save the file into your project folder or paste its text into the chat.
