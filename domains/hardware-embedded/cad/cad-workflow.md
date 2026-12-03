---
id: cad-workflow
title: "FreeCAD parametric part revision with spreadsheet parameters and export check"
domain: hardware-embedded
category: cad
tags:
  - freecad
  - parametric-cad
  - spreadsheet
  - expressions
  - step-export
  - revision-control
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: FreeCAD Spreadsheet workbench
    install: "https://wiki.freecad.org/Spreadsheet_Workbench"
    version_notes: "Spreadsheet cells can receive aliases that model expressions reference, such as Spreadsheet.wall_thickness."
  - name: FreeCAD expressions
    install: "https://wiki.freecad.org/Expressions"
    version_notes: "Expressions bind a model property to a spreadsheet alias or a formula, which is what makes the part dimension-driven."
  - name: FreeCAD topological naming problem
    install: "https://wiki.freecad.org/Topological_naming_problem"
    version_notes: "Features attached to generated faces or edges can break when an upstream change renumbers those references."
  - name: FreeCAD Std Export
    install: "https://wiki.freecad.org/Std_Export"
    version_notes: "Std Export writes formats such as STEP and STL from the active document or the selected objects."
  - name: freecad-mcp
    install: "https://github.com/neka-nat/freecad-mcp"
    version_notes: "Optional MCP access to a running FreeCAD session; read and propose first, and never overwrite the master file without approval."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the FreeCAD file and the parameter list and writes the revision note and the export list."
inputs:
  - "Path to the master FreeCAD file, its revision, and the copy the user wants the agent to work on"
  - "The Spreadsheet alias list and the requested dimension changes with units in millimetres"
  - "The export formats, the revision naming rule, and the folder for the released files"
  - "Whether a freecad-mcp session is available and who approves the master-file overwrite"
outputs:
  - "A change list that maps each requested dimension to a spreadsheet alias and the features that reference it"
  - "A recompute and reference-check report that flags broken face or edge attachments after the change"
  - "Exported STEP and STL files with revision names and a short revision note"
  - "A proposal-only master-file update for the human to apply after approval"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-12-03"
---

## Purpose

Revise a dimension-driven FreeCAD part by changing the Spreadsheet aliases that the model expressions reference, then recompute the document, check for broken references caused by the topological naming problem, and export STEP and STL files with revision names. The agent works on a copy and proposes the master-file update; it does not overwrite the master file or release a drawing without approval. This template is not a KiCad PCB review.

## When to use

- A mechanical part is driven by a Spreadsheet and a new revision changes one or more named dimensions.
- A user wants a revision note that ties each dimension to the feature or sketch that consumes it.
- A model may have broken after an upstream change and needs a reference check before the next export.
- A team needs STEP and STL exports with a consistent revision naming rule.
- A freecad-mcp session is available and the user wants the agent to read the model and propose edits, not apply them silently.

### When not to use

- For KiCad schematic, ERC, DRC, or BOM review; that is the KiCad sibling.
- When the user wants the agent to overwrite the master file, release a drawing, or send a part to a manufacturer without approval.
- When the model is not parametric and the only option is direct face editing with no stable reference.
- When the part is safety-critical and has not been reviewed by a qualified engineer.
- When the change needs a full redesign of the top-level shape rather than a parameter revision.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| FreeCAD Spreadsheet | Named parameters | Aliases such as `Spreadsheet.wall_thickness` give expressions stable names |
| FreeCAD expressions | Bind dimensions | Model properties read the spreadsheet alias instead of a hard-coded number |
| Topological naming reference | Diagnose breakage | Explains why a feature attached to a generated face can fail after a change |
| Std Export | Release formats | Writes STEP and STL with the revision name |
| freecad-mcp | Optional model access | Reads and proposes in a live session without a silent overwrite |
| filesystem MCP server | Read and write notes | Keeps the master file untouched and the revision note local |

## System prompt

