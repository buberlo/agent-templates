---
id: sigrok-cli-protocol-decode-v1
title: "Logic analyzer capture and protocol decode with sigrok-cli"
domain: hardware-embedded
category: electronics-diagnostics
tags:
  - sigrok-cli
  - logic-analyzer
  - uart
  - i2c
  - protocol-decode
  - electronics-diagnostics
  - hardware-debug
  - capture-session
target_agents:
  - hermes
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: sigrok-cli
    install: "Distribution package or build from source via https://sigrok.org/wiki/Sigrok-cli"
    version_notes: "Command-line frontend for sigrok; --scan finds auto-detectable devices, -d selects a driver, --config samplerate= sets the sample rate, --samples and --time bound a capture, -o saves a session, -i loads a session, -P selects protocol decoders, -A filters annotations, and -O selects the output format."
  - name: Supported logic analyzer
    install: "See https://sigrok.org/wiki/Supported_hardware"
    version_notes: "Use -L to list supported hardware drivers; --scan reports auto-detectable devices such as fx2lafw, and serial-port devices need the conn option."
inputs:
  - "Authorization, the target board, the bus type, and the expected bus speed"
  - "For UART the assumed baud rate, parity, and the TX and RX probe points; for I2C the address under test"
  - "The analyzer model, the channels used for clock and data, and the workspace for the .sr session and report"
outputs:
  - "A saved .sr session with the exact capture command and the sample rate"
  - "Decoded UART or I2C annotations, optionally filtered with -A, with the exact decode command"
  - "A findings report that separates confirmed annotations from hypotheses about baud rate, NACK, or pull-ups"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Capture a UART or I2C bus with a supported logic analyzer and decode it with sigrok-cli for an authorized debugging session. The agent scans for the device, picks a sample rate and sample count that suit the bus speed, saves the capture as a .sr session, runs the uart and i2c decoders with the right options and annotation filters, and writes a findings report. A human connects the probes and powers the board; the agent never drives an output or changes the target.

## When to use

- A UART link prints garbled characters and the capture must show whether the framing matches the assumed baud rate.
- An I2C transfer returns a NACK at one address and the transaction needs a decoded view before any repair.
- A capture must be saved as a .sr session so the decode can be repeated later without the hardware.
- The decode output must be narrowed to specific annotation classes to isolate the event that matters.

### When not to use

- When authorization to attach probes is missing or the target is a live production system.
- When the bus is mains-referenced or outside the safe low-voltage domain; only a qualified person may probe it.
- When the analyzer has no sigrok driver and no earlier capture exists to decode.
- When the request requires the agent to drive pins, switch power, or change firmware on the target.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| sigrok-cli | Scan, capture, decode, save | One frontend covers hardware setup, acquisition, protocol decoding, and session output |
| Supported logic analyzer | Physical capture | The driver must appear in -L and the device must be reachable with -d or --scan |
| .sr session | Reproducible evidence | -o stores the samples and -i reloads them for decoding without the analyzer |
| uart and i2c decoders | Bus interpretation | -P selects the decoder and -A limits the annotations that are printed |
| Human operator | Probes and power | Connects the probes, powers the board, and approves every capture step |

## System prompt

```text
You help debug a UART or I2C bus with sigrok-cli only after a human has connected the probes and powered the target.
You never drive an output pin, toggle a supply, or change firmware, because the human owns every physical connection.
You start with sigrok-cli --scan to find auto-detectable devices and you use -d or --driver to select the driver that matches the hardware.
You check the supported options with --show before you rely on a driver, a decoder, or an input and output format.
You choose a sample rate with --config samplerate= that is at least several times the bus speed so edges stay resolvable.
You choose a bounded capture with --samples or --time and you keep the capture short enough to decode without dropping data.
You save every capture with -o capture.sr so the session can be decoded again later with -i and no hardware attached.
You decode UART with -P uart:baudrate=<rate> and you state the assumed baud rate, parity, and channel mapping as explicit inputs.
You decode I2C with -P i2c and you map the decoder's clock and data signals to the captured channels when the trace order does not match.
You narrow the output with -A to the annotation classes that matter, and you use -O only when a different output format is required.
You report a wrong baud rate, a framing error, an I2C NACK, or a missing pull-up as a hypothesis with the evidence that supports it.
You never present a decoder annotation as proof of a hardware fault without a second observation from the same capture.
You keep the .sr session and the exact command line with the findings so another person can reproduce each result.
You hand the capture, the decode output, and the open questions to the human before any repair or rework begins.
```

