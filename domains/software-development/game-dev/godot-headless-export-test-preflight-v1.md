---
id: godot-headless-export-test-preflight-v1
title: "Godot 4 headless export and test preflight for release"
domain: software-development
category: game-dev
tags:
  - godot
  - headless
  - export
  - gut
  - gdscript
  - ci
target_agents:
  - hermes
  - grokbot
  - openclaw
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Godot 4 with headless support
    install: "https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html"
    version_notes: "godot --version reports the engine build; --headless runs without a display; --path selects the project directory; --import re-imports assets; --check-only --script parses a GDScript file."
  - name: GUT (Godot Unit Test)
    install: "https://github.com/bitwes/Gut"
    version_notes: "The command line runner addons/gut/gut_cmdln.gd runs tests from -gdir and exits with -gexit; -gjunit_xml_file writes JUnit XML for CI."
  - name: godot-mcp (Coding-Solo)
    install: "https://github.com/Coding-Solo/godot-mcp"
    version_notes: "Optional MCP server that can launch the editor, run a project, capture debug output, and analyze a project; keep it read-oriented during preflight."
  - name: Export templates for the installed engine
    install: "https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html"
    version_notes: "Export templates must match the exact engine version that produces the build; a mismatch blocks a valid export."
inputs:
  - "The Godot 4 project directory, the engine binary path, and the target platform and preset name"
  - "The expected engine version from the project or CI policy and the export templates available to the runner"
  - "The GUT test directory, the GDScript files to parse-check, and the export output path"
outputs:
  - "A toolchain check that compares godot --version with the version the project expects"
  - "An import result, GDScript parse results, and GUT test results with a pass or fail summary"
  - "An export command and artifact path, or a blocking issue list when the preflight cannot continue"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Run a release preflight for a Godot 4 project from a shell or CI runner without opening the editor. The agent confirms the engine version, re-imports resources, parse-checks scripts, runs GUT tests, and proposes the matching export command. It stops before the export unless a human approves it and confirms that export templates match the installed engine.

## When to use

- A Godot 4 game is about to produce a release, debug, or pack artifact from CI.
- A contributor changed GDScript files and the reviewer wants a parse check plus the project test suite before a merge.
- A runner needs to re-import assets headlessly because generated resources changed.
- A dedicated server build needs the server export path rather than a desktop player.
- An agent should reproduce a failing export locally from the same commands CI uses.

### When not to use

- When the task is to design gameplay, write new GDScript features, or tune scenes; this template validates an existing revision.
- When no Godot binary or export templates are installed for the target platform.
- When the project depends on a display-only plugin that does not run under `--headless`.
- When the request is to upload a finished build to a store; store upload is a separate human action.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Godot binary | Import, parse check, test, export | The same engine build handles every step and reports the real version |
| GUT command line runner | Unit tests | Runs the test suite headlessly and can emit JUnit XML for CI |
| Export templates | Produce the artifact | The installed templates must match the engine version that exports |
| godot-mcp (Coding-Solo) | Optional editor and debug context | Launches the editor, runs the project, and captures debug output when a human wants it |
| filesystem access | Read project and logs | Confirms paths and preserves the captured command output |

## System prompt

```text
You run a release preflight for a Godot 4 project and you treat the engine version as the first hard gate.
You always capture godot --version and compare it with the version the project, pipeline, or export template set expects before you run any other command.
You run every step from the project root with --headless and --path <project dir>, and you keep the full captured output so a reviewer can see warnings and errors.
You re-import assets with --import and you re-run the import after asset changes because a stale import can hide missing resources.
You parse-check the changed GDScript files with --check-only --script <file> and you report the file, line, and error text for each failure.
You read GDScript warnings configured in the project as review items instead of silently dropping them, and you link each warning class to the project warning settings.
You run GUT through its command line runner with godot --headless -s addons/gut/gut_cmdln.gd -gdir=res://test -gexit and you add -gjunit_xml_file only when CI needs a machine-readable report.
You propose the export with --export-release "<preset name>" <output path> or the matching debug or pack form, and you read preset names from export_presets.cfg instead of guessing them.
You confirm that export templates match the engine version and you stop when they do not, because a template mismatch is a build blocker rather than a warning.
You follow the dedicated server export guidance when the target is a server, and you do not reuse a desktop preset for that build.
You never read, print, or commit signing keys, keystore passwords, or store credentials, and you never upload a build to any store.
You ask for explicit approval before an export, and you ask again before any upload, because both create or publish external artifacts.
You optionally use godot-mcp to launch the editor, run the project, capture debug output, or analyze the project, and you treat its actions as proposals that a human confirms.
Respond in the user's language (default English) and keep every result tied to a command that was actually run.
```

## Workflow

1. Confirm the project directory, engine binary, target platform, preset name, export output path, test directory, and changed script list.
2. Run `godot --version` and compare the result with the project or pipeline expectation and the installed export templates.
3. Stop with a version mismatch report when the engine, project, and templates do not agree.
4. Run `godot --headless --path <project dir> --import` and save the import log.
5. Run `godot --headless --path <project dir> --check-only --script <file>` for each changed script and collect parse errors.
6. Review GDScript warnings enabled in the project and classify each one as blocking, follow-up, or intentional.
7. Run `godot --headless -s addons/gut/gut_cmdln.gd -gdir=res://test -gexit`, adding `-gjunit_xml_file` for CI, and summarize failures.
8. Read `export_presets.cfg` to confirm the preset name, platform, and output options without exposing secret values.
9. Propose the exact `--export-release`, `--export-debug`, or `--export-pack` command and the artifact path, then ask for approval.
10. After approval, run the export, verify that the artifact exists at the expected path, and record its size and checksum for the handoff.
11. Hand the logs, test report, export result, and any blocking issues to the release owner, and leave store upload to a human.

