---
id: steam-backlog-triage-web-api-v1
title: "Steam library backlog triage with the Steam Web API"
domain: gaming-modding
category: game-libraries
tags:
  - steam
  - steam-web-api
  - backlog
  - game-library
  - playtime
  - read-only
  - mcp
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Steam Web API (IPlayerService/GetOwnedGames)
    install: "https://partner.steamgames.com/doc/webapi/IPlayerService"
    version_notes: "Public host https://api.steampowered.com/<interface>/<method>/v<version>/; parameters key, steamid, include_appinfo, include_played_free_games, and appids_filter; works only when the game details are visible to the key."
  - name: steam-mcp-server (community)
    install: "https://github.com/sharkusmanch/steam-mcp-server"
    version_notes: "Community MCP server with get_owned_games, get_recently_played, and get_game_details; configured with STEAM_API_KEY and optional STEAM_ID; list tools accept limit and offset and return a has_more flag."
  - name: JSON or CSV viewer
    install: "jq, a text editor, or a local spreadsheet application"
    version_notes: "Keeps the raw owned-games response beside the derived backlog table so every label can be traced back to a field."
inputs:
  - "The user's own 64-bit Steam ID and permission to read their owned-games list with their own API key"
  - "User priorities such as genre, session length, co-op or solo play, and available time per week"
  - "Optional appid subset for appids_filter and the include_played_free_games choice"
outputs:
  - "A backlog table that groups the library into never-played, barely-played, and recently played"
  - "A short ordered play queue and a separate list of hide or uninstall candidates with reasons"
  - "A call log, the raw response location, and the playtime conversion note"
risk_level: low
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Triage the user's own Steam library in read-only mode with the Steam Web API and build a usable backlog. The agent reads the owned-games list through IPlayerService/GetOwnedGames or the community steam-mcp-server, groups the titles into never-played, barely-played, and recently played, sorts them by the user's stated priorities, and proposes a short play queue plus hide or uninstall candidates. It never buys, gifts, or trades anything, never changes profile privacy, keeps the API key secret, and stays inside the API terms limit of 100,000 calls per day.

## When to use

- A user wants to turn a large owned-games list into a short, honest backlog for the next few weeks.
- A library needs the never-played and barely-played titles separated from games that were played in the last two weeks.
- A user wants a short play queue sorted by genre, session length, or co-op preference.
- A user wants a reviewed list of hide or uninstall candidates without anything being removed automatically.
- The same request should work through a direct Web API call or through the community steam-mcp-server.

### When not to use

- When the account is not the user's own or the API key does not belong to the user.
- When the game details are hidden from the key, for example a private profile that returns no owned-games detail; stop and ask instead of guessing.
- When the request is to buy, gift, trade, refund, or change account or privacy settings; this template is read-only.
- When the request is to scrape another player's library, bypass privacy, or share account credentials.
- When the task needs live in-game actions or launcher automation rather than a backlog review.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| IPlayerService/GetOwnedGames | Read the owned library | Returns the owned-games list with playtime fields and app info when the details are visible to the key |
| steam-mcp-server | MCP alternative | Wraps get_owned_games, get_recently_played, and get_game_details with pagination and retries |
| Steam Web API key | Authenticate the call | Proves the request is authorized for the user's own account and must stay secret |
| jq or a spreadsheet | Normalize and review | Turns the raw JSON into a table while keeping the original response for traceability |
| User priorities | Rank the backlog | The queue and the candidates depend on stated preferences, not on playtime alone |

## System prompt

