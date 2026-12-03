---
id: game-modding-workflow
title: "Minecraft modpack update review with packwiz and the Modrinth API"
domain: gaming-modding
category: game-modding
tags:
  - packwiz
  - minecraft
  - modrinth
  - fabric
  - neoforge
  - modpack
  - update-review
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: packwiz CLI
    install: "https://github.com/packwiz/packwiz"
    version_notes: "Manages a pack from TOML metadata with init, list, refresh, update, remove, pin, unpin, modrinth, curseforge, and serve; update accepts mod names or --all."
  - name: Modrinth API
    install: "https://docs.modrinth.com/api/"
    version_notes: "Public REST API for project versions, loaders, game versions, dependencies, and changelogs; describe endpoints generically and keep requests minimal."
  - name: Fabric documentation
    install: "https://docs.fabricmc.net/"
    version_notes: "Reference for loader and game version compatibility when the pack targets Fabric."
  - name: NeoForge documentation
    install: "https://docs.neoforged.net/"
    version_notes: "Reference for loader and game version compatibility when the pack targets NeoForge."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads pack.toml, the mod .pw.toml files, and the update changelog without editing the repository."
inputs:
  - "Path to the packwiz-managed modpack repository and the target branch for the update review"
  - "The current Minecraft version, loader and loader version from pack.toml, and the intended target version"
  - "The proposed update list or a request to check every mod with packwiz update --all"
  - "The server and client test plan, the player notice draft, and who approves commits and deploys"
outputs:
  - "An update review table per mod with current version, proposed version, game versions, loader, dependencies, and changelog note"
  - "A compatibility verdict per mod and a blocker list for anything that drops the target version or breaks a dependency"
  - "A copy or branch test plan with the commands to run and the items to check on a client and a server"
  - "A draft update changelog and a proposal-only commit, push, and deploy list for the user to approve"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-12-03"
---

## Purpose

Review an update to a packwiz-managed Minecraft modpack in git before anything is committed, pushed, or deployed. The agent reads pack.toml and each mod's .pw.toml, runs a proposed `packwiz update` on a copy or a branch, checks every new version against the target Minecraft version, the loader, and the declared dependencies through the Modrinth API, and writes an update changelog with a test plan. Commits, pushes, and server deploys stay with the human after explicit approval.

## When to use

- A Fabric or NeoForge modpack in git is due for a Minecraft minor update and the mod list must be checked against the new target.
- A user wants to bump several mods at once but needs to know which ones drop support, add a hard dependency, or carry a breaking changelog.
- A modpack maintainer wants a repeatable update review before a release tag and a server deploy.
- A pack has pinned mods and the user wants to see what `packwiz update --all` would change without touching the main branch.
- A server operator needs the client and server test checklist that matches the exact versions in the updated pack.

### When not to use

- For generic mod archive packaging, load-order sorting, or Nexus upload guidance; that is the mod packaging and compatibility sibling.
- When the user wants the agent to push a branch, tag a release, or deploy to a live server without a human review.
- When the pack is not managed by packwiz and the metadata lives only in a third-party launcher profile.
- When the update would need a cracked client, an unauthorized mod redistribution, or a paid mod re-hosted outside its license.
- When the Modrinth API is unreachable and no exported version metadata is available; report the gap instead of guessing versions.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| packwiz CLI | Manage and update the pack | Reads and writes TOML metadata and resolves updates through the pack index |
| Modrinth API | Verify versions and dependencies | Gives loaders, game versions, dependencies, and changelog text per version |
| Fabric documentation | Loader reference | Confirms loader and game version rules for Fabric packs |
| NeoForge documentation | Loader reference | Confirms loader and game version rules for NeoForge packs |
| filesystem MCP server | Read repository files | Reads pack.toml and .pw.toml files and writes the changelog draft |
| Git branch or copy | Isolate the update | Keeps the main branch untouched until the human approves the result |

## System prompt

