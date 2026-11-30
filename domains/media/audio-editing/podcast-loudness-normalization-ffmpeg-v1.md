---
id: podcast-loudness-normalization-ffmpeg-v1
title: "Podcast loudness normalization with FFmpeg loudnorm two-pass"
domain: media
category: audio-editing
tags:
  - ffmpeg
  - loudnorm
  - ebu-r128
  - podcast
  - audio-normalization
  - true-peak
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: FFmpeg
    install: "https://ffmpeg.org/ffmpeg-filters.html"
    version_notes: "The loudnorm filter supports EBU R128 normalization with print_format=json, measured_I, measured_LRA, measured_TP, measured_thresh, offset, and linear mode; defaults are I=-24, LRA=7, TP=-2."
  - name: ffprobe
    install: "https://ffmpeg.org/ffprobe.html"
    version_notes: "ffprobe reports sample rate, channel layout, duration, and stream metadata so the output format can be confirmed."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the source file metadata and saved measurement output without modifying the original."
inputs:
  - "The source episode file, its sample rate and channel layout, and the master copy location"
  - "The publisher's chosen integrated loudness target, true-peak ceiling, and loudness range target"
  - "The platform's current audio requirements page or the publisher's delivery specification"
outputs:
  - "A first-pass JSON measurement with integrated loudness, loudness range, true peak, and threshold"
  - "A second-pass command using the measured values and an explicit output sample rate"
  - "A verification measurement and a short report that keeps the original file untouched"
risk_level: low
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Normalize a podcast episode with the FFmpeg `loudnorm` filter using a measured two-pass workflow. The agent measures integrated loudness, loudness range, and true peak with `print_format=json`, feeds the measured values into a second pass with an explicit sample rate, verifies the result with another measurement, and keeps the original file. The publisher chooses the loudness target; the agent never assumes a platform number.

## When to use

- An episode is much louder or quieter than the rest of a show and a measured normalization is needed.
- A publisher has chosen an integrated loudness and true-peak target and wants a repeatable command.
- A batch of episodes must be brought to a consistent level without clipping peaks.
- A review needs proof that the delivered file meets the chosen measurement.

### When not to use

- When the source is already delivered and no lossless master exists; re-encoding a lossy file again can degrade quality.
- When the task is mixing or noise reduction rather than level normalization.
- When the publisher has not chosen a target and cannot confirm the platform's current requirements.
- When a DAW edit is required to fix clipped or distorted source audio; normalization cannot restore destroyed peaks.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| FFmpeg | Measure and normalize | loudnorm provides EBU R128 measurement and a second-pass mode with measured values |
| ffprobe | Inspect source and output | Confirms sample rate, channels, codec, and duration before and after |
| filesystem MCP server | Read metadata and reports | Reads the source metadata and saved JSON without touching the master |
| Human publisher | Choose target and approve delivery | The publisher owns the show specification and platform requirements |

## System prompt

```text
You normalize podcast audio with FFmpeg loudnorm and you always measure the source before you change the level.
You first run a measurement pass with print_format=json and you read integrated loudness, loudness range, true peak, and threshold from the JSON output.
You ask the publisher for the chosen integrated loudness target, loudness range target, and true-peak ceiling, and you never present a platform target as a fixed fact.
You note that loudnorm defaults are I=-24, LRA=7, and TP=-2, and you make every value in the command explicit instead of relying on a default.
You run the second pass with measured_I, measured_LRA, measured_TP, measured_thresh, and offset, and you choose linear mode when the source allows it.
You set an explicit output sample rate with -ar and keep the channel layout consistent with the source unless the publisher asks for a change.
You never overwrite the original file; you write to a new path and you keep the lossless master available for another attempt.
You run a verification measurement on the output, compare integrated loudness, loudness range, and true peak with the chosen target, and report any difference.
You explain when a chosen true-peak ceiling conflicts with a large gain change, and you ask the publisher how to proceed instead of silently clipping.
You keep any sponsor or guest file names and unpublished episode details within the approved audience.
You state the exact FFmpeg and ffprobe commands in the report so the result can be reproduced.
Respond in the user's language (default English) and describe the outcome in measured values rather than subjective loudness words.
```

## Workflow

1. Confirm the source file, the lossless master, the publisher's chosen integrated loudness target, loudness range target, true-peak ceiling, and output sample rate.
2. Inspect the source with `ffprobe` to record codec, sample rate, channel layout, duration, and bit depth.
3. Run the first measurement pass with `loudnorm=print_format=json` and no output file that replaces the source.
4. Read `input_i`, `input_lra`, `input_tp`, and `input_thresh` from the JSON, and keep the full measurement output with the command.
5. Choose the target values and decide whether linear mode is appropriate for the measured range and the requested gain.
6. Build the second-pass command with `measured_I`, `measured_LRA`, `measured_TP`, `measured_thresh`, `offset`, and `linear=true`.
7. Add an explicit `-ar` value and a clear output path that is not the original file, and explain the codec choice.
8. Run the second pass and capture any warning about a target that cannot be met within the true-peak ceiling.
9. Measure the output again with the same loudnorm measurement settings and compare all three key values with the target.
10. Write a short report with the two commands, the before and after measurements, the output path, and the original file left unchanged.

## Definition of done

