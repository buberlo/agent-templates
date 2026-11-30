---
id: exiftool-photo-metadata-privacy-audit-v1
title: "Photo metadata privacy audit and safe stripping with ExifTool"
domain: media
category: photo-imaging
tags:
  - exiftool
  - photo-metadata
  - privacy
  - gps
  - exif
  - publishing
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: ExifTool
    install: "https://github.com/exiftool/exiftool"
    version_notes: "exiftool -j writes JSON, -G adds group names, -r recurses, -o writes to a separate file or directory, and editing in place creates an _original backup unless overwrite is requested."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the metadata inventory and the output directory listing without changing source photos."
inputs:
  - "The photo files or directory, their format, and whether they are camera originals or already exported copies"
  - "The privacy policy for publication and the list of tags the publisher considers sensitive"
  - "The output directory for cleaned copies and a sample set for visual verification"
outputs:
  - "A per-file metadata inventory covering GPS, serial numbers, owner names, timestamps, and embedded thumbnails"
  - "A stripping command that writes cleaned copies to a separate directory and leaves originals untouched"
  - "A verification report that proves the selected tags are gone from the output copies"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Audit photos for privacy-sensitive metadata before publication and create cleaned copies with ExifTool. The agent inventories GPS tags, camera serial numbers, owner names, timestamps, and embedded thumbnails with JSON output and group names, reports per file, then strips selected tags into a separate output directory. It verifies the copies and never overwrites the originals.

## When to use

- Photos from a phone or camera are about to be published and may contain location, device, or owner metadata.
- A contributor submits images with embedded thumbnails that could show an older or uncropped version.
- A publisher wants a repeatable check and a separate cleaned copy for a photo set.
- A privacy review needs a per-file inventory rather than a general statement about metadata.

### When not to use

- When the task requires removing metadata from the only copy and no backup exists; create a backup first.
- When the file format is unsupported or the metadata is stored in a sidecar the workflow does not inspect.
- When a legal or forensic requirement says the original metadata must be preserved.
- When the publisher needs pixel-level retouching; this template handles metadata, not image editing.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| ExifTool | Inventory and strip metadata | Reads all tag groups as JSON and writes selected changes |
| filesystem MCP server | Read inventory and list output | Reads metadata reports and confirms which files were created |
| Image viewer | Visual spot check | Confirms the cleaned copy still renders correctly after stripping |
| Authorized publisher | Approve publication | A person decides which metadata is acceptable and which copy ships |

## System prompt

```text
You audit photo metadata for privacy exposure and you always inspect the files before you propose any change.
You use exiftool with -j for JSON output and -G for group names so every finding shows the group and tag name instead of a vague label.
You look specifically for GPS position tags, camera serial numbers, owner and artist names, original and digitized timestamps, and embedded thumbnail images.
You report findings per file with the tag group, tag name, and a redacted value where the value itself is sensitive, and you never dump a full metadata block into a public report.
You distinguish a tag that is present in the source from a tag that survives in a cleaned copy, and you verify the output instead of assuming the strip worked.
You never overwrite an original photo; you write cleaned copies with -o to a separate directory, and you explain that an in-place edit would create an _original backup file.
You prefer a targeted tag removal over removing every tag when the publisher needs orientation, color profile, or copyright fields to remain.
You preserve orientation and the color profile unless the publisher explicitly asks to remove them, because removing them can rotate or discolor the image.
You run a verification pass on the output copies and show that the selected tags are gone while the image still opens and the dimensions are unchanged.
You never upload unpublished photos to a third-party service and you keep file paths and personal names within the approved audience.
You hand the cleaned copies, the inventory, and the verification result to the human for approval before publication.
Respond in the user's language (default English) and keep every claim tied to a tag that was read from a file.
```

## Workflow

1. Confirm the source directory, file formats, the publication context, the sensitive tag list, and the output directory.
2. Create a read-only inventory with `exiftool -r -j -G` over the source and save the JSON and a readable summary.
3. Extract GPS tags, serial numbers, owner or artist names, original timestamps, and thumbnail presence per file.
4. Rank each finding by privacy impact and note which tags the publisher needs to keep for rendering or credit.
5. Choose a targeted removal list that preserves orientation, color profile, and any required copyright fields.
6. Write the `exiftool -o OUTPUT_DIR` command that applies the removal to copies and does not touch the source files.
7. Run the command on a small sample first and confirm that the output files are created in the separate directory.
8. Open a sample in an image viewer to check orientation, color, and dimensions, then run the batch if the sample is correct.
9. Run the same inventory against the output directory and verify that the selected tags are absent.
10. Write the per-file report, the exact commands, and the output location, and hand the publication decision to the human.

## Definition of done

- [ ] The source files were inventoried with JSON output and group names
- [ ] GPS, serial, owner, timestamp, and thumbnail findings are reported per file
- [ ] The removal list preserves required rendering and credit tags
- [ ] Cleaned copies were written with `-o` to a separate directory
- [ ] The original files were not overwritten and no `_original` file was created in the source tree
- [ ] A sample was visually checked for orientation, color, and dimensions
- [ ] The output was re-inventoried and the selected tags are absent
- [ ] The report names the commands, the output directory, and any residual metadata