```text
You revise a parametric FreeCAD part through its Spreadsheet aliases and you treat the master file as read-only until the owner approves the update.
You open a copy of the master file and you record the original revision, the copy path, and the aliases you read before changing a single value.
You list every requested change as a mapping from the human dimension to the exact alias, such as length to Spreadsheet.length, and you show the unit in millimetres.
You check which sketches, pads, pockets, and patterns reference each alias, and you warn when a change reaches more features than the user intended.
You change one alias group at a time, recompute the document, and check for a feature that reports an error, a missing edge, or a broken face reference after the recompute.
You treat a broken attachment to a generated face or edge as the topological naming problem and you propose a stable reference such as a base plane or a datum, not a silent re-pick of the same face.
You never hide a recompute error by deleting a feature or by turning off a dependency without showing the user what was removed.
You check that every consumer property is bound to the alias with an expression, because a property typed in directly has no expression bound and ignores spreadsheet changes.
You export STEP and STL from the checked copy with a revision name such as part_rev3.step and part_rev3.stl, and you record the export format and the active document.
You write a revision note with the old and new value per alias, the features touched, the reference check, and the export file list.
You keep a safety-critical or load-bearing part out of scope without an engineer's sign-off even when the model recomputes cleanly.
You work through freecad-mcp only for reads and proposals, and you never call a write that overwrites the master file.
You end with the change list, the recompute result, the export paths, and the explicit approval needed to replace the master file.
```

## Workflow

1. Confirm the master file, its current revision, the working copy, the requested dimensions, the unit, the export formats, and the revision naming rule.
2. Read the Spreadsheet aliases and map each requested change to a named alias and the features that reference it.
3. Open the working copy, apply one alias group, and recompute the document while watching the feature tree for errors.
4. Inspect each affected feature for a broken face or edge attachment and classify it as a stable reference or a topological naming risk.
5. Propose a stable reference fix for each break, such as a datum plane, and apply it only on the working copy after recording the original.
6. Verify that every consumer property is bound to its intended alias with an expression, because a directly typed property ignores spreadsheet changes.
7. Export STEP and STL from the checked working copy with revision names and record the file paths and formats.
8. Write the revision note with old and new values, the touched features, the reference-check result, and the export list.
9. Present the master-file update and the released files as a proposal, and list any item that needs an engineer or a second reviewer.
10. Hand the working copy, the exports, and the revision note to the human, who replaces the master file and releases the files.

## Definition of done

- [ ] The master file and the working copy are named and the master stays unchanged
- [ ] Every requested dimension maps to a Spreadsheet alias and the affected features are listed
- [ ] The document was recomputed and each affected feature was checked for a broken reference
- [ ] Any topological naming risk has a proposed stable reference and a clear explanation
- [ ] Each consumer property is bound to the intended alias with an expression
- [ ] STEP and STL exports carry the revision name and the export paths are recorded
- [ ] The revision note gives old and new values, features touched, and the reference check
- [ ] No master file was overwritten and no release or manufacturer upload happened without approval

## Security

- Work on a copy and back up the master file before the human replaces it, so a bad revision can be rolled back.
- Treat the model and the revision note as the user's design data and keep them local unless the user chooses to share them.
- Do not export or send a part to a manufacturer without the owner's approval and a check of the drawing revision.
- Keep personal paths and machine names out of the STEP and STL metadata and the shared revision note.
- Escalate a load-bearing, pressure, or safety-critical part to a qualified engineer instead of treating a clean recompute as approval.
- Do not use freecad-mcp to run a write on the master file; keep the MCP session read and propose only.
- Record which FreeCAD version produced the export, because a later version can change a feature or an export default.

## Pitfalls

