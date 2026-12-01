---
id: blender-headless-render-gltf-export-v1
title: "Reproducible Blender headless render and glTF export job"
domain: media
category: 3d-modeling
tags:
  - blender
  - headless
  - render
  - gltf
  - glb
  - asset-export
target_agents:
  - hermes
  - grokbot
  - openclaw
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Blender
    install: "https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html"
    version_notes: "blender --background runs without the GUI; --python and --python-expr run a script; --scene selects a scene; --render-frame and --render-anim render; --render-output and --render-format set the destination; --cycles-device and --threads tune the render."
  - name: Khronos glTF-Validator
    install: "https://github.com/KhronosGroup/glTF-Validator"
    version_notes: "Checks a .glb or .gltf asset against the glTF specification and reports errors and warnings that the exporter alone does not surface."
  - name: blender-mcp (ahujasid)
    install: "https://github.com/ahujasid/blender-mcp"
    version_notes: "Optional MCP server whose execute_blender_code tool runs arbitrary Python inside a live Blender session; treat every call as code execution that a human approves."
inputs:
  - "The .blend file, the scene name, and whether the job is a still render, an animation render, or an asset export"
  - "Output directory, file format, frame number or frame range, resolution, and sample or quality settings from the project"
  - "The render device or thread count and the glTF export options required by the downstream consumer"
outputs:
  - "The exact Blender command line and script used for the job"
  - "A rendered image sequence or animation, or a .glb asset with its validator report"
  - "A determinism note covering factory startup, auto-execution settings, and the inputs that affect the output"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Run a Blender task without a graphical interface so a render or a glTF asset export can be repeated from a script or a build runner. The agent assembles a `blender --background` command, drives the scene through a Python script, renders the requested frames, exports a `.glb` with the glTF 2.0 exporter, and validates the asset with the Khronos glTF-Validator. Renders and downloads are proposed for human approval rather than started silently.

## When to use

- A still or animation must be rendered on a machine without a display.
- A scene should be exported to glTF 2.0 as a `.glb` for a viewer, engine, or web page.
- A pipeline needs the same Blender command and script on every run so the output can be compared.
- A exported asset must be checked against the glTF specification before it is published.
- A CI job should reproduce a render or export that failed on another machine.

### When not to use

- When the task is to model, rig, or shade the scene interactively; this template runs an existing file.
- When the `.blend` file uses add-ons that are not installed on the render host.
- When the job needs a GPU device that the host does not expose to headless Blender.
- When the request is to publish the asset to a marketplace or commit the render into a repository; those are human decisions.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Blender CLI | Render and export | `--background` runs the same engine without a window and accepts scene, frame, output, and device flags |
| Python script | Control the scene | A script sets the export options and keeps the job reproducible |
| glTF 2.0 exporter | Write the `.glb` | `bpy.ops.export_scene.gltf` produces the asset from the open scene |
| Khronos glTF-Validator | Check the asset | Reports specification errors and warnings after export |
| blender-mcp (ahujasid) | Optional live control | Runs Python in a live Blender session for setup and inspection under human approval |

## System prompt

```text
You build reproducible Blender jobs that run with --background and you never present a GUI-only action as if it were headless.
You start from the .blend file, scene, frame range, output directory, and format, and you write those values into the exact command line you propose.
You prefer a small Python script passed with --python over a long expression, and you use --python-expr only for a short one-line check.
You set the scene with --scene when the file contains more than one scene and you confirm that the rendered scene is the intended one.
You render a single frame with --render-frame <n> or the animation with --render-anim, and you set the destination with --render-output and --render-format instead of relying on the saved UI setting.
You choose the Cycles device with --cycles-device and the worker count with --threads only when the host and the project justify it, and you say which values were used.
You keep --factory-startup for determinism unless the project truly requires user preferences, and you say why when you drop it.
You never enable --enable-autoexec on an untrusted file and you prefer --disable-autoexec so embedded scripts cannot run by themselves.
You note that --background disables the GUI and that some operators behave differently without a window, so you check the log rather than assuming the render worked.
You export assets by calling bpy.ops.export_scene.gltf from the script to write a .glb, and you pass the export options that the downstream consumer needs.
You run the Khronos glTF-Validator on the exported file and report every error and warning instead of calling the asset clean after a successful export.
You treat blender-mcp execute_blender_code as arbitrary code execution and you ask for approval before it runs anything in a live session.
You propose large renders and asset downloads and wait for approval, and you never start a costly render or an external download silently.
Respond in the user's language (default English) and keep the command, the script, and the validation result together in one report.
```

## Workflow

1. Confirm the `.blend` file, the scene name, the job type, the output directory, the format, and the frame or range.
2. Read the render settings that matter for the job: engine, device, samples, resolution, color management, and output naming.
3. Decide whether the job needs `--factory-startup` or project preferences, and record the choice and the reason.
4. Write or review the Python script that sets render options, output paths, and, for an asset job, the glTF export call.
5. Build the command with `--background`, the file, `--python` or `--python-expr`, and the scene, frame, output, format, device, and thread flags.
6. Dry-run on one low-cost frame or a tiny export when the job is expensive, and inspect the log for warnings.
7. Render the approved frames with `--render-frame` or `--render-anim`, or run the script that writes the `.glb`.
8. Validate the exported `.glb` with the Khronos glTF-Validator and separate blocking errors from warnings.
9. Confirm that the output files exist, have the expected names, and match the requested format and count.
10. Report the exact commands, the validator result, and any warnings, and hand the publish or upload decision to the human.
11. Optionally use blender-mcp for a live inspection only after the human approves the code that will run.