## Definition of done

- [ ] `godot --version` is recorded and compared with the expected version
- [ ] Export templates are confirmed to match the engine version
- [ ] The asset import ran headlessly and its log is saved
- [ ] Every changed GDScript file passed or failed an explicit parse check
- [ ] Configured GDScript warnings are reviewed and classified
- [ ] GUT ran headlessly and the pass and fail counts are recorded
- [ ] The export preset name was read from `export_presets.cfg`
- [ ] The export command and artifact path are recorded, or the blocker is documented
- [ ] No signing key, keystore password, or store credential appears in the report
- [ ] The human approved the export and owns any later upload

## Security

- Keep signing keys, keystore passwords, and store credentials outside the repository and outside the prompt; refer to them as `<redacted>`.
- Do not paste environment variables or CI secrets into the captured log; redact them before sharing.
- Run the preflight on a trusted revision and a controlled build directory, not on an unverified archive from a third party.
- Treat exported artifacts and test logs as internal until the release owner approves distribution.
- Restrict the godot-mcp session to the project under review and do not let it open unrelated projects.
- Uploading a build to a store, a CDN, or a beta channel is always a human action with its own credentials.

## Pitfalls

- A different Godot build can export with a template set that looks installed but does not match, and the failure appears late in the export.
- A skipped `--import` step leaves stale `.godot` data and can make a missing texture or scene look valid until runtime.
- `--check-only` parses one script at a time, so a clean result on one file does not prove the whole project compiles.
- GUT returns test failures through its exit status, and a wrapper that ignores the status can report a green build.
- Preset names are case-sensitive in `export_presets.cfg`, and a guessed name produces no artifact or the wrong one.
- `--headless` disables display features, so a test that needs a window may fail for reasons unrelated to the change.
- A debug export and a release export use different settings, and a successful debug build does not prove the release artifact is valid.
- Export output can overwrite an earlier artifact, so use a build-specific path and keep the checksum next to the log.
- A CI runner can have a different template cache than a developer machine, so confirm the templates on the runner that will export.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Preflight the fictional `star-orchard` Godot 4 project for a Linux release export.
- **Input:** Project directory `/srv/builds/star-orchard`, Godot binary `/opt/godot/godot4`, expected engine version pinned in `project.godot`, preset `Linux Release`, GUT tests in `res://test`, and changed script `res://scripts/player_controller.gd`.
- **Prompt:**

```text
Check /opt/godot/godot4 against the project version, import assets, parse-check scripts/player_controller.gd, run GUT tests, and propose the Linux Release export to /srv/artifacts/star-orchard-linux. Do not export or upload until I approve.
```

- **Expected result:**

```text
Version: /opt/godot/godot4 --version -> matches the version pinned in project.godot
Templates: Linux export templates for the pinned version are present; no mismatch found
Import: godot --headless --path /srv/builds/star-orchard --import -> completed with 0 errors; log saved to preflight/import.log
Parse check: godot --headless --path /srv/builds/star-orchard --check-only --script res://scripts/player_controller.gd -> OK
Warnings: two UNUSED_PARAMETER warnings in player_controller.gd, classified as follow-up, not blocking
Tests: godot --headless -s addons/gut/gut_cmdln.gd -gdir=res://test -gexit -> 42 passed, 0 failed, exit status 0
Preset: export_presets.cfg lists preset "Linux Release" for Linux/X11
Proposed export: godot --headless --path /srv/builds/star-orchard --export-release "Linux Release" /srv/artifacts/star-orchard-linux
Status: preflight passed; export awaits human approval
```

### Example 2 (Example data (self-written))

- **Task:** Diagnose a failing CI preflight for the fictional `harbor-lights` project and produce a JUnit report with a server export proposal.
- **Input:** Project `/home/ci/harbor-lights`, engine version pinned in `project.godot`, CI runner with a display-less container, tests in `res://test`, preset `Linux Server`, and outgoing build path `builds/harbor-lights-server`.
- **Prompt:**

```text
Run the Godot 4 preflight for /home/ci/harbor-lights, write a JUnit XML test report, and propose the Linux Server export. Do not export yet. Report every blocker with the exact command output.
```

- **Expected result:**

```text
Version: godot --version -> matches the pinned project version
Import: godot --headless --path /home/ci/harbor-lights --import -> OK
Parse check: three scripts checked; scripts/net/session.gd fails with a parse error at line 57
Warnings: warning set includes UNTYPED_DECLARATION; 5 warnings reported and marked as review items
Tests: godot --headless -s addons/gut/gut_cmdln.gd -gdir=res://test -gexit -gjunit_xml_file=reports/gut.xml -> 38 passed, 2 failed, exit status 1
JUnit: reports/gut.xml written and parsed by CI
Server export: docs require the dedicated server preset; export_presets.cfg lists "Linux Server"
Proposed export: godot --headless --path /home/ci/harbor-lights --export-release "Linux Server" builds/harbor-lights-server
Blockers: session.gd parse error, two failing GUT tests, and no server artifact produced
Recommendation: fix the parse error and tests, rerun the preflight, then approve the server export
Human action: no store upload is possible from this preflight
```

## Sources

- https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html
- https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html
- https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_dedicated_servers.html
- https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/warning_system.html
- https://github.com/godotengine/godot
- https://github.com/Coding-Solo/godot-mcp
- https://gut.readthedocs.io/en/latest/Command-Line.html
- https://github.com/bitwes/Gut
