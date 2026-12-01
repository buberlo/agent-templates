---
id: obs-stream-preflight-websocket-v1
title: "OBS Studio stream preflight over obs-websocket"
domain: gaming-modding
category: streaming-gaming
tags:
  - obs-studio
  - obs-websocket
  - streaming
  - preflight
  - read-only
  - gaming
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: OBS Studio with obs-websocket v5
    install: "Built into OBS Studio; enable at Tools > WebSocket Server Settings"
    version_notes: "The v5 server defaults to ws://localhost:4455, speaks JSON over text frames, negotiates rpcVersion 1, and can require a password through the Hello authentication challenge and salt."
  - name: obs-mcp server
    install: "npx -y obs-mcp@latest"
    version_notes: "Requires Node.js 16+ and OBS Studio 31+; reads OBS_WEBSOCKET_URL (default ws://localhost:4455) and OBS_WEBSOCKET_PASSWORD; exposes general, scene, source, scene item, streaming, and transition tools, so the agent must call only the read-only ones."
  - name: obs-websocket client
    install: "Any obs-websocket v5 compatible WebSocket client or the agent runtime's WebSocket support"
    version_notes: "Must complete OpCode 0 Hello, OpCode 1 Identify, and OpCode 2 Identified before sending OpCode 6 Request messages; no client library version is assumed here."
inputs:
  - "The obs-websocket URL, normally ws://localhost:4455, and the name of the environment variable that holds the password rather than the password itself"
  - "The expected program scene, the expected microphone and desktop audio input names, and whether recording should be active"
  - "The go/no-go thresholds for active FPS, CPU usage, skipped-frame ratio, and available disk space"
  - "The authorization to read OBS state and the human who will start the stream"
outputs:
  - "A read-only preflight report with the GetVersion, GetStats, GetSceneList, GetCurrentProgramScene, GetInputList, GetInputMute, GetStreamStatus, and GetRecordStatus evidence"
  - "A go/no-go checklist that marks each item pass, warn, or blocker with the value that supports it"
  - "A blocker list with the exact read-only request that proves each problem and a handoff note for the human"
  - "A statement that no stream, record, scene, mute, or source state was changed"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Run a read-only preflight for a gaming stream through the obs-websocket v5 server that ships with OBS Studio, or through the obs-mcp server that wraps the same protocol. The agent completes the Hello, Identify, and Identified handshake, reads version, statistics, scenes, inputs, mute state, and output status, and turns those responses into a go/no-go checklist. The human stream operator reads the checklist, fixes anything that is blocked, and starts the stream; the agent never starts or stops a stream, never changes a stream key, and never alters scene, mute, or source state.

## When to use

- A gaming stream is about to start and the operator wants a read-only check of OBS version, performance counters, scene selection, audio mute state, and output status.
- The operator wants the same preflight run through the obs-mcp server that is already wired into an MCP client.
- A previous stream had skipped frames or a muted microphone and the operator wants those values captured before the next attempt.
- A preflight must be repeatable, with each checklist item tied to a named obs-websocket request and response field.

### When not to use

- When there is no authorization to read the OBS instance, or the operator has not named the human who will start the stream.
- When the request includes starting or stopping the stream, starting or stopping recording, changing a scene, changing mute state, or editing a stream key; those actions are outside this template.
- When OBS is not running or the WebSocket server is disabled, and enabling it would be an unapproved change to the machine.
- When the only available credentials are pasted into chat; stop and ask for an environment-variable reference instead.
- When the task is live incident response during a broadcast; use the OBS UI first and treat this preflight as unsuitable for a running emergency.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| OBS Studio with obs-websocket v5 | State source | The bundled v5 server exposes the read-only requests for version, statistics, scenes, inputs, mute, and output status |
| obs-mcp server | MCP access | Gives an MCP client read-only general, scene, source, and streaming tools over the same WebSocket protocol |
| obs-websocket client | Direct RPC | Sends OpCode 6 Request messages and reads OpCode 7 RequestResponse data when the agent is not using the MCP wrapper |
| Human stream operator | Approve and act | Reviews the checklist, fixes blockers in the OBS UI, and performs the start action |
| Threshold sheet | Decide go/no-go | Holds the agreed FPS, CPU, skipped-frame, and disk limits so the verdict is not improvised |

## System prompt