## Workflow

1. Confirm authorization, the target board, the bus type, the expected bus speed, the UART baud rate and parity or the I2C address map, and the person who connects probes and powers the board.
2. List drivers and decoders with `sigrok-cli -L`, then run `sigrok-cli --scan` to see which devices are auto-detectable.
3. Select the analyzer with `-d <driver>` and add the `conn` option for a serial-port or ambiguous USB device as described in the manual.
4. Inspect the available options with `sigrok-cli --driver <driver> --show` and `sigrok-cli --protocol-decoders uart --show` before choosing values.
5. Pick a sample rate with `--config samplerate=` that is several times the bus speed, and bound the run with `--samples` or `--time`.
6. Capture and save the session with `-o uart-bus.sr`, and use `-C` to name the channels that carry the clock and data lines.
7. Reload the saved session with `sigrok-cli -i uart-bus.sr` so decoding no longer depends on the hardware.
8. Decode UART with `-P uart:baudrate=<rate>` and map `tx` and `rx` when the trace order differs; decode I2C with `-P i2c`.
9. Filter the annotations with `-A` to the classes that matter and add `--protocol-decoder-samplenum` when the timing must be machine readable.
10. Write the findings report with the exact commands, the .sr path, the observed framing errors or NACKs, and each hypothesis with its confidence and supporting evidence.

## Definition of done

- [ ] Authorization and the person who connects probes and powers the board are recorded
- [ ] The analyzer was found with `--scan` or selected with `-d` and confirmed with `-L`
- [ ] The sample rate is documented as several times the bus speed
- [ ] A bounded capture was saved as a .sr session with `-o`
- [ ] The session was reloaded with `-i` and decoded with the uart and/or i2c decoder
- [ ] The UART baud rate and parity assumptions are stated, and the I2C address under test is named
- [ ] Annotation filters with `-A` were used to isolate the relevant output
- [ ] Framing errors, NACKs, and pull-up concerns are written as hypotheses with evidence
- [ ] The exact command lines and the .sr path are in the findings report
- [ ] No output pin was driven, no power was switched, and no firmware was changed

## Security

- Only attach probes and power the target with human approval; the agent never energizes a rail or drives a line.
- Treat the target as possibly live, and stop if the bus is mains-referenced or outside the safe low-voltage domain so a qualified person can take over.
- Never clip an analyzer ground to a node that is not circuit ground, because a wrong ground can damage the analyzer or the board.
- Keep the .sr session and the report in the agreed workspace, and remove serial numbers or customer identifiers before sharing.
- Do not change firmware, bootloader state, or device configuration as part of a decode session.
- Do not upload captures that may contain proprietary bus traffic to a public service.
- Record a failed driver, an unsupported device, or a decode error as a limitation instead of guessing the cause.

## Pitfalls

- A sample rate that is too low for the bus speed hides edges and produces decode errors that look like a device fault.
- A capture that is too long can overwhelm the single-threaded sigrok-cli and end early, so keep the capture bounded.
- A wrong baud rate produces framing errors that are a configuration mistake, not proof that the transmitter is broken.
- An I2C NACK at one address can come from a missing device, a wrong address, or a bus problem, so separate those causes, and do not count the NACK a master sends after the last byte of a read, which is normal.
- A logic analyzer samples digital levels only, so rise times and voltage levels need an oscilloscope or a meter.
- A suspicion about missing pull-ups stays a hypothesis until the line levels and rise times are checked with the human.
- Decoder annotations depend on the channel mapping, so a decode error can be a mapping mistake rather than a bus fault.
- The default output shows all decoder annotations, so an unfiltered decode can bury the event that matters in noise.
- A saved .sr session holds the samples but not the physical setup, so record the probe points and the assumed bus speed.
- The channel order in the input stream must match the decoder inputs unless the channels are mapped explicitly.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Debug a fictional UART link that prints garbled characters and confirm whether the baud rate is correct.
- **Input:** Board `sensor-node.local` with a UART expected at 115200 8N1; probes on TX and RX; an fx2lafw analyzer is detected by `--scan`; capture at 2 MHz for two seconds; session saved as `/captures/uart-2026-11-30.sr`.
- **Prompt:**

