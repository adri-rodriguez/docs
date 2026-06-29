---
title: "03 · Agents, Gates, and Scoring"
parent: Dungeon Driven Development
nav_order: 3
permalink: /ddd/03-agents-gates-and-scoring/
---

## 03. Agents, Gates, and Scoring

## Role Separation

```text
Quest Architect creates the quest.
Playable agents execute or review responsibilities.
Final Warden closes or blocks the quest.
Silent Scribe repairs the product record when drift is detected.
```

## Orchestration Principle

Dungeon Driven Development does not require a separate orchestration agent for the MVP.

The primary GitHub Copilot session is the orchestration surface.

Canonical routing flow:

```text
user request
-> repository instructions load
-> prompt or command selects the current mode
-> task triage infers responsibility
-> expected agent is derived from responsibility
-> selected agent is compared with expected agent
-> match or mismatch consequences apply
```

This keeps orchestration visible inside the repository instead of hiding it in an external workflow service.

## Agent Definition Standard

Agent files in `.github/agents/` are not flavor text.

Each agent definition should specify:

- mission and playable purpose;
- responsibilities and non-responsibilities;
- evidence it is expected to produce or validate;
- allowed prompts and likely commands;
- handoff conditions;
- mismatch or escalation conditions;
- the repository areas it primarily influences.

An agent is only considered production-ready when a future session can recover how to use it without relying on memory from a previous chat.

## MVP Playable Guild

| Visible name | Technical role | Playable responsibility |
| --- | --- | --- |
| Arcane Architect | Solution Architect | Design approach, API contract and execution plan |
| Forge Mage | Implementation Engineer | Implement code changes |
| Sentinel Paladin | Security Reviewer | Review auth, authorization, ownership and abuse risk |
| Oracle of Trials | QA Engineer | Propose or generate tests and review coverage |
| Final Warden | Final Reviewer | Validate evidence and close or block the quest |

## Responsibility Match

Agent selection is not task execution.

The hidden skill is correctly inferring what kind of work the current step actually is.

Canonical flow:

```text
select agent
-> user asks task
-> triage_user_task detects responsibility
-> compare selected agent vs expected responsibility
-> match or mismatch
```

## Scoring

MVP scoring is intentionally lightweight.

XP can be awarded for:

- correct responsibility routing;
- valid design evidence;
- working implementation evidence;
- valid security review;
- meaningful test plan;
- executed test evidence;
- clean gate closure.

## Final Warden

Final Warden validates:

- victory conditions;
- required responsibilities;
- evidence records;
- security review;
- test plan and executed test evidence;
- no premature or unsafe closure.

Final Warden may:

- pass the quest;
- block the quest;
- request missing evidence;
- trigger Titivillus check after a pass.
