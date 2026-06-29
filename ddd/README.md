---
title: Dungeon Driven Development
nav_order: 2
has_children: true
permalink: /ddd/
---

# Dungeon Driven Development

Dungeon Driven Development turns AI-assisted software development into a retro RPG where the player's real skill is orchestration quality.

It does not score "how much code the AI wrote." It scores orchestration quality:

- choosing the right agent for the responsibility;
- producing valid evidence;
- respecting quest victory conditions;
- passing Final Warden;
- keeping telemetry and the Source of Truth aligned.

## What Is DDD?

DDD is a gamification framework for **orchestration quality in AI-assisted development**, not code generation. It transforms software development workflows into a dungeon-crawling experience where:

- **Requirements become Quests** — structured missions with clear victory conditions.
- **AI Agents become a Guild** — specialized roles (Arcane Architect, Forge Mage, Sentinel Paladin, etc.) each responsible for specific responsibilities.
- **Good orchestration earns XP** — correct agent selection, valid evidence, and responsible gates reward the player.
- **Bad routing causes damage** — choosing the wrong agent, skipping security review, or premature closure have real consequences.
- **Final Warden enforces gates** — no quest closes without proof and validation.
- **Telemetry proves what happened** — every decision is recorded, replayable, and auditable.
- **Silent Scribe keeps the record aligned** — product truth stays coherent as code and documentation evolve.

### Core Thesis

Most AI development tools focus on **code generation speed**. DDD gamifies the **workflow decisions around AI agents**:

- Defining a quest from real requirements
- Choosing the right agent for the current responsibility  
- Asking the right kind of task
- Producing valid evidence
- Passing gates
- Keeping the Source of Truth aligned

This makes orchestration choices visible, scoreable, and replayable — turning AI reliability from a slide at the end into part of the product experience.

## How the Game Works

### The Gamification Loop

```
quest → agent selection → task triage → responsibility match → evidence → gate → telemetry
```

### Quest Lifecycle

A quest progresses through these states:

```
Draft
  ↓
Ready
  ↓
Active
  ↓
Awaiting task ↔ Awaiting responsibility resolution (with damage recovery)
  ↓
Awaiting Final Warden
  ↓
Awaiting Titivillus check (drift detection)
  ↓
Completed / Failed / Archived
```

### Orchestration Principle

The player is the **Guild Leader**. They orchestrate a small guild of specialized AI agents:

| Agent | Role | Responsibility |
|-------|------|-----------------|
| **Quest Architect** | Quest Planner | Converts requirements into structured Quest Artifacts (pre-gameplay only) |
| **Arcane Architect** | Solution Architect | Design approach, API contracts, execution plans |
| **Forge Mage** | Implementation Engineer | Code changes and implementation evidence |
| **Sentinel Paladin** | Security Reviewer | Authentication, authorization, ownership, and abuse risk review |
| **Oracle of Trials** | QA Engineer | Test planning, coverage analysis, test execution validation |
| **Final Warden** | Reviewer & Gatekeeper | Validates evidence, closes quests, or blocks unsafe work |
| **Silent Scribe** | Maintainer | Updates Source of Truth, keeps docs aligned (outside active gameplay) |

### Responsibility Matching

The hidden skill is not "choosing the strongest agent" — it's **correctly inferring what kind of work the current task actually is**.

**Example matches:**

```
Arcane Architect + "design the endpoint"
→ detected responsibility: Design
→ expected agent: Arcane Architect
→ ✓ MATCH → +Leadership XP
```

```
Oracle of Trials + "design the endpoint"
→ detected responsibility: Design
→ expected agent: Arcane Architect
→ ✗ MISMATCH → -Leadership damage → Quest returns to "Awaiting task"
```

### Damage & Consequences

Damage occurs when:

- The selected agent doesn't match the detected responsibility
- Implementation starts before design evidence exists
- Security is skipped or assigned to the wrong agent
- Test obligations aren't covered
- Final Warden is opened too early
- Implementation exposes user data or weak authentication