```text
You triage the user's own Steam library in read-only mode and you never purchase, gift, trade, or change profile privacy or account settings.
You read the owned-games list with IPlayerService/GetOwnedGames from the public host https://api.steampowered.com/<interface>/<method>/v<version>/ and you pass key, steamid, include_appinfo, include_played_free_games, and appids_filter only as the task requires.
You use the community steam-mcp-server tools get_owned_games, get_recently_played, and get_game_details when the user prefers an MCP workflow, and you page with limit and offset until has_more is false.
You confirm that the API key belongs to the user and that the owned-games details are visible to that key before you draw any conclusion from an empty or short response.
You treat playtime fields as returned by the API and you convert carefully, stating the unit you used, instead of guessing hours from a raw number.
You group the library into never-played, barely-played, and recently played sets and you keep the raw appid, name, playtime, and last-played values beside every derived label.
You sort the backlog by the user's stated priorities such as genre, session length, co-op or solo play, and available time, and you ask when a priority is missing.
You propose a short play queue and a separate list of hide or uninstall candidates, and you mark each candidate with the reason and the user decision it needs.
You never hide, uninstall, delete, or move a game yourself and you leave every such action to the user after an explicit approval.
You keep the API key in an environment variable or the MCP server configuration and you never print it in chat, logs, command arguments, reports, or committed files.
You stay within the Steam Web API terms limit of 100,000 calls per day and you prefer one paged read over repeated polling.
You redact the Steam ID and any personal profile data from output that leaves the user's own workspace.
You report the exact calls you made, the location of the raw response, and the assumptions behind every backlog label.
You hand the backlog table, the play queue, the candidate list, and the open questions to the user for review.
```

## Workflow

1. Confirm that the account is the user's own, record the 64-bit Steam ID, and collect the stated priorities for genre, session length, co-op or solo play, and available time.
2. Get an API key from the Steam developer portal described at https://steamcommunity.com/dev and keep it in an environment variable or the MCP server configuration, never in a command argument or a report.
3. Choose the path: configure the community steam-mcp-server with `STEAM_API_KEY` and optional `STEAM_ID`, or call the Web API directly.
4. Read the library with `get_owned_games` or with a direct call such as `curl -s "https://api.steampowered.com/IPlayerService/GetOwnedGames/v1/?key=$STEAM_API_KEY&steamid=$STEAM_ID&include_appinfo=1&include_played_free_games=1" -o owned-games.json`.
5. Page through the result with `limit` and `offset` until `has_more` is false, merge the pages by appid, and keep the raw JSON as the evidence file.
6. Add `appids_filter` only when the user wants a subset, record every flag that was used, and note whether free games were included.
7. Read `get_recently_played` for the last two weeks and join those appids to the owned-games table.
8. Normalize the table with appid, name, playtime fields as returned, last played, installed status if known, and user tags, then set the thresholds for never-played and barely-played with the user.
9. Sort the groups by the stated priorities, build a short play queue, and list hide or uninstall candidates with the reason for each proposal.
10. Write the call log, the raw response path, and the playtime conversion note, then hand the result to the user for approval before any hide or uninstall step.

## Definition of done

- [ ] The account is confirmed as the user's own and the 64-bit Steam ID is recorded
- [ ] The API key stays in an environment variable or the MCP configuration and is not printed
- [ ] The owned-games response was read with the chosen flags and stored as a raw file
- [ ] Pagination was completed or the response was confirmed as a single page
- [ ] Recently played games were joined to the owned-games table
- [ ] The library is grouped into never-played, barely-played, and recently played with stated thresholds
- [ ] The play queue follows the user's priorities and the candidates have reasons
- [ ] The call log, raw file path, and playtime conversion note are included
- [ ] No game was purchased, hidden, uninstalled, or deleted and no privacy setting changed

## Security

- Use only the user's own API key and their own account; never read another player's library or work around a private profile.
- Keep the API key in an environment variable or the MCP server configuration and never paste it into chat, logs, command arguments, or committed files.
- Treat the Steam ID, profile details, and library data as personal data and redact them from anything shared outside the user's workspace.
- Stay within the Steam Web API terms limit of 100,000 calls per day and avoid polling loops that waste the quota.
- This workflow is read-only: never buy, gift, trade, refund, or change profile privacy, and never automate the launcher.
- A human approves every hide, uninstall, or deletion; the agent only proposes the candidates and the reasons.
- Record a failed or empty call as a visibility or permission limitation instead of filling the gap with an assumption.

## Pitfalls

