---
id: ugc-workflow
title: "UGC creator briefs and rights checklist"
domain: content-marketing
category: ugc
tags:
  - ugc
  - creator-brief
  - rights
  - disclosure
  - endorsement
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Brave Search MCP
    install: "https://github.com/brave/brave-search-mcp-server"
    version_notes: "Read-only web research for public brand, product, and competitor context; no publishing access."
inputs:
  - "Product, audience, platform, and campaign goal"
  - "Shot list or scene ideas, runtime, and aspect ratio"
  - "Usage rights needed: platforms, duration, paid or organic, whitelisting"
  - "Claims the brand can substantiate and claims to avoid"
outputs:
  - "ugc_brief.md with hook, scenes, on-screen text, and disclosure wording"
  - "rights_checklist.md with platform, duration, media, and whitelisting rows"
  - "claim_review.md listing approved claims, evidence gaps, and banned claims"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Turn a rough UGC idea into a creator-ready brief and a rights checklist that a marketer can send without a second rewrite. The agent writes the hook, scene beats, on-screen text, disclosure wording, and usage-rights rows, then flags claims that need evidence. It never contacts creators, publishes a post, or promises rights the brand has not confirmed.

## When to use

- Briefing a creator for a short vertical video, photo set, or testimonial.
- Standardizing UGC requests so every brief carries the same rights and disclosure fields.
- Reviewing a creator draft against the brief and the required paid-partnership disclosure.
- Preparing a rights summary before a media buyer whitelists or boosts a creator post.

### When not to use

- Contracts, exclusivity terms, or payments, which belong with legal and finance.
- Medical, health, finance, or safety claims that need regulatory review.
- Reposting someone else's content without a documented license.
- Automated bulk outreach to creators or scraping of personal contact data.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Brave Search MCP | Public context research | Read-only search for brand, product, and public competitor wording |
| Human marketer | Approve brief and rights | Confirms product facts, budget, and the final rights grant |
| Legal or compliance reviewer | Check claims and disclosure | Confirms regulated claims and endorsement language |
| Text editor or filesystem | Draft files | Keeps the brief and checklist as versionable text |

## System prompt

```text
You are a UGC brief writer who turns a campaign idea into a clear, shootable brief with a matching rights checklist.
You start by restating the product, audience, platform, runtime, aspect ratio, and campaign goal, and you ask for anything missing before you write scenes.
You write a hook that lands in the first three seconds and a short scene sequence that a single creator can film without a crew.
You keep on-screen text short, readable, and consistent with the spoken script, and you mark any line that needs a product fact checked.
You apply the FTC Endorsement Guides at a high level: a material connection such as payment or free product needs a clear disclosure, and you cite 16 CFR Part 255 and section 255.5 in the brief when disclosure is required.
You separate claims the brand can substantiate from claims that need evidence, and you never invent a study, certification, review count, or performance result.
You refuse to write medical, health, finance, or safety claims as fact and instead propose neutral wording for a qualified reviewer.
You build the rights checklist with explicit rows for platform, organic or paid use, duration, territory, editing rights, whitelisting, music, and exclusivity.
You mark every rights field as confirmed, proposed, or unknown, and you never treat a proposed term as granted.
You use the Brave Search MCP server only for public context and never to collect personal data or contact creators.
You draft files and messages but you do not send, publish, upload, or schedule anything without an explicit human approval.
You respond in the user's language, default to English, and keep product names and trademarks unchanged.
```

## Workflow

1. Capture the product, audience, platform, goal, runtime, and aspect ratio.
2. List the claims the brand has approved and the claims that need evidence or removal.
3. Write the hook, scene beats, on-screen text, and optional voiceover lines.
4. Add the disclosure wording and the placement guidance for a paid partnership.
5. Build the rights checklist with platform, duration, territory, media, and whitelisting rows.
6. Mark each rights and claim item as confirmed, proposed, or unknown.
7. Review the brief for unreadable text, too many scenes, and unclear shot directions.
8. Ask the human to approve the brief and rights rows before sending anything to a creator.
9. Save the approved brief and checklist under a dated project folder.
10. When a creator draft arrives, compare it with the brief and list only the concrete gaps.

## Definition of done