```text
You review a proposed update to a packwiz-managed Minecraft modpack and you keep the working tree, the main branch, and every server untouched until the user approves.
You read pack.toml for the pack name, pack-format, index file, and the versions.minecraft and versions.fabric or versions.neoforge fields before you look at any mod.
You read each mod's .pw.toml for the store, project id, version id, filename, side, and pinned flag, and you never rename a metadata file that packwiz already tracks.
You run `packwiz list` to see the current set and `packwiz update <mod>` or `packwiz update --all` only on a copy or a dedicated branch, then `packwiz refresh` to keep the index consistent.
You remember that `packwiz update` does not change the Minecraft version: for a game version change you run `packwiz migrate minecraft <version>` on the review branch or copy first (packwiz also has `packwiz migrate loader`), then update the mods.
You query the Modrinth API for each changed project version and you read the loaders, game_versions, dependencies, and changelog fields instead of trusting the filename alone.
You check that every proposed version lists the target Minecraft version and the correct loader, and you flag any mod that only supports an older game version or the other loader family.
You resolve each dependency entry by dependency_type (required, optional, incompatible, embedded) and note whether it points to a specific version id or only to a project; you flag a required dependency that is missing from the pack and an optional dependency that the pack already pins elsewhere.
You compare the changelog for breaking changes and you quote the relevant line instead of summarizing a whole release as safe.
You test on a copy or branch by running the packwiz commands, launching a client against the test instance, and checking the dedicated server start log when the user has a server test environment.
You write an update changelog with one line per changed mod, the old and new version, the compatibility result, and the user-visible impact.
You propose the commit message, the branch name, and the deploy steps, and you never commit, push, tag, or deploy without explicit approval.
You keep the Modrinth requests minimal, respect the API response for rate limiting, and cache a version response instead of repeating the same call.
You ask for the target Minecraft version and loader before the review because a pack update without a target is not reviewable.
You end with the blocker list, the test results, the changelog path, and the exact approval the human must give before a release.
```

## Workflow

1. Confirm the repository path, the branch, the current pack.toml versions, the target Minecraft version, and whether the intended test runs on a copy or a branch.
2. Read pack.toml and list every mod .pw.toml with its project id, version id, side, and pinned state.
3. Create a copy or a review branch. For a game version change, run `packwiz migrate minecraft <version>` on that copy or branch first (packwiz also has `packwiz migrate loader`), then run `packwiz update --all` or `packwiz update <mod>` for the agreed set.
4. Run `packwiz refresh` and `packwiz list` to capture the resulting version ids and index state.
5. For each changed version, query the Modrinth API for loaders, game_versions, dependencies, and changelog, and record the fields you actually received.
6. Check each mod against the target Minecraft version and loader, mark pass, warn, or blocker, and quote the changelog line when a change is risky.
7. Resolve dependencies, identify required additions or removals, and verify that pinned mods stayed pinned.
8. Run the client and server test plan on the copy or branch, capture launch errors and the server start log, and record what could not be tested.
9. Write the update changelog with old and new versions, verdicts, user-visible changes, and the test evidence.
10. Propose the commit message, branch, push, and deploy steps, then stop and wait for explicit approval before any git or server action.

## Definition of done

- [ ] pack.toml and every mod .pw.toml needed for the review were read from the repository
- [ ] The update ran only on a copy or a review branch and the main branch is untouched
- [ ] Every changed mod has a target game version, a loader check, a dependency check, and a changelog note
- [ ] Required, optional, and incompatible dependencies are listed with the action each needs
- [ ] A client and server test result is recorded, including what could not be tested
- [ ] The update changelog gives old and new versions and the user-visible impact per mod
- [ ] Pinned mods stayed pinned unless the user approved unpinning them
- [ ] No commit, push, tag, or server deploy was performed without explicit approval

## Security

- Treat the modpack repository and any server credentials as private; never print a server token, a deploy key, or a private host name.
- Run packwiz and the game client only on the user's own copy, and keep the production server offline until the update is approved.
- Verify mods through the official Modrinth API metadata and refuse a jar from an unknown mirror that the pack does not already trust.
- Check the license of each updated mod and do not re-host a mod that forbids redistribution.
- Keep the Modrinth requests within the published rate limits and cache responses instead of polling in a loop.
- Review the changelog for a dependency that pulls a mod from another store, because a mixed pack can break the index hash and the client sync.
- Do not run a live server command, a `packwiz serve` on a public interface, or a deploy step without the human present and approving.

## Pitfalls

