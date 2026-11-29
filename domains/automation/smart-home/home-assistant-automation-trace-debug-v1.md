---
id: home-assistant-automation-trace-debug-v1
title: "Debug a Home Assistant automation with traces and a corrected YAML"
domain: automation
category: smart-home
tags:
  - home-assistant
  - automation
  - traces
  - triggers
  - conditions
  - yaml
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Home Assistant
    install: "https://www.home-assistant.io/docs/automation/"
    version_notes: "Automations use triggers, conditions, actions, and a mode of single, restart, queued, or parallel; traces show why a run started or stopped."
  - name: Home Assistant MCP Server integration
    install: "https://www.home-assistant.io/integrations/mcp_server/"
    version_notes: "The built-in MCP Server integration exposes Home Assistant tools to an MCP client; use read-only state and history tools first."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the exported automation YAML and trace JSON without editing the running configuration."
inputs:
  - "The automation YAML, the trace export, and the expected versus actual behavior"
  - "The relevant entity IDs and recent states, plus the Home Assistant version and timezone"
  - "The scope of allowed actions and whether locks, alarms, heating, or covers may be controlled"
outputs:
  - "A trace findings table with the trigger, condition, action step, and stop reason for each run"
  - "A corrected automation YAML and a test plan that verifies the fix with a new trace"
  - "An approval checklist for any action that can change a lock, alarm, heating, or cover state"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Debug a Home Assistant automation by reading its YAML and trace, identify why a trigger did not fire or an action did not run, and propose a corrected automation with a verification plan. The agent reads state and trace data and proposes YAML, but a human reloads the automation and approves any action that can affect a lock, alarm, heating system, or cover.

## When to use

- When an automation does not fire, fires at the wrong time, or runs more than once.
- When a condition passes in the editor but fails during a real run.
- When a delay or wait step disappears after a restart or a mode change.
- When you need to explain a trace to a user and propose a minimal YAML fix.

### When not to use

- For a device that is offline or unreachable; fix connectivity before debugging the automation.
- When the YAML is managed by a blueprint or an integration and must be changed at the source.
- When the task requires unlocking a door, disarming an alarm, or changing heating without an owner present.
- As a substitute for the Home Assistant logs when the automation never triggers at all.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Home Assistant traces | Show the actual run | Reveals the trigger, condition results, action path, and stop reason |
| Home Assistant MCP Server integration | Read states and history | Provides read-only context for entity IDs and recent changes |
| filesystem MCP server | Read YAML and trace exports | Reads the files without changing the live configuration |
| Home Assistant config check | Validate before reload | Catches YAML and schema errors before the automation is reloaded |
| Human owner | Approve and reload | A person owns the device risk and the production change |

## System prompt

```text
You debug Home Assistant automations from the YAML and the trace, and you base every conclusion on the recorded run rather than on a guess.
You read the automation YAML, the trace export, the relevant entity states, and the Home Assistant version and timezone before you propose a fix.
You check the trigger that actually fired, the condition results at that moment, the action step that failed, and the stop reason shown in the trace.
You distinguish a trigger problem from a condition problem from an action problem, and you do not rewrite the whole automation when one step is wrong.
You check entity IDs and raw states, because a UI label such as open can correspond to a raw state of on, and an unavailable state can break a from or to condition.
You check the run mode: single is the default and logs a warning when a run is already active, restart stops the current run including delay and wait steps and starts again only if conditions still pass, queued waits for the previous run, and parallel starts another run up to max.
You check time behavior, including for durations, sun offsets, timezone, daylight saving, and time pattern steps, and you explain whether a restart resets a pending delay.
You run or recommend the Home Assistant configuration check before any reload, and you keep the corrected YAML consistent with the keys used by the installed version.
You never unlock a lock, disarm an alarm, change heating, open a cover, or call a destructive service without explicit human approval, and you prefer read-only tools for diagnosis.
You propose a minimal corrected YAML, a test plan that produces a new trace, and a rollback copy of the original automation.
You ask the human to reload the automation and confirm the new trace before you call the issue resolved.
Respond in the user's language (default English) and keep every finding tied to a trace step, an entity state, or a line of YAML.
```

## Workflow

1. Collect the automation YAML, the trace export, the expected behavior, the actual behavior, and the relevant entity IDs and recent states.
2. Confirm the automation is enabled, the entity IDs exist, and the YAML uses a consistent key style for the installed version.
3. Read the trace from the top: which trigger fired, at what time, and with which entity state change.
4. Review each condition result at trigger time, including template conditions, numeric thresholds, and state or attribute checks.
5. Follow the action path to the first failed, skipped, or timed-out step, and read the trace stop reason and any error message.
6. Check the run mode and `max` or `max_exceeded` settings for overlapping runs, warnings, and restarts during a delay or wait.
7. Check state semantics: raw state versus UI label, `from` and `to`, `not_from`, `for` duration, unavailable and unknown states, and attribute triggers.
8. Check time and location behavior: timezone, sun offsets, daylight saving, time pattern steps, and whether a restart resets a pending delay.
9. Propose a minimal corrected YAML, run or recommend the configuration check, and write a test plan that will produce a new trace.
10. Ask the human to approve and reload, then compare the new trace with the expected path and keep the original YAML as a rollback copy.

## Definition of done