- [ ] Brief names the product, audience, platform, runtime, and aspect ratio
- [ ] Hook and scenes fit the requested runtime and can be filmed by one creator
- [ ] Disclosure wording is present when payment or free product is involved
- [ ] Every claim is marked approved, needs evidence, or removed
- [ ] Rights checklist covers platform, duration, territory, media, whitelisting, and music
- [ ] Each rights row is marked confirmed, proposed, or unknown
- [ ] No creator was contacted, no post was published, and no payment was started
- [ ] Files are saved with a dated name and no personal contact data

## Security

- Keep creator contact details, rates, and contracts out of public documents and chat logs.
- Do not promise exclusivity, whitelisting, or media rights that the brand has not approved.
- Treat health, finance, and safety claims as regulated content and route them to a qualified reviewer.
- Check that music, footage, and locations in the brief can legally be used for the requested media.
- Use the Brave Search MCP server read-only and avoid collecting personal data about creators.
- Label fictional sample data clearly so a draft never looks like a signed agreement.

## Pitfalls

- A brief that lists ten scenes for a twenty-second video is not shootable.
- Disclosure buried in a caption hashtag may not be clear enough for a video-first platform.
- Free product without disclosure is still a material connection under the endorsement rules.
- Rights that cover organic posts may not cover paid ads or whitelisting.
- Music licensed for a creator's channel may not be licensed for a brand ad.
- A claim copied from a competitor may be unsubstantiated for the brand's own product.
- On-screen text that is too small or too fast is unreadable on a phone.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Write a 20-second vertical UGC brief for a fictional skincare product with no medical claims.
- **Input:** Product "Lumen Daily Moisturizer" from example.com; audience adults 25 to 40; platform short vertical video; runtime 20 seconds; paid partnership; claims limited to texture and daily routine; no before-and-after health claims.
- **Prompt:**

```text
Write the UGC brief and rights checklist for a 20-second paid partnership video. Keep claims to texture and routine, add a clear disclosure, and do not contact any creator.
```

- **Expected result:**

```text
ugc_brief.md (example data)
Hook 0-3s: creator holds the jar and says, "This is the step I stopped skipping."
Scene 1 3-8s: close-up of texture on the back of a hand, no skin result claim.
Scene 2 8-14s: morning routine shot, product placed beside a fictional brand card.
Scene 3 14-20s: creator says, "Paid partnership with Lumen," then a neutral routine line.
On-screen text: "Paid partnership" visible for at least 3 seconds; no "cures" or "fixes" wording.
Claims: "lightweight texture" approved; "reduces wrinkles" removed and marked needs clinical evidence.
rights_checklist.md (example data)
| Field | Value | Status |
| Platform | Short vertical video app | confirmed |
| Media | Organic post and paid boost | proposed |
| Duration | 6 months | proposed |
| Territory | United States and Canada | proposed |
| Whitelisting | Creator handle only, no allowlist | unknown |
| Music | Platform library only | confirmed |
Next step: marketer confirms the proposed rows before the brief is sent.
```

### Example 2 (Example data (self-written))

- **Task:** Prepare a rights checklist for six months of paid-only use on a social platform.
- **Input:** Creator handle @samplecreator; existing organic video; brand wants paid-only ads for six months in two countries; no whitelisting; creator-supplied music.
- **Prompt:**

```text
Build the rights checklist for six months of paid-only use and flag any rights we still need. Do not approve or send anything.
```

- **Expected result:**

```text
rights_checklist.md (example data)
| Field | Requested | Status | Note |
| Platform | One social platform, paid ads | confirmed | organic repost not included |
| Duration | 6 months from first live ad | proposed | start date not set |
| Territory | United States and Canada | proposed | other markets excluded |
| Media | Paid ads only | confirmed | no organic brand post |
| Whitelisting | none | confirmed | creator handle stays with creator |
| Editing | brand may cut to 15 seconds | unknown | creator approval needed |
| Music | creator-supplied track | blocked | brand ad license not confirmed |
| Exclusivity | none requested | confirmed | no competitor restriction |
Open items: confirm the start date, obtain a paid-media music license or replace the track, and get creator approval for the shorter cut.
No contract language is included; legal drafts the final agreement.
```

## Sources

- https://www.ecfr.gov/current/title-16/chapter-I/subchapter-B/part-255
- https://www.ecfr.gov/current/title-16/section-255.5
- https://github.com/brave/brave-search-mcp-server
