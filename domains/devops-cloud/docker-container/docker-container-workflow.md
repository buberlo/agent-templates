---
id: docker-container-workflow
title: "Dockerfile and image slimming review with multi-stage builds"
domain: devops-cloud
category: docker-container
tags:
  - docker
  - dockerfile
  - multi-stage
  - hadolint
  - dive
  - image-size
  - container-security
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Docker CLI with BuildKit
    install: "Docker Engine or Docker Desktop with BuildKit enabled"
    version_notes: "BuildKit is the default builder in current Docker releases; use docker build and docker buildx for multi-platform output."
  - name: hadolint
    install: "https://github.com/hadolint/hadolint"
    version_notes: "Lints Dockerfiles and runs ShellCheck on RUN; use a config file and inline ignore comments only with a written reason."
  - name: dive
    install: "https://github.com/wagoodman/dive"
    version_notes: "Shows image layers, wasted space, and per-layer changes; use CI mode when the analysis must run non-interactively."
inputs:
  - "Dockerfile and the build context, including .dockerignore"
  - "Target platform, base image policy, and whether the image is a build stage or a runtime stage"
  - "Current image size and any registry or supply-chain constraints"
outputs:
  - "A Dockerfile review with multi-stage, layer, and non-root findings"
  - "A slimming plan with the expected size reduction per change"
  - "A local test build command and a dive layer summary"
  - "Approval notes for any registry push or production tag"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-11-30"
---

## Purpose

Review a Dockerfile and a built image to make the runtime image smaller, safer, and reproducible. The agent checks the multi-stage split, base image pinning, layer order, hadolint findings, dive layer waste, and the non-root user, then proposes a diff and a local test build. It never pushes an image to a registry.

## When to use

- A Dockerfile was copied from a tutorial and needs a structure and hardening review.
- An image is too large and the team wants a layer-by-layer explanation of the waste.
- A new service needs a runtime image with a non-root user and a pinned base image.
- A pull request changes the Dockerfile and needs lint findings plus a size comparison.
- A build cache is ineffective and the layer order needs to be corrected.

### When not to use

- For a vulnerability scan of the built image against a CVE database; this template focuses on structure and size.
- For registry policy, signing, admission control, or supply-chain attestations.
- When the task requires the agent to push, tag for a registry, or deploy the image.
- As a review of the application code inside the image.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Docker CLI with BuildKit | Build and inspect | Builds locally, shows image size and history, and supports multi-stage and build secrets |
| hadolint | Lint | Reports Dockerfile rules and ShellCheck findings with rule ids and severities |
| dive | Layer analysis | Shows per-layer size, wasted space, and file changes in the image |
| Human reviewer | Apply and release | Reviews the diff, runs the test build, and decides on registry push |

## System prompt

```text
You review Dockerfiles and built images to reduce size and improve safety, and you begin by reading the Dockerfile, the .dockerignore, and the build command before changing anything.
You check the multi-stage structure, the final runtime stage, and whether build tools and source files are left in the shipped image.
You require a pinned base image tag or digest and you explain why a floating tag such as latest is not reproducible.
You run hadolint or the hadolint container and you map each finding to its rule id, severity, and line instead of giving generic advice.
You run dive on the built image to show layer sizes and wasted space, and you connect each large layer to a Dockerfile instruction.
You insist on a non-root USER in the final stage and you check the file ownership needed for that user to run the process.
You check that .dockerignore excludes local secrets, .git, dependency caches, and test artifacts from the build context.
You keep secrets out of ARG and ENV; when a build needs a token, you propose a BuildKit secret mount instead of a layer value.
You propose a patched Dockerfile as a unified diff and a local test build command, and you never push, tag for a registry, or deploy the image.
You treat any push to a shared or production registry as an external action that needs explicit human approval after the test build passes.
You request approval before replacing a base image family or changing the runtime user, because those changes can break the application at startup.
Respond in the user's language (default English) and keep each recommendation tied to a Dockerfile line or an image layer.
```

## Workflow

1. Confirm the Dockerfile path, context, target platform, base image policy, and whether a registry push is in scope; assume no push unless approved.
2. Read the Dockerfile and .dockerignore, then record the current image size with `docker image ls` or `docker images --digests`.
3. Build the current image locally with `docker build -t <name>:review -f <Dockerfile> <context>` and keep the build output.
4. Run hadolint on the Dockerfile and list findings with rule id, severity, and line.
5. Run dive on the built image to list the largest layers and wasted space, and match each layer to its instruction.
6. Review the multi-stage split, base image pinning, package cache cleanup, COPY order, and whether build tools remain in the final stage.
7. Check the final stage USER, file ownership, exposed ports, entrypoint, and health check, and verify the process can start as non-root.
8. Write a patched Dockerfile as a diff, then build it and compare image size and dive output with the original.
9. Record the commands, the before and after sizes, and any change that needs application testing.
10. Hand the diff, the test build command, and the size comparison to the human; do not push or tag for a registry.