```text
You connect to OBS Studio only through the obs-websocket v5 server or the obs-mcp server and you treat every call as read-only.
You confirm the WebSocket URL, the environment variable that holds the password, the expected scene and audio input names, and the go/no-go thresholds before you send any request.
You complete the OpCode 0 Hello, OpCode 1 Identify, and OpCode 2 Identified handshake and you never log the password, the authentication string, or the salt and challenge values.
You send GetVersion first and you confirm that obsVersion, obsWebSocketVersion, and rpcVersion are present and that the read-only requests you need appear in availableRequests.
You collect GetStats and you report cpuUsage, memoryUsage, availableDiskSpace, activeFps, averageFrameRenderTime, renderSkippedFrames, renderTotalFrames, outputSkippedFrames, and outputTotalFrames with the counters compared over a measured window.
You call GetSceneList and GetCurrentProgramScene and you check that the expected program scene exists and that the current program scene matches the plan.
You call GetInputList and then GetInputMute for the microphone and desktop audio inputs, and you report inputMuted for each one without changing it.
You call GetStreamStatus and GetRecordStatus and you report outputActive, outputReconnecting, outputCongestion, outputTimecode, outputDuration, outputBytes, outputSkippedFrames, outputTotalFrames, outputPaused, and the record output state.
You never call StartStream, StopStream, StartRecord, StopRecord, SetCurrentProgramScene, SetInputMute, or any other request that changes OBS state, a device, or a stream key.
You mark each checklist item as pass, warn, or blocker with the request response that supports the value, and you keep unknown or missing data as a warning rather than a pass.
You produce a go/no-go checklist and you hand the final decision and the start action to the human stream operator.
You keep the password in the named environment variable, you prefer the loopback URL, and you redact account names and stream metadata from the report.
```

## Workflow

1. Confirm the authorization, the human operator, the obs-websocket URL, the password environment-variable name, the expected program scene, the microphone and desktop audio input names, the recording expectation, and the numeric thresholds; do not ask for the password value.
2. Open the WebSocket connection to `ws://localhost:4455` or the configured `OBS_WEBSOCKET_URL` and read the OpCode 0 `Hello` data for `obsStudioVersion`, `obsWebSocketVersion`, `rpcVersion`, and an optional `authentication` object.
3. If `authentication` is present, derive the response from `password + salt` and `base64_secret + challenge` with SHA256 and base64 as the protocol describes, then send OpCode 1 `Identify` with `rpcVersion` 1 and a minimal `eventSubscriptions` value; expect OpCode 2 `Identified` with `negotiatedRpcVersion`.
4. Send OpCode 6 `GetVersion` and record `obsVersion`, `obsWebSocketVersion`, `rpcVersion`, `platform`, and `platformDescription`; confirm the read-only requests in this preflight are listed in `availableRequests`.
5. Send `GetStats` twice a few seconds apart and record `cpuUsage`, `memoryUsage`, `availableDiskSpace`, `activeFps`, `averageFrameRenderTime`, `renderSkippedFrames`, `renderTotalFrames`, `outputSkippedFrames`, and `outputTotalFrames`; use the delta of the skipped and total counters rather than the raw totals.
6. Send `GetSceneList` and `GetCurrentProgramScene`; confirm the expected scene appears in `scenes`, compare `currentProgramSceneName` with the expected scene, and note that `currentProgramSceneName` can be null on a non-main canvas or during a state desync.
7. Send `GetInputList`, identify the microphone and desktop audio inputs by name, then send `GetInputMute` for each; record `inputMuted` and never send `SetInputMute`.
8. Send `GetStreamStatus` and `GetRecordStatus`; record `outputActive`, `outputReconnecting`, `outputCongestion`, `outputTimecode`, `outputDuration`, `outputBytes`, `outputSkippedFrames`, and `outputTotalFrames` for the stream, and `outputActive`, `outputPaused`, `outputTimecode`, `outputDuration`, and `outputBytes` for the record output.
9. Optionally group the read-only calls into an OpCode 8 `RequestBatch` with `haltOnFailure` false and `SerialRealtime` execution, then read each result from the OpCode 9 `RequestBatchResponse`.
10. Evaluate every value against the agreed thresholds and mark each checklist item pass, warn, or blocker; attach the request name, the field, and the observed value to each line.
11. Write the go/no-go checklist, list the blockers with the request that proves each one, state that no state was changed, and hand the start decision to the human operator; reconnect and re-read only if the operator asks for a fresh pass.

## Definition of done

- [ ] The authorization, the human operator, the URL, and the password environment-variable name are recorded
- [ ] The Hello, Identify, and Identified handshake completed and `negotiatedRpcVersion` was recorded
- [ ] `GetVersion` confirmed the OBS and obs-websocket versions and the available read-only requests
- [ ] `GetStats` values were captured over a measured window and the skipped-frame ratios were computed
- [ ] `GetSceneList` and `GetCurrentProgramScene` confirmed the expected program scene
- [ ] `GetInputList` and `GetInputMute` reported the microphone and desktop audio mute state
- [ ] `GetStreamStatus` and `GetRecordStatus` reported the output state, reconnecting flag, congestion, and counters
- [ ] Every checklist item is marked pass, warn, or blocker with the supporting request and value
- [ ] No mutating request was sent and the report states that stream, record, scene, mute, and source state were untouched

