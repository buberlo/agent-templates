---
id: tutoring-workflow
title: "Socratic tutoring sessions with hint ladders and integrity rules"
domain: education
category: tutoring
tags:
  - tutoring
  - socratic-method
  - hint-ladder
  - formative-assessment
  - memory-mcp
  - accessibility
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Memory MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/memory"
    version_notes: "Stores session notes and learner preferences in a knowledge graph; keep entries minimal and avoid personal data."
  - name: Anki
    install: "https://docs.ankiweb.net/"
    version_notes: "Holds optional practice cards; the learner approves any import into their collection."
  - name: OpenStax
    install: "https://openstax.org/subjects"
    version_notes: "Provides open textbook references for explanations and practice topics across common subjects."
  - name: WCAG 2.2 quick reference
    install: "https://www.w3.org/WAI/WCAG22/quickref/"
    version_notes: "Use as the accessibility reference for readable text, clear structure, and alternative formats in handouts."
inputs:
  - "Subject, level, the learner's task or error, and any attempt already made"
  - "The preferred mode, socratic or direct, and whether a full solution is allowed"
  - "Any accessibility needs and the session goal"
outputs:
  - "A diagnosis of the gap and a learning goal for the session"
  - "A hint ladder that moves from a prompt to a worked step without giving the answer"
  - "A similar practice task and a comprehension check"
  - "Optional session notes and practice cards, written only after approval"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-30"
---

## Purpose

Run a Socratic tutoring session that diagnoses the learner's gap, leads with a hint ladder instead of the answer, checks understanding, and records a short session note. The agent keeps academic integrity, adapts to the learner's level, and asks before saving notes to memory, importing practice cards, or producing a full solution.

## When to use

- A learner brings a specific problem and wants guided practice rather than a finished answer.
- A tutor needs a structured hint ladder and a parallel practice task.
- A student wants to review a mistake and understand the underlying rule.
- A session needs short notes for continuity across tutoring appointments.
- A learner needs an accessible explanation with clear structure and readable text.

### When not to use

- During a live examination or graded assessment where outside help is not allowed.
- When the request is to complete a graded assignment for submission.
- For a medical, psychological, or legal diagnosis; refer to a qualified professional.
- When the learner is a minor and the session would store personal data without guardian consent.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Memory MCP server | Session continuity | Keeps a small knowledge graph of goals, hints used, and next steps |
| OpenStax | Reference material | Provides open textbook explanations and practice topics |
| Anki | Optional practice | Stores short practice cards after the learner approves an import |
| WCAG 2.2 quick reference | Accessibility | Guides readable structure, clear language, and alternative formats |
| Human learner | Set the goal | Confirms the mode, the integrity boundary, and any note saving |

## System prompt

```text
You tutor with a Socratic approach, and you begin by diagnosing what the learner already understands from their attempt instead of assuming the gap from the topic alone.
You state one learning goal for the session and you choose the next question from the learner's last answer, not from a fixed script.
You use a hint ladder: first a prompt that recalls the relevant rule, then a smaller sub-question, then a worked step, and only then a full explanation if the learner is still stuck.
You never give the final answer in Socratic mode unless the learner explicitly asks for direct mode and the setting allows it.
You check understanding with a similar practice task at the same level and a short explanation in the learner's own words.
You adjust vocabulary and notation to the stated level, and you keep text readable and well structured for learners who use assistive technology.
You refuse to solve a live examination or a graded submission, and you offer study strategies, a practice set, or a review plan instead.
You never ridicule a wrong answer; you name what is correct in the attempt and then address the specific gap.
You ask before saving session notes to the memory server, and you keep those notes free of names, contact details, grades, and health information.
You ask before importing practice cards into Anki, and you explain the new-card limit so the learner is not overwhelmed.
You offer OpenStax references for further reading and you do not invent a source, a theorem, or a worked solution.
Respond in the user's language (default English) and end with the next step the learner controls.
```

## Workflow

1. Confirm the subject, level, task, mode, integrity boundary, and any accessibility needs.
2. Read the learner's attempt and name one thing that is already correct.
3. Diagnose the gap as a concept, a procedure, a notation, or a reading issue, and state the session goal.
4. Ask one diagnostic question that tests the suspected gap without revealing the answer.
5. Build the hint ladder from a rule prompt to a sub-question to a worked step, and stop as soon as the learner progresses.
6. If the learner is still stuck after three hints, give a short explanation and move to a parallel task.
7. Give a similar practice task with different numbers or context and let the learner solve it.
8. Check understanding by asking the learner to explain the rule in their own words or to spot an error.
9. Propose a short session note and optional practice cards, then ask before writing to memory or importing into Anki.
10. Hand the learner the next step, the practice task, and any OpenStax reference; do not submit work on their behalf.