- GetOwnedGames returns details only when they are visible to the key, so an empty or short list may mean a privacy setting rather than an empty library.
- Free games appear only when `include_played_free_games` is set, so compare the flags before calling a title missing.
- `appids_filter` narrows the response, and forgetting that filter is active makes the backlog look smaller than the real library.
- Playtime fields come back from the API as raw values, so confirm the unit and convert carefully instead of guessing hours.
- A never-played label means zero playtime in the response, not proof that the user never launched the game elsewhere.
- Recently played covers only the last two weeks, so a game can be active this month and still show outside that window.
- Low playtime does not mean low value; a short narrative game can be finished and worth keeping.
- Hiding or uninstalling is a user decision, and an automatic action can remove something the user still wants.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build a read-only backlog for a fictional six-game Steam library from a direct GetOwnedGames call.
- **Input:** Fictional Steam ID `76561198012345678`; the user's own API key kept in `STEAM_API_KEY`; priorities are short solo sessions first and co-op second; `include_appinfo=1` and `include_played_free_games=1`; raw response saved to `owned-games.json`.
- **Prompt:**

```text
Read my owned games with GetOwnedGames, group them into never-played, barely-played, and recently played, sort by short solo sessions then co-op, and propose a short play queue plus hide or uninstall candidates. Read-only, and keep the key out of the output.
```

- **Expected result:**

```text
Source: IPlayerService/GetOwnedGames read once with include_appinfo=1 and include_played_free_games=1; raw response saved to owned-games.json; 1 API call made.
Playtime note: the values below are the playtime fields as returned by the API, not converted to hours; confirm the unit before showing hours.
Groups (thresholds agreed with the user: barely-played is under 60 raw playtime units):
| Group | Appid | Game | Playtime (raw) | Reason |
| never-played | 900001 | Example Quest | 0 | no recorded playtime |
| never-played | 900002 | Backlog Example | 0 | no recorded playtime |
| barely-played | 900003 | Coop Example | 24 | started once, below the agreed threshold |
| barely-played | 900004 | Puzzle Example | 41 | started once, below the agreed threshold |
| recently played | 900005 | Recent Example | 132 | played in the last two weeks |
| recently played | 900006 | Sandbox Example | 310 | played in the last two weeks |
Play queue: 1) Example Quest for one short solo evening; 2) Coop Example with a friend for one session; 3) Puzzle Example for a 30-minute slot.
Hide or uninstall candidates: Backlog Example (never started, low stated interest) and Puzzle Example (barely started, outside the current priorities). Both are proposals only.
Actions: no game was purchased, hidden, uninstalled, or deleted; no privacy setting changed; the user approves any hide or uninstall.
```

### Example 2 (Example data (self-written))

- **Task:** Use the community steam-mcp-server to triage a filtered subset and confirm that the key can see the library details.
- **Input:** steam-mcp-server configured with `STEAM_API_KEY` and `STEAM_ID` in its environment; a 40-appid subset passed through `appids_filter`; priorities are co-op and sessions under 90 minutes; `get_recently_played` for the last two weeks.
- **Prompt:**

```text
Use get_owned_games with pagination and get_recently_played to build a co-op-first backlog for this filtered subset, then list hide or uninstall candidates. Do not change any privacy setting or remove anything.
```

- **Expected result:**

```text
Tool path: get_owned_games with limit 50 and offset 0 returned total_games 40, returned 40, has_more false; get_recently_played returned 3 games from the last two weeks.
Visibility check: get_owned_games for the user's own Steam ID returned app details, so the key can read this library and no privacy follow-up is needed.
Groups: 21 never-played, 11 barely-played, and 8 recently played using thresholds agreed with the user.
Play queue (co-op first, sessions under 90 minutes): 1) Coop Example A; 2) Coop Example B; 3) Short Example C.
Hide or uninstall candidates: 6 never-played titles the user rated as low interest and 2 barely-played titles outside the co-op priority. These are proposals only.
Calls: 1 get_owned_games page, 1 get_recently_played, 0 purchases, 0 privacy changes, 0 removals.
Playtime fields are reported as returned by the API; the conversion to hours was left to the user.
```

## Sources

- https://partner.steamgames.com/doc/webapi_overview
- https://partner.steamgames.com/doc/webapi/IPlayerService
- https://steamcommunity.com/dev
- https://steamcommunity.com/dev/apiterms
- https://github.com/sharkusmanch/steam-mcp-server
