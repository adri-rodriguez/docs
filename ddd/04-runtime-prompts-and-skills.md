---
title: "04 · Runtime, Prompts, and Skills"
parent: Dungeon Driven Development
nav_order: 4
permalink: /ddd/04-runtime-prompts-and-skills/
---

## 04. Runtime, Prompts, and Skills

## Runtime Principle

DDD should use real GitHub Copilot repository primitives where possible:

- repository instructions;
- agent instructions;
- prompt files;
- observable tools or skills;
- future clickable UI when supported.

The dungeon skin is presentation. The workflow must still map to recognizable engineering mechanisms.

## Operational Quality Bar

Repository primitives are part of the product.

Agents, prompts, skills and routing rules are not considered ready just because files exist.

They are ready only when a future Copilot session can use them consistently without relying on chat memory.

## Repository Instructions

Canonical file: `.github/copilot-instructions.md`

Expected rules:

```text
Follow the Source of Truth in /docs.
Do not award XP or damage from narrative text.
XP, damage and quest progress must come from validated gameplay events.
Quest Architect creates quests but is not selectable inside active quests.
Silent Scribe maintains product truth when drift is detected.
```

## Prompt Registry

Canonical MVP commands:

| Command | Prompt file | Expected effect |
| --- | --- | --- |
| `#help` | `help.prompt.md` | Lists available commands |
| `#start` | `start.prompt.md` | Shows title screen, player setup and quest selector |
| `#listQuests` | `list-quests.prompt.md` | Lists available and completed quests |
| `#summon` | `summon.prompt.md` | Selects the active agent |
| `#startQuest` | `start-quest.prompt.md` | Starts a quest |
| `#runGate` | `run-gate.prompt.md` | Opens Final Warden gate |
| `#character` | `show-character.prompt.md` | Shows character projection |
| `#replayDemo` | `replay-demo.prompt.md` | Replays validated gameplay events as telemetry |

## Skills

A prompt asks Copilot to reason or act.

A skill produces an observable effect.

Skills are the trust boundary of the game.

If a gameplay consequence affects XP, damage, quest state, character state, gate verdicts or replay, it must come from a skill, deterministic rule or persisted gameplay event.

## Rules

```text
Agents do not award points by talking.
They earn points through validated gameplay events.
```

```text
Responsibility matched != responsibility resolved.
```

```text
Test plan != executed test evidence.
```

```text
Replay does not invent history.
It only re-emits validated gameplay records.
```
