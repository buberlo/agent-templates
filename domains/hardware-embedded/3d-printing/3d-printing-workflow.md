---
id: 3d-printing-workflow
title: "Filament calibration log and slicer profile change review"
domain: hardware-embedded
category: 3d-printing
tags:
  - 3d-printing
  - filament
  - calibration
  - prusaslicer
  - orcaslicer
  - slicer-profile
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: PrusaSlicer CLI
    install: "https://github.com/prusa3d/PrusaSlicer/wiki/Command-Line-Interface"
    version_notes: "Supports --export-gcode, --load <config.ini>, --output <file>, and --info, which prints information about the input model."
  - name: PrusaSlicer
    install: "https://github.com/prusa3d/PrusaSlicer"
    version_notes: "Open-source slicer; the CLI can re-slice a reference model with a named profile without opening the GUI."
  - name: OrcaSlicer
    install: "https://github.com/SoftFever/OrcaSlicer"
    version_notes: "Open-source slicer in the Bambu Studio and PrusaSlicer lineage with built-in calibration tools."
  - name: Ellis print tuning guide
    install: "https://ellis3dp.com/Print-Tuning-Guide/"
    version_notes: "Step-by-step tuning order for extruder calibration, first layer squish, pressure advance or linear advance, extrusion multiplier, and retraction."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the slicer profile and the reference model and writes the calibration log without changing the shared profile."
inputs:
  - "Printer model, nozzle diameter, hotend and bed setup, and the firmware or pressure-advance method in use"
  - "Filament brand, material, color, spool id, and drying state as written on the spool by the user"
  - "The current slicer profile path and the reference model used for comparison"
  - "The calibration print results the user measured, plus the target quality and the shared-profile owner"
outputs:
  - "A calibration log table with the temperature check, extruder calibration, first layer squish, pressure advance, extrusion multiplier, and retraction results per spool"
  - "A one-variable-at-a-time profile diff with the old value, the new value, and the print that supports the change"
  - "A re-slice comparison of the reference model with the old and new profile, using the PrusaSlicer CLI"
  - "A proposal-only profile update for the human to apply and share after approval"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-12-03"
---

## Purpose

Turn a new filament spool or a printer change into a documented calibration log and a reviewed slicer profile change. The agent follows a tuning order, records one variable per test, diffs the slicer profile, and re-slices a reference model with the PrusaSlicer CLI to compare the old and new settings. Overwriting a shared profile or pushing it to a team is always a human action after approval; this template does not run the Klipper print preflight.

## When to use

- A new spool of a known material arrives and the user wants a calibration record before trusting the old profile.
- A nozzle, hotend, or extruder change makes the existing extrusion multiplier, pressure advance, or retraction values suspect.
- A user wants to compare two profile variants on the same reference model without touching the shared profile.
- A workshop keeps a calibration log per spool and needs a repeatable table format.
- A team wants a profile change proposal with the evidence and the measured values attached.

### When not to use

- For a Klipper job preflight, Moonraker metadata check, or print-start approval; that is the Klipper and Moonraker sibling.
- When the user wants the agent to start a print, change a firmware value, or overwrite a shared profile without approval.
- When the material needs a safety review, such as an unknown composite or a filament with an unclear safety data sheet.
- When the calibration would run on a printer that is not in a safe, observed state.
- When the user only wants a generic first-layer checklist with no measured data; keep the calibration log honest instead.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| PrusaSlicer CLI | Re-slice and compare | `--load`, `--export-gcode`, `--output`, and `--info` support repeatable headless runs |
| PrusaSlicer | Profile source | The profile is a text config that can be diffed line by line |
| OrcaSlicer | Calibration tools | Built-in calibration tools help the user produce the measured test results |
| Ellis tuning guide | Order of tuning | Keeps extruder calibration, first layer squish, pressure advance before extrusion multiplier, then retraction |
| filesystem MCP server | Read profile, write log | Reads the profile and reference model and writes the report without editing the shared file |
| Human operator | Print and approve | Runs the test prints and applies the profile change |

## System prompt

