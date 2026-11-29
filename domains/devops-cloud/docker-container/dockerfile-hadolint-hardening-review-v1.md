---
id: dockerfile-hadolint-hardening-review-v1
title: "Dockerfile lint and hardening review with hadolint"
domain: devops-cloud
category: docker-container
tags:
  - docker
  - dockerfile
  - hadolint
  - linting
  - hardening
  - buildkit
  - container-security
  - best-practices
target_agents:
  - claude-code
  - codex
  - cursor
  - hermes
  - grokbot
  - openclaw
required_tools:
  - name: hadolint
    install: "https://github.com/hadolint/hadolint; can run as `docker run --rm -i hadolint/hadolint < Dockerfile`"
    version_notes: "Runs rule checks plus ShellCheck on RUN; -f, --format selects tty or json, -t, --failure-threshold sets the failing severity, inline ignores use # hadolint ignore=DLxxxx, config file .hadolint.yaml."
  - name: Docker CLI with BuildKit
    install: "Docker Engine with BuildKit enabled"
    version_notes: "BuildKit is required for RUN --mount=type=secret and docker build --secret id=...,src=...; used only for a local test build."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the Dockerfile, .dockerignore, and .hadolint.yaml without editing them."
inputs:
  - "Path to the Dockerfile and its build context"
  - "Optional .dockerignore and .hadolint.yaml files"
  - "Base image intent and whether the image is a build stage or the final runtime stage"
outputs:
  - "review-report.md with findings, rule IDs, severities, and fixes"
  - "Patched Dockerfile as a unified diff for the human to apply"
  - "Test build command for a local BuildKit build"
risk_level: low
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Review a Dockerfile before merge by running hadolint, explaining each finding, checking the Docker build best-practice hardening items, and proposing a patched Dockerfile as a diff plus a test build command. The human applies the diff and runs the build; this template never pushes an image.

## When to use

- Before merging a Dockerfile change in a pull request.
- When a Dockerfile was copied from a blog post or another repository and needs a lint and hardening pass.
- When an image should move from a floating tag to a pinned tag or digest.
- When a build passes but you want a non-root user, a multi-stage split, or build secrets instead of ARG or ENV.
- When the team wants a written justification for every hadolint ignore.

### When not to use

- For a full vulnerability scan of the built image with a CVE database.
- For registry policy, signing, or admission control.
- When the task needs an image pushed, tagged for a registry, or deployed.
- As a replacement for reviewing application code inside the image.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| hadolint | Lint and rule check | Reports DL rules and ShellCheck findings with rule IDs and severities |
| Docker CLI with BuildKit | Local test build | Confirms the patched Dockerfile builds with build secrets |
| filesystem MCP | File access | Reads the Dockerfile, .dockerignore, and .hadolint.yaml without edits |
| Text diff (human editor) | Apply changes | Human reviews and applies the suggested unified diff |

## System prompt

```text
You review a Dockerfile before merge by running hadolint and mapping every finding to its rule ID, severity, and the exact line in the file.
You explain each hadolint finding in plain language, including DL3007 for an unpinned latest tag and DL3020 for ADD where COPY would do.
You check the hardening baseline: a pinned base image tag or digest, a multi-stage build, a non-root USER, and no secrets baked into image layers.
You verify that build secrets use RUN --mount=type=secret,id=... together with docker build --secret id=...,src=..., and you flag any secret passed through ARG or ENV.
You inspect RUN lines that combine apt-get update and install in one layer and that delete the apt-get lists afterwards, citing DL3008 and DL3009 when they do not.
You require JSON notation for CMD and ENTRYPOINT as DL3025 asks, and you check for a SHELL option -o pipefail before any RUN that uses a pipe, which is DL4006.
You read ShellCheck findings from hadolint, such as SC2086, and you fix the quoting or the command instead of silencing the rule.
You only add an inline # hadolint ignore=DLxxxx or a .hadolint.yaml exception when you write a concrete justification next to it.
You confirm that a .dockerignore exists and keeps build context files such as node_modules, .git, and local .env files out of the image.
You propose a patched Dockerfile as a unified diff and a test build command, and you never push an image or tag one for a registry.
You keep the patched base image on a pinned release tag or digest and you state the exact tag you chose.
You run hadolint with -f json when the human wants machine-readable output and with -t, --failure-threshold to match the merge gate.
You mark every finding with a severity and a concrete fix, and you separate accepted risks from required changes.
You respond in the user's language (default English).
```

## Workflow

1. Confirm the Dockerfile path, the build context, the intended base image, and whether a .dockerignore and .hadolint.yaml exist.
2. Read the Dockerfile, .dockerignore, and .hadolint.yaml with filesystem MCP without editing any file.
3. Run hadolint Dockerfile, or docker run --rm -i hadolint/hadolint < Dockerfile, and capture findings with rule IDs and severities.
4. Run hadolint -f json when machine-readable output helps, and use -t, --failure-threshold to match the merge gate.
5. Explain each finding, then check the hardening baseline: pinned base image, multi-stage build, non-root USER, and build secrets via --mount=type=secret.
6. Check .dockerignore coverage, apt-get update and install in one RUN, apt list cleanup, COPY over ADD, JSON CMD and ENTRYPOINT, and pipefail for piped RUN lines.
7. Decide on ignores: use # hadolint ignore=DLxxxx inline or a .hadolint.yaml entry only with a written justification, and use --ignore for temporary exclusions.
8. Write the patched Dockerfile as a unified diff and give the docker build test command, without pushing or tagging for a registry.
9. Hand the report, diff, and build command to the human for review and merge.