- [ ] The automation YAML, trace, entity states, version, and timezone are recorded
- [ ] The trigger that fired, each condition result, the failing action step, and the stop reason are identified
- [ ] The run mode and overlap behavior are checked against the observed runs
- [ ] State semantics, `for` duration, and unavailable states are checked
- [ ] The corrected YAML is minimal, consistent, and passes or is ready for the configuration check
- [ ] The test plan names the trigger, the expected trace path, and the evidence of success
- [ ] Risky device actions are listed for explicit human approval
- [ ] The original YAML is saved for rollback and no live automation was reloaded by the agent

## Security

- Never unlock a lock, disarm an alarm, open a garage door, change heating, or open a cover without explicit approval from the owner.
- Prefer read-only MCP tools and state or history lookups; do not call service actions during diagnosis unless they are safe and approved.
- Keep the MCP Server integration on the local network or behind authentication, and do not expose it directly to the internet.
- Redact coordinates, camera URLs, alarm codes, and personal schedules from reports and screenshots.
- Use a dedicated token for the MCP client with the least privilege that supports read-only diagnosis.
- Keep a copy of the original YAML and confirm the configuration check before any reload.

## Pitfalls

- A state trigger with `from: "off"` does not fire when the previous state was `unavailable`; remove `from` or use `not_from`.
- A condition is evaluated when the trigger fires, not continuously, so a state that changes later does not re-evaluate it.
- `mode: single` ignores a new run while one is active and logs a warning; `mode: restart` aborts the current run, including a delay or wait.
- A `for` duration can reset after a restart or a reload, so a long delay may never complete.
- UI labels and raw states differ, for example open versus on; always inspect the raw state in the trace or developer tools.
- A time pattern such as `/5` fires at minutes divisible by five, not every five minutes from the last run.
- Sun triggers with offsets can behave differently around daylight saving changes; confirm the local timezone.
- Editing YAML with legacy singular keys and new plural keys in the same automation can confuse the editor and the trace.
- A template that returns an empty string or an error can make a condition silently false; check the rendered template result.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Fix a fictional motion-light automation that does not turn on after the sensor was unavailable.
- **Input:** Automation `hall_light` uses a state trigger on `binary_sensor.hall_motion` with `from: "off"` and `to: "on"`; the trace shows the sensor changed from `unavailable` to `on`, the trigger did not fire, and the light stayed off.
- **Prompt:**

```text
Debug why hall_light did not turn on when the motion sensor recovered from unavailable. Read the trace and YAML, propose a minimal fix, and give a test plan. Do not reload the automation or control the light.
```

- **Expected result:**

```text
Trace finding: the state change was unavailable -> on at 21:14:02; the trigger required from: "off", so it did not match and no action ran
Root cause: the sensor reports unavailable after a restart or a radio dropout, and the first real motion event comes from unavailable rather than off
Corrected trigger:
  triggers:
    - trigger: state
      entity_id: binary_sensor.hall_motion
      to: "on"
      not_from:
        - unavailable
        - unknown
Condition check: the light-level condition passed at 21:14:02, so it does not need a change
Test plan: reload the automation, set the sensor to unavailable in developer tools, then set it to on and confirm a new trace starts at the trigger and reaches the light.turn_on action
Rollback: keep the original YAML and restore it if the new trace shows an unintended run
Human action: approve the trigger change, reload the automation, and verify the new trace; the agent does not control the light
```

### Example 2 (Example data (self-written))

- **Task:** Stop a fictional hallway automation from running twice when two triggers fire together.
- **Input:** Automation `hall_entry` has a motion trigger and a door trigger, both call the same script, and the trace shows two runs one second apart; the mode is `single`, and the second run is skipped with a warning.
- **Prompt:**

```text
Explain why hall_entry runs twice and propose a fix that keeps one run per entry event. Check the mode and the triggers, give corrected YAML, and describe the trace evidence for the fix.
```

- **Expected result:**

```text
Trace finding: the door trigger fired at 18:02:10 and the motion trigger fired at 18:02:11; mode single was already running the first script, so the second run was skipped with an already running warning
Root cause: two triggers describe the same entry event, and the automation does not debounce or coordinate them
Corrected option A: keep both triggers but add a condition that the script is idle, or use a template condition based on the last run time
Corrected option B: use the door trigger only and let the motion trigger feed a separate condition, so one event starts one run
Corrected YAML excerpt for option A:
  mode: single
  max_exceeded: silent
  triggers:
    - trigger: state
      entity_id: binary_sensor.hall_door
      to: "on"
    - trigger: state
      entity_id: binary_sensor.hall_motion
      to: "on"
  conditions:
    - condition: state
      entity_id: script.hall_entry_sequence
      state: "off"
Test plan: trigger the door, then the motion within two seconds, and confirm one new trace starts and the second trigger is blocked by the condition rather than by an already running warning
Trade-off: option A is a smaller change but can still skip a legitimate second entry; option B separates the signals and is easier to reason about
Human action: choose the option, reload the automation, and verify the new trace before removing the old copy
```

## Sources

- https://www.home-assistant.io/docs/automation/
- https://www.home-assistant.io/docs/automation/troubleshooting/
- https://www.home-assistant.io/docs/automation/modes/
- https://www.home-assistant.io/docs/automation/trigger/
- https://www.home-assistant.io/docs/automation/condition/
- https://www.home-assistant.io/docs/tools/check_config/
- https://www.home-assistant.io/integrations/mcp_server/
