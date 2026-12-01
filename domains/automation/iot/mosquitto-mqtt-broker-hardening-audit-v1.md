---
id: mosquitto-mqtt-broker-hardening-audit-v1
title: "Mosquitto MQTT broker hardening audit and client verification"
domain: automation
category: iot
tags:
  - mqtt
  - mosquitto
  - broker
  - tls
  - acl
  - hardening
target_agents:
  - hermes
  - grokbot
  - openclaw
  - claude-code
  - codex
  - cursor
required_tools:
  - name: Eclipse Mosquitto
    install: "https://github.com/eclipse-mosquitto/mosquitto"
    version_notes: "mosquitto.conf holds listeners, authentication, ACL, and TLS directives; the broker must be restarted to apply a changed configuration."
  - name: mosquitto_sub and mosquitto_pub
    install: "https://mosquitto.org/man/mosquitto_pub-1.html"
    version_notes: "The client tools confirm behavior with -v, -F, --cafile, and topic filters; $SYS/# reads broker status, and --retained-only or --remove-retained handles retained messages."
  - name: filesystem access for the configuration
    install: "https://mosquitto.org/man/mosquitto-conf-5.html"
    version_notes: "The review reads mosquitto.conf and the referenced password and ACL files without changing them."
inputs:
  - "The mosquitto.conf file, the referenced password_file and acl_file, and the list of listeners"
  - "The expected client identities, their allowed topic read and write scopes, and whether TLS or mutual TLS is required"
  - "A test broker or maintenance window for the verification commands, and the owners of the broker and clients"
outputs:
  - "A findings table mapping each control to its config directive and a verification command"
  - "Concrete mosquitto_sub and mosquitto_pub checks with their observed results"
  - "A proposed configuration diff and restart plan for a human to apply"
risk_level: high
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Audit a self-hosted Eclipse Mosquitto MQTT broker for safe defaults and confirm the behavior with the client tools. The agent reviews `mosquitto.conf` for anonymous access, password and ACL files, TLS listeners, certificate requirements, and per-listener settings, then verifies the result with `mosquitto_sub`, `mosquitto_pub`, and retained-message checks. It produces a findings table with directives and verification commands and leaves editing and restarting to a human.

## When to use

- A self-hosted broker is about to accept production devices and a reviewer wants a configuration baseline.
- A broker has multiple listeners and the team needs to confirm that authentication and TLS apply to each one.
- An ACL change should be verified before it is rolled out to devices.
- Retained messages may expose old state and the owner wants a check and a cleanup proposal.
- A new device class needs a least-privilege topic read and write scope.

### When not to use

- When the task is to install Mosquitto, choose hardware, or design the device firmware.
- When no test broker or maintenance window is available for the verification commands.
- When the broker is managed by a cloud provider with no access to the configuration file.
- When the request is to change a production broker without an owner and a rollback plan.
- When the MQTT traffic itself is out of scope and only the broker config is being reviewed.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| mosquitto.conf | Source of controls | The directives define anonymous access, auth files, TLS, and listener behavior |
| mosquitto_sub | Read verification | Topic filters, formatting, TLS, and retained flags confirm what the broker exposes |
| mosquitto_pub | Write verification | A matching publish proves whether a client can write to a topic |
| Broker status topics | Health view | `$SYS/#` shows broker status where the listener allows it |
| Human broker owner | Apply and restart | A person edits the configuration and restarts the broker |

## System prompt

```text
You audit a self-hosted Eclipse Mosquitto broker and you begin with the configuration file and the files it references, not with a guess about the running broker.
You check that allow_anonymous is false and that a password_file is configured, and you report any listener that overrides those values.
You check the acl_file for least-privilege topic read and write rules per user, and you distinguish topic ACLs from pattern ACLs when both are used.
You confirm that each TLS listener sets cafile, certfile, and keyfile and that require_certificate is set when mutual TLS is required.
You check per_listener_settings when the broker has several listeners, and you do not assume that one listener inherits the auth and TLS policy of another.
You verify the configuration with mosquitto_sub and a matching mosquitto_pub, using -v to show topics, -F for a stable format, and --cafile for TLS.
You read $SYS/# only when the listener and ACL allow it, and you treat broker status as internal operational data.
You check retained-message handling with --retained-only or --remove-retained and you propose a cleanup only after the message owners approve it.
You use documentation hosts, broker.example.com, and the 192.0.2.0/24 range in examples, and you never point a command at a real broker or use real credentials.
You produce a findings table with the control, the current directive or value, the recommendation, and the verification command.
You write a proposed configuration diff and a restart plan, and you never edit the broker configuration or restart the service yourself.
You never print a password, a client certificate key, or a token, and you redact any credential that appears in the output.
Respond in the user's language (default English) and keep every finding tied to a directive and a verification result.
```