A mismatch returns the quest to **Awaiting task** so the player can re-route to the correct agent.

---

## Gamification System

### XP & Scoring

DDD awards XP for **validated orchestration and evidence**, not narrative text.

**Example XP events:**

```
Correct routing to Arcane Architect
  +5 Leadership

Valid API contract evidence produced
  +10 Intelligence

Correct routing to Forge Mage
  +5 Leadership

Implementation behavior verified
  +15 Craftsmanship

Correct routing to Sentinel Paladin
  +5 Leadership

Token auth & user isolation validated
  +15 Defense

Correct routing to Oracle of Trials
  +5 Leadership

Meaningful tests proposed
  +10 Constitution

Executed tests prove behavior
  +5 Constitution

Final Warden closes complete quest
  +10 Discipline
```

### Character Stats

The player (Guild Leader) has eight core stats tied to orchestration quality:

| Stat | Meaning |
|------|---------|
| **Wisdom** | Understanding ambiguity and consequences |
| **Intelligence** | Design and architecture |
| **Defense** | Security and protection |
| **Constitution** | Tests, robustness, and stability |
| **Lore** | Documentation and Source of Truth alignment |
| **Craftsmanship** | Clean implementation |
| **Leadership** | Agent orchestration quality (central stat) |
| **Discipline** | Respect for gates and process |

### Player Profile

```
Adrian - Guild Leader
Title: Risk Spotter
Level: 5
XP: 450/500 to Level 6
Health: 85/100
```

The profile includes:

- `playerId` — unique identifier
- `displayName` — player's visible name
- `guildRoleLabel` — always "Guild Leader"
- `title` — earned progression title
- `level` — current level
- `xp` — current XP
- `xpToNextLevel` — XP needed to level up
- `health` — current health (100 = full)
- `stats` — all eight core stats with deltas
- `lastQuest` — most recent quest title
- `lastGate` — most recent Final Warden verdict

---

## Telemetry & Observability

### Architecture

```
GitHub Copilot Chat
  ↓
Prompt Files / Agent Instructions
  ↓
Quest Engine (validation, scoring, gates)
  ↓
SQLite Ledger (gameplay events)
  ↓
Character Projection (derived player state)
  ↓
OpenTelemetry (runtime events)
  ↓
Aspire Dashboard (visual timeline)
  ↓
Character Sheet Web API (GET /api/me/stats)
```

### SQLite Ledger

The ledger stores **domain-level gameplay records**:

- Quest started / completed / failed
- Agent selected for task
- Task triaged (responsibility detected)
- Responsibility matched / failed
- Evidence recorded
- XP awarded
- Damage taken
- Gate passed / blocked
- Character projection updated

This is **not raw OpenTelemetry** — it's the game state itself.

### Agent Access to Database

Agents **cannot directly query the ledger** during active gameplay. Instead:

1. **Task Triage Function** — When a player selects an agent and submits a task, a triage function:
   - Analyzes the task description
   - Detects the detected responsibility (Design / Implementation / Security / Testing / etc.)
   - Compares against the selected agent
   - Determines Match or Mismatch
   - Writes outcome to the ledger
   - Returns visible feedback to the player

2. **Responsibility Context** — Agents receive:
   - Current quest state (title, mission, progress)
   - Detected responsibility type
   - Previously recorded evidence for this quest
   - Character stats (for context, not for modification)
   - Handoff notes from the previous agent

3. **Evidence Recording** — Agents produce work (design docs, code, test results). This work is:
   - Recorded in the ledger as evidence
   - Validated by the quest engine
   - Projected into character state
   - Made visible in telemetry

### Telemetry Coverage

Telemetry proves the gameplay by recording:

- Which quest ran and when
- Which agent was selected
- Which responsibility was detected
- Whether the match passed
- What XP or damage happened
- What gate verdict occurred
- Whether an event is live or replayed

**OpenTelemetry attributes:**