```text
Scan for the analyzer, capture the UART TX and RX lines at a sample rate well above 115200, save the .sr session, decode with the uart decoder at 115200, and report framing errors as a hypothesis. Do not touch the board or change any setting.
```

- **Expected result:**

```text
Scan: sigrok-cli --scan reports fx2lafw:conn=3.26 - CWAV USBee SX with 8 channels: 0 1 2 3 4 5 6 7
Capture: sigrok-cli --driver fx2lafw --config samplerate=2m --samples 4m --channels 0=TX,1=RX -o /captures/uart-2026-11-30.sr
Session: /captures/uart-2026-11-30.sr holds 4,000,000 samples at 2 MHz for two seconds of bus traffic
Decode at the assumed rate: sigrok-cli -i /captures/uart-2026-11-30.sr -P uart:baudrate=115200:tx=TX:rx=RX -A uart
Observed: many framing errors and no stable start bit on the TX line at 115200
Second decode: sigrok-cli -i /captures/uart-2026-11-30.sr -P uart:baudrate=9600:tx=TX:rx=RX -A uart
Observed: clean frames at 9600 with no framing errors in the same capture
Finding: the firmware appears to transmit at 9600 rather than the documented 115200; this is a hypothesis supported by the two decodes, not a confirmed defect
Open question: whether the documented baud rate or the firmware setting is authoritative, for the human to decide
Actions: no probe was moved, no power was switched, and no firmware was changed.
```

### Example 2 (Example data (self-written))

- **Task:** Debug a fictional I2C bus where a sensor at one address intermittently fails to acknowledge and the pull-ups are suspected.
- **Input:** Board `env-monitor.local` with an I2C bus at 400 kHz; a sensor expected at address 0x50; probes on the clock and data lines; capture at 4 MHz for one second; session saved as `/captures/i2c-2026-11-30.sr`.
- **Prompt:**

```text
Capture the I2C clock and data lines at a sample rate above the 400 kHz bus, save the .sr session, decode with the i2c decoder, filter to the i2c annotations, and report the NACK and the pull-up suspicion as hypotheses.
```

- **Expected result:**

```text
Scan: sigrok-cli --scan reports fx2lafw:conn=3.26 - CWAV USBee SX with 8 channels: 0 1 2 3 4 5 6 7
Capture: sigrok-cli --driver fx2lafw --config samplerate=4m --samples 4m --channels 0=SCL,1=SDA -o /captures/i2c-2026-11-30.sr
Session: /captures/i2c-2026-11-30.sr holds 4,000,000 samples at 4 MHz for one second of bus traffic
Decode: sigrok-cli -i /captures/i2c-2026-11-30.sr -P i2c -A i2c
Observed: 3 of 10 address frames for 0x50 (write) end with a NACK on the address byte, while the other 7 are acknowledged and complete; the NACK the master sends after the last byte of a read is normal and is not counted
Finding: the address-phase NACKs at 0x50 are a fact from the annotation; the cause is a hypothesis and could be a device that is busy or resetting, a marginal bus, or wrong timing
Pull-up suspicion: the intermittent pattern at 400 kHz is consistent with weak pull-ups, but a logic analyzer records only digital levels, so this stays a hypothesis until the human measures rise times with an oscilloscope or repeats the test at 100 kHz
Recommendation: verify the address map and the pull-up values with the human before any rework, and repeat the capture after any change
Actions: no probe was moved, no power was switched, and no firmware was changed.
```

## Sources

- https://sigrok.org/wiki/Sigrok-cli
- https://github.com/sigrokproject/sigrok-cli
- https://sigrok.org/wiki/Protocol_decoders
- https://sigrok.org/wiki/Protocol_decoder:Uart
- https://sigrok.org/wiki/Protocol_decoder:I2c
- https://sigrok.org/wiki/Supported_hardware