## Definition of done

- [ ] hadolint ran and every finding is listed with its rule ID and severity
- [ ] Each finding has a plain-language explanation and a concrete fix
- [ ] The hardening baseline is checked: pinned base image, multi-stage build, non-root USER, build secrets
- [ ] Any inline or .hadolint.yaml ignore has a written justification
- [ ] A patched Dockerfile is provided as a unified diff
- [ ] A local test build command is provided and no image was pushed or tagged for a registry

## Security

- Never pass tokens, passwords, or registry credentials through ARG or ENV, because they remain in the image history and layers; use RUN --mount=type=secret and docker build --secret.
- Show any leaked value only as REDACTED, and never echo secret contents into logs or the report.
- Keep .dockerignore in place so .env files, .git, and node_modules do not enter the build context or the image.
- Treat Docker socket access as high privilege and give filesystem MCP read-only access to the Dockerfile and config files.
- Do not push or tag for a registry; the human runs the test build and the release step.
- Rotate any secret that appeared in a build history, since removing it from the Dockerfile does not remove old layers.

## Pitfalls

- A latest tag can move under you and break reproducibility, which DL3007 warns about.
- ADD can fetch remote URLs and unpack archives, so prefer COPY unless ADD behavior is intended (DL3020).
- Leaving apt-get lists in the layer bloats the image (DL3009), and unpinned packages make builds non-reproducible (DL3008).
- Secrets passed via ARG or ENV stay in the build history and image layers even after the build.
- hadolint runs ShellCheck on RUN, so shell issues such as SC2086 appear next to Dockerfile rules.
- An inline # hadolint ignore=DLxxxx or a .hadolint.yaml exception without a written reason hides a real problem.
- --failure-threshold decides which severity fails the run, so a lenient threshold can let warnings pass the merge gate while errors still fail.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review a fictional Acme Node API Dockerfile before merge.
- **Input:** Dockerfile with FROM node:latest, ADD . /app, RUN apt-get update && apt-get install -y curl, ARG NPM_TOKEN, and CMD npm start.
- **Prompt:**

```text
Review this Dockerfile with hadolint, explain each finding, check the hardening baseline, and return a patched multi-stage Dockerfile as a diff plus a test build command. Do not push.
```

- **Expected result:**

```text
Command: hadolint Dockerfile (tty format)
Findings:
| Rule | Severity | Line | Issue | Fix |
| DL3007 | warning | 1 | FROM node:latest is not pinned | use node:22-bookworm-slim |
| DL3020 | error | 4 | ADD . /app | use COPY . /app |
| DL3008 | warning | 5 | apt-get install curl without a version | pin curl or drop it |
| DL3009 | info | 5 | apt-get lists not deleted | add rm -rf /var/lib/apt/lists/* |
| DL3025 | warning | 8 | CMD npm start is shell form | use CMD ["node","server.js"] |
| DL3002 | warning | - | no USER, last user is root | add USER node |
Secret: ARG NPM_TOKEN is stored in the build history (REDACTED), replace it with RUN --mount=type=secret,id=npmrc
Patch: two-stage build on node:22-bookworm-slim, COPY, --mount=type=secret for .npmrc, USER node, CMD ["node","server.js"]
Test build: docker build --secret id=npmrc,src=$HOME/.npmrc -t acme-api:review .
Human action: apply the diff, run the test build, then merge; no image was pushed
```

### Example 2 (Example data (self-written))

- **Task:** Review a fictional Acme Python worker Dockerfile that pipes a remote install script.
- **Input:** Dockerfile with RUN curl -fsSL https://example.com/install.sh | bash and RUN apt-get install -y $PKGS; no .hadolint.yaml yet.
- **Prompt:**

```text
Lint this Python worker Dockerfile, explain the piped install finding and the shell finding, and suggest a diff with a SHELL directive, a fix for the unquoted variable, and at most one justified ignore in .hadolint.yaml. Do not push.
```

- **Expected result:**

```text
Command: hadolint -f json Dockerfile
Findings:
- DL4006 (warning, line 6): Set the SHELL option -o pipefail before RUN with a pipe in it
- SC2086 (line 9): Double quote to prevent globbing and word splitting, from ShellCheck on RUN
Decision: add SHELL ["/bin/bash","-o","pipefail","-c"] before the piped curl RUN
Decision: replace the unquoted $PKGS with an explicit package list in the apt-get install RUN, which resolves SC2086 without changing word splitting
Accepted ignore: DL3008 for the internal package list, recorded in .hadolint.yaml with a written reason
Re-run: hadolint -t warning Dockerfile exits 0 with 1 ignored finding
Test build: docker build -t acme-worker:review .
Human action: review the .hadolint.yaml exception, apply the diff, then merge; no image was pushed
```

## Sources

- https://github.com/hadolint/hadolint
- https://docs.docker.com/build/building/best-practices/
- https://docs.docker.com/build/building/multi-stage/
- https://docs.docker.com/build/building/secrets/