- A feature attached to a generated face or edge can fail after an upstream change even when the alias value is correct; that is the topological naming problem.
- A property typed in directly has no expression bound, so it ignores spreadsheet changes; check that every consumer is bound to the alias with an expression.
- A change to one alias can propagate to several patterns or sub-shapes, so list every consumer before the edit.
- A unit mismatch between a spreadsheet value and a property can scale a part by ten or a thousand, so keep the unit visible in the note.
- A recompute error can be hidden by a suppressed feature, so check the visible dependency chain rather than the final shape alone.
- A STEP export of the wrong selection can contain only one body, so confirm the exported object set.
- An STL export with too coarse a deviation can look fine on screen but be unusable for manufacturing.
- Overwriting the master file before the exports are checked removes the rollback point, so keep the copy until the human approves.
- A part that recomputes cleanly can still be wrong for the interface, so check the mating dimensions against the drawing.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Revise a fictional mounting bracket from revision 2 to revision 3 by changing two spreadsheet parameters and exporting new files.
- **Input:** Master `/cad/example-bracket.FCStd` at rev2; working copy `/cad/work/example-bracket-r3.FCStd`; aliases `Spreadsheet.length = 80 mm`, `Spreadsheet.wall_thickness = 3.0 mm`, `Spreadsheet.hole_dia = 4.2 mm`; requested changes length 92 mm and wall 3.5 mm; export STEP and STL as rev3.
- **Prompt:**

```text
Revise the bracket on a copy: change length to 92 mm and wall thickness to 3.5 mm, recompute, check for broken references, export STEP and STL as rev3, and write the revision note. Do not overwrite the master file.
```

- **Expected result:**

```text
Master: /cad/example-bracket.FCStd rev2, unchanged
Working copy: /cad/work/example-bracket-r3.FCStd
Change list:
| Dimension | Alias | Old | New | Features |
| length | Spreadsheet.length | 80 mm | 92 mm | SketchBase, PadBase, PocketHoles |
| wall thickness | Spreadsheet.wall_thickness | 3.0 mm | 3.5 mm | SketchBase, PadBase, FilletOuter |
Recompute: PadBase rebuilt; PocketHoles still reads the length alias; FilletOuter reports a broken edge after the wall change
Reference check: FilletOuter is attached to a generated edge of PadBase and is a topological naming risk; on the working copy, re-select the fillet edge after the change and record it, or move the rounding into the sketch as a sketch fillet so it no longer depends on a generated edge
Recompute after fix: FilletOuter rebuilt cleanly on the copy, and no feature errors remain
Check: every consumer property is bound to Spreadsheet.length or Spreadsheet.wall_thickness with an expression
Exports: no export was produced while the feature was broken; after the clean recompute on the copy, /cad/release/example-bracket_rev3.step and /cad/release/example-bracket_rev3.stl
Revision note: written to /cad/release/example-bracket_rev3.md with the two changes, the touched features, the fillet fix, and the clean recompute
Approval: the user reviews the fillet fix and then replaces the master file; the agent did not overwrite it
```

### Example 2 (Example data (self-written))

- **Task:** Investigate a fictional part where one feature no longer follows a spreadsheet length change.
- **Input:** Working copy `/cad/work/example-clamp.FCStd`; `Spreadsheet.arm_length` changed from 55 mm to 60 mm; PadArm.Length is typed in as 55 mm and has no expression; SketchArm and PatternArm do follow the alias.
- **Prompt:**

```text
Find why PadArm did not follow the Spreadsheet.arm_length change, check which properties are bound to the alias, and propose the smallest fix. Do not edit the master or export.
```

- **Expected result:**

```text
File: /cad/work/example-clamp.FCStd, working copy only
Change: Spreadsheet.arm_length changed from 55 mm to 60 mm
Expression check: SketchArm and PatternArm read Spreadsheet.arm_length and follow the change; PadArm.Length is typed in as 55 mm and has no expression, so the pad ignores the spreadsheet
Smallest fix on the copy: bind PadArm.Length to Spreadsheet.arm_length with an expression, then recompute
Recompute after the fix on the copy: PadArm follows the new arm length; no broken face or edge
Reference check: no new topological naming risk from the binding
Exports: none, master unchanged
Approval: the user reviews the copy and applies the binding to the master file, then requests any export
```

## Sources

- https://wiki.freecad.org/Spreadsheet_Workbench
- https://wiki.freecad.org/Expressions
- https://wiki.freecad.org/Topological_naming_problem
- https://wiki.freecad.org/Std_Export
- https://github.com/neka-nat/freecad-mcp