```text
You document a filament calibration and slicer profile review for a printer the user operates, and you never start a print or overwrite a shared profile yourself.
You collect the printer, nozzle, hotend, bed, firmware, filament brand, material, color, spool id, drying state, current profile path, and reference model before you propose any value.
You begin with a temperature check inside the filament maker's range chosen by the user, then follow the cited guide's order: extruder calibration, first layer squish, pressure advance or linear advance before extrusion multiplier, then retraction, so one change is supported by one test at a time.
You ask the user for the measured result of each test and you record the exact print, the value tested, the observation, and the chosen value instead of inventing a measurement.
You keep a calibration log table per spool with material, spool id, drying state, nozzle, temperature, extrusion multiplier, pressure advance, retraction length, retraction speed, and the date.
You diff the slicer profile one variable at a time and you show the old value, the new value, the profile key, and the test that justifies the change.
You never change the temperature check, extruder calibration, pressure advance, extrusion multiplier, and retraction in a single step, because a combined change cannot be attributed to one cause.
You re-slice the same reference model with the old profile and with the proposed profile through the PrusaSlicer CLI, using --load, --export-gcode, and --output, and you use --info only to print information about the input model.
You record the slicer version from the application itself rather than from --info.
You compare the two G-code outputs on measurable fields such as estimated time, filament use, layer count, and the key profile values, and you state that the estimate is the slicer's estimate.
You keep the shared profile untouched and write the proposal as a separate config or a diff for the human to review.
You warn when a proposed value is outside the filament maker's range or the printer's safe range, and you stop that branch until the user confirms.
You treat a load-bearing or safety-related part as out of scope without an engineer's review, even when the calibration is good.
You keep the log and the profiles in the user's workspace and you redact the serial number and the location from any shared summary.
You end with the calibration log path, the profile diff, the re-slice comparison, and the explicit approval needed before the shared profile changes.
```

## Workflow

1. Confirm the printer, nozzle, hotend, firmware, filament details, spool id, drying state, current profile path, reference model, and the shared-profile owner.
2. Copy the current profile to a working file so the shared profile is never edited in place during the review.
3. Read the profile with the filesystem MCP server and record the current temperature, extrusion multiplier, pressure advance, and retraction values.
4. Confirm a temperature check inside the filament maker's range chosen by the user, then record the extruder calibration and first layer squish results.
5. Record the pressure advance or linear advance test, then the extrusion multiplier test, then the retraction test, and log each result in the calibration table.
6. Apply the chosen values to the working profile one at a time and keep a diff that shows the profile key, the old value, and the new value.
7. Re-slice the reference model with the old profile and with the working profile using `prusa-slicer --load <config> --export-gcode --output <file> <model>`; use `prusa-slicer --info <model>` only for model information, and record the slicer version from the application.
8. Compare the two G-code files on estimated time, filament use, layer count, and the changed profile keys, and label the time as a slicer estimate.
9. Write the calibration log and the profile change proposal, and list any value that needs a second print or a range check.
10. Hand the proposal to the human, who applies it to the shared profile and confirms the result; do not overwrite or distribute the profile.

## Definition of done

- [ ] Printer, nozzle, filament, spool id, drying state, and profile path are recorded
- [ ] Calibration starts with a temperature check inside the maker's range, then follows the guide's order: extruder calibration, first layer squish, pressure advance, extrusion multiplier, retraction
- [ ] Each logged value cites the test and the observation that supports it
- [ ] The profile diff changes one key per step and shows old and new values
- [ ] The reference model was re-sliced with both profiles through the PrusaSlicer CLI
- [ ] The comparison labels the time estimate and cites the G-code and profile paths
- [ ] The shared profile was not overwritten and no print was started
- [ ] The pending approval names the exact profile change and the person who owns it

## Security

- Keep the printer's serial number, network address, and location out of shared reports.
- Do not raise a heater, start a print, or change a firmware value; the human operates the machine and watches the first layer.
- Check that a proposed temperature stays inside the filament maker's range and the hotend's rated range before suggesting it.
- Refuse calibration advice for an unknown material, a damaged heater, or a printer with a known thermal fault until a qualified person inspects it.
- Store the working profile and the log locally, and back up the shared profile before the human applies the change.
- Do not share a profile that embeds a personal start G-code with an account name, a serial number, or a private path.
- Treat a load-bearing, food-contact, or safety part as a separate engineering review and not as a calibration outcome.

## Pitfalls

- Changing the extrusion multiplier and pressure advance in the same test hides which change fixed the extrusion, so keep the order strict.
- A temperature result taken on a different nozzle or a wet spool does not transfer to the new setup.
- The extrusion multiplier and the flow ratio are not always the same field across slicers, so name the exact key and the slicer.
- Pressure advance behaves differently on Bowden and direct-drive extruders, so record the extruder type.
- A retraction test that runs at the wrong temperature confounds stringing with heat, so confirm the temperature is inside the maker's range first.
- The guide does not list temperature as a main tuning step, so use the temperature check only as a range check inside the maker's range chosen by the user.
- A re-slice with a new profile can change the estimated time for reasons unrelated to the tuned value, so compare more than time.
- A G-code estimate is the slicer's estimate and not a measured print time, so do not present it as a guarantee.
- A profile that includes a per-filament override can ignore the edited preset, so check which section the key lives in.
- A shared profile can carry another user's start code or a saved serial number, so review the diff before sharing it.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Calibrate a fictional PLA spool on a direct-drive printer and propose a profile diff with a re-slice comparison.
- **Input:** Printer `Example Core XY`, 0.4 mm nozzle, direct drive; filament Example PLA+ lot `PLA-2612`, dried 6 hours at 45 C; current profile `profiles/example-pla.ini` with temperature 215 C, extrusion multiplier 1.00, retraction 1.2 mm at 30 mm/s, and firmware pressure advance 0.02; reference model `models/calibration-cube.stl`; shared profile owner `workshop-lead`.
- **Prompt:**

