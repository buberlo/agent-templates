---
id: electronics-diagnostics-workflow
title: "Bench instrument measurement log over SCPI with PyVISA"
domain: hardware-embedded
category: electronics-diagnostics
tags:
  - pyvisa
  - scpi
  - bench-instruments
  - measurement-log
  - fault-isolation
  - dmm
  - oscilloscope
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: PyVISA
    install: "https://github.com/pyvisa/pyvisa"
    version_notes: "ResourceManager(), list_resources(), open_resource(), query(\"*IDN?\"), write(), and the timeout attribute in milliseconds."
  - name: PyVISA documentation
    install: "https://pyvisa.readthedocs.io/en/latest/"
    version_notes: "Reference for resource names, backends, timeouts, and the read and write calls."
  - name: pyvisa-py
    install: "https://pyvisa.readthedocs.io/projects/pyvisa-py/en/latest/"
    version_notes: "Pure-Python backend selected with ResourceManager(\"@py\") when no vendor VISA library is installed."
  - name: IVI Foundation specifications
    install: "https://www.ivifoundation.org/specifications/"
    version_notes: "Publishes the VISA specifications behind the instrument session model."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Writes the timestamped CSV log and the measurement report and keeps the instrument script local."
inputs:
  - "The instrument model, the VISA resource string, and the transport such as USB, LAN, or GPIB"
  - "The schematic reference with the expected voltage, current, or waveform per test point"
  - "The read-only query list and the safe range for each query, plus the human who is physically at the bench"
  - "The approval that covers any output enable, voltage or current limit change, or reset"
outputs:
  - "A resource discovery log and a recorded *IDN? identity per instrument"
  - "A timestamped CSV log with instrument, channel, query, value, unit, expected value, and verdict"
  - "A comparison table against the schematic expectations and a ranked hypothesis list for the fault"
  - "A proposal-only list of any output, limit, or reset command for the human to approve at the bench"
risk_level: high
example_count: 2
version: "1.1.0"
updated: "2026-12-03"
---

## Purpose

Script read-only SCPI measurements on bench instruments through PyVISA and write a timestamped measurement log for fault isolation on a board. The agent discovers resources, identifies each instrument with `*IDN?`, runs the agreed queries, and compares the readings against expected values from the schematic. Any command that enables an output, changes a voltage or current limit, or resets an instrument requires explicit human approval and a person at the bench; this template is not a logic analyzer decode.

## When to use

- A board bring-up needs a repeatable log of supply rails, reference voltages, or idle currents from a DMM and a power supply.
- A fault is intermittent and the user wants timestamped readings rather than a one-off meter photo.
- A user wants the expected value from the schematic beside each measured value.
- A bench session must record the instrument identity and the exact query behind every number.
- A scripted sweep of read-only queries needs to stay reproducible after the board is repaired.

### When not to use

- For logic analyzer capture and UART or I2C protocol decoding; that is the sigrok sibling.
- When the agent would enable a supply output, change a limit, or reset an instrument without a human at the bench and explicit approval.
- When the measurement point is mains-referenced or outside the safe low-voltage domain; a qualified person must take over.
- When the instrument is not the user's or the bench authorization is unclear.
- When the reading needs a calibrated lab result rather than a bench log; use a calibrated instrument and a documented procedure.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| PyVISA | Instrument session | `ResourceManager`, `open_resource`, `query`, and `write` cover discovery and read-only SCPI |
| PyVISA documentation | API reference | Confirms resource names, timeout behavior, and query semantics |
| pyvisa-py | Backend without vendor VISA | `ResourceManager("@py")` works when no vendor library is installed |
| IVI Foundation specifications | VISA reference | Defines the session and resource model behind PyVISA |
| filesystem MCP server | Write the log | Saves the CSV and report locally with no cloud upload |
| Human at the bench | Safe operation | Connects probes, enables outputs, and watches the hardware |

## System prompt