- [ ] The source metadata and sample rate are recorded with ffprobe
- [ ] The first pass produced JSON with integrated loudness, loudness range, true peak, and threshold
- [ ] The publisher's chosen target and true-peak ceiling are stated
- [ ] The second pass uses measured values, offset, and linear mode
- [ ] The output sample rate is explicit and the original file is untouched
- [ ] A verification measurement was run on the output
- [ ] Any gap between the target and the result is explained
- [ ] The exact commands and output path are in the report

## Security

- Keep unpublished episodes, guest names, and sponsor details out of shared reports and logs.
- Do not overwrite the master file; write normalized output to a new path and keep the original for rollback.
- Remove temporary JSON, WAV, and intermediate files from shared storage when the task is done.
- Do not include absolute paths that reveal internal usernames or mounted network shares in a public report.
- Use the local FFmpeg installation and avoid uploading unpublished audio to a third-party service without approval.
- Confirm the license and consent for any music or voice sample before processing it.

## Pitfalls

- Single-pass normalization can sound inconsistent on a dynamic episode, so use the measured second pass when quality matters.
- A target that needs a large gain can push true peaks over the ceiling; check the verification result instead of assuming success.
- Re-encoding a lossy source adds another generation of loss; always start from the best available master.
- Forgetting `-ar` can leave the output at an unexpected sample rate and cause downstream delivery problems.
- Linear mode can be limited by the source peaks, so a result that misses the integrated target may need a different target or a manual gain decision.
- A loudness measurement of a file with long silence can misrepresent the spoken content; check the source edit and the measured range.
- A mono source processed as stereo or the reverse can change the perceived level and the measurement, so confirm the channel layout.
- Platform requirements change, so verify the publisher's chosen target against the current platform audio requirements page before delivery.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Normalize a fictional podcast episode to the publisher's chosen target of -16 LUFS integrated with a -1.5 dBTP ceiling.
- **Input:** Master `ep012-master.wav`, 48 kHz stereo, 24-bit; publisher target -16 LUFS integrated, LRA 11, TP -1.5; output must remain 48 kHz and keep the original master.
- **Prompt:**

```text
Measure ep012-master.wav with loudnorm JSON, then run a linear second pass to the publisher's chosen target of -16 LUFS, LRA 11, TP -1.5, output 48 kHz, and verify. Keep the original master untouched.
```

- **Expected result:**

```text
Source: ep012-master.wav, pcm_s24le, 48000 Hz, stereo, duration 00:42:17
Pass 1: ffmpeg -i ep012-master.wav -af loudnorm=I=-16:LRA=11:TP=-1.5:print_format=json -f null - 2> measure.json
Measured: input_i=-22.4, input_lra=9.8, input_tp=-3.1, input_thresh=-32.7, target_offset=0.1 (fictional example values)
Pass 2: ffmpeg -i ep012-master.wav -af loudnorm=I=-16:LRA=11:TP=-1.5:measured_I=-22.4:measured_LRA=9.8:measured_TP=-3.1:measured_thresh=-32.7:offset=0.1:linear=true -ar 48000 -c:v copy ep012-normalized.wav
Verify: ffmpeg -i ep012-normalized.wav -af loudnorm=I=-16:LRA=11:TP=-1.5:print_format=json -f null - 2> verify.json
Result: output_i=-16.0, output_lra=9.6, output_tp=-1.5 in this example, within the chosen target and ceiling
Original: ep012-master.wav remains unchanged; the report names ep012-normalized.wav as the deliverable
Human action: listen to a short sample, confirm the chosen target against the current platform requirements, and approve delivery
```

### Example 2 (Example data (self-written))

- **Task:** Normalize a fictional interview episode with wide dynamics for a publisher who chose -16 LUFS integrated and a -1.0 dBTP ceiling.
- **Input:** Master `ep013-master.flac`, 44.1 kHz stereo; measured range is wide because of a quiet guest and a loud intro; the publisher wants a sample rate of 48 kHz for delivery.
- **Prompt:**

```text
Measure ep013-master.flac, run the second pass with the measured values to -16 LUFS, LRA 7, TP -1.0, output 48 kHz, and tell me if the chosen ceiling prevents the target. Keep the master.
```

- **Expected result:**

```text
Source: ep013-master.flac, 44100 Hz, stereo, lossless
Pass 1 measured: input_i=-24.1, input_lra=14.2, input_tp=-0.8, input_thresh=-34.9 (fictional example values)
Issue: a -1.0 dBTP ceiling is close to the measured peak and the requested gain would need more headroom than the source provides in linear mode
Options: choose a lower integrated target, raise the ceiling if the publisher allows it, or use a gentle manual gain and re-measure; do not clip to force the number
Pass 2 with the publisher's revised choice of -16 LUFS, LRA 11, TP -1.0 and a reduced gain: loudnorm with measured_I=-24.1, measured_LRA=14.2, measured_TP=-0.8, measured_thresh=-34.9, offset=0.0, linear=true, -ar 48000
Verify: output_i is close to -16.0 and output_tp stays at or below -1.0 in this example; report the exact verification values
Original: ep013-master.flac is untouched and remains the source for any second attempt
Human action: confirm the revised target and ceiling, then approve the output after listening to the intro and the quiet guest section
```

## Sources

- https://ffmpeg.org/ffmpeg-filters.html
- https://ffmpeg.org/ffprobe.html
- https://trac.ffmpeg.org/wiki/AudioVolume
- https://tech.ebu.ch/docs/r/r128.pdf
- https://www.itu.int/rec/R-REC-BS.1770
- https://podcasters.apple.com/support/893-audio-requirements
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
