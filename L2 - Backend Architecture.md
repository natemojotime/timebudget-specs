> **Spec Layer:** L2 — Clarification | [Spec Index](README.md)

# Backend Architecture Design

**Phase 2 - Detailed Backend Design for Time Budget App**

---

## 0. Architectural Conventions & Constraints

### ID Prefixes (Entity Type Clarity)

All IDs use ULID format with a prefix indicating entity type, making IDs self-documenting and preventing accidental type confusion:

**Entity Type Prefixes:**
- `person-` — Person (unique human identity; can have multiple accounts)
- `account-` — Account (login credential: OAuth provider + email, or email/password)
- `activity-` — Activity (work item or time block)
- `activity-template-` — Activity template (blueprint for recurring activities)
- `habit-` — Habit
- `event-` — Event (stored in event sourcing store)
- `conflict-` — Conflict (detected scheduling or concurrent mutation conflict)
- `observation-` — Activity observation (state snapshot for delegated/observation-mode tracking)
- `tag-` — Activity tag
- `device-` — Device (for login tracking)
- `person-link-` — Person-account link record (for multi-account tracking)

Benefits:
- IDs are self-documenting and debugger-friendly
- Client-side validation can occur before API calls
- Eliminates type confusion in APIs and logs

### Event Sourcing: Aggregate Roots & Event Mapping

All state changes are immutable events. Events are append-only to the PostgreSQL event store, then projected into read models.

**Core principle:** All events for the same entity aggregate under its root ID. For example, all events modifying an activity (start, pause, resume, complete, rename, etc.) share the same `activity-{id}` as the aggregate root.

Query pattern: `SELECT * FROM events WHERE aggregate_id = 'activity-abc123' ORDER BY version` reconstructs the full history of a single activity.

Each event includes:
- `aggregateId` — the root entity being modified
- `aggregateType` — category ("activity", "habit", "person", "account")
- `eventId` — unique event identifier
- `eventType` — event name ("ActivityStartedEvent", "ActivityPausedEvent", etc.)
- `version` — aggregate version after this event
- `timestamp` — when the event occurred
- `data` — event-specific payload

**Aggregate roots in Time Budget:**
- `person-*` — PersonCreatedEvent, AccountLinkedEvent, etc.
- `account-*` — AccountCreatedEvent, etc.
- `activity-*` — ActivityCreatedEvent, ActivityStartedEvent, ActivityPausedEvent, ActivityCompletedEvent, ActivityInterruptedEvent, etc.
- `activity-template-*` — ActivityTemplateCreatedEvent, RecurrenceInstanceCreatedEvent, RecurrenceTerminatedEvent
- `habit-*` — HabitCheckedEvent, HabitMissedEvent, ActivityUpgradedToHabitEvent, HabitDowngradedToActivityEvent
- `conflict-*` — ScheduleConflictDetectedEvent, ScheduleConflictResolvedEvent, ConcurrentMutationConflictDetectedEvent, ConcurrentMutationConflictResolvedEvent

### CQRS → GraphQL Mapping

Maintain a 1:1 mapping between mutations, commands, events, and queries:

| Mutation | Command | Event(s) | Projection Query |
|---|---|---|---|
| `createActivity()` | CreateActivityCmd | ActivityCreatedEvent | `activity()`, `activities()` |
| `startActivity()` | StartActivityCmd | ActivityStartedEvent | `activity()` (state field) |
| `pauseActivity()` | PauseActivityCmd | ActivityPausedEvent | `activity()` (state, elapsedSeconds, interruptionCount) |
| `resumeActivity()` | ResumeActivityCmd | ActivityResumedEvent | `activity()` (state) |
| `completeActivity()` | CompleteActivityCmd | ActivityCompletedEvent | `activity()` (state, completedAt) |
| `recordActivityObservation()` | RecordActivityObservationCmd | ActivityObservationRecordedEvent | `activityObservations()`, `activity()` (elapsedSeconds) |
| `linkAccountToMyPerson()` | LinkAccountCmd | AccountLinkedToPersonEvent | `myAccounts()` |
| `upgradeActivityToHabit()` | UpgradeActivityCmd | ActivityUpgradedToHabitEvent | `habits()`, `habit()` |

Benefits:
- Clear mapping: every GraphQL mutation has a corresponding event
- Audit trail: can replay events to rebuild any state
- Testing: mutations → events → projections can be tested separately

### Read Model Projection Strategy

Projections are built from events and updated asynchronously (every 100–500ms). Each projection table corresponds to one GraphQL type:

- `ActivityCreatedEvent` → updates `activities_projection` (create row)
- `ActivityStartedEvent` → updates `activities_projection` (state = ACTIVE, startedAt)
- `ActivityPausedEvent` → updates `activities_projection` (state = PAUSED, totalElapsedSeconds, interruptionCount++)
- `ActivityCompletedEvent` → updates `activities_projection` (state = COMPLETED, completedAt, totalElapsedSeconds)
- `ActivityObservationRecordedEvent` → updates `activities_projection` (observations array, estimate elapsedSeconds)

---

## 1. Domain Events (Event Sourcing Core)

All state changes are immutable events appended to the event store.

### Event Structure & Versioning

Each event includes a base structure with type-specific fields:

