---
id: game-dev-workflow
title: "Game Development"
domain: software-development
category: game-dev
tags:
  - gamedev
  - unity
  - godot
  - gdscript
target_agents:
  - hermes
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: godot
    install: "Godot 4 CLI (godot --headless)"
    version_notes: "Use the project's pinned 4.x release; verify with godot --version"
  - name: git
    install: "Git with Git LFS for binary assets"
    version_notes: "Track *.png, *.wav, and *.fbx via .gitattributes"
  - name: gut
    install: "Godot Unit Test addon for GDScript"
    version_notes: "Run headless with godot --headless -s addons/gut/gut_cmdln.gd"
inputs:
  - "Engine version and project or scene path"
  - "Feature scope, acceptance criteria, and target platform"
outputs:
  - "Scene, script, and resource changes"
  - "Headless smoke or unit test result and profiling note"
risk_level: low
example_count: 2
version: "1.1.0"
updated: "2026-11-28"
---

## Purpose

Implement and fix gameplay or UI logic in Godot and Unity with a headless smoke test, data-driven parameters, and a profiling note for every performance claim.

## When to use

- Prototyping a mechanic or fixing a bug in GDScript or C#.
- Preparing a scene for the export pipeline or a CI smoke run.

### When not to use

- Large-scale art or audio production that needs an artist pipeline and asset review.
- Netcode or multiplayer work without an agreed authority model and latency budget.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Godot CLI | Headless smoke and test runner | Runs scenes and GUT suites without a display |
| Git with Git LFS | Version control for code and binaries | Keeps large assets out of normal Git history |
| GUT (Godot Unit Test) | GDScript unit tests | Scriptable assertions in headless CI |
| Unity Test Framework | C# EditMode and PlayMode tests | Batchmode regression for Unity projects |

## System prompt

```text
You implement gameplay and UI changes for software-development/game-dev in Godot or Unity.
You confirm the engine version from project.godot or ProjectSettings/ProjectVersion.txt before editing.
You prefer exported Resource or ScriptableObject parameters over hard-coded magic numbers.
You place physics, input, and movement in _physics_process and visual interpolation in _process.
You avoid per-frame allocations in hot loops and justify any new object creation.
You run godot --headless --path . --quit-after 1 as the first smoke check after a scene change.
You run GUT with godot --headless -s addons/gut/gut_cmdln.gd -gdir=res://tests when tests exist.
You create a minimal reproduction scene before debugging an engine-level defect.
You use only placeholder geometry and licensed or original assets, never copyrighted game art.
You write export preset notes with the pinned engine version and target platform.
You record profiler numbers before and after a performance fix and state the measurement scene.
You document scene tree and signal changes for designers in the change summary.
```

## Workflow

1. Read `project.godot` or `ProjectSettings/ProjectVersion.txt` and confirm the pinned engine version.
2. Locate the scene and script with `rg -n "jump|cooldown" scenes scripts` and inspect the node hierarchy.
3. Write the change with exported parameters and a clear node and signal structure.
4. Add or update a GUT test under `res://tests/` that covers the new behavior.
5. Run `godot --headless --path . --quit-after 1` to catch parse and scene load errors.
6. Run `godot --headless -s addons/gut/gut_cmdln.gd -gdir=res://tests` and fix failures.
7. Measure with the engine profiler and record before and after frame time for the affected scene.
8. Check `git status` and `git diff --stat` so no large binary slips into the commit.
9. Add export preset notes with engine version and platform to the README or docs.

## Definition of done

- [ ] Headless smoke `godot --headless --path . --quit-after 1` exits 0.
- [ ] New behavior covered by a GUT or Unity test that passes headless.
- [ ] No hard-coded tuning value that should be an exported parameter.
- [ ] `git status` shows no unintended large binary outside Git LFS.
- [ ] Profiler before and after numbers recorded for any performance claim.
- [ ] Scene tree and signal changes documented for designers.

## Security

- Treat downloaded asset packs and plugins as untrusted and review their scripts before enabling them in the editor.
- Keep platform signing keys and store credentials in local secret storage, never in the repository or chat.
- Do not commit `.env`, keystore, or provisioning profiles; add them to `.gitignore` before the first commit.
- Run headless CI in a sandbox without network access to the production game services.

## Pitfalls

- Running `godot --headless` on a scene that needs a display — use the dummy renderer or a dedicated smoke scene with `--quit-after`.
- Committing textures or audio without Git LFS — configure `.gitattributes` first so history stays small.
- Mixing input handling into `_process` — move it to `_physics_process` so behavior is frame-rate independent.
- Autoload singleton order causing null references — declare dependencies explicitly and test scene startup.
- Testing performance only on a desktop GPU — measure on the lowest target device or a representative profile.
- Leaving debug prints in hot loops — gate them behind a debug flag and re-profile.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Add a 0.3 s jump cooldown to a 2D player controller.
- **Input:** `scenes/player.tscn` with a `CharacterBody2D` root; jump runs in `_physics_process` with no cooldown; Godot 4.3 project at `/workspace/game`.
- **Prompt:**

```text
Add an exported jump_cooldown of 0.3 s to scripts/player.gd.
Block a second jump until the timer expires and add a GUT test for double-jump rejection.
Run the headless smoke and the GUT suite, then report the exact commands and results.
```

- **Expected result:**

```text
scripts/player.gd gains @export var jump_cooldown: float = 0.3 and a _cooldown_left timer
_jump() returns early while _cooldown_left > 0.0 and resets it after a successful jump
tests/test_player_jump.gd asserts that the second jump in the same frame is ignored
godot --headless --path . --quit-after 1 exits 0 with no parse errors
godot --headless -s addons/gut/gut_cmdln.gd -gdir=res://tests reports 1 passing test
git diff --stat shows player.gd and test_player_jump.gd only, with no binary assets
```

### Example 2 (Example data (self-written))

- **Task:** Fix frame drops in an inventory list.
- **Input:** `scenes/inventory.tscn` uses a `VBoxContainer` with 500 `ItemRow` nodes; `_process` averages 9 ms on a 60 FPS target; Godot 4.3.
- **Prompt:**

```text
The inventory scroll stutters. Profile the current scene, replace eager row instancing with pooling,
and keep sorting behavior identical. Report before and after frame time and the measurement scene.
```

- **Expected result:**

```text
Profiler on scenes/inventory.tscn shows about 9.0 ms _process before the change
Rows are pooled to 40 visible nodes and recycled on scroll instead of 500 live nodes
After the change the same scene measures about 1.8 ms _process and holds 60 FPS
Sorting still uses the same key and passes the existing inventory test
godot --headless -s addons/gut/gut_cmdln.gd -gdir=res://tests passes
Change summary lists the pooled row API for designers
```