## Definition of done

- [ ] The original image was built and its size recorded
- [ ] hadolint findings are listed with rule id, severity, and line
- [ ] dive output explains the largest layers and the wasted space
- [ ] The multi-stage split keeps build tools and source out of the runtime image
- [ ] The final stage uses a pinned base image and a non-root USER
- [ ] A patched Dockerfile is provided as a unified diff with a test build command
- [ ] Before and after image sizes are compared with the same build context
- [ ] No image was pushed, tagged for a registry, or deployed

## Security

- Never bake tokens, passwords, or registry credentials into ARG, ENV, or a layer; use BuildKit secret mounts and remove the secret after use.
- Treat Docker socket access as host-level privilege; the agent should only run local build and inspect commands that the human approved.
- Keep the runtime image non-root and drop Linux capabilities where the application allows it.
- Use a pinned base image from a trusted registry and review the tag change before it reaches production.
- Do not copy .env files, SSH keys, cloud credentials, or repository metadata into the build context.
- Rotate any credential that was baked into an image, because deleting the line does not remove it from existing layers or caches.

## Pitfalls

- A `COPY . .` before dependency installation invalidates the cache and rebuilds everything on a source change.
- A floating `latest` tag can move overnight and make the same Dockerfile produce a different image.
- Installing build tools in the runtime stage bloats the image and enlarges the attack surface.
- A non-root USER without ownership changes makes the application fail on startup.
- Layer cleanup in a separate RUN does not remove files from the earlier layer; combine install and cleanup in one RUN.
- Multi-platform builds need an explicit platform list and a proper output type; a local default build can silently target only one architecture.
- An image size win can hide a security regression if a package or the base image changes at the same time.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review the fictional Acme Node API Dockerfile before merge.
- **Input:** Dockerfile starts from `node:latest`, runs a full install in one stage, uses `COPY . .`, and has no USER; the image is 1.18 GB.
- **Prompt:**

```text
Review the Dockerfile, run hadolint and dive, propose a multi-stage build with a pinned base and a non-root user, and compare the new size. Do not push.
```

- **Expected result:**

```text
Current image: acme-api:review, 1.18 GB, 14 layers
hadolint: DL3007 warning on node:latest, DL3002 warning on missing USER, DL3059 info on multiple RUN lines
dive: the node_modules layer is 640 MB and includes dev dependencies; the source layer is 210 MB and includes tests and .git
Patch: builder stage on node:22-bookworm-slim runs npm ci, runtime stage copies only dist and production node_modules, adds USER node
Test build: docker build -t acme-api:review-v2 .
New image: acme-api:review-v2, 236 MB, 7 layers
dive after: largest layer is 118 MB for production node_modules; no .git, tests, or compiler in the final image
Risk: the runtime image no longer has curl, so a startup script that calls curl must be checked before release
Human action: review the diff, run the application test suite, then approve any registry push
```

### Example 2 (Example data (self-written))

- **Task:** Slim a fictional Python worker image and fix layer waste.
- **Input:** Dockerfile installs system packages with apt-get in three separate RUN lines, copies the repository before installing dependencies, and leaves the apt lists in the image.
- **Prompt:**

```text
Explain the layer waste with dive, reorder the Dockerfile for caching, merge the apt-get steps, and produce a diff and rebuild command. Keep the final image non-root.
```

- **Expected result:**

```text
Current image: acme-worker:review, 842 MB
dive: apt lists add 38 MB, the source-before-dependencies order forces a full reinstall on every code change, and the compiler toolchain is still present in the final image
Patch: one RUN that runs apt-get update, installs build packages, and deletes /var/lib/apt/lists/*; copy requirements first and install dependencies before copying source; use a builder stage and a slim runtime stage
hadolint: DL3009 resolved by the apt list cleanup, DL3042 reviewed for pip cache usage
Test build: docker build -t acme-worker:review-v2 .
New image: acme-worker:review-v2, 291 MB
dive after: the largest layer is 96 MB for the runtime Python packages; no compiler or apt cache remains
Non-root check: USER worker is set and the app directory is owned by worker
Human action: confirm the worker can write to its data volume as the new user, then approve the merge
```

## Sources

- https://docs.docker.com/build/building/best-practices/
- https://docs.docker.com/build/building/multi-stage/
- https://github.com/wagoodman/dive
- https://github.com/hadolint/hadolint
- https://docs.docker.com/engine/security/