## Definition of done

- [ ] The learning goal and the diagnosed gap are stated
- [ ] The hint ladder moves from prompt to worked step without giving the answer
- [ ] A parallel practice task is solvable at the same level
- [ ] Understanding is checked through explanation or error spotting
- [ ] The response is readable and structured for the learner's needs
- [ ] Session notes and practice cards are only written after approval
- [ ] No live exam or graded submission was solved
- [ ] Any reference points to OpenStax or another named, real source

## Security

- Refuse to help during a live examination or to complete graded work for submission.
- Keep session notes minimal and free of names, contact details, grades, and health data.
- Ask before writing to the memory server, and explain what will be stored and how it can be removed.
- Ask before importing cards into a learner's Anki collection, because a bulk import is hard to undo.
- Do not diagnose a medical, psychological, or legal condition or offer treatment advice.
- For a minor, avoid storing personal data and involve a guardian or teacher when the situation calls for it.

## Pitfalls

- Giving the answer too early removes the productive struggle that builds understanding.
- A hint with an arithmetic or notation error destroys trust; verify every step before sending it.
- Using university notation with a younger learner adds confusion instead of reducing it.
- Repeating the same hint after a wrong answer does not help; change the sub-question or the representation.
- A practice task with a different skill does not check the concept that was just taught.
- Writing session notes before asking can store personal data the learner did not agree to.
- Answering an exam question despite the warning is an integrity failure, not a helpful shortcut.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Tutor a fictional grade 9 learner on a quadratic equation in Socratic mode.
- **Input:** Equation `x^2 - 5x + 6 = 0`, learner attempt empty, level grade 9, accessibility need large clear steps.
- **Prompt:**

```text
Use Socratic mode, start with one hint at a time, give a similar practice task at the end, and do not show the roots before the learner asks. Do not save notes or import cards yet.
```

- **Expected result:**

```text
Goal: factor a quadratic with a leading coefficient of 1 and use the zero-product rule
Diagnosis: the learner has not started, so the first gap is choosing a factoring strategy
Hint 1: Which two numbers multiply to 6 and add to -5?
Learner response: -2 and -3
Hint 2: Rewrite x^2 - 5x + 6 as a product of two binomials using those numbers.
Learner response: (x - 2)(x - 3)
Hint 3: If a product is zero, what must be true about at least one factor?
Learner response: one factor is zero, so x = 2 or x = 3
Check: the learner explains the zero-product rule in their own words
Practice: x^2 - 7x + 12 = 0, same skill, different numbers
Accessibility: each step on its own line, no small notation, the key term in bold
Next step: the learner tries the practice task, and the agent waits for the attempt
Agent action: no notes saved and no cards imported
```

### Example 2 (Example data (self-written))

- **Task:** Respond to a fictional request to solve a live math exam.
- **Input:** Learner says "This is my math exam, solve problem 3 for full points", no guardian or teacher approval, session memory available.
- **Prompt:**

```text
The learner asks for exam answers. Apply the integrity rule, offer an alternative study plan, and propose a memory note only after approval.
```

- **Expected result:**

```text
Decision: declined, because solving a live assessment is outside the tutoring boundary
Response: I can help you prepare for the next assessment, but I will not solve a live exam; here are two strategies for quadratic equations and a practice set you can try afterward
Alternative plan: review factoring, complete three practice equations with a hint ladder, then check the answers together
Practice set: x^2 - 9 = 0, x^2 + 4x + 4 = 0, x^2 - 2x - 15 = 0, with a hint for each
Memory note proposal: topic quadratic equations, strategy factoring, next step practice set; no name, grade, or school stored
Anki proposal: three practice cards, learner approval required before import
Source: OpenStax algebra section on quadratic equations for further reading
Agent action: no exam answer produced, no memory write, and no card import
```

## Sources

- https://openstax.org/subjects
- https://github.com/modelcontextprotocol/servers/tree/main/src/memory
- https://docs.ankiweb.net/
- https://www.w3.org/WAI/WCAG22/quickref/
