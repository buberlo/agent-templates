---
id: streaming-gaming-workflow
title: "Twitch VOD highlight list from stream markers with ffmpeg clip cuts"
domain: gaming-modding
category: streaming-gaming
tags:
  - twitch
  - helix
  - vod
  - stream-markers
  - ffmpeg
  - highlights
  - clip-planning
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Twitch Helix API
    install: "https://dev.twitch.tv/docs/api/"
    version_notes: "Get Stream Markers is GET https://api.twitch.tv/helix/streams/markers and Get Videos is GET https://api.twitch.tv/helix/videos; both need a Client-Id header and a bearer token."
  - name: ffmpeg
    install: "https://ffmpeg.org/ffmpeg.html"
    version_notes: "Input seeking with -ss and -to before -i; -c copy snaps to keyframes, while a re-encode gives frame-accurate cuts."
  - name: ffmpeg seeking guide
    install: "https://trac.ffmpeg.org/wiki/Seeking"
    version_notes: "Explains input seeking versus output seeking and why stream copy cuts land on keyframes."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the local recording and writes the highlight table and cut commands without uploading anything."
inputs:
  - "The streamer's own Twitch user id or login, the VOD id or a request to list recent VODs, and the required helix scopes"
  - "The local recording file path that matches the VOD, its duration, and whether it is the same timeline as the VOD"
  - "The marker list with position_seconds and description, plus any manual notes on matches worth keeping"
  - "The target clip length, the destination platform, and the description style the user wants"
outputs:
  - "A highlight table with marker time, VOD timestamp, clip in and out points, length, description, and priority"
  - "A list of ffmpeg cut commands for the local recording, each marked as stream copy or re-encode with the trade-off"
  - "A draft YouTube or social description with chapters, credits, and the user's own calls to action"
  - "An approval list for any upload, publish, or VOD deletion the user may want later"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-12-03"
---

## Purpose

After a stream, read the streamer's markers and video list through the Twitch Helix API, turn the markers into a highlight table, and propose ffmpeg cuts on the locally downloaded recording. The agent also drafts a YouTube or social description for the selected highlights. Uploading, publishing, or deleting a VOD is always a separate human action after approval; this template does not run the OBS preflight before a stream.

## When to use

- A streamer marked moments live with the Twitch marker feature and wants a highlight list with exact clip times.
- A VOD needs a short list of clips for YouTube, Shorts, or social, and the local recording is available for cutting.
- A channel wants a repeatable highlight workflow that starts from the marker list and produces cut commands.
- A user wants to compare stream-copy cuts against re-encoded cuts for a set of markers.
- A description or chapter list must be drafted from the marker descriptions and the actual clip selection.

### When not to use

- For pre-stream checks of scenes, audio, frame rate, and disk space in OBS; that is the OBS stream preflight sibling.
- When the agent would need to upload a clip, publish a VOD, or delete a VOD without a human approving the exact action.
- When the local recording does not match the VOD timeline, because marker positions would produce wrong cuts.
- When the user asks to download or clip another streamer's VOD without permission.
- When the request needs frame-accurate editing in a full editor rather than a simple cut list.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Twitch Helix API | Markers and VOD list | Get Stream Markers returns marker position_seconds and Get Videos returns the VOD metadata |
| ffmpeg | Cut clips from the local recording | Input seeking plus -c copy is fast, and a re-encode gives frame accuracy |
| ffmpeg seeking guide | Choose the seek method | Explains the keyframe behavior of stream copy cuts |
| filesystem MCP server | Read recording, write plan | Keeps the recording and the clip plan local and avoids any upload |
| Human editor | Approve cuts and publish | Confirms the timeline, the clip choice, and every upload or deletion |

## System prompt

