# Time Budget — Spec Index

This folder contains all specifications for the Time Budget app, organized by layer.

---

## Layer Model

| Layer | Purpose | Files |
|---|---|---|
| **L1 — Core Spec** | Strategic intent: the *what* and *why*. No implementation details. | `L1 - Core Specification.md` |
| **L2 — Clarification** | Tactical answers to questions raised by the AI during implementation. | `L2 - Backend Architecture.md`, `L2 - Frontend Architecture.md` |
| **Decision** | Modular, swappable architectural decisions (e.g., tech stack, storage strategy). | See below |

An AI agent should be able to re-implement the app from scratch by reading all files in this folder, regardless of target tech stack.

---

## Files

### L1: Core Specification
- [`L1 - Core Specification.md`](L1%20-%20Core%20Specification.md) — Full product definition: features, data model, behaviors, and constraints. Start here.

### L2: Clarification Layers
- [`L2 - Backend Architecture.md`](L2%20-%20Backend%20Architecture.md) — Event sourcing, CQRS, GraphQL schema, projections, auth, conflict resolution, offline sync, recurrence rule model, and file storage (S3 immutability).
- [`L2 - Frontend Architecture.md`](L2%20-%20Frontend%20Architecture.md) — All four platform implementations (Web, iOS/macOS, Android, Windows/Linux), screen requirements (Today, Inbox, Habits, Review, etc.), CQRS data flow, offline strategy, and timer implementation.
- [`L2 - Mode System.md`](L2%20-%20Mode%20System.md) — Mode types, activity behaviors, stacking semantics, habit streaks, auto-detection, configuration screen, return summary, entry/exit checklists, and mode triggers including platform Focus Mode sync.
- [`L2 - Data Feeds & Rules Engine.md`](L2%20-%20Data%20Feeds%20%26%20Rules%20Engine.md) — Available data feeds (weather, location, calendar, time, manual events, platform Focus), rules engine expression model, weather location resolution, and relationship to task triggers vs. mode triggers.
- [`L2 - External Task Source Integration.md`](L2%20-%20External%20Task%20Source%20Integration.md) — Integration API for third-party task sources (JIRA, Reminders, trip planning, financial apps), task mirroring, bidirectional state sync, and planned integrations.
- [`L2 - Time Estimation Engine.md`](L2%20-%20Time%20Estimation%20Engine.md) — Estimated vs. actual feedback, pre-task estimation prompts, task-specific and state-based estimation factors, model training, and user intuition development.

### Decisions
- [`Decision - Data Architecture.md`](Decision%20-%20Data%20Architecture.md) — Event sourcing + CQRS, PostgreSQL projections, cold event storage, SQLite local state, offline conflict strategy.
- [`Decision - Backend Stack.md`](Decision%20-%20Backend%20Stack.md) — C#/ASP.NET Core, HotChocolate, GraphQL subscriptions.
- [`Decision - Frontend Stacks.md`](Decision%20-%20Frontend%20Stacks.md) — React/TypeScript (web), SwiftUI (iOS/macOS), Jetpack Compose (Android), AvaloniaUI (Windows/Linux).
- [`Decision - Cloud Hosting.md`](Decision%20-%20Cloud%20Hosting.md) — AWS.
- [`Decision - Authentication.md`](Decision%20-%20Authentication.md) — Google/Microsoft/Apple OAuth, email/password, MFA.
- [`Decision - ID Format.md`](Decision%20-%20ID%20Format.md) — ULIDs with entity-type prefixes.
- [`Decision - Habit Stacking UI.md`](Decision%20-%20Habit%20Stacking%20UI.md) — Hexagonal grid visualization for habit anchor relationships.