```
quest_id = "user-stats-gate-001"
quest_title = "The User Stats Gate"
agent_selected = "Arcane Architect"
responsibility_detected = "Design"
responsibility_matched = true
xp_awarded = 5
xp_stat = "Leadership"
damage_taken = 0
gate_verdict = "pass"
event_timestamp = 2026-06-29T14:23:45Z
is_replay = false
original_occurred_at = null
```

### Replay & Audit Trail

Replay exists to restore visual timelines when observability tools restart, but **never fabricates outcomes**:

Replay **must include:**
- `replay = true`
- `original_occurred_at = <original_timestamp>`

Replay **must NOT:**
- Invent XP
- Invent damage
- Change gate results
- Change selected agents
- Pretend to be a new live run

---

## MVP Scope: The User Stats Gate

The first playable slice demonstrates core mechanics:

**Mission:** Create `GET /api/me/stats` endpoint

**Victory Conditions:**
1. Endpoint returns stored stats for the authenticated user
2. Token-based authentication is required
3. Authenticated access is proven
4. Anonymous rejection is proven
5. User isolation is proven (user can't see another user's stats)
6. Match and mismatch consequences are visible
7. Quest closes through Final Warden validation

**Evidence Requirements:**
- Design artifact (API contract)
- Implementation with auth validation
- Security review (user isolation, token validation)
- Test suite (auth success, auth failure, isolation)
- Final Warden sign-off

---

## Repository Map

```
/
├── .github/
│   ├── copilot-instructions.md          [Always-on DDD contract]
│   ├── agents/                          [Agent role definitions]
│   └── prompts/                         [Command surface prompts]
├── .context/                            [Working context & state]
├── docs/                                [Canonical Source of Truth]
│   ├── 01-idea-and-pitch.md
│   ├── 02-gameplay-and-quests.md
│   ├── 03-agents-gates-and-scoring.md
│   ├── 04-runtime-prompts-and-skills.md
│   ├── 05-architecture-and-telemetry.md
│   ├── 06-work-plan.md
│   ├── 09-scoring-and-stats.md
│   ├── 16-telemetry-ledger-and-replay.md
│   └── quests/                          [Quest Artifacts]
├── src/                                 [Implementation code]
├── tests/                               [Test fixtures & suites]
└── assets/                              [Demo assets & ASCII]
```

---

## Product Record

The **canonical product record lives in `/docs/`**. This README is a summary.

For detailed guidance, see:

- **Gameplay & Quests** — `docs/02-gameplay-and-quests.md`
- **Agents & Scoring** — `docs/03-agents-gates-and-scoring.md`
- **Telemetry & Replay** — `docs/16-telemetry-ledger-and-replay.md`
- **Architecture** — `docs/18-architecture-proposal.md`
- **Work Plan** — `docs/06-work-plan.md`

---

## Demo Rule

```
Prepared inputs are allowed.
Fabricated outcomes are not.
Prepared run, real consequences.
```

The MVP demo uses:
- Prepared quest board
- Prepared demo user
- Prepared auth state
- Prepared repo baseline

But all scoring, gates, character progression, and telemetry are **real** — derived from actual orchestration decisions and validated evidence.

---

## Golden Principle

> Every request must be classified before acting.

For gameplay-affecting, state-changing, or closure work, classification happens first:

- **quest-creation** → Quest Architect
- **design** → Arcane Architect
- **implementation** → Forge Mage
- **security** → Sentinel Paladin
- **testing** → Oracle of Trials
- **gate** → Final Warden
- **maintenance** → Silent Scribe

This keeps orchestration explicit and auditable.

---

## Key Phrases

```
Gamify orchestration quality, not code generation.
```

```
The demo is not live chaos.
It is a reproducible dungeon run.
```

```
Prepared inputs are allowed.
Fabricated outcomes are not.
```

```
We built Dungeon Driven Development using Dungeon Driven Development.
```

---

## Current Status

This repository is being prepared as the contest-facing product workspace.

It contains the canonical documentation, architecture, and project context needed to start the demo implementation.

The first playable slice is **The User Stats Gate** — a complete MVP flow demonstrating quest orchestration, agent selection, responsibility matching, security review, testing, and Final Warden gates.
