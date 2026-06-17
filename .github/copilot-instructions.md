# Copilot onboarding for this repository

## What this repository is
This repo is a small Godot 4.6 tutorial-style 2D RPG project with GDScript gameplay logic and a bundled Godot AI addon. It is not a traditional package-based app with npm/pip/Make/pytest targets.

Verified repo facts:
- Size: about 2.3 MB on disk.
- File count: 262 files total.
- Primary runtime: Godot Engine 4.6.2 stable.
- Primary languages/formats: GDScript, Godot scene files (.tscn), PNG assets, and the addon plugin under addons/.

## High-level layout
Use this as the first stop for where to make changes:
- project.godot — main Godot project config and editor/plugin settings.
- player.gd — the main gameplay script for the player character.
- player.tscn — the player scene.
- test_map.tscn — the map/scene used for testing or exploration.
- assets/ — tile/map and sprite assets.
- addons/godot_ai/ — bundled Godot AI plugin and its own README.

Important notes:
- There is no root README.md in this repository; the main documentation is in addons/godot_ai/README.md.
- There is no .github/workflows/ directory, no CI pipeline, no Makefile, no package.json, and no custom lint/test script to run.
- The root .editorconfig and .gitignore are the only repo-level tooling config files present.

## Build, run, and validation
Do not assume a separate build step exists. This repository is validated by starting the Godot project itself.

### Verified commands
Run these from the repository root:

1. Check the Godot runtime version:
   /Applications/Godot.app/Contents/MacOS/Godot --version

2. Verify the project opens successfully in headless mode:
   /Applications/Godot.app/Contents/MacOS/Godot --headless --path . --quit

These were verified in this environment and work for project startup validation. The headless command completes without errors and initializes the project, including the Godot AI helper autoload.

### What to do when changing code
- Prefer editing the existing Godot scene/script files in place rather than creating new build tooling.
- If the change touches the bundled addon under addons/godot_ai/, expect the addon to be the main place for plugin-related logic.
- For gameplay or scene changes, update the relevant .gd/.tscn file and validate with the headless Godot command above.

### Environment notes
- The project is configured for Godot 4.6 in project.godot (config/features includes 4.6).
- The addon README mentions uv for the Godot AI server/runtime setup, but there is no separate project build or test pipeline in this repo itself.

## Architecture and change guidance
- The main gameplay loop lives in player.gd and is wired to the player scene in player.tscn.
- The project enables the Godot AI plugin through project.godot, so addon changes may affect editor-side behavior.
- The repo is small and scene-driven; most work should stay close to the top-level Godot files and assets rather than introducing new scripts or toolchains.

## Working rule for Copilot
Trust these instructions first. Only perform additional search if something here is incomplete, out of date, or clearly wrong.