**Base fields (all events):**
- `aggregateId` — entity being modified (e.g., "activity-abc123", "person-def456")
- `aggregateType` — category of entity ("activity", "account", "habit", etc.)
- `eventId` — unique event identifier
- `eventType` — event class name (e.g., "ActivityStartedEvent", "HabitCheckedEvent")
- `eventVersion` — schema version of this event type (allows schema evolution)
- `version` — aggregate version after this event
- `timestamp` — when the event occurred
- `data` — event-specific payload (see event type details below)

**Event Versioning Strategy:**
- `eventVersion` tracks schema evolution; allows old event handlers to coexist with new ones for ≥31 days
- Enables safe schema changes without data loss
- Dead-letter queue catches unparseable events for manual re-processing

### Person / Account / User Model

**Terminology:**
- **Person:** Unique human identity (can have multiple accounts, or no account at all)
- **Account:** Login credential (OAuth provider + email, or email/password)
- **User:** Deprecated term; use "Person" or "Account" in new code

**Relationships:**
A Person can have multiple Accounts. Example: a person with Google OAuth login (personal@gmail.com) and a Microsoft OAuth login (work@company.com) are both linked to the same Person.

A Person can exist without any linked Account. This supports recording observations for people who don't have login credentials (e.g., children, family members delegated chores).

**Operations:**
- MergePeople: consolidate multiple persons into one (all accounts move)
- SplitPerson: move one or more accounts to a new person (person splits into two)

### Activity Instance Events

Activities represent work items or time blocks.

**ActivityCreatedEvent** — fired when a new activity is created
- Key fields: title, description, scheduledStart (when scheduled), estimatedMinutes (expected effort), accountId, personId
- Sets initial state to `Todo`
- Can link to an activity template if recurring

**ActivityStartedEvent** — fired when user starts an activity
- Key fields: activityId, startedAt timestamp, accountId
- Transitions state from Todo or Paused to Active
- Cross-account: if this person has a running activity in another account, that activity is paused (ActivityInterruptedEvent)

**ActivityPausedEvent** — fired when user pauses an activity
- Key fields: activityId, pausedAt timestamp, elapsedSeconds (elapsed since start), accountId
- Transitions state from Active to Paused
- Increments `interruptionCount` (tracks how many times this activity was paused)

**ActivityResumedEvent** — fired when user resumes a paused activity
- Key fields: activityId, resumedAt timestamp, accountId
- Transitions state from Paused to Active

**ActivityCompletedEvent** — fired when user completes an activity
- Key fields: activityId, completedAt timestamp, totalElapsedSeconds (total time across all sessions), accountId
- Transitions state to Completed
- If activity has sub-tasks, sub-tasks become available to start

**ActivityCancelledEvent** — fired when user cancels an activity before starting or during execution
- Key fields: activityId, reason (optional), accountId

**ActivityTerminatedEvent** — fired when user abandons a running/paused activity without completing it
- Key fields: activityId, reason (optional), accountId

**ActivityRenamedEvent, ActivityDescriptionUpdatedEvent** — fired when activity metadata is updated

**ActivityMetadataUpdatedEvent, ActivityPrerequisiteAddedEvent, ActivityPrerequisiteRemovedEvent** — for structured metadata and dependency management

**ActivityInterruptedEvent** — fired when an activity in one account pauses an activity in another account of the same person
- Indicates the reason: "new_activity_started_in_other_account"
- Tracks: which activity was interrupted, which activity caused it, when

**ActivityInterruptedByOtherAccountEvent** — variant used for cross-account tracking

**ActivityExtendedEvent** — fired when an activity runs over its allocated time
- Allows tracking of activities that go longer than planned

**ActivityConfirmedForTodayEvent** — fired when the user explicitly commits to doing a task today
- Key fields: activityId, confirmedDate (the calendar date; always today when fired from the UI), accountId
- Appends confirmedDate to the activity's confirmedDates list; drives the Confirmed vs. Unconfirmed sections on the Today Screen
- The UI only permits confirming for the current date; confirmedDate is included in the event for auditability

**ReviewSessionStartedEvent** — fired when the user enters the Review Screen
- Key fields: accountId, personId, startedAt
- Used to suppress the review prompt across all devices until the next cadence

**ActivityObservationRecordedEvent** — fired for activities with `trackingMode = observation`
- Key fields: activityId, observedAt (when the state was observed, may be backdated), observedState (not_started, in_progress, paused, completed), recordedByPersonId (person who recorded it), note (optional context)
- Supports delegation scenarios: a parent records a child's task progress without the child having a timer running
- Supports persons without accounts (recordedByPersonId is a Person ID, not necessarily linked to an Account)

### Activity Template & Recurrence Events

**ActivityTemplateCreatedEvent** — fired when a recurring activity template is created
- Key fields: activityTemplateId, title, description, type, recurrenceSpectrum (see Section 2 for spectrum model)
- Optional: endDate (stop generating instances after), maxOccurrences (stop after N instances)
- Immutable after creation; to modify, cancel and recreate

**RecurrenceInstanceCreatedEvent** — fired when a recurrence instance is generated from a template
- Creates a new independent Activity aggregate
- Copies recurrenceSpectrum from template, with relative-to-activity references resolved
- Key fields: instanceId, activityTemplateId, occurrenceNumber (1st, 2nd, 3rd, etc.)