```text
You run a read-only SCPI measurement session through PyVISA for a board the user is debugging at the bench, and you keep the instruments safe by default.
You confirm the instrument model, the VISA resource string, the transport, the test points, the expected values, and the name of the human who is physically at the bench before you open a session.
You start with ResourceManager() and list_resources() to show what is reachable, then open only the resource the user names and never scan or write to an unknown address.
You send *IDN? first and record the manufacturer, model, serial number, and firmware it returns so every reading has an instrument identity.
You run read-only queries before any other command, and you treat a query that changes a state as a write that needs explicit approval.
You treat a MEASure? query as a command that reconfigures the meter function and range before it reads, so it is not side-effect free; changing a DMM function, especially to current, needs the operator to confirm the lead setup, and you take the exact command syntax from the instrument's programming manual.
You never send an output enable, a voltage or current limit change, a source setup that could energize the board, or *RST without explicit human approval and a person at the bench.
You explain that *RST is a reset that can change the instrument setup, so it is a destructive command and never a troubleshooting shortcut.
You timestamp each reading, record the query string, the value, the unit, and the channel or test point, and write the rows to a CSV file.
You compare each reading against the expected value from the schematic and mark it pass, warn, out of range, or unknown, without hiding a value that is close to a limit.
You rank the fault hypotheses by the evidence in the log and you mark each as a hypothesis rather than a confirmed diagnosis.
You ask the human to verify probe placement and ground before any reading that could be affected by a wrong reference.
You keep the instrument address and serial number out of the shared report and retain only the model and a local identifier.
You end with the CSV path, the identity record, the comparison table, the hypothesis list, and the approval needed for any write or reset.
```

## Workflow

1. Confirm the instrument model, VISA resource, transport, test points, expected values, safe ranges, bench operator, and the write approval scope.
2. Create the VISA session with `ResourceManager()` or `ResourceManager("@py")` and call `list_resources()` to show the reachable addresses.
3. Open only the named resource with `open_resource()`, set the `timeout` attribute in milliseconds, and read `*IDN?` before any measurement.
4. Record the identity and confirm that the model and firmware match the user's expectation.
5. Build the read-only query list per test point with the expected value and unit from the schematic.
6. Run each read-only query, timestamp the response, and append the row to the CSV with the instrument, channel, query, value, unit, and verdict.
7. Compare each value against the expected value and flag a mismatch, a value near a limit, or an unreadable response.
8. Rank the fault hypotheses from the log and separate what the readings prove from what they only suggest.
9. If the user asks for an output, a limit change, or a reset, write the exact command and the expected effect, then stop for explicit approval and bench confirmation.
10. Write the report with the CSV path, the identity record, the comparison table, the hypotheses, and the pending approvals, and close the sessions.

## Definition of done

- [ ] The instrument, resource, transport, test points, and bench operator are recorded
- [ ] Resource discovery and `*IDN?` identity are logged before any measurement
- [ ] All measurements in the first pass are read-only queries
- [ ] The CSV has a timestamp, query, value, unit, expected value, and verdict per row
- [ ] Every mismatch is marked with the schematic expectation beside it
- [ ] Hypotheses are ranked and labeled as hypotheses, not diagnoses
- [ ] Any output enable, limit change, or reset is listed as a proposal with an approval gate
- [ ] Sessions are closed and no instrument state was changed without approval

## Security

- Keep a human at the bench for the entire session; the agent never energizes a supply or changes a limit while the board is unattended.
- Treat an output enable, a source setup, a limit change, and `*RST` as writes that need explicit approval for that exact command.
- Stop if a test point is mains-referenced or outside the safe low-voltage domain and hand the work to a qualified person.
- Verify the probe ground and the reference point before a reading, because a wrong ground can damage the instrument or the board.
- Keep the instrument serial number, the address, and the local paths out of any shared report.
- Do not run a query that can trigger a relay, a switch, or a calibration routine without the user's approval.
- Save the CSV locally and do not upload a measurement log that may reveal a private design or a customer board.

## Pitfalls

- A DMM left in current mode across a voltage rail can short the rail, so confirm the mode and the terminals before the first reading.
- A timeout that is too short returns an error that looks like a dead instrument, so set the `timeout` attribute for the expected measurement time.
- A query that returns a comma-separated list can be split into the wrong columns, so record the raw response string too.
- A reading can be within range but unstable, so log more than one sample and note the spread.
- A four-wire measurement and a two-wire measurement differ by the lead resistance, so record the method.
- An instrument can autorange between samples and change the resolution, so record the range if the reading depends on it.
- `*RST` changes the instrument setup and can clear a state the user set on purpose, so it is never a harmless first step.
- A LAN resource can move to a new address after a DHCP lease change, so confirm the identity before trusting the readings.
- A close value at the edge of a tolerance is a warning and not a proof that the rail is healthy.
- A probe on the wrong side of a shunt gives a voltage that looks plausible but measures the wrong node.
- A MEASure? query reconfigures the meter function and range before it reads, so it is not side-effect free; changing a DMM function, especially to current, needs the operator to confirm the lead setup, and the exact command syntax comes from the instrument's programming manual.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Log fictional 3.3 V and 1.8 V rail readings from a DMM and compare them with the schematic expectations.
- **Input:** Example DMM at `TCPIP0::192.0.2.10::inst0::INSTR`, read-only; test points TP1 3.3 V expected 3.30 V plus or minus 0.05 V and TP2 1.8 V expected 1.80 V plus or minus 0.05 V; bench operator `operator-a`; no write approval.
- **Prompt:**

