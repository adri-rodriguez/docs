---
title: "05 · Architecture and Telemetry"
parent: Dungeon Driven Development
nav_order: 5
permalink: /ddd/05-architecture-and-telemetry/
---

## 05. Architecture and Telemetry

## MVP Architecture

```text
GitHub Copilot Chat
  -> prompt files / agents
  -> Quest Engine
  -> gameplay ledger
  -> character projection
  -> OpenTelemetry
  -> Aspire Dashboard
```

## Components

| Component | Responsibility |
| --- | --- |
| Copilot Chat | Main dungeon terminal |
| Prompt files | User-facing command surface |
| Agent instructions | Role-specific behavior |
| Quest Engine | Validates state, scoring, damage and gates |
| SQLite ledger | Durable gameplay events and projections |
| OpenTelemetry | Runtime proof and demo timeline |
| Aspire | Visual observability surface |
| Character Sheet | Simple player stats view |

## Ledger

SQLite stores domain-level gameplay records:

- quest started;
- agent selected;
- task triaged;
- responsibility matched;
- responsibility failed;
- evidence recorded;
- XP awarded;
- damage taken;
- gate passed or failed;
- character projection updated;
- quest completed.

It does not store raw OpenTelemetry.

## Telemetry

Telemetry should prove the gameplay:

- which quest ran;
- which agent was selected;
- which responsibility was detected;
- whether the match passed;
- what XP or damage happened;
- what gate verdict occurred;
- whether an event is live or replayed.

## Demo Boundaries

Real in the demo:

- quest and agent selection;
- task triage;
- match and mismatch rules;
- XP, damage and gate consequences;
- evidence records;
- character projection;
- ledger events;
- replay marked as replay.

Prepared or seeded:

- quest board;
- demo user;
- auth state;
- repo baseline;
- golden path;
- failure path.

Never faked:

- scoring outcomes;
- gate verdicts;
- ticket or commit completion;
- character state.