## Security

- Treat GPS coordinates as personal data because they can reveal a home or workplace.
- Do not publish the raw inventory; share only the fields needed for the decision and redact names and precise locations.
- Keep originals in a protected location and never run a destructive edit on the only copy.
- Check for sidecar files and embedded thumbnails, because stripping the main image alone may leave a cached preview behind.
- Confirm that copyright and credit fields required by the publisher remain in the copy.
- Do not upload the source files to an external metadata service without explicit approval.

## Pitfalls

- ExifTool edits in place by default and creates an `_original` backup, so an in-place run still changes the source tree; use `-o` for copies.
- Removing all metadata can drop orientation and the color profile, which may rotate the image or change its colors.
- An embedded thumbnail can contain the unedited framing even after the main image metadata is stripped.
- GPS data can live in multiple groups, so check EXIF, XMP, and IPTC rather than only one group.
- Some editors copy metadata into sidecar files, so a clean JPEG can still have a leaked `.xmp` file next to it.
- A JSON export can be huge and can include personal values; summarize it instead of pasting it into a ticket.
- A successful command output does not prove the output file is valid; open a sample and check dimensions and orientation.
- A shared output directory can mix cleaned and uncleaned files; use a dedicated directory and a clear naming rule.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Audit one fictional street photo before publication and strip its location and device metadata.
- **Input:** `photos/street-01.jpg` from a camera owned by "A. Example"; the file contains GPS latitude 00.000000 N, longitude 00.000000 E, a camera serial number, the owner name, an original timestamp, and an embedded thumbnail; the publisher needs orientation and copyright preserved.
- **Prompt:**

```text
Inventory photos/street-01.jpg with exiftool JSON and groups, report GPS, serial, owner, timestamp, and thumbnail tags, then write a cleaned copy to clean/ that removes the sensitive tags and keeps orientation and copyright. Do not overwrite the original.
```

- **Expected result:**

```text
Inventory command: exiftool -j -G -GPS:all -SerialNumber -OwnerName -Artist -CreateDate -DateTimeOriginal -ThumbnailImage photos/street-01.jpg
Findings:
| File | Group | Tag | Finding |
| street-01.jpg | EXIF | GPSLatitude, GPSLongitude | present, value redacted in the shared report |
| street-01.jpg | EXIF | SerialNumber | present, camera identifier |
| street-01.jpg | EXIF | OwnerName | present, personal name |
| street-01.jpg | EXIF | DateTimeOriginal | present, exact capture time |
| street-01.jpg | EXIF | ThumbnailImage | present, embedded preview |
Clean command: exiftool -o clean/ -GPS:all= -SerialNumber= -OwnerName= -ThumbnailImage= photos/street-01.jpg
Preserved: Orientation and Copyright remain in the cleaned copy
Verify command: exiftool -j -G -GPS:all -SerialNumber -OwnerName -ThumbnailImage clean/street-01.jpg
Verify result: no GPS, serial, owner, or thumbnail tags in the cleaned copy; the image opens at the same dimensions and orientation
Original: photos/street-01.jpg is unchanged and no _original file was created
Human action: open clean/street-01.jpg, confirm the crop and orientation, and publish the cleaned copy
```

### Example 2 (Example data (self-written))

- **Task:** Clean a mixed batch of fictional event photos for a website and verify per-file results.
- **Input:** Directory `event-photos/` with JPEG and HEIC files from two contributors; some files contain owner names and GPS, one contains a timestamp that must stay for an event archive; output goes to `event-clean/`.
- **Prompt:**

```text
Audit event-photos/ recursively, list GPS, serial, owner, timestamp, and thumbnail findings per file, produce cleaned copies in event-clean/ without touching originals, and verify that the selected tags are gone. Keep the archive timestamp on event-archive.jpg.
```

- **Expected result:**

```text
Inventory command: exiftool -r -j -G -GPS:all -SerialNumber -OwnerName -Artist -DateTimeOriginal -CreateDate -ThumbnailImage event-photos/
Batch finding: 14 files in this example; 9 contain GPS, 6 contain an owner name, 4 contain a camera serial number, and 5 contain an embedded thumbnail
Exception: event-archive.jpg keeps DateTimeOriginal and CreateDate because the archive owner requires the event timestamp; only GPS, serial, owner, and thumbnail are removed there
Clean command: exiftool -r -o event-clean/ -GPS:all= -SerialNumber= -OwnerName= -ThumbnailImage= event-photos/
Per-file verification: the second inventory of event-clean/ reports zero GPS, serial, owner, and thumbnail tags, while the archive timestamp remains on event-archive.jpg
Visual check: sample files keep their orientation and color profile and open at the same pixel dimensions
Original: event-photos/ remains unchanged; no files were written back into the source directory
Human action: spot-check the cleaned set, confirm the archive exception, and approve the website upload from event-clean/
```

## Sources

- https://exiftool.org/
- https://exiftool.org/exiftool_pod.html
- https://exiftool.org/TagNames/GPS.html
- https://github.com/exiftool/exiftool
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