**RecurrenceTerminatedEvent** — fired when a recurring activity template stops generating new instances
- No effect on already-created instances (they remain independent)

### Habit Events

**ActivityMarkedEligibleForHabitEvent** — marks a regular activity as eligible to become a habit if completed consistently

**ActivityUpgradedToHabitEvent** — fired when an activity is converted to a habit
- Automatic trigger: activity completes all of its recurrence instances consistently
- Or: manual request by user

**HabitCheckedEvent** — fired when user checks a habit (inverted check: check when NOT done)
- Key fields: habitId, checkedOn (the date), timestamp

**HabitMissedEvent** — fired when a habit is missed (implicitly: user didn't mark it as done when they should have)

**HabitDowngradedToActivityEvent** — fired when a habit is broken and converted back to a regular activity
- Triggered by: user explicitly misses the habit, or configurable auto-downgrade criteria

**HabitUpgradedFromActivityEvent** — fired when a regular activity is manually upgraded to a habit

### Scheduled Conflict Resolution Events

**ScheduleConflictDetectedEvent** — fired when two activities overlap in time
- Key fields: conflictId, activity1Id, activity2Id, conflictingTimeRange (start/end), conflictDurationMinutes
- Includes: `suggestedResolutions` (array of LLM-generated suggestions with confidence scores)
- Status: UNRESOLVED (awaiting user resolution)

**ScheduleConflictResolvedEvent** — fired when a scheduling conflict is resolved
- Key fields: conflictId, resolutionType (RESCHEDULE, DELAY, SPLIT, COMPRESS, DELEGATE, or ACCEPT)
- Includes: resolutionDetails (activity-specific changes), userChose (boolean: true if accepted LLM suggestion, false if manual)

**ActivityRescheduledEvent** — fired when an activity's scheduled time is changed
- Includes reason (if from conflict resolution) or "manual reschedule"

### Concurrent Mutation Conflict Events

**ConcurrentMutationConflictDetectedEvent** — fired when two devices edit the same entity concurrently
- Includes: divergent events from each side, read model snapshots at key points
- Provides: nRulesEvaluation (rules checked, reasons for rejection)
- Status: UNRESOLVED

**ConcurrentMutationConflictResolvedEvent** — fired when user resolves a concurrent mutation conflict
- Includes: resolutionType (NRULES_AUTO, MANUAL_USER_CHOICE, or MANUAL_MERGE)
- Includes: appliedEvents (the resolved event sequence)

---

## 2. Recurrence Rules: Frequency Spectrum Model

Recurrence is modeled as an array of **frequency components** that compose to create the final schedule, inspired by FFT decomposition and CRON's multi-dimensional approach.

### Philosophy

Instead of nested exception rules, represent complex recurrence as independent frequency components with add/subtract operators:

**Example:** "Every weekday except US holidays except Thanksgiving"
- Add: all weekdays
- Subtract: US holidays (all of them)
- Add: US Thanksgiving specifically (exception to the exception)

### Spectrum Component

Each component specifies:
- `op` — "add" (include instances) or "subtract" (exclude instances)
- `frequency` — base rule type: "minutes", "hours", "days", "weeks", "months", "years", or named days ("Mondays", "Tuesdays", etc.), time periods ("mornings", "afternoons", "evenings"), or special keywords ("holidays", "activity_tag", "relative_to_last_instance", "relative_to_activity")
- `interval` — repeat every N units (e.g., every 2 weeks)
- `timeOfDay` — specific time in HH:MM format (e.g., "09:00", "14:30")
- `byWeekday` — filter to specific days of week (MO, TU, WE, TH, FR, SA, SU)
- `byMonth` — filter to specific months (1-12)
- `byMonthDay` — filter to specific days of month (1-31, or -1 = last day)
- `byHour` — filter to specific hours (0-23)
- `holidayNames` — for holiday frequency (e.g., "US_THANKSGIVING", "EASTER")
- `countryCode` — country context for holiday resolution
- `tag` — for activity_tag frequency, tag name to match
- `relativeToActivityId` — when relative to another activity
- `relativeToLastCompletion` — relative to last completion time (vs. scheduled time)
- `offset` — offset duration (e.g., "15 minutes after completion")
- `startDate`, `endDate` — when this component becomes/stops being active
- `occurrences` — stop component after N occurrences
- `priority` — higher priority overrides lower (default 0)
- `temporaryOverride` — explicitly temporary component (expires at endDate)

### Example Spectra

**"The Saturday 4-5 weeks before major holidays":**
Add component: relative_to_activity (US Thanksgiving), offset -4 weeks, byWeekday [SA]
Add component: relative_to_activity (US Christmas), offset -4 weeks, byWeekday [SA]
(repeat for each holiday)

**"Debrief 15 minutes after Focus Session completes":**
Add component: relative_to_activity (focus-session-id), relativeToLastCompletion=true, offset +15 minutes

**"Temporary skip Fridays for one month":**
Subtract component: Fridays, startDate=2026-03-18, endDate=2026-04-18, priority=100

### Evaluation Algorithm

To generate actual instances from a spectrum over a date range:
1. Sort components by priority (lower first, so high-priority components override)
2. For each component:
   - Generate all instances matching that component's frequency
   - If op=add: include them
   - If op=subtract: exclude them
3. Return the set of final instance dates

### Storage

Recurrence spectrum is stored as a field on:
- `ActivityTemplateCreatedEvent` — for templates
- `ActivityCreatedEvent` — for one-off recurring activities
- `RecurrenceInstanceCreatedEvent` — copy of spectrum with relative references resolved

Also stored: `recurrenceDisplayText` (simplified text like "Every weekday except holidays") for UI display.

### LLM-Powered Natural Language Parsing

Users can describe complex recurrence in natural language. The API parses this to a spectrum:

**Input:** "Every weekday except holidays"
**Output:**
- Spectrum with components: (add weekdays), (subtract holidays)
- displayText: "Every weekday except holidays"
- confidence: 0.95

---

## 3. GraphQL Schema

The GraphQL API exposes queries, mutations, and subscriptions aligned with CQRS principles.

### Query Root

The Query type provides read access to the current state:

**Current User & Account:**
- `me() -> CurrentUser` — returns current person and all linked accounts
- `person(id) -> Person` — fetch a person by ID
- `myAccounts() -> [Account]` — all accounts linked to current person
- `account(id) -> Account` — fetch an account by ID

**Activities:**
- `activity(id) -> Activity` — fetch a single activity
- `activities(filter, limit, offset) -> [Activity]` — fetch filtered activities
- `activitiesActive() -> [Activity]` — currently started/paused activities in current account
- `activitiesByTag(tag) -> [Activity]` — activities with a specific tag
- `activitiesByType(type) -> [Activity]` — activities of type task, time_block, or anti_task

**Cross-Account (with BUSY_ONLY redaction):**
- `myRunningActivities() -> [ActivityWithAccount]` — all running activities across accounts; cross-account ones show as "Busy" with redacted details
- `myRunningActivitiesCount() -> Int` — count of running activities
- `upcomingConflicts() -> [ActivityConflict]` — detected scheduling overlaps; cross-account activities redacted

**Habits:**
- `habit(id) -> Habit` — fetch a habit
- `habits() -> [Habit]` — all habits for current person
- `habitStats(habitId, days) -> HabitStats` — habit statistics over a time period

**Conflicts:**
- `conflicts(resolved) -> [OfflineConflict]` — offline/concurrent mutation conflicts
- `conflict(id) -> OfflineConflict` — single conflict

**Observations:**
- `activityObservations(activityId) -> [ActivityObservation]` — state observations for a delegated task

**Recurrence:**
- `recurringPattern(taskId) -> RecurringPattern` — template and upcoming instances
- `upcomingInstances(days) -> [RecurringInstance]` — recurring instances in next N days

### Mutation Root

Mutations modify state and emit events:

**Activity CRUD:**
- `createActivity(input) -> Activity` — create a new activity
- `updateActivity(id, input) -> Activity` — update activity (title, description, time allocations)
- `deleteActivity(id) -> Boolean` — soft-delete an activity
- `renameActivity(activityId, newTitle) -> Activity`
- `updateActivityDescription(activityId, description) -> Activity`
- `extendActivity(activityId, newEndTime, reason) -> Activity` — extend allocated time

**Activity Timer (tracking mode = timer):**
- `startActivity(id) -> Activity` — start timer (auto-pauses running activity in other accounts if same person)
- `pauseActivity(id) -> Activity` — pause timer (errors if tracking mode is observation)
- `resumeActivity(id) -> Activity` — resume timer
- `completeActivity(id) -> Activity` — mark complete

**Activity Observations (tracking mode = observation):**
- `recordActivityObservation(input) -> Activity` — record a state snapshot for delegated task (errors if tracking mode is timer)

**Activity Structure:**
- `setActivityMetadata(activityId, key, value) -> Activity` — set custom metadata
- `addActivityTag(activityId, tag) -> Activity` — add a tag
- `removeActivityTag(activityId, tag) -> Activity` — remove a tag
- `addActivityPrerequisite(activityId, prerequisiteId) -> Activity` — add dependency
- `removeActivityPrerequisite(activityId, prerequisiteId) -> Activity` — remove dependency

**Habit Lifecycle:**
- `markActivityEligibleForHabit(activityId, frequency, customCron) -> Activity` — mark as eligible
- `upgradeActivityToHabit(activityId, reason) -> Habit` — convert to habit
- `downgradeHabitToActivity(habitId) -> Activity` — convert back to activity

**Interruptions:**
- `createPlannedInterruption(input) -> PlannedInterruption` — record intentional overlap
- `removePlannedInterruption(interruptionId) -> Boolean` — remove it

**Recurrence:**
- `parseRecurrenceFromNaturalLanguage(input) -> RecurrenceRuleResult` — LLM parsing
- `createRecurringActivity(input) -> RecurringPattern` — create a template + instances

**Conflicts:**
- `resolveConflict(conflictId, resolution) -> OfflineConflict` — resolve offline or scheduling conflict

**Auth:**
- `logout() -> Boolean` — invalidate tokens, wipe local data
- `enableMFA(method) -> String` — start MFA setup (returns secret or setup code)
- `confirmMFA(code) -> Boolean` — confirm MFA code
- `linkAccountToMyPerson(email) -> Person` — link existing account to current person (server-side only; no new data stored on device)
- `unlinkAccountFromMyPerson(accountId) -> Boolean` — unlink account

### Subscription Semantics

Subscriptions deliver a **full entity snapshot** whenever any field of the subscribed entity changes. The snapshot shape is identical to the corresponding Query type — clients treat incoming subscription events exactly like query responses and replace their cached state with the incoming snapshot.

**Core model:**
- Subscribe to one or more entities (or all entities of a type within an account)
- Whenever a domain event causes any field of that entity's read model to change, the server emits a new snapshot of the entity in its updated state
- Clients do not need to track deltas or apply patches
- The triggering event type is included in the payload for auditing and UI display

**Transport:** Subscriptions are delivered over a persistent connection (WebSocket or equivalent long-lived protocol). The same bearer token used for queries applies. All authorization rules from the Query Root apply identically.

**Subscription payload envelope:**

Every subscription event includes:
- `entity` — full snapshot of the entity (same shape as the corresponding Query type)
- `triggeringEvent` — the domain event that caused the emission: `eventType` + `timestamp`
- `version` — the aggregate version after this event

### Subscription Root

**Activity subscriptions:**
- `activity(id: ID!) -> ActivitySubscriptionEvent` — fires whenever any field of a single activity changes
- `accountActivities(accountId: ID!) -> ActivitySubscriptionEvent` — fires when any activity in the account is created, updated, or soft-deleted
- `activeActivities(accountId: ID!) -> ActivitySubscriptionEvent` — fires when an activity enters or exits Active/Paused state, or is modified while in those states

**Habit subscriptions:**
- `habit(id: ID!) -> HabitSubscriptionEvent` — fires whenever any field of a single habit changes
- `personHabits(personId: ID!) -> HabitSubscriptionEvent` — fires when any habit for the person changes, is created, or is downgraded

**Observation subscriptions:**
- `activityObservations(activityId: ID!) -> ActivityObservationSubscriptionEvent` — fires when a new observation is recorded for a delegated activity

**Conflict subscriptions:**
- `conflicts(accountId: ID!) -> ConflictSubscriptionEvent` — fires when a new conflict is detected or an existing conflict is resolved
- `conflict(id: ID!) -> ConflictSubscriptionEvent` — fires when a specific conflict's state changes

**Person/Account subscriptions:**
- `myPerson() -> PersonSubscriptionEvent` — fires when accounts are linked/unlinked or person data changes
- `myRunningActivities() -> MyRunningActivitiesSubscriptionEvent` — fires when any of the person's accounts starts, pauses, or completes an activity; cross-account activities are redacted per BUSY_ONLY rules (see Section 7)

### Subscription Change Trigger Matrix

Each subscription fires in response to specific domain events:

| Domain Event | Subscription(s) Triggered |
|---|---|
| ActivityCreatedEvent | `accountActivities` |
| ActivityStartedEvent | `activity`, `accountActivities`, `activeActivities`, `myRunningActivities` |
| ActivityPausedEvent | `activity`, `accountActivities`, `activeActivities`, `myRunningActivities` |
| ActivityResumedEvent | `activity`, `accountActivities`, `activeActivities`, `myRunningActivities` |
| ActivityCompletedEvent | `activity`, `accountActivities`, `activeActivities`, `myRunningActivities` |
| ActivityCancelledEvent | `activity`, `accountActivities` |
| ActivityTerminatedEvent | `activity`, `accountActivities` |
| ActivityRenamedEvent | `activity`, `accountActivities` |
| ActivityDescriptionUpdatedEvent | `activity`, `accountActivities` |
| ActivityMetadataUpdatedEvent | `activity`, `accountActivities` |
| ActivityPrerequisiteAddedEvent | `activity`, `accountActivities` |
| ActivityPrerequisiteRemovedEvent | `activity`, `accountActivities` |
| ActivityInterruptedEvent | `activity`, `accountActivities`, `myRunningActivities` |
| ActivityExtendedEvent | `activity`, `accountActivities` |
| ActivityObservationRecordedEvent | `activity`, `activityObservations`, `accountActivities` |
| ActivityRescheduledEvent | `activity`, `accountActivities` |
| HabitCheckedEvent | `habit`, `personHabits` |
| HabitMissedEvent | `habit`, `personHabits` |
| ActivityUpgradedToHabitEvent | `personHabits` |
| HabitDowngradedToActivityEvent | `habit`, `personHabits` |
| ScheduleConflictDetectedEvent | `conflicts` |
| ScheduleConflictResolvedEvent | `conflict`, `conflicts` |
| ConcurrentMutationConflictDetectedEvent | `conflicts` |
| ConcurrentMutationConflictResolvedEvent | `conflict`, `conflicts` |
| AccountLinkedToPersonEvent | `myPerson`, `myRunningActivities` |

---

## 4. Projections (Read Models)

Projections are built from events and stored in PostgreSQL. Each projection provides a denormalized view optimized for a common query pattern.

### Activity Projection

The main projection for activities with the following fields:

| Field | Type | Notes |
|---|---|---|
| id | ULID | activity-{id} |
| accountId | ULID | account that owns this activity |
| personId | ULID | person who owns the account |
| type | string | "task", "time_block", or "anti_task" |
| title | string | activity name |
| description | string | optional longer description |
| state | string | "Todo", "Active", "Paused", "Completed", "Cancelled" |
| scheduledStart | timestamp | when scheduled (for time_block) |
| allocatedMinutes | int | scheduled duration |
| estimatedMinutes | int | expected effort (for task) |
| trackingMode | string | "timer" or "observation" |
| totalElapsedSeconds | long | accumulated time from all sessions |
| elapsedSecondsIsApproximate | boolean | true for observation-mode (estimated, not precise) |
| startedAt | timestamp | when first started |
| pausedAt | timestamp | last pause time |
| completedAt | timestamp | completion time |
| actualEndTime | timestamp | if activity ran over allocated time |
| interruptionCount | int | how many times paused (tracks focus breaks) |
| parentActivityId | ULID | for sub-tasks or recurring instances |
| isRecurringInstance | boolean | true if generated from a template |
| recurringPatternId | ULID | link to template |
| taskFilter | JSON | for time blocks: which activities to show |
| tags | string[] | activity tags |
| metadata | JSON | custom key-value metadata |
| confirmedDates | Date[] | dates on which the user explicitly committed to doing this task; the Today Screen checks whether today is in this list to determine Confirmed vs. Unconfirmed placement |
| location | string | optional location name or coordinates used for geofence triggers |
| estimationMetadata | JSON | task-specific estimation factors recorded by the user |
| sortOrder | int | manual ordering within UI sections (client-writable in read model) |
| createdAt | timestamp | creation time |
| updatedAt | timestamp | last update |
| version | int | event version |

Updates triggered by events:
- `ActivityCreatedEvent` → insert row with state=Todo
- `ActivityStartedEvent` → state=Active, startedAt=now
- `ActivityPausedEvent` → state=Paused, totalElapsedSeconds+={elapsed}, interruptionCount++
- `ActivityResumedEvent` → state=Active, startedAt=now
- `ActivityCompletedEvent` → state=Completed, completedAt=now, totalElapsedSeconds={total}
- `ActivityObservationRecordedEvent` → add to observations array, estimate totalElapsedSeconds based on observations, set elapsedSecondsIsApproximate=true

### Observation-Based Time Estimation

For activities with `trackingMode = "observation"`, elapsed time is estimated from recorded observations:

**Algorithm:**
1. Sort observations by `observedAt` ascending
2. elapsed = 0
3. For each consecutive pair (A, B):
   - If A.observedState = "in_progress" AND B.observedState in ("paused", "completed"):
     - elapsed += B.observedAt - A.observedAt
4. Return elapsed

This is approximate and cannot capture sub-session interruptions, but is sufficient for delegated task tracking. The `elapsedSecondsIsApproximate` flag alerts frontends to display with a "~" prefix.

### Habit Projection

| Field | Type | Notes |
|---|---|---|
| id | ULID | habit-{id} |
| personId | ULID | person who owns this habit |
| title | string | habit name |
| frequency | string | "DAILY", "WEEKDAYS", "WEEKENDS", "CUSTOM" |
| frequency_custom_cron | string | CRON expression if frequency=CUSTOM |
| state | string | "HABIT" or "DOWNGRADED" (broken) |
| daysSinceBroken | int | primary habit metric (null if never broken) |
| currentStreak | int | consecutive days done (for DAILY habits) |
| checksThisMonth | int | count of checks this month |
| missesThisMonth | int | count of misses this month |
| tags | string[] | habit tags |
| metadata | JSON | custom metadata |
| createdAt | timestamp | creation |
| lastBrokenAt | timestamp | when last broken (if ever) |
| updatedAt | timestamp | last update |

### Planned Interruption Projection

Tracks when activities intentionally overlap:

| Field | Type | Notes |
|---|---|---|
| id | ULID | interruption-{id} |
| accountId | ULID | account |
| activityId | ULID | activity being interrupted |
| overlappingActivityId | ULID | activity causing interruption |
| startTime | timestamp | when overlap starts |
| endTime | timestamp | when overlap ends |
| reason | string | optional reason |
| createdAt | timestamp | creation |

### Activity Observations Projection

Tracks state snapshots for observation-mode activities:

| Field | Type | Notes |
|---|---|---|
| id | ULID | observation-{id} |
| activityId | ULID | activity observed |
| observedAt | timestamp | when the state was true (may be backdated) |
| observedState | string | "not_started", "in_progress", "paused", "completed" |
| recordedAt | timestamp | server time when recorded |
| recordedByPersonId | ULID | person who recorded (may not have an account) |
| note | string | optional context |
| createdAt | timestamp | creation |

---

## 4b. File Storage

Files uploaded by users (e.g., scanned documents, task attachments) are stored in S3 as **immutable objects**. A file is never overwritten in place — replacing a file creates a new S3 object with a new key; the old object is retained. This simplifies GraphQL subscription semantics: a changed file URL in a subscription payload unambiguously signals a new version.

Files may be deleted only for content policy violations (e.g., prohibited content). In all other cases, file history is preserved alongside event history.

---

## 5. Event Store

The event store is an append-only log in PostgreSQL. Events are never modified or deleted.

**Event Store Table Schema:**

| Column | Type | Notes |
|---|---|---|
| id | ULID | event-{id} |
| aggregateId | ULID | entity being modified (activity-{id}, person-{id}, etc.) |
| aggregateType | string | "activity", "habit", "person", "account", etc. |
| eventType | string | "ActivityStartedEvent", "HabitCheckedEvent", etc. |
| personId | ULID | which person (for cross-account queries) |
| accountId | ULID | which account (if applicable) |
| version | int | version of the aggregate after this event |
| timestamp | timestamp | when event occurred |
| recordedAt | timestamp | when stored in database |
| data | JSON | full event payload |
| metadata | JSON | device_id, offline_flag, client_version, etc. |
| (indexed on) | | aggregateId, eventType, personId, timestamp |

**Event Snapshots Table:**

For large aggregates, snapshots reduce replay time:

| Column | Type | Notes |
|---|---|---|
| id | ULID | snapshot-{id} |
| aggregateId | ULID | which aggregate |
| aggregateType | string | type of aggregate |
| version | int | aggregate version at snapshot time |
| snapshotData | JSON | complete state at this version |
| createdAt | timestamp | when snapshot taken |
| (unique on) | | aggregateId, version |

**Event Archive References Table:**

Events older than 90 days are moved to DuckDB/S3 for cost savings:

| Column | Type | Notes |
|---|---|---|
| id | ULID | reference-{id} |
| aggregateId | ULID | which aggregate |
| eventId | ULID | which event |
| archiveLocation | string | "duckdb://bucket/path" or "s3://bucket/key" |
| archivedAt | timestamp | when archived |

---

## 6. Authentication & Security Flow

### Login Flow

1. Client: `POST /auth/login { email, provider }`
2. Backend: OAuth redirect or email/password verification
3. Backend: Check if MFA enabled for account
4. If MFA enabled: return MFA challenge
5. Else: Generate JWT access token + refresh token
6. Return: `{ accessToken, refreshToken, personId, accountId }`

### MFA Flow

1. Client: `POST /auth/mfa/verify { code, challenge }`
2. Backend: Verify TOTP or SMS code
3. Backend: Generate JWT + refresh token
4. Return: `{ accessToken, refreshToken }`

### Ongoing API Auth

All GraphQL requests include: `Authorization: Bearer {accessToken}`

### Token Refresh

1. Client: `POST /auth/refresh { refreshToken }`
2. Backend: Validate refresh token (not expired, not revoked)
3. Return: `{ accessToken, newRefreshToken }`

### MFA Setup

1. User: `POST /auth/mfa/enable { method: "totp" | "sms" }`
2. Backend: Generate TOTP secret or send SMS
3. Return: `{ secret?, setupCode }` (user sets up authenticator app or receives SMS)
4. User: `POST /auth/mfa/confirm { code }`
5. Backend: Mark MFA enabled

---

## 7. Cross-Account BUSY_ONLY Filtering

When querying activities across multiple accounts of the same person, activities from other accounts are redacted to prevent information leakage:

**Redaction rules:**
- Own account (current account): return full Activity details (title, description, metadata, tags, etc.)
- Other accounts: return Activity with title="Busy", no description, no metadata, no tags, but keep scheduledStart and allocatedMinutes (so user knows time is blocked)

**Implementation:**
- Server-side: `myRunningActivities()` query filters and redacts
- Client-side: receives BUSY-only activities but cannot double-book (backend validates before accepting startActivity)

**Double-Booking Prevention:**
- When `startActivity()` is called in account A:
  - Backend queries all of person's accounts (B, C, D, ...)
  - Finds any ACTIVE activities in the time range
  - Automatically pauses them
  - Fires ActivityInterruptedEvent in those accounts
  - Returns success to client

Result: User sees only "Busy" from other accounts but cannot accidentally double-book across accounts.

---

## 8. Scheduled Conflict Detection & Resolution (Model 2: Always Stored)

When activities are created or scheduled, overlapping time blocks must be explicitly resolved. No defaults—all conflicts force user acknowledgement with intelligent LLM suggestions.

### Conflict Prediction Service

When `ActivityCreatedEvent` or `ActivityRescheduledEvent` is detected:

1. Check if activity overlaps with existing scheduled activities
2. If overlap found:
   - Invoke PredictConflictResolution service (synchronous, 2–3 second timeout)
   - Service calls Claude with SearchConflictHistory tool
   - Claude queries user's historical conflict resolutions (weighted by recency)
   - Claude ranks suggested resolutions by confidence
3. Fire ScheduleConflictDetectedEvent with suggestions
4. Client presents conflict sheet; user must choose
5. User can accept LLM suggestion → ScheduleConflictResolvedEvent(userChose: true)
6. Or manually reschedule → ActivityRescheduledEvent + ScheduleConflictResolvedEvent(userChose: false)

### LLM Tool: SearchConflictHistory

The Claude service has access to a tool that queries past conflict resolutions:

**Inputs:**
- accountId, activity1 filters (name, tags, description, type, recurrence), activity2 filters, resolution type filter, date range, limit

**Outputs:**
- List of past conflicts matching criteria, with fields:
  - activity1/activity2 details
  - resolutionType (what was done)
  - userChose (whether it was LLM suggestion or manual)
  - resolvedAt timestamp
  - weightedRecentness (0.0–1.0, time decay applied)

**Time Decay Function:**
- < 7 days old: weight = 1.0
- < 31 days old: weight = 0.9 to 0.8
- < 365 days old: weight = 0.5 to 0.2
- >= 365 days old: weight = 0.2

Results returned sorted by weightedRecentness descending.

### Data Model: activity_resolution_patterns

Historical conflicts are indexed for fast LLM queries:

| Field | Type | Notes |
|---|---|---|
| id | ULID | pattern-{id} |
| accountId | ULID | which account |
| activity1_id, activity1_name, activity1_type, activity1_tags, activity1_description, activity1_recurring_id | various | activity 1 details |
| activity2_id, activity2_name, activity2_type, activity2_tags, activity2_description, activity2_recurring_id | various | activity 2 details |
| conflictTimeRange | timestamp range | when they overlap |
| conflictDurationMinutes | int | overlap duration |
| timeOfDay | int | hour of day (0-23) for context |
| dayOfWeek | int | day of week (0-6) for context |
| resolutionType | string | "RESCHEDULE", "DELAY", "SPLIT", "COMPRESS", "DELEGATE", "ACCEPT" |
| resolutionDetails | JSON | activity-specific changes |
| userChose | boolean | true if LLM suggestion, false if manual |
| detectedAt, resolvedAt | timestamp | timeline |
| archivedAt | timestamp | when > 31 days old (moved to cold storage) |

---

## 9. Offline & Sync Strategy

### Local Event Queue

The client maintains a local event queue (in SQLite) for unconfirmed mutations:

| Field | Type | Notes |
|---|---|---|
| id | ULID | event-{id} |
| aggregateId | ULID | entity being modified |
| aggregateType | string | "activity", "habit", etc. |
| eventType | string | event name |
| payload | JSON | event data |
| enqueuedAt | timestamp | when queued |
| confirmed | boolean | true if server accepted |
| retryCount | int | retry attempts |
| lastRetryAt | timestamp | last retry time |

### Sync Metadata

Tracks sync state per account:

| Field | Type | Notes |
|---|---|---|
| accountId | ULID | account |
| lastSyncedAt | timestamp | last successful full sync |
| lastSnapshotVersion | int | event version of last snapshot applied |
| lastEventVersion | int | highest event version applied |
| offlineSince | timestamp | when device went offline (null if online) |

### Full Sync (First Login / Long Gap)

1. AuthService.validAccessToken()
2. GET `/api/sync/snapshot?accountId={id}`
   - Returns: snapshotData, snapshotVersion (e.g., 847)
   - ProjectionService applies snapshot → Apollo cache populated
3. GET `/api/sync/events?accountId={id}&afterVersion=847`
   - Returns: events since version 847
   - ProjectionService applies events → Apollo cache updated
4. GRDB: update sync_state (lastSyncedAt, lastSnapshotVersion=847, lastEventVersion=<latest>)
5. LocalEventQueue.flush()

### Incremental Sync (Foreground / Reconnect)

1. Read sync_state.lastEventVersion from local DB
2. GET `/api/sync/events?accountId={id}&afterVersion={lastEventVersion}`
3. ProjectionService applies events
4. GRDB: update lastEventVersion
5. LocalEventQueue.flush()

### Flush Local Event Queue

1. Read all unconfirmed LocalEvents (ordered by enqueuedAt)
2. POST `/api/sync/events { events: [...] }` (batches of up to 50)
3. Response: `{ accepted: [eventIds], conflicts: [conflictPayloads] }`
4. Accepted: mark confirmed=true in local DB
5. Conflicts: ConflictStore.add() → UI handles resolution

### Background Sync

Each platform implements background sync appropriately:
- **iOS/macOS:** BGAppRefreshTask scheduled every 15 minutes
- **Web:** Service Worker or polling (if allowed by browser)
- **Android:** WorkManager periodic task
- **Windows/Linux:** Platform background task

### 24-Hour Offline Warning

Sync metadata tracks `offlineSince`. When `now - offlineSince >= 24h`, UI shows warning: "Offline for over 24 hours — sync before continuing"

---

## 10. Conflict Resolution: Model 2 (Always Stored)

### Concurrent Mutation Conflicts

When two devices edit the same activity concurrently and the changes diverge:

1. Device A sends mutation → accepted and stored
2. Device B sends conflicting mutation → detected by backend
3. Backend:
   - Finds last common ancestor event
   - Collects divergent events from each side
   - Computes read model snapshots at key points
   - Checks N-rules for automatic resolution (if configured)
   - Invokes Claude for resolution suggestions (optional)
4. ScheduleConflictDetectedEvent returned to client
5. User resolves conflict:
   - Auto-resolution (N-rules) → applied automatically
   - Manual choice: picks one side or merges manually
   - ConcurrentMutationConflictResolvedEvent emitted

### Scheduling Conflicts

When activities overlap:

1. Conflict detected during activity creation/rescheduling
2. ScheduleConflictDetectedEvent fired with LLM suggestions
3. Client shows conflict sheet with suggestions and manual editor
4. User resolves; ScheduleConflictResolvedEvent emitted

---

## Summary

The backend uses event sourcing + CQRS to provide a reliable, auditable system with:
- Complete history of all changes (never delete events)
- Read models optimized for common queries
- Offline-first sync with conflict resolution
- LLM-powered suggestions for complex decisions
- Cross-account coordination without data leakage
- Support for both timer-based and observation-based task tracking