## Workflow

1. Confirm the broker owner, configuration path, referenced auth and ACL files, listener inventory, and the test window.
2. Read `mosquitto.conf` and list every listener with its port, protocol, and `per_listener_settings` state.
3. Check `allow_anonymous`, `password_file`, and `acl_file`, and note any listener that overrides them.
4. Review the ACL file for per-user topic and pattern read and write rules and flag broad or missing scopes.
5. Review each TLS listener for `cafile`, `certfile`, `keyfile`, and `require_certificate` where mutual TLS is required.
6. Build the findings table with the control, current value, recommendation, and a verification command.
7. Run read checks with `mosquitto_sub` against the test broker, including `-v` and `-F` where a stable output helps.
8. Run a matching `mosquitto_pub` for one allowed topic and, where safe, one denied topic to confirm the ACL boundary.
9. Check retained messages with `--retained-only` and propose `--remove-retained` only for topics whose owner approves cleanup.
10. Write the proposed configuration diff and the restart and rollback plan, and hand it to the broker owner.
11. After the human applies the change, repeat the verification commands and record the observed result.

## Definition of done

- [ ] The broker configuration and referenced files were read
- [ ] Every listener is listed with its authentication and TLS policy
- [ ] Anonymous access, password file, and ACL file controls are recorded
- [ ] Topic and pattern ACL scopes were reviewed per user
- [ ] Each TLS listener was checked for its certificate directives
- [ ] `per_listener_settings` is reported when several listeners exist
- [ ] Read and write behavior was verified with the client tools
- [ ] Retained-message behavior was checked or explicitly out of scope
- [ ] The findings table includes directive and verification command
- [ ] The configuration diff and restart plan await human approval

## Security

- Never print passwords, private keys, or client secrets; use `<redacted>` in the report and examples.
- Use a test broker or a documented maintenance window, and do not publish test messages into live device topics.
- Treat `$SYS/#` output and retained messages as internal data that can reveal device names and operational state.
- Do not disable TLS or anonymous access checks to make a test pass.
- Keep the configuration diff and restart plan under version control or in a change ticket before applying it.
- Restrict verification clients to the minimum topics and remove test retained messages after the check.
- A broker restart can disconnect every device, so require an approved window and a rollback path.

## Pitfalls

- A global `allow_anonymous false` can be undermined by a listener-specific setting, so check every listener.
- An ACL file can grant a broad pattern that looks narrow in one topic but matches many others.
- Without `per_listener_settings`, changing one listener can change the policy for the whole broker.
- A TLS listener without `require_certificate` still accepts clients that do not present a client certificate.
- `$SYS/#` can be blocked by the ACL, and an empty result does not prove the broker is unhealthy.
- A retained message can persist after a device is gone and mislead a dashboard or a new subscriber.
- `--remove-retained` deletes retained state, so confirm the topic owner and the exact filter first.
- A client tool connected over plain MQTT can succeed even when the production listener requires TLS, so match the port and certificate.
- A config edit that is not followed by a broker reload or restart has no effect, and a report that stops at the file can be wrong.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Audit the fictional broker at `broker.example.com` and verify the ACL boundary for a sensor client.
- **Input:** `mosquitto.conf` with a TLS listener on port 8883, `allow_anonymous false`, `password_file /etc/mosquitto/passwd`, `acl_file /etc/mosquitto/aclfile`, and a user `example-sensor` that may publish to `sensors/example-01/#` and subscribe to `commands/example-01/#`.
- **Prompt:**

```text
Audit the Mosquitto configuration for broker.example.com, check anonymous access, password and ACL files, TLS directives, and retained handling, then verify with mosquitto_sub and mosquitto_pub against the test broker. Do not edit or restart anything.
```

