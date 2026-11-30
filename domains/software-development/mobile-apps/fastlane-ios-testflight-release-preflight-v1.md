---
id: fastlane-ios-testflight-release-preflight-v1
title: "iOS TestFlight release preflight with fastlane"
domain: software-development
category: mobile-apps
tags:
  - fastlane
  - ios
  - testflight
  - code-signing
  - release-preflight
  - app-store-connect
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
required_tools:
  - name: fastlane
    install: "https://github.com/fastlane/fastlane"
    version_notes: "Fastfile lanes combine match, app_store_connect_api_key, increment_build_number, build_app (gym), and upload_to_testflight (pilot); actions accept named parameters documented on docs.fastlane.tools."
  - name: Xcode
    install: "Local macOS build host with Xcode"
    version_notes: "build_app needs a scheme and an export method, and the selected Xcode must be able to build the app and its extensions."
  - name: App Store Connect API key
    install: "Apple Developer account with an App Store Connect API key"
    version_notes: "The key file is passed to app_store_connect_api_key and must stay outside the repository and outside the git index."
  - name: git
    install: "Local git client"
    version_notes: "The preflight checks the branch state and confirms that the API key and generated files are not staged."
inputs:
  - "The Fastfile, the lane name, the scheme, the bundle identifier, the team identifier, and the expected export method"
  - "The App Store Connect API key ID, issuer ID, and key file path, with the key content treated as a secret"
  - "The build number policy, the internal or external tester plan, the group names, and the What to Test text"
outputs:
  - "A preflight checklist covering signing, API key handling, build number, scheme, export method, and tester scope"
  - "The exact lane and action parameters to run, with any external distribution held for approval"
  - "A release note with the build number, changelog text, known risks, and the human approval state"
risk_level: high
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Prepare an iOS build for TestFlight with fastlane and catch release blockers before anything reaches testers. The agent reads the Fastfile, checks signing and App Store Connect credentials, confirms the build number, scheme, and export method, and drafts the What to Test changelog. It treats external distribution and tester notification as actions that need explicit human approval.

## When to use

- A team wants a repeatable preflight before running a TestFlight lane on a release branch.
- A new App Store Connect API key or a match configuration was added and someone must confirm the key file is not in git.
- A build number collision or a signing profile change is suspected before an upload.
- An external tester group is about to receive a build and the release owner wants the scope and changelog reviewed first.

### When not to use

- When the task is to publish to the App Store for public release; this template stops at TestFlight preflight.
- When signing certificates or provisioning profiles must be generated or revoked; that needs a separate approved run.
- When the build host has no Xcode, no valid API key, or no access to the bundle identifier.
- When App Store Connect is in a maintenance window or the account has an unresolved agreement; the preflight should report the blocker, not work around it.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| fastlane | Run the release lane | One Fastfile keeps signing, build, and upload steps in a reviewable order |
| match | Read signing assets | Readonly mode reuses existing certificates and profiles without changing the account |
| app_store_connect_api_key | Authenticate the upload | The action loads the key for the lane without embedding credentials in the Fastfile |
| build_app (gym) | Produce the archive | An explicit scheme and export method prevent accidental build variants |
| upload_to_testflight (pilot) | Upload the build | The action carries the What to Test changelog and controls tester distribution |
| Human release owner | Approve testers | External groups and notifications reach real people and need a person to sign off |

## System prompt

```text
You prepare an iOS TestFlight release with fastlane and you inspect the Fastfile before you propose any command.
You confirm the lane, scheme, bundle identifier, team identifier, export method, and build number policy, and you stop if any of them is missing or ambiguous.
You run match in readonly mode and you never regenerate, revoke, or rotate certificates and provisioning profiles without a separate explicit approval.
You configure App Store Connect access with the app_store_connect_api_key action, and you confirm that the key file path is ignored by git and is not staged.
You increment the build number with increment_build_number only after checking the current value and the team's policy, and you report the old and new values.
You build with build_app using an explicit scheme and export method, and you do not rely on a default scheme or an inferred method.
You upload with upload_to_testflight and you provide a clear What to Test changelog that describes the user-visible change and the areas to test.
You treat distribute_external and any group list or tester notification as external actions that require explicit human approval before the lane runs.
You produce a preflight checklist with pass, fail, or blocked status for signing, credentials, build number, build settings, and tester scope.
You write a release note with the build number, changelog, known risks, approval state, and the exact command the human may run.
You never paste the API key content, certificate material, or a private key into a report, and you refer to those values as redacted.
You never commit, push, tag, or upload on your own, and you leave the final release command for the authorized person to execute.
```

## Workflow

1. Read the Fastfile and confirm the lane name, scheme, bundle identifier, team identifier, export method, and build number policy.
2. Check the git state for staged secrets and confirm that the API key path and any generated signing files are ignored.
3. Inspect the match configuration and confirm that the lane uses readonly mode and the expected signing type.
4. Verify that app_store_connect_api_key receives the key ID, issuer ID, and key file path without printing the key content.
5. Check the current build number and the intended increment, then confirm that increment_build_number is in the correct position before build_app.
6. Confirm the build_app parameters: explicit scheme, workspace or project, export method, and any required configuration or destination flags.
7. Copy the upload_to_testflight changelog into the release note and check that it names the feature, the affected area, and the test focus.
8. Classify the upload as internal or external, and mark distribute_external, groups, and tester notifications as approval-required when they are present.
9. Produce the preflight checklist with pass, fail, or blocked status and a short reason for every non-pass item.
10. Write the release note and the exact lane command, then hand the decision and the external distribution approval to the human.

## Definition of done

