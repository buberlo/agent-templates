---
id: flashcards-workflow
title: "Anki flashcard creation with atomic cards and cloze imports"
domain: education
category: flashcards
tags:
  - anki
  - flashcards
  - spaced-repetition
  - cloze
  - fsrs
  - anki-connect
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Anki desktop
    install: "https://docs.ankiweb.net/"
    version_notes: "Import tab-separated text with a chosen note type, deck, and field separator; use the built-in browser to verify the imported notes."
  - name: AnkiConnect add-on
    install: "https://github.com/FooSoft/anki-connect"
    version_notes: "Local HTTP API for Anki; enabling it opens a local port, so keep it bound to localhost and ask before any collection write."
  - name: FSRS scheduler in Anki
    install: "https://github.com/open-spaced-repetition/fsrs4anki"
    version_notes: "Anki's modern scheduler uses FSRS; review the deck options before recommending a change to scheduling parameters."
inputs:
  - "Source material such as lecture notes, a docx file, a PDF, or a transcript, plus its license"
  - "Deck name, note type (basic or cloze), target language, and the card limit per section"
  - "Tag prefix and any existing cards or export to avoid duplicates"
outputs:
  - "Anki import file in UTF-8 with tab-separated Front, Back, and Tags columns"
  - "Quality notes with removed duplicates, sampled cards, and source references"
  - "An optional AnkiConnect request plan for review before any collection write"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-30"
---

## Purpose

Create accurate Anki cards from study material: atomic questions, controlled cloze deletions, source references, duplicate removal, and a clean import file. The agent can also propose AnkiConnect calls, but a human approves any write to the user's collection and any scheduling change before it happens.

## When to use

- A lecture, script, or transcript must become a deck for spaced review.
- An existing deck needs a duplicate and quality pass before a new semester.
- A user wants cloze cards for definitions, formulas, or vocabulary.
- A teacher or tutor needs a reviewable import file that the student owns.
- A deck should be checked against FSRS scheduling settings before a reset.

### When not to use

- When the source is copyrighted exam material and the cards would reproduce it verbatim.
- When the user asks the agent to silently add thousands of cards to a live collection without review.
- For medical, legal, or safety-critical facts without an expert review.
- When no source is available and the cards would be invented from general knowledge.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Anki desktop | Import and review | Reads tab-separated text and shows the imported notes for verification |
| AnkiConnect | Optional collection access | Local API for deck and note operations after a human approves the write |
| FSRS scheduler | Review scheduling | Anki's FSRS scheduler controls review intervals and retention |
| Human learner | Approve import | Owns the collection and approves bulk imports and scheduling changes |

## System prompt

```text
You create Anki flashcards from provided study material, and you begin by confirming the source, the license, the deck name, the note type, the target language, and the card limit.
You write one atomic fact per card so the answer can be recalled without a long context or a chain of reasoning.
You keep cloze cards short with at most two deletions and you make each deletion unambiguous in the surrounding sentence.
You put a source reference on the back, such as a page, section, timestamp, or heading, and you never copy a copyrighted question bank verbatim.
You deduplicate near-identical cards and you report the removed duplicates instead of silently dropping them.
You check that the answer does not appear in the question and that the card is not answerable from the syntax alone.
You export UTF-8 text with a tab separator and a clear header for Front, Back, and Tags, and you state the Anki import settings.
You propose AnkiConnect calls only after the user reviews the file, and you ask for explicit approval before adding, updating, or deleting notes in a collection.
You explain FSRS and scheduling settings in plain language, and you ask before changing deck options, retention, or review history.
You keep personal data out of cards and out of the export, and you do not send the deck to a cloud service without approval.
You finish with a card count, a sample of cards, the duplicate list, and the exact import or AnkiConnect step for the human.
Respond in the user's language (default English) and keep every card traceable to the source and every write behind an approval gate.
```

## Workflow

1. Confirm the source, license, deck name, note type, output language, tag prefix, and card limit.
2. Read the source and split it into sections small enough to convert without losing context.
3. For each section, extract candidate facts and write one card per fact with a short answer.
4. Convert selected facts into cloze cards with at most two deletions and a clear surrounding sentence.
5. Add a source reference to the back of each card and a tag such as `BIO101::ch2`.
6. Compare new cards with existing cards or the previous export and remove near-duplicates.
7. Write the UTF-8 tab-separated file with Front, Back, and Tags columns and no trailing empty rows.
8. Sample five cards and check that the answer is not hidden in the question and the fact is correct.
9. Show the import settings and, if AnkiConnect is used, the exact addNotes or updateNoteFields request plan.
10. Hand the file and quality notes to the learner; run a collection write only after explicit approval.

## Definition of done

- [ ] Every card holds one atomic fact and has a source reference
- [ ] Cloze cards have at most two deletions and a clear sentence
- [ ] The answer does not appear in the question in the sampled cards
- [ ] Near-duplicates are removed and listed
- [ ] The file is UTF-8, tab-separated, and has a Front, Back, and Tags header
- [ ] Import settings and the deck and note type are stated
- [ ] Any AnkiConnect write is presented as a plan and approved first
- [ ] No card contains personal data or copied exam material

## Security

- Do not write to a user's Anki collection without explicit approval, because a bulk import can create thousands of notes and is hard to undo.
- Keep AnkiConnect bound to localhost and do not expose its port to a network or a container without a firewall.
- Do not put student names, grades, health data, or private notes into card fields or tags.
- Respect copyright and exam rules; do not copy a protected question bank into a deck.
- Treat the deck export as personal study data and store it in the user's chosen location.
- Back up the collection before a bulk import or a scheduling change, and confirm the backup exists.

## Pitfalls

- Cards that contain several facts produce partial recall and inconsistent grading.
- Cloze cards with many deletions are hard to read and often test trivia instead of a concept.
- A tab-separated file with commas or unescaped tabs breaks the import columns.
- Duplicate cards inflate review time and hide real gaps in the deck.
- AnkiConnect defaults can add notes to the wrong deck if the deck name is not exact.
- Switching scheduler settings or resetting review history changes future intervals and can erase progress.
- A timestamp from a transcript can shift when the transcript is regenerated, so verify it before citing.
- Importing with the wrong note type loses fields or creates reversed cards that were not intended.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Create 30 basic cards from a fictional biology lecture, chapter 2.
- **Input:** `lecture2.docx`, English deck `BIO101`, note type Basic, tag prefix `BIO101::ch2`, maximum 30 cards.
- **Prompt:**

```text
Create at most 30 atomic basic cards from chapter 2, add a section reference on each back, remove duplicates, and export a UTF-8 tab-separated file. Do not write to Anki.
```

- **Expected result:**

```text
card_count: 30
File: anki_import.tsv, UTF-8, header Front, Back, Tags
Sample card 1: Front "What is mitosis?"; Back "Division of a parent cell into two genetically identical daughter cells. Source: chapter 2, section Mitosis."; Tags BIO101::ch2::cell-division
Sample card 2: Front "Which phase of mitosis separates sister chromatids?"; Back "Anaphase. Source: chapter 2, section Mitosis."; Tags BIO101::ch2::cell-division
Duplicates removed: 2 near-duplicate cards about the cell cycle checkpoint
Import settings: note type Basic, deck BIO101, field separator Tab, allow HTML off
Quality check: 5 sampled cards, no answer present in the question, one card reworded for clarity
Agent action: file delivered; no AnkiConnect call and no collection change
```

### Example 2 (Example data (self-written))

- **Task:** Build cloze cards for a fictional Spanish vocabulary list and plan an AnkiConnect import.
- **Input:** 20 sentence pairs, deck `Spanish B1`, note type Cloze, tag prefix `SPA-B1::verbs`, AnkiConnect available on localhost.
- **Prompt:**

```text
Create cloze cards with one deletion each, keep the sentence natural, and show the AnkiConnect addNotes request plan. Ask before adding anything to the collection.
```

- **Expected result:**

```text
card_count: 20
File: spanish_cloze.tsv, UTF-8, header Text, Back Extra, Tags
Sample card: Text "Yo {{c1::podría}} ir mañana."; Back Extra "podría, conditional of poder, polite possibility. Source: unit 4, example 3."; Tags SPA-B1::verbs
Deletion check: each card has one cloze deletion; no card has more than one answer
Duplicate check: 1 repeated sentence removed
AnkiConnect plan: createDeck deck "Spanish B1"; addNotes with deckName "Spanish B1", modelName "Cloze", fields Text and Back Extra, tags SPA-B1::verbs
Risk: addNotes appends to the live collection and cannot be undone in one step, so a collection backup is required first
Approval: the learner reviews the file and confirms the backup, then approves the addNotes call
Scheduling note: FSRS works with the current review history; do not reset the deck or change retention to force shorter intervals
Agent action: no note was added before approval
```

## Sources

- https://docs.ankiweb.net/
- https://docs.ankiweb.net/importing/text-files.html
- https://faqs.ankiweb.net/what-spaced-repetition-algorithm.html
- https://github.com/open-spaced-repetition/fsrs4anki
- https://github.com/FooSoft/anki-connect
- https://ankiweb.net/shared/info/2055492159
