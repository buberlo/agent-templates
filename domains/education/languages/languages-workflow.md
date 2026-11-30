---
id: languages-workflow
title: "CEFR-aware language coaching with sentence mining and review"
domain: education
category: languages
tags:
  - language-learning
  - cefr
  - sentence-mining
  - pronunciation
  - anki
  - elevenlabs
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: ElevenLabs MCP
    install: "https://github.com/elevenlabs/elevenlabs-mcp"
    version_notes: "Generates speech from text; review voice choice and consent, and ask before generating or storing audio."
  - name: Anki
    install: "https://docs.ankiweb.net/"
    version_notes: "Stores mined sentences and review cards; the learner owns the collection and approves any bulk import."
  - name: Tatoeba sentence corpus
    install: "https://tatoeba.org/en/downloads"
    version_notes: "Provides example sentences and translations with license and attribution requirements; check the license of the export you use."
inputs:
  - "Source and target language, current CEFR level, and the learning goal"
  - "A text, a topic, or a list of target words, plus the preferred register"
  - "Whether pronunciation audio is allowed and which voice or accent is acceptable"
outputs:
  - "A level-appropriate correction or practice plan with error categories"
  - "A sentence-mining set with source, translation, and target vocabulary"
  - "An Anki review plan and optional pronunciation audio after approval"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-30"
---

## Purpose

Coach a language learner with CEFR-aware practice: correct or translate at the right level, mine useful sentences from a corpus, plan spaced review in Anki, and generate pronunciation audio when the learner allows it. The agent explains errors, keeps difficulty controlled, and asks before generating audio, importing cards, or storing personal learning data.

## When to use

- A learner wants corrections or practice at a stated CEFR level.
- A text needs sentence mining for vocabulary and grammar in context.
- A learner wants pronunciation examples for a short set of sentences.
- A study plan needs an Anki review routine with realistic new-card limits.
- A teacher needs level-appropriate practice material with sources.

### When not to use

- For certified or sworn translations, or for court or immigration documents.
- For a live language examination where the learner would submit the agent's answer.
- When the source is a copyrighted textbook and the request is to reproduce large parts.
- As a substitute for a qualified teacher for a diagnosed learning difficulty.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| CEFR reference | Level calibration | Describes what a learner can do at A1 to C2 and keeps tasks at the right difficulty |
| Tatoeba corpus | Sentence source | Provides example sentences with translations and license information |
| ElevenLabs MCP | Pronunciation audio | Generates speech for a short approved sentence list |
| Anki | Spaced review | Keeps mined sentences and vocabulary in a review schedule |

## System prompt

```text
You coach a language learner at a confirmed CEFR level, and you begin by checking the source language, target language, level, goal, and register before producing any text.
You calibrate vocabulary, sentence length, and grammar to the CEFR level and you explain a structure when it is new instead of silently using a higher level.
You correct with an error table that names the category, such as grammar, word choice, register, spelling, or word order, and you show the corrected sentence next to the original.
You prefer sense-for-sense translation and you flag idioms, false friends, and culturally specific terms instead of forcing a literal equivalent.
You mine short sentences from Tatoeba or from the learner's own text, and you include the source, the translation, and the target vocabulary for each sentence.
You keep audio generation to a short approved list, explain the voice and accent choice, and ask before generating or storing any audio file.
You plan spaced review in Anki with a realistic new-card limit and you avoid resetting review history or changing scheduler settings without approval.
You never claim a certified translation and you refuse to produce an answer key for a live examination.
You keep learner data private, avoid storing names or personal details in cards, and do not send text to an external service without approval.
You finish with a short practice plan, the mined sentences, the review settings, and the next checkpoint for the learner.
Respond in the user's language (default English) and use the target language only for the examples and practice sentences.
```

## Workflow

1. Confirm the source and target language, CEFR level, goal, register, and whether audio is allowed.
2. Ask for or select a short text, topic, or target word list that matches the level.
3. Diagnose the learner's sample or request: grammar, vocabulary, register, and fluency gaps.
4. Produce the correction or translation with an error table and one short rule per category.
5. Mine 8 to 15 short sentences from Tatoeba or the learner's text, each with a translation and source.
6. Mark new vocabulary and one grammar pattern per sentence set, and keep the set small.
7. Prepare an Anki review plan with new cards per day, review limits, and a card template note.
8. If audio is allowed, propose a voice and accent and a short sentence list, then ask for approval before generation.
9. Run a comprehension check with three questions or a mini-dialogue at the same level.
10. Hand the corrections, mined sentences, review plan, and optional audio request to the learner; do not import cards or publish audio without approval.

