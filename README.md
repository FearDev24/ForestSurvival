# Forest Survival

[Português (Brasil)](README.pt-BR.md)

Forest Survival is an original 2D survivor-like game built with Godot and GDScript. The player controls a forest guardian, survives escalating waves, chooses upgrades and faces a boss in an offline-first vertical slice.

## Project status

**Playable vertical slice; content and publication are still in progress.** The repository contains the core loop, combat, waves, upgrades, local save, mobile input support and Android export configuration. More content, device coverage and store release remain roadmap work.

The project is not presented as a finished commercial game.

## Implemented systems

- Player movement, dodge, combat, health and death.
- Automatic weapons across multiple families: melee, projectile, area and orbital.
- Enemy types, waves, elite and boss encounters.
- Experience, level-up choices and permanent upgrades.
- HUD, pause, game-over, victory and restart flows.
- Offline local save in `user://`.
- Virtual joystick, safe areas and Android export configuration.
- Original visual/audio assets and real gameplay captures in [`publicacao/screenshots/`](publicacao/screenshots/).

## Technology and architecture

- Godot 4.7.2 stable
- GDScript
- 2D mobile renderer with landscape layout
- Data-oriented `Resource` files for weapons, upgrades, waves and enemies
- Reusable components for health, hitboxes, hurtboxes and progression
- No backend or multiplayer in the MVP

Gameplay logic is kept separate from visual nodes so placeholders and approved assets can evolve independently. See [docs/02_ARCHITECTURE.md](docs/02_ARCHITECTURE.md) and [docs/DECISIONS.md](docs/DECISIONS.md).

## Run locally

Open the repository in Godot 4.7.2 and run the main scene. The documented command is:

```bash
godot --path .
```

Run the headless suites from the project root:

```bash
godot --headless --path . -s res://tests/test_foundation.gd
godot --headless --path . -s res://tests/test_phase1.gd
```

The full suite list and device-only checks are in [docs/TEST_PLAN.md](docs/TEST_PLAN.md). Headless tests validate logic but cannot replace visual capture or Android-device validation.

## Evidence and limitations

The repository contains 21 Godot suites and historical performance/mobile measurements in `docs/HANDOFF.md`. On 2026-12-07, all 21 suites were rerun headlessly with the official Godot 4.7.2 console binary: 21/21 exited successfully. The run validates scripted behavior; visual review, Android export and physical-device measurements remain separate acceptance steps.

Known limitations include pending resolution tests, pending internal/closed store testing, content expansion and assets awaiting explicit approval where marked `CANDIDATE`.

## AI-assisted development

The project includes `AGENTS.md`, `CLAUDE.md`, `CHATGPT.md`, handoff, decisions, roadmap and asset workflow documents to support context-preserving work between coding agents. The owner reports using Codex, Claude Code and ChatGPT; claims about a historical prompt or review are only made when recorded in the repository.

See [docs/AI_DEVELOPMENT.md](docs/AI_DEVELOPMENT.md) and [docs/CASE_STUDIES.md](docs/CASE_STUDIES.md).

## Intellectual property

The project policy forbids third-party sprites, tilesets, audio, models and recognizable assets from other games. Asset provenance is tracked in [ASSET_REGISTRY.md](ASSET_REGISTRY.md).

## Author and license

Leonardo Alves Delfino.

No license file was found during this audit. No license is assumed on the author's behalf.