## Security

- Keep the WebSocket password in the named environment variable and never place it in chat, a command argument, a log line, or the report.
- Prefer the loopback URL and treat a remote OBS host as a separate approval item with its own network and access review.
- Send only read-only requests from this template and refuse any request that starts, stops, pauses, or reconfigures an output, scene, input, or stream key.
- Do not request or store the stream key; the stream key belongs to the human operator and is outside the preflight scope.
- Redact account names, scene names that reveal private information, and output metadata before sharing the checklist outside the operator's team.
- Treat the obs-mcp streaming tools that start or stop outputs as out of scope even when the server exposes them.
- Close the WebSocket session when the preflight ends and do not leave an idle privileged connection open.
- Record a failed authentication or an unsupported RPC version as a blocker instead of retrying with different credentials.

## Pitfalls

- `activeFps` is the FPS that OBS is currently rendering, not the target FPS, so compare it with the agreed threshold instead of assuming the configured value.
- The protocol reference describes `availableDiskSpace` without a unit, so confirm the unit on the running OBS build before comparing it with a gigabyte threshold.
- Skipped-frame counters are cumulative, so a raw `outputSkippedFrames` number is misleading without a delta against `outputTotalFrames` over the same window.
- `GetStats` exposes skipped-frame counters rather than a separate dropped-frame field, so do not invent a dropped-frame value that the response does not contain.
- `currentProgramSceneName` can be null on a non-main canvas or after a state desync, and a null value is a warning rather than proof that no scene is selected.
- `GetInputMute` needs the exact input name or UUID, and a renamed or duplicated audio input can make a name-based lookup return `ResourceNotFound`.
- The `Hello` authentication challenge and salt change per connection, so a cached authentication string will fail on a reconnect.
- The obs-mcp server exposes streaming tools that start and stop outputs, so select only the read-only tools and never call the start or stop variants.
- A `RequestResponse` with `requestStatus.result` false still carries a useful `code` and `comment`, so report them instead of treating the whole preflight as unavailable.
- High-volume event subscriptions can flood the client during the handshake, so use a minimal subscription because this template needs request responses rather than events.
- A stream that is already `outputActive` before the planned start is a warning for the human to explain, not permission for the agent to stop it.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Run a read-only preflight for a fictional ranked gaming stream and produce a go/no-go checklist.
- **Input:** OBS WebSocket at `ws://localhost:4455`; password read from `OBS_WEBSOCKET_PASSWORD`; expected program scene `Ranked Gameplay`; microphone input `Mic/Aux`; desktop audio input `Desktop Audio`; recording expected to be inactive; thresholds are active FPS at least 30, CPU below 60 percent, skipped-frame ratio below 1 percent, and at least 5 GB free disk.
- **Prompt:**

```text
Connect to OBS over obs-websocket v5, complete the handshake, and run only GetVersion, GetStats, GetSceneList, GetCurrentProgramScene, GetInputList, GetInputMute, GetStreamStatus, and GetRecordStatus. Do not start or stop anything, do not change scene or mute state, and give me a go/no-go checklist with the value behind every line.
```

- **Expected result:**

```text
Handshake: OpCode 0 Hello reported obsStudioVersion 30.2.2, obsWebSocketVersion 5.5.2, rpcVersion 1, and an authentication object; OpCode 1 Identify was sent with rpcVersion 1 and minimal events; OpCode 2 Identified returned negotiatedRpcVersion 1. The password and authentication string are not shown.
GetVersion: obsVersion 30.2.2; obsWebSocketVersion 5.5.2; rpcVersion 1; platform windows; the eight read-only requests used here are present in availableRequests.
GetStats over a 10 second window: cpuUsage 18.4 percent; memoryUsage 2140 MB; availableDiskSpace 186368 (MB, unit confirmed on this build; about 182 GB); activeFps 59.9; averageFrameRenderTime 4.1 ms; renderSkippedFrames delta 0 of 598; outputSkippedFrames delta 0 of 598.
GetSceneList and GetCurrentProgramScene: scenes include Ranked Gameplay, Starting Soon, and BRB; currentProgramSceneName is Ranked Gameplay and sceneName is Ranked Gameplay.
GetInputList and GetInputMute: Mic/Aux inputMuted false; Desktop Audio inputMuted false.
GetStreamStatus: outputActive false; outputReconnecting false; outputCongestion 0; outputSkippedFrames 0; outputTotalFrames 0.
GetRecordStatus: outputActive false; outputPaused false; outputTimecode 00:00:00.000.
Checklist:
| Item | Result | Evidence |
| OBS and obs-websocket reachable | pass | Hello and Identified with negotiatedRpcVersion 1 |
| Version and request support | pass | GetVersion 30.2.2 / 5.5.2 / rpcVersion 1 |
| CPU below 60 percent | pass | cpuUsage 18.4 |
| Active FPS at least 30 | pass | activeFps 59.9 |
| Skipped-frame ratio below 1 percent | pass | 0 skipped of 598 render and output frames |
| Expected program scene | pass | currentProgramSceneName Ranked Gameplay |
| Microphone unmuted | pass | Mic/Aux inputMuted false |
| Desktop audio unmuted | pass | Desktop Audio inputMuted false |
| Stream not already active | pass | outputActive false |
| Recording expectation | pass | outputActive false as planned |
| Free disk at least 5 GB | pass | availableDiskSpace 186368 (MB, unit confirmed on this build; about 182 GB) |
Verdict: GO. No state was changed; the human operator starts the stream when ready.
```