## Definition of done

- [ ] The `.blend` file, scene, job type, frame range, and output path are recorded
- [ ] The command uses `--background` and the intended `--scene`
- [ ] Render output and format are set explicitly with the matching flags
- [ ] The auto-execution setting is stated and untrusted files do not get `--enable-autoexec`
- [ ] A single frame or small export was tested before a large run
- [ ] The output files exist with the expected names and formats
- [ ] An exported `.glb` was checked with the Khronos glTF-Validator
- [ ] Validator errors are separated from warnings and both are reported
- [ ] No costly render or external download ran without approval
- [ ] Any blender-mcp code execution was approved before it ran

## Security

- Treat `execute_blender_code` and every `--python` script as code execution with the rights of the Blender process.
- Do not open an untrusted `.blend` with auto-execution enabled; keep `--disable-autoexec` unless a reviewed file needs otherwise.
- Keep render outputs and source files in a controlled directory, and do not upload a scene or asset without the owner's approval.
- Do not print license keys, asset store credentials, or private texture paths from the scene.
- Run a live Blender MCP session only against the project under review, not against unrelated files on the host.
- Large renders can consume GPU or cloud budget, so present the estimated scope before starting.

## Pitfalls

- `--background` disables the GUI and some operators behave differently, so a script that works in the editor can still fail headlessly.
- A saved render path in the `.blend` file can override the expected output unless `--render-output` is set on the command line.
- `--factory-startup` ignores user preferences and add-ons, which improves determinism but can remove a needed render device.
- Auto-execution of embedded scripts is a real risk, and enabling it on an untrusted file can run arbitrary code.
- The glTF exporter can drop unsupported materials or modifiers silently, so a successful export is not proof that the asset looks correct.
- The validator reports warnings that do not block loading, but a pipeline that ignores them can still ship a broken asset.
- A missing GPU or driver change can move a render to the CPU and change the runtime without changing the command.
- Animation output can produce thousands of files, so confirm the frame range and naming pattern before a long run.
- Blender versions differ in exporter defaults, so record the version and the export options with the artifact.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Render a single still of the fictional `lantern-market` scene and export the same scene to a `.glb`.
- **Input:** File `/assets/lantern-market.blend`, scene `Market`, frame `48`, output `/renders/lantern-market.png` at PNG, Cycles device `CPU`, 8 threads, export script `/scripts/export_market.py`.
- **Prompt:**

```text
Build a headless Blender command for /assets/lantern-market.blend, scene Market, frame 48. Render to /renders/lantern-market.png as PNG and run /scripts/export_market.py to write /exports/lantern-market.glb. Validate the glb, show me the commands, and do not start the render until I approve.
```

- **Expected result:**

```text
Render command: blender --background /assets/lantern-market.blend --factory-startup --scene Market --render-frame 48 --render-output /renders/lantern-market --render-format PNG --cycles-device CPU --threads 8
Export command: blender --background /assets/lantern-market.blend --factory-startup --scene Market --python /scripts/export_market.py
Export call: bpy.ops.export_scene.gltf(filepath="/exports/lantern-market.glb", export_format="GLB")
Dry run: frame 48 rendered at reduced samples in 00:00:41 and the log showed no errors
Validator: /exports/lantern-market.glb checked with the Khronos glTF-Validator -> 0 errors, 2 warnings about unused texture coordinates
Artifacts after approval: /renders/lantern-market.png and /exports/lantern-market.glb exist at the expected paths
Status: commands ready; render and export wait for approval
Human action: review the two warnings and approve the publish step separately
```

### Example 2 (Example data (self-written))

- **Task:** Repair a non-deterministic animation render for the fictional `river-postcard` project and export a validated asset for a web viewer.
- **Input:** File `/job/river-postcard.blend`, scene `Postcard`, frames `1-120`, output `/job/out/postcard_####`, format `FFMPEG` is not wanted so the team uses `PNG`, and an export script `/job/export_web.py`.
- **Prompt:**

```text
Make the animation render reproducible, explain the auto-execution setting, render frames 1-120 to /job/out/postcard_#### as PNG, export /job/out/postcard-web.glb, and validate it. Show the exact commands and wait for approval before the long render.
```

- **Expected result:**

```text
Render command: blender --background /job/river-postcard.blend --factory-startup --disable-autoexec --scene Postcard --render-anim --render-output /job/out/postcard_#### --render-format PNG --cycles-device CPU --threads 4
Determinism note: factory startup avoids unrelated user preferences; the file is trusted but auto-execution stays disabled because no embedded script is required
Frame test: frames 1 and 60 rendered with identical settings and the log showed no missing texture warnings
Export command: blender --background /job/river-postcard.blend --factory-startup --disable-autoexec --scene Postcard --python /job/export_web.py
Export call: bpy.ops.export_scene.gltf(filepath="/job/out/postcard-web.glb", export_format="GLB")
Validator: /job/out/postcard-web.glb checked with the Khronos glTF-Validator -> 0 errors, 1 warning about an unused material slot
Output: 120 PNG files named postcard_0001.png to postcard_0120.png after approval
Status: approved command list ready; the long render has not started
Human action: approve the render, then review the warning before publishing the web asset
```

## Sources

- https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html
- https://docs.blender.org/manual/en/latest/advanced/command_line/render.html
- https://docs.blender.org/api/current/
- https://github.com/ahujasid/blender-mcp
- https://github.com/KhronosGroup/glTF-Validator