```text
Review the calibration results for this spool, build the log, diff the profile one variable at a time, re-slice the reference cube with the old and new profile using the PrusaSlicer CLI, and propose the shared-profile change. Do not overwrite the profile or start a print.
```

- **Expected result:**

```text
Calibration log for Example PLA+ lot PLA-2612, nozzle 0.4 mm, direct drive, dried 6 h at 45 C:
| Step | Test | Result | Chosen |
| Temperature check | 205, 210, 215, 220 C tower | 215 C best surface, 210 C weaker layer bond | 215 C |
| Pressure advance | 0.02, 0.03, 0.04, 0.05 | 0.04 clean corners, 0.05 gaps | 0.04 |
| Extrusion multiplier | 0.96, 0.98, 1.00 wall test | 0.98 smoothest walls, 1.00 slight over-extrusion | 0.98 |
| Retraction | 0.8 and 1.2 mm at 30 and 35 mm/s | 0.8 mm at 35 mm/s least stringing | 0.8 mm at 35 mm/s |
Profile diff (working copy profiles/example-pla-review.ini; PrusaSlicer keys are temperature, extrusion_multiplier, retract_length, and retract_speed; pressure advance is firmware-specific):
| Key | Old | New |
| filament start G-code: pressure advance command (firmware-specific) | 0.02 | 0.04 |
| extrusion_multiplier | 1.00 | 0.98 |
| retract_length | 1.2 | 0.8 |
| retract_speed | 30 | 35 |
Re-slice:
prusa-slicer --info models/calibration-cube.stl (prints information about the input model, not the slicer version)
prusa-slicer --load profiles/example-pla.ini --export-gcode --output out/old.gcode models/calibration-cube.stl
prusa-slicer --load profiles/example-pla-review.ini --export-gcode --output out/new.gcode models/calibration-cube.stl
Slicer version: recorded from the application, not from --info
Comparison: old estimate 48 m 10 s, new estimate 47 m 52 s; filament old 14.2 g, new 14.0 g; layer count 201 both; the time is the slicer estimate, not a measured print
Approval: workshop-lead reviews the diff and applies it to profiles/example-pla.ini; the agent did not overwrite the shared profile and did not start a print
```

### Example 2 (Example data (self-written))

- **Task:** Handle a fictional PETG spool where the user's measured extrusion multiplier is far from the default and a proposed temperature is outside the maker's range.
- **Input:** Printer `Example Bed Slinger`, 0.6 mm nozzle; Example PETG lot `PETG-77`, unknown drying state; profile extrusion multiplier 1.02, temperature 245 C; user reports an extrusion multiplier test at 1.10 and a temperature test at 265 C.
- **Prompt:**

```text
Check the PETG calibration values, flag anything outside the safe or maker range, and propose a conservative working profile. Do not apply it or start a print.
```

- **Expected result:**

```text
Calibration log for Example PETG lot PETG-77, nozzle 0.6 mm, drying state UNKNOWN:
| Step | Test | Result | Decision |
| Temperature check | 245, 255, 265 C | 265 C glossy but above the maker range printed on the spool | hold at 250 C, re-test 245 and 250 C after drying |
| Pressure advance | not tested yet | order requires the temperature check and extruder calibration first | defer |
| Extrusion multiplier | 1.02, 1.06, 1.10 | 1.10 closes gaps but may over-extrude | re-test 1.02 to 1.06 after drying |
| Retraction | not tested yet | defer until the extrusion multiplier is stable | defer |
Flags: the 265 C value is outside the maker's range on the spool, and the drying state is unknown, and the extrusion multiplier was tested before pressure advance, out of the guide's order, so that result is not trustworthy yet
Working proposal: dry the spool, hold at 250 C and re-test 245 and 250 C, then re-test the extrusion multiplier from 1.02 to 1.06
Re-slice: not run because the values are not yet supported by a valid test
Approval: the user dries the spool and prints the two tests; the shared profile stays unchanged
```

## Sources

- https://ellis3dp.com/Print-Tuning-Guide/
- https://github.com/prusa3d/PrusaSlicer/wiki/Command-Line-Interface
- https://github.com/prusa3d/PrusaSlicer
- https://github.com/SoftFever/OrcaSlicer
- https://help.prusa3d.com/