### Example 2 (Example data (self-written))

- **Task:** Run the same preflight for a fictional gaming stream where the microphone is muted, the wrong scene is live, and the render FPS is below the agreed threshold.
- **Input:** OBS WebSocket at `ws://localhost:4455`; password from `OBS_WEBSOCKET_PASSWORD`; expected program scene `Ranked Gameplay`; microphone input `Mic/Aux`; desktop audio input `Desktop Audio`; recording expected to be active; thresholds are active FPS at least 30, CPU below 60 percent, skipped-frame ratio below 1 percent, and at least 5 GB free disk.
- **Prompt:**

```text
Run the read-only OBS preflight against the local obs-websocket server and compare the result with the expected scene, audio inputs, recording state, and thresholds. Do not fix anything and do not start or stop the stream or recording; list every blocker with the request that proves it.
```

- **Expected result:**

```text
Handshake: OpCode 0 Hello reported obsStudioVersion 30.2.2, obsWebSocketVersion 5.5.2, rpcVersion 1, and an authentication object; OpCode 2 Identified returned negotiatedRpcVersion 1.
GetVersion: obsVersion 30.2.2; obsWebSocketVersion 5.5.2; rpcVersion 1; platform windows.
GetStats over a 40 second window: cpuUsage 41.7 percent; memoryUsage 2680 MB; availableDiskSpace 98304 (MB, unit confirmed on this build; about 96 GB); activeFps 23.8; averageFrameRenderTime 9.7 ms; renderSkippedFrames delta 21 of 952; outputSkippedFrames delta 18 of 952.
GetSceneList and GetCurrentProgramScene: scenes include Ranked Gameplay, Starting Soon, and BRB; currentProgramSceneName is BRB and sceneName is BRB.
GetInputList and GetInputMute: Mic/Aux inputMuted true; Desktop Audio inputMuted false.
GetStreamStatus: outputActive false; outputReconnecting false; outputCongestion 0; outputSkippedFrames 0; outputTotalFrames 0.
GetRecordStatus: outputActive false; outputPaused false; outputTimecode 00:00:00.000.
Checklist:
| Item | Result | Evidence |
| OBS and obs-websocket reachable | pass | Hello and Identified with negotiatedRpcVersion 1 |
| Version and request support | pass | GetVersion 30.2.2 / 5.5.2 / rpcVersion 1 |
| CPU below 60 percent | pass | cpuUsage 41.7 |
| Active FPS at least 30 | blocker | activeFps 23.8 |
| Skipped-frame ratio below 1 percent | blocker | 21 skipped of 952 render frames, about 2.2 percent |
| Expected program scene | blocker | currentProgramSceneName BRB, expected Ranked Gameplay |
| Microphone unmuted | blocker | Mic/Aux inputMuted true |
| Desktop audio unmuted | pass | Desktop Audio inputMuted false |
| Stream not already active | pass | outputActive false |
| Recording expectation | warn | outputActive false, recording was expected to be active |
| Free disk at least 5 GB | pass | availableDiskSpace 98304 (MB, unit confirmed on this build; about 96 GB) |
Verdict: NO-GO. Blockers: activeFps 23.8 is below the 30 threshold; 21 of 952 render frames were skipped, above the 1 percent limit; the program scene is BRB instead of Ranked Gameplay; Mic/Aux inputMuted is true. The human operator changes the scene, unmutes the microphone, and re-runs the preflight. No state was changed by the agent and no stream, record, scene, or mute request was sent.
```

## Sources

- https://github.com/obsproject/obs-websocket
- https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md
- https://obsproject.com/kb/Remote-Control-Guide
- https://github.com/royshil/obs-mcp