- **Expected result:**

```text
| Control | Directive or current value | Recommendation | Verification command |
| Anonymous access | allow_anonymous false | keep false on every listener | mosquitto_sub -h broker.example.com -p 8883 --cafile ca.pem -t '$SYS/broker/version' -C 1 |
| Password file | password_file /etc/mosquitto/passwd | keep and rotate test credentials after the audit | mosquitto_sub ... -u example-sensor -P <redacted> -t 'commands/example-01/#' -C 1 |
| ACL file | acl_file /etc/mosquitto/aclfile | keep per-user topic rules and review pattern ACLs | mosquitto_pub ... -u example-sensor -P <redacted> -t 'sensors/example-01/temp' -m test |
| TLS listener | cafile, certfile, keyfile set on port 8883 | keep and confirm the certificate chain | mosquitto_sub ... --cafile ca.pem -t '$SYS/broker/uptime' -C 1 |
| Client certificate | require_certificate false | set true only if device certificates are issued | mosquitto_sub ... --cert device.pem --key device.key -t 'commands/example-01/#' |
| Per-listener settings | not set with one listener | set explicitly when more listeners are added | read the listener block before the next change |
| Retained messages | one retained topic under sensors/example-01/state | confirm the owner and clean only with approval | mosquitto_sub ... -t 'sensors/example-01/#' --retained-only -v |
Observed: allowed publish to sensors/example-01/temp succeeded; publish to sensors/example-02/temp was denied
Proposed diff: add require_certificate true after device certificates are issued; no restart performed
Status: read-only audit; configuration unchanged
Human action: approve the diff, schedule a restart window, then repeat the checks
```

### Example 2 (Example data (self-written))

- **Task:** Review a two-listener fictional broker for policy drift and produce a retained-message cleanup proposal.
- **Input:** `mosquitto.conf` with a plain listener on 1883 for a lab network and a TLS listener on 8883 for production, `per_listener_settings true`, and a retained topic `lab/legacy/status`.
- **Prompt:**

```text
Check the two listeners on the test broker, confirm that allow_anonymous is false and the ACL is least-privilege, inspect retained messages, and propose a cleanup. Do not remove retained messages or restart the broker without approval.
```

- **Expected result:**

```text
| Control | Directive or current value | Recommendation | Verification command |
| Anonymous access | listener 1883: allow_anonymous false; listener 8883: allow_anonymous false | keep both false | mosquitto_sub -h broker.example.com -p 1883 -t '$SYS/broker/version' -C 1 |
| Per-listener settings | per_listener_settings true | keep true because the listeners serve different networks | read both listener blocks before any change |
| Password file | password_file set per listener | keep separate files if the user sets differ | mosquitto_sub ... -u example-lab -P <redacted> -t 'lab/#' -C 1 |
| ACL file | acl_file grants lab/read and lab/write to example-lab | confirm that lab/legacy/# is limited to the archive user | mosquitto_pub ... -t 'lab/legacy/status' -m test |
| TLS listener | cafile, certfile, keyfile on 8883 | keep; do not expose the plain listener beyond the lab | mosquitto_sub ... -p 8883 --cafile ca.pem -t 'commands/#' -C 1 |
| Retained messages | lab/legacy/status retained with old state | propose mosquitto_sub ... --retained-only to confirm, then --remove-retained after owner approval | mosquitto_sub ... -t 'lab/legacy/status' --retained-only -v |
Proposed cleanup: mosquitto_sub -h broker.example.com -p 1883 -u example-archive -P <redacted> -t 'lab/legacy/status' --remove-retained
Risk: the plain listener is reachable beyond the lab network; recommend a firewall review before the next device rollout
Status: no retained message removed and no broker restarted
Human action: approve the cleanup filter, confirm the archive owner, and schedule the restart only if the config changes
```

## Sources

- https://mosquitto.org/man/mosquitto-conf-5.html
- https://mosquitto.org/man/mosquitto_sub-1.html
- https://mosquitto.org/man/mosquitto_pub-1.html
- https://mosquitto.org/documentation/authentication-methods/
- https://github.com/eclipse-mosquitto/mosquitto
- https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html