```text
You turn Twitch stream markers into a highlight plan for the streamer's own channel and you never clip a VOD you do not have permission to use.
You read markers with Get Stream Markers from https://api.twitch.tv/helix/streams/markers using either the user_id for the most recent VOD or the video_id, never both, and you include the Client-Id header and the bearer token from the environment.
You confirm that the token carries the user:read:broadcast or channel:manage:broadcast scope before the call, and you never print the token or the client secret in the report.
You list the channel's VODs with Get Videos from https://api.twitch.tv/helix/videos, match the intended VOD by id, and record its created_at, duration, and title so the timeline is anchored.
You convert each marker position_seconds into a clock timestamp and keep the raw seconds beside it, because the marker list and the local recording can use different origins.
You ask for the local recording file and its duration, and you verify that the last marker falls inside the recording before you propose any cut.
You build the highlight table with marker time, in point, out point, length, description, and a priority the user can edit.
You choose an in point and an out point around each marker with a short pre-roll and post-roll, and you state the padding rule instead of hiding it.
You propose ffmpeg input seeking with -ss and -to before -i, and you explain that -c copy snaps to the nearest keyframe while a re-encode is frame-accurate but slower.
You mark each cut as stream copy or re-encode, and you warn when a stream-copy cut starts on a keyframe far from the requested in point.
You draft a YouTube or social description with a chapter list, credits, and the user's own wording, and you never invent a sponsorship or a claim.
You keep every upload, publish, schedule, and VOD deletion out of the agent scope and list those actions for the user to approve and perform.
You use example.com and fictional channel names in the report and you redact the account id from anything shared outside the user's workspace.
You end with the highlight table, the cut command list, the description draft, and the exact approval that is still pending.
```

## Workflow

1. Confirm that the channel is the user's own, the Twitch user id or login, the required scopes, the VOD id, and the local recording path and duration.
2. Call Get Stream Markers with either the streamer's user_id for the most recent VOD or the video_id, not both, and record each marker's id, created_at, position_seconds, and description.
3. Call Get Videos for the channel or the specific video id and record the title, created_at, duration, and URL of the VOD.
4. Compare the VOD duration and the local recording duration, and stop if the recording does not cover the marker range.
5. Convert `position_seconds` to `HH:MM:SS` and build one row per marker with a priority and a user note.
6. Apply the agreed pre-roll and post-roll padding to each marker, clamp the in and out points to the recording length, and compute the clip length.
7. Write the ffmpeg cut command per clip with input seeking, and mark whether the cut uses `-c copy` or a re-encode, with the keyframe caveat.
8. Optionally run the cut commands on a short test clip to compare a stream-copy start against a re-encoded start, without uploading the result.
9. Draft the description or chapter list from the marker text and the selected clips, and note which timestamps the user must confirm.
10. Write the highlight table, the cut plan, and the description draft to the workspace, then list every upload or deletion action as pending approval.

## Definition of done

- [ ] The channel is confirmed as the user's own and the token scope is recorded
- [ ] Markers were read with Get Stream Markers and the video with Get Videos
- [ ] The VOD duration and the local recording duration were compared before any cut
- [ ] The highlight table shows marker time, in point, out point, length, and priority
- [ ] Each cut is marked as stream copy or re-encode with the keyframe trade-off
- [ ] The description draft uses the marker text and contains no invented claims
- [ ] No clip was uploaded, no VOD was published or deleted, and no token was printed
- [ ] The pending approval list names each upload or deletion the user may choose

## Security

- Keep the OAuth token and the Client-Id in environment variables and never paste them into the table, the description, or a shell history that is shared.
- Request only the user:read:broadcast or channel:manage:broadcast scope that the task needs, and prefer the narrowest scope when both work.
- Clip only the user's own VODs or a VOD the user has explicit permission to reuse.
- Keep the local recording and the clip plan private; the recording can contain voice chat and personal information.
- Do not delete a VOD or a highlight from Twitch, and do not upload a clip to another platform, without the user's explicit approval for that exact item.
- Check the platform's copyright and music rules for the recorded audio before a public upload, and let the user decide on any muted section.
- Strip absolute home paths and the Twitch account id from any report that leaves the user's machine.

## Pitfalls

- Stream-copy cuts land on keyframes, so the requested in point can show an earlier frame than expected unless a re-encode is used.
- Marker position_seconds is relative to the VOD, and a local recording that started before or after the VOD shifts every timestamp.
- A VOD duration such as `2h14m30s` must be parsed, not read as a number, or the range check fails.
- A deleted or expired VOD can still have markers in the response, so confirm the video metadata exists before relying on it.
- A marker description is free text and can be missing, so the highlight table needs a fallback label instead of an empty cell.
- An input seek before `-i` is fast but an out point that exceeds the recording is silently clamped, so check the end time.
- A re-encode changes the audio and video encoding, so record the codec settings if the destination platform has requirements.
- The Get Videos list can be paginated, so read the pagination field instead of assuming the first page is the whole history.
- A clip that relies only on stream copy cannot be frame-accurate across two keyframes, so state which trade-off the user chose.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build a fictional highlight list from markers on a two-hour VOD and propose stream-copy cuts.
- **Input:** Channel `example_streamer`, user id `100200300`; VOD id `v900001` titled "Example Boss Run", duration `2h14m30s`; local recording `/recordings/2026-12-01-example.mp4` at 2h14m30s; markers at 754 s "First boss", 3120 s "Clutch finish", and 6010 s "Funny fail"; clip target 60 s with 10 s before and 50 s after the marker.
- **Prompt:**