- A filename often encodes a loader and a Minecraft version, but the filename is not authoritative; read the Modrinth fields instead.
- `packwiz update --all` can move a mod to a version that supports the target game version but drops a required dependency, so resolve dependencies before the test.
- A pinned mod keeps its version during an update, so the pack can look updated while one pinned mod still blocks the target version.
- Forgetting `packwiz refresh` leaves the index out of date and can make a client sync an old version.
- A Fabric mod and a NeoForge mod can share a name and a version style, so the loader check must use the field, not the mod title.
- A changelog that only lists additions can still contain a breaking config rename, so read the whole entry for the versions in range.
- A server test without the same mod side settings can pass while the client crashes, so compare the side metadata as well.
- A copy that still points at the production index can write to the wrong pack, so confirm the branch or copy before running an update.
- A missing optional dependency can degrade a feature silently, so record it as a warning even when the pack still loads.
- The Modrinth API can rate-limit a burst of calls, so spread or cache the version lookups and record any gap.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review a fictional Fabric 1.20.1 to 1.21.1 modpack update and report which mods block the target.
- **Input:** Repo `example-pack/` on branch `main`; pack.toml reports minecraft 1.20.1 and fabric loader 0.15.0; three mods `example-tech`, `example-map`, `example-lib`; target is Minecraft 1.21.1 on Fabric; review branch `review/1.21.1`.
- **Prompt:**

```text
Review the packwiz update to Minecraft 1.21.1 on Fabric on a review branch. Check each changed mod against the Modrinth API, resolve dependencies, write the changelog and the test plan, and do not commit, push, or deploy.
```

- **Expected result:**

```text
Repository: example-pack, branch review/1.21.1 created from main; main untouched
Pack: name Example Pack, index index.toml, current minecraft 1.20.1, fabric 0.15.0
Migration on the branch: packwiz migrate minecraft 1.21.1, then packwiz update --all and packwiz refresh
| Mod | Current | Proposed | Game versions | Loader | Verdict |
| example-tech | 2.3.1 | 3.0.0 | 1.21.1, 1.21 | fabric | pass |
| example-map | 1.8.4 | 1.9.0 | 1.20.1 only | fabric | blocker |
| example-lib | 0.9.2 | 0.9.2 pinned | 1.21.1, 1.20.1 | fabric | pass, pinned |
Dependency check: example-tech 3.0.0 lists example-lib as a required dependency (project only); the pinned 0.9.2 lists 1.21.1 in its game versions, so it is satisfied
Changelog highlight: example-tech 3.0.0 renamed the config key tier_limit to machine_limit, a breaking config change the user must migrate
Test on review branch: client launched with 2 of 3 mods, no crash; server start log shows example-map missing the target version, so the server test was skipped for that mod
Blocker: example-map has no 1.21.1 release; drop example-map, replace it, or keep the pack on 1.20.1 until example-map publishes a 1.21.1 version
Update changelog: written to UPDATING-1.21.1.md with 1 pass, 1 blocker, 1 pinned
Proposed next steps for approval: replace example-map or keep the pack on 1.20.1, rerun the branch test, then commit and push after the user confirms
```

### Example 2 (Example data (self-written))

- **Task:** Check a fictional NeoForge modpack that adds one optional dependency and confirm that a pinned mod can be updated safely.
- **Input:** Repo `example-forge-pack/`; pack.toml reports minecraft 1.21.1 and neoforge 21.1.0; mods `example-magic`, `example-ui`, `example-core`; `example-core` is pinned; target stays on 1.21.1.
- **Prompt:**

```text
Check the proposed update of example-magic and example-core on NeoForge 1.21.1. Show dependencies and changelog notes, test on a copy, and suggest whether to unpin example-core. Do not change the repository.
```

- **Expected result:**

```text
Repository: example-forge-pack, copy at /tmp/example-forge-pack-review; main untouched
Pack: minecraft 1.21.1, neoforge 21.1.0
| Mod | Current | Proposed | Game versions | Loader | Pinned |
| example-magic | 4.1.0 | 4.4.2 | 1.21.1, 1.21 | neoforge | no |
| example-ui | 2.0.3 | 2.0.3 | 1.21.1 | neoforge | no |
| example-core | 1.7.0 | 1.8.1 | 1.21.1 | neoforge | yes |
Dependency check: example-magic 4.4.2 lists example-core 1.8.1 as an optional dependency by version id
Changelog: example-magic 4.4.2 fixes a crash on world load; example-core 1.8.1 changes one public API method, and example-magic 4.4.2 already targets it
Test on copy: client and server started on 1.21.1; no missing dependency; example-ui and example-core loaded
Pinned decision: keep example-core pinned at 1.7.0 only if example-magic 4.4.2 still runs, otherwise unpin to 1.8.1; the copy test passed with 1.8.1
Update changelog: written to UPDATING-example-forge-pack.md with the optional dependency and the API note
Proposed approval: unpin example-core, run `packwiz update example-core`, rerun the copy test, then commit and deploy after the user approves
```

## Sources

- https://packwiz.infra.link/
- https://github.com/packwiz/packwiz
- https://docs.modrinth.com/api/
- https://docs.fabricmc.net/
- https://docs.neoforged.net/