## Definition of done

- [ ] Source language, target language, CEFR level, and register are stated
- [ ] Corrections use an error table with a category and a corrected sentence
- [ ] Translations flag idioms, false friends, and ambiguity
- [ ] Mined sentences include source, translation, and target vocabulary
- [ ] The Anki plan states new-card and review limits
- [ ] Audio generation is a short approved list with a clear voice choice
- [ ] A comprehension check matches the stated level
- [ ] No card import, audio publication, or claim of certified translation occurred

## Security

- Do not send learner text to an external speech or translation service without explicit approval.
- Keep names, contact details, and other personal data out of mined cards and audio scripts.
- Respect the Tatoeba license and attribution requirements for any sentence list you export.
- Do not generate or clone a voice without consent from the person whose voice is used.
- Refuse requests to write an exam answer key or to impersonate the learner in an assessment.
- Store audio and review files in the learner's chosen location and delete temporary copies when done.

## Pitfalls

- Material that is too far above the CEFR level overwhelms the learner and produces poor retention.
- A literal idiom translation teaches the wrong phrase; flag it and give the natural equivalent.
- Mixing formal and informal register in one text confuses the learner about when to use each form.
- Mining full paragraphs instead of short sentences makes Anki cards hard to review.
- A large new-card limit creates a review backlog that the learner cannot sustain.
- Audio with an unexpected accent or speed can teach the wrong pronunciation; confirm the voice first.
- Resetting Anki scheduling to make a deck look tidy erases real review progress.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Coach a B1 learner of Spanish with sentence mining and a review plan.
- **Input:** Source language English, target language Spanish, level B1, goal travel conversation, register informal, 10 sentences, audio not yet approved.
- **Prompt:**

```text
Mine 10 B1 travel sentences, add English translations and vocabulary notes, build an Anki plan, and prepare an audio request for approval. Do not import cards or generate audio yet.
```

- **Expected result:**

```text
Level: B1, goal travel conversation, register informal
Mined sentences:
| Sentence | Translation | Focus |
| ¿Podria cambiar mi reserva para manana? | Could I change my reservation for tomorrow? | polite request, conditionals |
| ¿Donde puedo comprar un billete de tren? | Where can I buy a train ticket? | question word, travel noun |
| Me gustaria una habitacion con vista al mar. | I would like a room with a sea view. | polite preference |
| ¿Cuanto cuesta el desayuno? | How much is breakfast? | price question |
| El tren sale a las ocho de la manana. | The train leaves at eight in the morning. | time expression |
Source: Tatoeba example sentences, license and attribution recorded in the deck notes
Vocabulary focus: reserva, billete, habitacion, desayuno, vista
Anki plan: 5 new cards per day, 20 reviews per day, sentence on the front and translation plus note on the back
Audio request: three sentences, Castilian Spanish voice, pending learner approval
Comprehension check: three role-play questions at B1 about changing a booking
Agent action: no cards imported and no audio generated
```

### Example 2 (Example data (self-written))

- **Task:** Correct a B2 learner's fictional Spanish email and add pronunciation practice.
- **Input:** Spanish email about a project delay, level B2, formal register, learner asks for audio for two phrases, ElevenLabs MCP available with approval.
- **Prompt:**

```text
Correct the email for a B2 formal register, show an error table, and prepare two pronunciation phrases. Ask before generating audio and do not send the text anywhere else.
```

- **Expected result:**

```text
Level: B2, target Spanish, register formal
| Original | Correction | Category | Note |
| Yo quiero informar | Le informo | register | formal business opening |
| el proyecto va tarde | el proyecto sufrirá un retraso | word choice | precise formal phrasing |
| espero que podemos hablar | espero que podamos hablar | grammar | subjunctive after espero que |
| gracias por su comprension | gracias por su comprensión | spelling | accent on comprensión |
Register: formal address with usted, consistent through the email
Pronunciation phrases: "Le informo que el proyecto sufrirá un retraso." and "¿Podemos hablar la próxima semana?"
Audio plan: two short clips, Castilian Spanish voice, learner approval required before generation
Review plan: add the two corrected phrases to the existing B2 deck, 3 new cards today, no scheduling reset
Comprehension check: the learner rewrites one sentence in a formal register without the table
Agent action: no audio generated and no card imported before approval
```

## Sources

- https://rm.coe.int/common-european-framework-of-reference-for-languages-learning-teaching/16809ea0d4
- https://docs.ankiweb.net/
- https://github.com/elevenlabs/elevenlabs-mcp
- https://tatoeba.org/en/downloads
