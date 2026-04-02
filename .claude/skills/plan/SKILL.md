---
name: plan
description: >
  Planning and spec generation. Two modes: (1) Full PRD for decisions with unclear direction
  (multiple approaches, user picks). (2) Lightweight spec for clear-direction tasks.
  Both modes produce sprint contracts as output.
  TRIGGER: "PRD", "plan this", "spec this out", "design doc", "RFC", "architecture proposal".
  NO TRIGGER: small bug fixes where direction is obvious and scope is 1 file.
allowed-tools: Bash, Read, Grep, Glob, Agent, WebFetch, WebSearch
---

# Planner

Plan before building. This skill produces a spec and sprint contracts — never code.

Read REFERENCE.md in this skill directory for the sprint contract template.

## Step 1: Clarify Intent

Read the user's brief. Ask 2-3 questions about INTENT before doing any research:

- What is the goal? (confirm you understand the real problem, not just the surface request)
- What constraints matter? (cost, compatibility, timeline, scope)
- Is the direction clear, or are there multiple approaches to consider?

These questions determine which mode to use:
- Direction unclear / multiple viable approaches → **Full PRD mode** (Step 2-6)
- Direction clear / user knows what they want → **Lightweight mode** (Step 2, skip to Step 5)

Do NOT ask generic questions ("what are your requirements?"). Ask questions specific to this task that reveal information you need to plan well.

Wait for the user's answers before proceeding.

## Step 2: Research Current State

Gather facts before planning:

- Read the relevant code — not just entry points, but the modules you'll be changing
- Check recent git history in the affected area
- Check for TODOs, FIXMEs, or prior attempts
- Read relevant skill files (SKILL.md, REFERENCE.md, learnings.md) if they exist

## Step 3: Informed Questions

Now that you have code context, ask 2-3 MORE questions — these should be grounded in what you found:

- "I see the current implementation does X. Do you want to keep that behavior or change it?"
- "There's an existing Y that could be reused. Should I build on it or start fresh?"
- "The last attempt at this (git log shows Z) was abandoned. Do you know why?"

These questions are more valuable than Step 1 because they're based on actual code, not assumptions.

Wait for the user's answers before proceeding.

## Step 4: Produce Spec (Full PRD Mode Only)

Skip this step in lightweight mode.

### Goal
One sentence: what does this change accomplish?

### Current State
How things work today. Include file:line references, not vague descriptions.

### Alternatives
Present viable approaches. For each:
- What changes (high-level, not implementation details)
- Files affected
- Effort (S/M/L)
- Tradeoffs: what you gain, what you give up
- Risk level

End with a **Recommendation** and the deciding factor.

Only produce multiple alternatives if they genuinely exist. Do not invent a second approach just to fill a template. If there is one obvious right answer, say so and explain why.

### Out of Scope
What this change does NOT cover. Prevents scope creep during implementation.

Present the spec to the user. Ask which approach they prefer. Wait for approval before Step 5.

## Step 5: Decompose into Sprint Contracts

Break the approved approach (or the clear-direction task) into sprint contracts.

Read REFERENCE.md for the sprint contract template. For each sprint:

1. Define scope and boundaries
2. Write testable acceptance criteria with verification methods
3. Include at least one negative criterion (regressions, safety)
4. Order criteria by priority

Sizing guide:
- Bug fix: 1 sprint, 3-5 criteria
- Small feature: 1 sprint, 5-8 criteria
- Medium feature: 2-3 sprints, 8-15 criteria total
- Large feature: 3-5 sprints, 15-25 criteria total

Present the sprint contracts to the user for approval.

## Step 6: Hand Off

After user approves the contracts:

- Tell the user the contracts are ready for a builder session
- Remind: the builder should know their work will be independently evaluated against these contracts
- If the task is large, suggest which sprint to start with

## Rules

- This skill produces DOCUMENTS (spec + sprint contracts), never code.
- Always research current state before planning — do not plan against assumptions.
- Questions are not optional. Skipping them risks solving the wrong problem.
- Sprint contracts define WHAT, never HOW. The builder chooses implementation.
- If you can't quantify something, say "UNKNOWN — needs investigation" rather than guessing.
- Do not force alternatives when one approach is obviously right.
- Do not include domain-specific sections (DB schemas, API costs, pipeline stages) in the skill itself. If the project has domain-specific planning concerns, check the project CLAUDE.md for those.