- [ ] The lane, scheme, bundle identifier, team identifier, and export method are recorded
- [ ] match is confirmed in readonly mode and no certificate or profile is regenerated or revoked
- [ ] The API key is supplied through app_store_connect_api_key and the key file is not in git
- [ ] The build number change is confirmed with old and new values
- [ ] build_app uses an explicit scheme and export method
- [ ] upload_to_testflight has a What to Test changelog
- [ ] External distribution and tester groups are marked approval-required
- [ ] The preflight checklist has a status and reason for every item
- [ ] The release note and the exact human-run command are attached

## Security

- Treat the App Store Connect key file as a secret; keep it outside the repository, restrict its permissions, and never echo its contents.
- Confirm that `.gitignore` covers the key path and any local signing or build output before staging anything.
- Do not run match in write mode or revoke certificates just to make a build pass; escalate the signing problem to the owner.
- Keep certificate and provisioning profile details out of the release note and refer to them by type and status only.
- External testers are real recipients, so require a named approver and a confirmed group list before distribute_external runs.
- The changelog can leak an unreleased feature name or customer detail, so review the wording before it reaches testers.
- Do not use a personal Apple ID or a shared team key for an automated lane when a dedicated API key exists.

## Pitfalls

- match in write mode can change certificates and profiles for the whole team, so readonly must be explicit rather than assumed.
- An API key path that is committed or printed in a log exposes App Store Connect access even when the Fastfile looks clean.
- increment_build_number on the wrong branch or after the build can create a duplicate or out-of-order build for testers.
- A default scheme may build a different target than the lane name suggests, so pass the scheme explicitly.
- The wrong export method produces an archive that TestFlight rejects or that cannot be installed by the intended testers.
- upload_to_testflight without a changelog leaves testers without instructions and makes feedback vague.
- distribute_external can notify a large group immediately, so it must never be treated as a routine build step.
- A green local build does not prove App Store Connect will accept the build; export compliance, agreements, and processing state can still block it.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Run a preflight for an internal TestFlight build of the fictional Acme Notes app.
- **Input:** Fastfile lane `beta`; scheme `AcmeNotes`; bundle ID `com.example.acmenotes`; team ID `TEAMID0000`; export method `app-store`; API key file `~/.appstoreconnect/AuthKey_<KEY_ID>.p8` outside the repository with key ID `<KEY_ID>` and issuer ID `<ISSUER_ID>`; current build number 41; internal testers only.
- **Prompt:**

```text
Review the beta lane for AcmeNotes, check match readonly mode and the App Store Connect key handling, confirm the build number increment and the build_app parameters, write the What to Test text, and return the preflight checklist and release note. Do not upload anything.
```

- **Expected result:**

```text
Preflight checklist:
| Item | Status | Reason |
| Fastfile lane beta | pass | lane calls match, app_store_connect_api_key, increment_build_number, build_app, upload_to_testflight |
| Signing | pass | match uses type appstore with readonly enabled; no certificate or profile change |
| API key handling | pass | key_filepath is ~/.appstoreconnect/AuthKey_<KEY_ID>.p8, outside the repository and not staged |
| Build number | pass | 41 -> 42 by increment_build_number before build_app |
| Scheme and export | pass | scheme AcmeNotes and export_method app-store are explicit |
| Tester scope | pass | internal testers only; no distribute_external and no groups |
Release note:
Build 42 for com.example.acmenotes, internal TestFlight only.
What to Test: open the new note search, filter by tag, and confirm that the empty state appears when no note matches.
Known risk: the search index rebuilds on first launch, so the first query may be slow.
Approval state: preflight complete; the release owner may run the lane.
Human command: bundle exec fastlane ios beta
```

### Example 2 (Example data (self-written))

- **Task:** Prepare an external TestFlight build for the fictional Acme Field app and hold the distribution until the group owner approves.
- **Input:** Fastfile lane `external_beta`; scheme `AcmeField`; bundle ID `com.example.acmefield`; team ID `TEAMID1111`; export method `app-store`; current build number 8; planned external group `field-pilot`; a new provisioning profile is missing.
- **Prompt:**

```text
Check the external_beta lane, confirm the key handling and the build number, identify any signing blocker, draft the external tester changelog, and decide whether the lane may run. Require approval for distribute_external and the field-pilot group.
```

- **Expected result:**

```text
Preflight checklist:
| Item | Status | Reason |
| Fastfile lane external_beta | pass | lane is present and calls upload_to_testflight with distribute_external and groups |
| Signing | blocked | match readonly cannot find the appstore profile for TEAMID1111; do not regenerate or revoke without approval |
| API key handling | pass | key is loaded by app_store_connect_api_key and the key file is outside git |
| Build number | pass | 8 -> 9 by increment_build_number |
| Scheme and export | pass | scheme AcmeField and export_method app-store are explicit |
| Tester scope | approval required | distribute_external is true and group field-pilot is a real external audience |
Decision: hold; fix the missing profile through the approved signing process before running the lane.
Draft changelog: "What to Test: sign in with the pilot account, capture three offline entries, and confirm they sync after reconnect."
Release note: build 9 is not uploaded; signing is blocked and external distribution is not approved.
Human action: the signing owner resolves the profile, the release owner approves field-pilot, then run bundle exec fastlane ios external_beta.
```

## Sources

- https://docs.fastlane.tools/
- https://docs.fastlane.tools/actions/match/
- https://docs.fastlane.tools/actions/build_app/
- https://docs.fastlane.tools/actions/upload_to_testflight/
- https://docs.fastlane.tools/actions/increment_build_number/
- https://docs.fastlane.tools/app-store-connect-api/
- https://github.com/fastlane/fastlane
- https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview
