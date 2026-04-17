> **Spec Layer:** L2 — Clarification | [Spec Index](README.md)

# External Task Source Integration

Timebudget is a hub that aggregates tasks from multiple external systems. Each external system owns its domain logic; timebudget provides a unified interface for tracking time, scheduling, and habit context against those tasks.

---

## 1. What Is an External Task Source

An external task source is any third-party system that has a concept of tasks and registers with timebudget via the integration API. Examples:

| Source | Domain Logic Owned by Source |
|---|---|
| JIRA / Linear | Engineering tickets, sprints, story points |
| Apple Reminders | Simple reminders and lists |
| Trip planning app | Routes, stops, packing checklists |
| Financial tracking app | Spending goals, savings targets (e.g., via Plaid or Finicity) |
| Any system with tasks | Source-specific concepts |

Timebudget does not replicate the source's domain model. It only mirrors the tasks that the source explicitly pushes in.

---

## 2. Registration

External sources register with timebudget by creating an **integration record** that includes:

- Source name and icon (displayed in the task list to indicate origin)
- Webhook endpoint for receiving state-change callbacks from timebudget
- OAuth scopes requested (read, write, or both)
- The account(s) the integration applies to

Registration is managed via the Settings screen and the GraphQL API.

---

## 3. Task Mirroring

When an external source pushes a task into timebudget, it is created as a native activity with:

- All standard activity fields (title, description, tags, metadata, scheduled start, estimated duration, location)
- An `externalSourceId` and `externalTaskId` linking it back to the origin
- A `sourceLabel` displayed on the task card (e.g., "JIRA", "Reminders")

Mirrored tasks support all native timebudget features: time tracking, scheduling, triggers, habit context, prerequisite linking, and planning mode.

---

## 4. Bidirectional State Sync

State changes flow in both directions:

**External → Timebudget:**
- Source pushes task creation, updates, and deletion via GraphQL mutations
- Source can update any standard field (title, description, due date, estimated duration, tags)
- Source can set and clear manual events programmatically (e.g., a trip planning app sets `Trip: Chicago Active = true` when a trip begins; timebudget rules can respond to this state)

**Timebudget → External:**
- When a mirrored task is completed in timebudget, a completion callback fires to the source's registered webhook
- Time-tracking data (elapsed seconds, interruption count) is included in the callback payload
- Sources can choose which callbacks to subscribe to (completion, cancellation, reschedule)

---

## 5. Conflict Behavior

If a mirrored task is updated simultaneously by both the external source and the user in timebudget, the conflict is treated identically to a concurrent mutation conflict between two timebudget devices (see [Decision - Data Architecture.md](Decision%20-%20Data%20Architecture.md)). The user resolves it in the standard conflict resolution UI.

---

## 6. Planned Integration Examples

These integrations are planned but not required for initial implementation:

**Financial tracking (Plaid / Finicity):**
A financial app tracks spending and savings against goals. It pushes recurring tasks into timebudget such as "Save $1,000 this month toward land purchase." The task appears in the user's task list as a normal recurring activity. The financial app updates the task's metadata with current progress (e.g., `saved_so_far: 500`); timebudget displays this as task metadata. Partial completion is recorded as metadata, not as task completion — the task is only marked complete by the source when the goal is fully met.

**Trip planning:**
A trip planning app owns routes, stops, and packing logic. It pushes individual action tasks into timebudget (e.g., "Pack plumbing tools," "Drive to mother's house," "Fix kitchen leak") with appropriate locations, prerequisites, and tags. Timebudget handles scheduling and time tracking; the trip planning app handles itinerary logic.
