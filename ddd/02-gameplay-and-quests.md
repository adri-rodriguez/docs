---
title: "02 · Gameplay and Quests"
parent: Dungeon Driven Development
nav_order: 2
permalink: /ddd/02-gameplay-and-quests/
---

## 02. Gameplay and Quests

## What Is Being Gamified

DDD gamifies orchestration decisions.

The player earns or loses progress based on:

- matching work to the right agent;
- respecting responsibility prerequisites;
- producing evidence;
- validating tests separately from test plans;
- opening Final Warden only when the quest is ready;
- keeping product truth aligned after changes.

## Quest Artifact

A Quest Artifact is the structured record for a playable unit of work.

It can be created from:

- a GitHub issue;
- a Copilot task;
- a direct requirement;
- a prepared demo seed.

It must preserve:

- quest id;
- title;
- type;
- rank;
- reward potential;
- main risk;
- source reference when available;
- mission;
- victory conditions;
- internal responsibilities;
- prerequisites;
- test obligations;
- completion summary template.

Quest Architect generation rules are defined in docs/08-quest-architect-generation.md

Quest type guidance is defined in docs/14-quest-types.md

## Visible Quest Page

The visible quest page should show:

- title;
- rank;
- type;
- reward potential;
- main risk;
- mission;
- victory conditions;
- suggested guild roster if available;
- high-level risk cues.

It should not show:

- the current hidden responsibility;
- a fixed guild route;
- exact XP formulas;
- the source ticket on the initial quest page.

Source traceability returns at completion with commit or ticket closure information.

## Progress Markers

Visible quest progress reuses the quest's Victory Conditions.

Default diegetic markers:

```text
DORMANT -> SEALED
```

The player sees which objectives have become sealed, but not a separate checklist of internal responsibilities.

## Quest Lifecycle

Quest-level states:

```text
Draft
Ready
Active
Awaiting task
Awaiting responsibility resolution
Blocked
Awaiting Final Warden
Awaiting Titivillus check
Repairing record
Completed
Failed
Archived
```

Minimum happy path:

```text
Draft
-> Ready
-> Active
-> Awaiting task
-> Awaiting Final Warden
-> Awaiting Titivillus check
-> Completed
```

Mismatch recovery:

```text
wrong agent / task match
-> damage
-> explanation
-> render quest context
-> Awaiting task
```

## Player Identity

At `#start`, the player may set a visible `displayName`.

Fallback name: The Guild Leader

`Guild Leader` is the role label, not necessarily the player's name.

## Start Flow

Recommended entry point: `#start`

Expected flow:

```text
#start
-> optional player name input
-> title screen
-> quest selector
-> selected quest screen
-> start_quest after confirmation
-> agent selection
-> user task
-> triage_user_task
-> match / mismatch
```

Clickable options are preferred when supported, but textual commands remain canonical.