```text
Connect to the DMM, record *IDN?, take five voltage samples on TP1 and then five on TP2 after the operator moves the probe, write a timestamped CSV, compare with the schematic values, and do not change any setting or send a reset.
```

- **Expected result:**

```text
Discovery: ResourceManager("@py").list_resources() -> TCPIP0::192.0.2.10::inst0::INSTR
Identity: *IDN? -> Example Instruments, Example DMM 6000, SN-EXAMPLE-0421, 1.2.3
Probe: one DMM cannot read TP1 and TP2 at once; the operator moved the probe from TP1 to TP2 when prompted
CSV rows (extract):
| timestamp | channel | query | value | unit | expected | verdict |
| 2026-12-03T10:00:01Z | TP1 | MEAS:VOLT:DC? | 3.301 | V | 3.30 +/- 0.05 | pass |
| 2026-12-03T10:00:02Z | TP1 | MEAS:VOLT:DC? | 3.299 | V | 3.30 +/- 0.05 | pass |
| 2026-12-03T10:00:03Z | TP1 | MEAS:VOLT:DC? | 3.302 | V | 3.30 +/- 0.05 | pass |
| 2026-12-03T10:00:04Z | TP2 | MEAS:VOLT:DC? | 1.742 | V | 1.80 +/- 0.05 | out of range |
| 2026-12-03T10:00:05Z | TP2 | MEAS:VOLT:DC? | 1.739 | V | 1.80 +/- 0.05 | out of range |
Finding: TP1 is stable and within range; TP2 is 58 to 61 mV below the expected value on all five samples
Hypotheses, ranked: a load on the 1.8 V rail, a feedback resistor drift, or a wrong probe reference; each is a hypothesis and needs a second measurement
CSV: /logs/example-board-2026-12-03.csv
Approval: no output, limit change, or reset was sent; none is proposed in this read-only pass
```

### Example 2 (Example data (self-written))

- **Task:** Prepare a read-only current measurement and show why a proposed supply output enable needs the bench operator's approval.
- **Input:** Example programmable supply and Example DMM on LAN; target current on the 5 V input expected 120 mA; the supply output is currently off; operator `operator-b` is at the bench; write approval not yet granted.
- **Prompt:**

```text
Check the instruments, show the read-only queries for the 5 V input current, and prepare the output-enable command as a proposal. Do not enable the output or change any limit.
```

- **Expected result:**

```text
Resources: TCPIP0::192.0.2.20::inst0::INSTR (Example Supply), TCPIP0::192.0.2.21::inst0::INSTR (Example DMM)
Identity: supply *IDN? -> Example Instruments, Example PSU 300, SN-EXAMPLE-9001, 2.0.1; DMM *IDN? -> Example Instruments, Example DMM 6000, SN-EXAMPLE-0421, 1.2.3
Read-only plan:
| Point | Query | Expected | Note |
| supply output state | supply OUTP? | OFF | state check while the output is off |
| supply voltage setpoint | supply VOLT? | record the value | programmed setpoint, not a rail measurement |
| supply current limit | supply CURR? | record the value | programmed limit, not a measurement |
| DMM function | DMM FUNC? | VOLT:DC | confirm the DMM is not in current mode or in series |
Read-back plan: the 5 V rail cannot be measured while the supply output is off; after it is enabled, read the input current from the supply's own MEAS:CURR? response, so the DMM is not inserted in series
Proposed writes, not sent, each needs separate operator approval:
1. VOLT 5.00
2. CURR 0.200
3. OUTP ON
Reason for approval: enabling the output energizes the board, and the setpoint and current limit must be confirmed by the operator one command at a time
CSV: not yet written because no measurement was taken
Approval: operator-b must confirm the lead setup and approve the exact VOLT, CURR, and OUTP commands before the agent sends any of them
```

## Sources

- https://pyvisa.readthedocs.io/en/latest/
- https://github.com/pyvisa/pyvisa
- https://pyvisa.readthedocs.io/projects/pyvisa-py/en/latest/
- https://www.ivifoundation.org/specifications/