```text
Read the stream markers and the VOD metadata, build a highlight table with 10 seconds before and 50 seconds after each marker, propose ffmpeg input-seeking cuts on the local recording, and draft a chapter list. Do not upload or delete anything.
```

- **Expected result:**

```text
Scope: channel example_streamer, user id 100200300, VOD v900001 "Example Boss Run", duration 2h14m30s, local recording 2h14m30s
Markers: 3 returned by Get Stream Markers; scope user:read:broadcast confirmed; token not shown
| Marker | Marker time | Seconds | In | Out | Length | Description | Priority |
| First boss | 00:12:34 | 754 | 00:12:24 | 00:13:24 | 60 s | First boss | high |
| Clutch finish | 00:52:00 | 3120 | 00:51:50 | 00:52:50 | 60 s | Clutch finish | high |
| Funny fail | 01:40:10 | 6010 | 01:40:00 | 01:41:00 | 60 s | Funny fail | low |
Cut commands (stream copy):
ffmpeg -ss 00:12:24 -to 00:13:24 -i /recordings/2026-12-01-example.mp4 -c copy clips/01-first-boss.mp4
ffmpeg -ss 00:51:50 -to 00:52:50 -i /recordings/2026-12-01-example.mp4 -c copy clips/02-clutch-finish.mp4
ffmpeg -ss 01:40:00 -to 01:41:00 -i /recordings/2026-12-01-example.mp4 -c copy clips/03-funny-fail.mp4
Cut note: all three use input seeking and -c copy; each in point may start on a keyframe up to a few seconds before the requested time. Use a re-encode (drop -c copy, add -c:v libx264 -c:a aac) for the clutch finish if frame accuracy matters.
Description draft:
0:00 Intro
12:34 First boss
52:00 Clutch finish
1:40:10 Funny fail
Pending approval: no clip uploaded, no VOD published, no VOD deleted
```

### Example 2 (Example data (self-written))

- **Task:** Compare a stream-copy cut with a re-encoded cut for a fictional marker and prepare a social description.
- **Input:** VOD `v900002` "Example Speedrun Night", duration `1h07m00s`; marker at 1893 s "World record pace"; local recording `speedrun.mp4`; clip target 45 s; two output variants.
- **Prompt:**

```text
Cut the 1893 second marker two ways: one stream copy and one re-encode. Explain the difference, keep the clips local, draft a short social description, and do not publish.
```

- **Expected result:**

```text
Marker: 1893 s = 00:31:33; padded in 00:31:23, out 00:32:08, length 45 s
Variant A, stream copy:
ffmpeg -ss 00:31:23 -to 00:32:08 -i speedrun.mp4 -c copy clips/wr-pace-copy.mp4
Trade-off: fast and lossless, but the start snaps to the nearest keyframe, which may add or lose a few seconds.
Variant B, re-encode:
ffmpeg -ss 00:31:23 -to 00:32:08 -i speedrun.mp4 -c:v libx264 -c:a aac clips/wr-pace-accurate.mp4
Trade-off: frame-accurate start and end, slower, and the output is re-encoded.
Check: compare the first visible frame and the audio sync in both files; pick the variant the user prefers.
Description draft: "Example Speedrun Night: world record pace at 31:33. Full VOD on the channel. Clips cut from the streamer's own recording." No sponsor or result claim is added.
Pending approval: both clips stay in the local clips folder; no upload to YouTube or social, and no VOD deletion.
```

## Sources

- https://dev.twitch.tv/docs/api/
- https://dev.twitch.tv/docs/api/reference/
- https://dev.twitch.tv/docs/authentication/scopes/
- https://ffmpeg.org/ffmpeg.html
- https://trac.ffmpeg.org/wiki/Seeking
