> **Spec Layer:** L2 — Clarification | [Spec Index](README.md)

# Frontend Architecture Design

**Multi-Platform Frontend Architecture for Time Budget**

---

## 0. General Architectural Principles

All frontends follow the same high-level patterns, adapted to platform capabilities:

### Typed Prefixed IDs

All IDs use ULID format with entity-type prefixes (e.g., `activity-abc123`, `person-def456`). Frontends wrap IDs in typed value types to prevent accidental mixing. Example: `ActivityID`, `PersonID`, `ConflictID`.

Benefits:
- Type safety at compile/type-check time
- Self-documenting code
- Prevents accidentally passing a PersonID where an ActivityID is expected

### No Runtime Reflection

Avoid dynamic runtime behavior (reflection, dynamic property access) in favor of:
- GraphQL-generated type definitions (Apollo on web, code generators on mobile)
- Explicit field mappings in serialization/deserialization
- Static type systems (TypeScript on web, Swift on iOS/macOS, Kotlin on Android)

### CQRS Data Flow (Command Query Responsibility Segregation)

All mutations follow this pattern:

1. **Optimistic Update** — immediately update local cache with the predicted result
2. **Enqueue Locally** — persist the command to local event queue (SQLite)
3. **Fire Mutation** — send GraphQL mutation to backend
4. **Reconcile** — on success, update cache with authoritative response; on error, roll back optimistic update

Benefits:
- Instant UI feedback (no spinner waiting for network)
- Offline support (mutations queue locally, flush on reconnect)
- Automatic conflict detection if local and server diverge

### Local Event Queue

Each device maintains a SQLite database for pending mutations:

**Purpose:**
- Hold unconfirmed commands when offline
- Retry failed mutations on reconnect
- Provide audit trail of local changes

**Lifecycle:**
- Command issued → enqueued (confirmed=false)
- Mutation succeeds → marked confirmed=true
- On reconnect → flush queue to server

**Conflict Handling:**
- Server may reject mutations due to conflicts
- Client receives conflict details and presents resolution UI
- User resolves → new events fired

### Local Read Model Cache

Each device caches a normalized read model:

**On Web:** Apollo Client with SQLite normalized cache
**On Native:** Platform-specific normalized cache (GRDB on iOS, Room on Android)

**Update Strategy:**
- Online: `fetchPolicy=returnCacheDataAndFetch` (serve from cache immediately, update in background)
- Offline: `fetchPolicy=returnCacheDataDontFetch` (serve from cache only)

### Offline & Sync Architecture

**Online Mode:**
- All mutations fire immediately
- Subscriptions receive real-time updates via WebSocket
- Queries use cache-first strategy

**Offline Mode:**
- Mutations enqueue locally only (no server call)
- UI shows "offline" indicator
- On reconnect → flush local queue → download delta events

**24-Hour Offline Warning:**
- If offline for 24h: show prominent warning
- User can continue working or force sync
- Resolved automatically on next successful sync

**Background Sync:**
- Platform-appropriate mechanism (BGAppRefreshTask on iOS, WorkManager on Android, Service Worker on web)
- Every 15-30 minutes, sync local changes and fetch latest events
- No user action required

### One Account Per Device

Each device is logged into exactly one account. Key implications:

- **Logout:** Wipes all local data (cache, event queue, tokens)
- **Multi-Account Coordination:** Handled server-side; device sees cross-account activities as "Busy" (redacted)
- **Account Linking:** User can link multiple accounts (work, personal, school) at the server level; device-to-device sync prevents double-booking

---

## 1. Platform Implementations

### Web Frontend (React/TypeScript) — Current Primary Implementation

**Status:** Most mature; implements full vertical slice of features

**Tech Stack:**
- React with hooks (functional components)
- TypeScript for type safety
- Apollo Client for GraphQL + caching
- Zustand or equivalent for local UI state
- Playwright for E2E testing
- Vite for bundling

**Architecture:**
- Tab-based navigation on mobile/tablet
- Sidebar + detail pane on desktop
- Apollo cache + local event queue (SQLite via library)

**Implemented Features:**
- Activity CRUD (create, read, update, delete)
- Timer control (start, pause, resume, complete)
- Interruption count display and tracking
- Manual drag-to-reorder tasks within sections
- Conflict detection and resolution UI
- Offline support with sync banner
- Habit tracking with inverted check semantics

**Pending Features:**
- Observation-mode task tracking (state snapshots for delegation)
- Calendar time-grid with drag-to-reschedule
- Advanced recurrence rule creation (LLM-powered natural language parsing)
- Scheduled conflict resolution with LLM suggestions

### iOS/macOS Frontend (SwiftUI) — Planned

**Purpose:** Enable native triggers (first login of day, location-based tasks, etc.)

**Architecture:**
- SwiftUI for UI (iOS 16+, macOS 13+)
- Combine or async/await for reactive updates
- Apollo Client (Swift) for GraphQL
- GRDB for local SQLite
- Same CQRS patterns as web

**Key Differences from Web:**
- SwiftUI's `@Environment` for dependency injection
- `TimelineView` for efficient periodic updates (timer ticks)
- Native Keychain for token storage
- BGAppRefreshTask for background sync
- Native notifications for alarms

**When to Implement:**
- After web vertical slice is stable
- For users needing native triggers (macOS automation, iOS shortcuts)
- Full feature parity with web (CRUD, timer, habits, conflicts, offline)

### Android Frontend (Jetpack Compose) — Planned

**Architecture:**
- Jetpack Compose for UI (Compose 1.0+)
- Kotlin Coroutines for async
- Apollo Client (Kotlin) for GraphQL
- Room for local SQLite
- Same CQRS patterns

**Key Differences:**
- Jetpack Compose's state hoisting pattern
- AndroidX WorkManager for background sync
- Android Keystore for token storage
- Android notifications framework

### Windows/Linux Frontend (AvaloniaUI) — Planned

**Architecture:**
- AvaloniaUI for cross-platform native UI
- C# / F# for logic
- Apollo Client (C#) for GraphQL
- SQLite via sqlite-net
- Same CQRS patterns

---

## 2. Screen Requirements (Platform-Agnostic)

All frontends must implement these screens:

### Today Screen

The main work interface. Shows tasks due today, ordered by user priority.

**Layout:**
- **Active / Paused Section** (top)
  - Running task: expanded card with live timer, progress bar, Pause and Done buttons
  - Paused tasks: normal-height rows indented below, showing name and accumulated time
  - Hidden if no tasks running/paused
- **Conflict Banner** (if conflicts exist)
  - Pinned above content: "N conflict(s) need attention [Review →]"
  - Tapping navigates to conflict resolution
  - Auto-dismisses when resolved
- **Confirmed / Due Today Section**
  - Tasks that are user-confirmed for today, ordered by priority
  - Rows support long-press drag handle on right edge to reorder within section
- **Overdue Section**
  - Tasks with due dates in the past
  - Same drag-to-reorder as Confirmed section
- **Unconfirmed Section** (de-emphasized, below the fold)
  - Auto-scheduled tasks that the user has not yet committed to
  - Visually subdued compared to the confirmed section (e.g., lower contrast, collapsed by default)
  - Each row has a **Confirm** button to move the task into the Confirmed section
  - Does not require immediate attention; the user triages this section during morning or weekly triage
- **Habits Strip** (web and native only, positioned above tab bar on web)
  - Horizontal scrollable row of habit chips
  - Each chip: habit name, current streak, "X" button to mark broken
  - Tapping chip navigates to Habits screen
- **Shadow Task** (shown when confirmed task list is large enough to cause decision fatigue)
  - A special row labeled "Organize my tasks" that is not persisted to the backend
  - Tapping it materializes the shadow task as a real in-progress activity and opens Planning Mode
  - If ignored, it does not accumulate as a missed task across days
- **FAB (Floating Action Button)**
  - "+" button in bottom-right corner
  - Opens sheet/dialog for creating new task or time block

**Display Modes:**
The Today Screen supports three display modes to manage decision fatigue:

| Mode | Description |
|---|---|
| **Full List** | All confirmed tasks (default) |
| **Quick Batch** | A curated short list (e.g., 3–5 highest-priority confirmed tasks) |
| **Just One Thing** | Only the single highest-priority confirmed task |

The user switches modes via a control at the top of the screen. The selected mode persists until changed. Display modes apply only to the Confirmed section; the Unconfirmed section is always present but collapsed.

**Drag-to-Reorder:**
- Long-press drag handle to move task within its section
- Position updates optimistically; API call fires onDrop
- sortOrder field updated in backend

**Due Today Criteria:**
- scheduledStart falls on today, OR
- Matches taskFilter of an active time block, OR
- Explicit deadline is today

### Inbox Screen

Landing zone for uncategorized tasks.

**Layout:**
- Full-screen task list showing all tasks in the Inbox list
- Same row format as All Tasks (name, status, due date, time spent)
- Tap to open task detail
- Each row has a quick-assign control to move the task to a specific list

**Purpose:**
New tasks created without an explicit list assignment land here. The Inbox is the first stop in the triage workflow. Users are expected to periodically clear the Inbox by assigning tasks to appropriate lists or deleting them.

---

### All Tasks Screen

Full-screen filterable task list (not time-blocked).

**Layout:**
- Searchable/filterable list
- Columns/rows: name, status, due date, time spent, interruption count
- Drag-to-reorder enabled
- Tap to open detail view
- Sub-tasks shown indented under parent

**Filters:**
- By tag, type (task vs time_block), state, priority
- Search by name/description

### Calendar Screen

Day-view calendar showing scheduled time blocks.

**Layout:**
- Time grid (hourly, scrollable vertically)
- Current day displayed; swipe left/right to change days
- "Today" button to jump to current date
- TimeBlockBar for scheduled activities showing title, duration, progress
- BusyBlock (hatched/grayed) for cross-account activities (redacted, no interaction)
- ConflictIndicator (red left border) on blocks with unresolved scheduling conflicts

**Interaction:**
- Tap TimeBlockBar to view/edit
- Long-press to enter drag mode
- While dragging: visual feedback showing potential overlap with other blocks
- On drop: reschedule activity; if conflict detected, present conflict sheet
- Tap ConflictIndicator to view conflict details

### Habits Screen

Habit management and monitoring.

**Layout:**
- Habit list with:
  - Name
  - Primary metric: streak value or most-positive recent framing (see Positive Framing below)
  - Formation progress bar (stages: Planned → Building Habit → Locked In)
  - 30-day sparkline (green = done, red = broken, gray = skipped-in-mode, gray = future)
  - "I didn't do this today" button (inverted check semantics)
- Habit Stacking view (accessible via button or tab)
  - Hexagonal grid showing habit anchor relationships (see [Decision - Habit Stacking UI.md](Decision%20-%20Habit%20Stacking%20UI.md))
- Downgraded Habits section
  - Habits broken and converted back to tasks
  - "Restore as habit" action per row

**Interaction:**
- Tap "I didn't do this today" with confirmation
- Tap sparkline to see daily history
- Tap to open detail view

**Positive Framing Rules:**

Rather than displaying the most recent (potentially discouraging) data, the app selects the most favorable factual metric from these candidates, in priority order:

1. Current streak (if > 0)
2. Completion rate over the last 30 days (if better than the last 7 days)
3. Completion rate over the last 7 days
4. Days since last completion ("Last done X days ago")
5. If none of the above is positive: show only the formation progress bar

"On pause" or "taking a break" language is used only when a mode (Vacation, Sick, etc.) was active during the gap — not just because the user missed some days.

**Formation Progress Bar Stages:**

| Stage | Trigger |
|---|---|
| Planned | Habit exists but streak = 0 |
| Building Habit | Streak > 0 but < ~14 days |
| Locked In | Streak ≥ ~14 days of consistent behavior |

The exact threshold for "Locked In" is configurable in settings (default: 14 days).

**Note on Habits:**
Habits use inverted check semantics: you check a habit when you *didn't* do it, to acknowledge the break. This encourages positive action ("I did the thing") over failure tracking.

### Review Screen

Structured reflection on completed work and upcoming plans.

**Entry Points:**
- Push notification / prompt at the configured cadence (weekly by default)
- Manual entry via navigation
- After returning from a mode (optional link from Return Summary)

**Layout:**
- **Completed Since Last Review**
  - List of tasks completed since the last review session
  - Each row: task name, actual time, estimated time, over/under indicator
  - Tap to add an after-action note (stored as task metadata)
- **Missed / Deferred**
  - Tasks that were scheduled during the review period but not completed
  - Options: reschedule, dismiss, or archive
- **Habit Summary**
  - Sparkline per habit for the review period
  - Formation progress bar
- **Goal Progress**
  - For each linked goal: actual vs. desired frequency over the review window
- **Enter Planning Mode**
  - Button to transition directly into Planning Mode for the next period

**Backend Behavior:**
When the user enters the Review Screen, the backend records a `ReviewSessionStartedEvent` with a timestamp. This event is used to suppress the review prompt on all other devices until the next cadence fires.

### Settings Screen

Account, sync, and notification configuration.

**Sections:**
- **Account Section**
  - Current account label (email, account type)
  - Link another person's account (server-side operation; UI link only)
  - Log Out (with confirmation)
- **Sync Section**
  - Last synced timestamp
  - Sync Now button (force immediate sync)
  - Offline indicator (if 24h+ offline)
- **Holiday List Section** (optional)
  - Subscribe to holiday calendars
- **Notifications Section**
  - Enable/disable notifications
  - Alarm settings for scheduled tasks

### Conflict Resolution Screens

Two types of conflicts can occur:

#### Concurrent Mutation Conflicts

When two devices edit the same activity concurrently and changes diverge:

**Flow:**
1. Conflict detected during sync
2. ConflictBanner taps navigate here
3. Screen shows:
   - **Left Panel ("Your Device"):** divergent events from device, read model snapshot after those events
   - **Right Panel ("Other Device"):** divergent events from server, read model snapshot after those events
   - **Scheduling Conflicts Implied:** if the left or right path creates scheduling overlaps, note them
4. **LLM Suggestions:** up to 3 rows showing:
   - Description of suggestion
   - Confidence bar
   - Reasoning (why this choice avoids conflicts)
   - "Accept" button
5. **Manual Merge Control:** expandable; per-event checkboxes to build custom resolution

**Outcome:**
- Accept LLM suggestion → `ConcurrentMutationConflictResolvedEvent` fired
- If remaining scheduling conflicts → ScheduleConflictView presented next
- Manual merge → custom event sequence sent to server

#### Scheduling Conflicts (Model 2)

When two activities overlap in time:

**Flow:**
1. Conflict detected during activity creation or reschedule
2. Conflict sheet/modal presented
3. Shows:
   - **Summary:** "Deep Work and Focus Block overlap 09:00–10:00"
   - **LLM Suggestions:** up to 3 rows (each with description, confidence, reasoning, "Accept" button)
   - **Manual Editor:** "I'll decide manually" → open calendar editor focused on both activities
4. Possible resolutions:
   - Accept LLM suggestion → fires `ScheduleConflictResolvedEvent(userChose: true)`
   - Manual reschedule in calendar → fires `ActivityRescheduledEvent + ScheduleConflictResolvedEvent(userChose: false)`
   - Accept overlap → fires `ScheduleConflictResolvedEvent(type: ACCEPT)`

**LLM Suggestion Loading:**
- Backend provides suggestions within 2–3 second timeout
- Frontend shows skeleton cards while loading
- On timeout: "Suggestions unavailable — resolve manually"

### Task Detail Modal

Deep-dive view for a single activity:

**Sections:**
- **Core:** title, description, tags, metadata
- **Timing:** scheduledStart, allocatedMinutes, estimatedMinutes
- **Progress:** state, startedAt, pausedAt, completedAt, totalElapsedSeconds, interruptionCount
- **Observations** (if observation-mode): list of recorded state snapshots
- **Prerequisites:** list of prerequisite tasks with completion status
- **Sub-tasks:** if task has children, list them
- **Actions:** start/pause/resume/complete/cancel, edit, delete

---

## 3. Core Services (Platform-Agnostic Description)

All frontends implement these services:

### Auth Service

**Responsibilities:**
- Store JWT and refresh token securely (platform's secure storage)
- Provide `validAccessToken() -> String` — transparently refresh if needed
- Publish `isAuthenticated: Bool` — triggers logout when false
- Handle MFA flow if enabled

**Token Storage:**
- Web: Secure HttpOnly cookie (or localStorage if XSS risk accepted)
- iOS/macOS: Keychain
- Android: AndroidKeyStore
- Windows/Linux: Credential Manager or encrypted local store

### Sync Engine

**Responsibilities:**
- Detect connectivity (network reachability)
- Publish `isOnline: Bool` — drives cache policy selection
- Track `offlineSince: DateTime` — triggers 24h warning
- Orchestrate full and incremental syncs
- Call `LocalEventQueue.flush()` on reconnect

**Lifecycle:**
- App launch: start connectivity monitor
- Offline detected: record offlineSince, switch to offline cache policy
- Online detected: call onReconnect() → full/incremental sync based on lastEventVersion
- After 24h offline: publish offlineWarning, show UI banner
- On successful sync: clear offlineSince, reset warning flag

### Command Service

**Responsibilities:**
- Single entry point for all mutations
- Pattern for every command:
  1. Write optimistic result to Apollo/local cache
  2. Enqueue LocalEvent to SQLite
  3. Fire GraphQL mutation
  4. On success: mark event confirmed, Apollo cache updated with authoritative response
  5. On error: roll back optimistic write, retry or keep queued

**Return Type:**
- `CommandResult = success | offline | conflictDetected(ConflictID) | error(Error)`

### Query Service

**Responsibilities:**
- Wrap Apollo `watch(query)` as an async sequence/observable
- Select cache policy based on `SyncEngine.isOnline`
- Handle initial load, updates, errors

**Policy Selection:**
- Online: `returnCacheDataAndFetch`
- Offline: `returnCacheDataDontFetch`

### Projection / Subscription Service

**Responsibilities:**
- Listen to WebSocket subscription events (real-time updates)
- Apply events to Apollo normalized cache
- All query watchers re-deliver automatically

**Update Pattern:**
- Receive subscription event (e.g., ActivityUpdated)
- Extract changed fields
- Update Apollo cache with explicit field assignments (no reflection)
- All queries watching that cache key re-deliver

### Conflict Store

**Responsibilities:**
- Observe `conflictDetected` subscription and sync flush response
- Track unresolved concurrent mutation conflicts
- Track unresolved scheduling conflicts
- Expose `hasUnresolved: Bool` → drives ConflictBanner visibility
- Methods: `add()`, `resolve()`, `clear()`

---

## 4. Timer Implementation

All platforms implement timers identically:

### Source of Truth

The source of truth for elapsed time is two fields on the Activity:
- `startedAt: DateTime` — when current running session began
- `totalElapsedSeconds: Long` — accumulated time from all previous sessions

**Live elapsed time** at any moment = `totalElapsedSeconds + (now - startedAt)` (when state == Active)

### Why This Works

- No server-side timer process required
- Background-safe: if app suspends for 2 hours, Date.now() on resume correctly reflects full elapsed time
- Supports offline: local cache has startedAt + totalElapsedSeconds; client computes live time
- Simple: computed at render time

### Display

**Active Tasks:**
- Render live timer that updates every 1 second
- Use TimelineView (web) or equivalent periodic rendering

**Paused/Completed:**
- Render static totalElapsedSeconds

**Observation-Mode:**
- Render approximate time with "~" prefix
- Set elapsedSecondsIsApproximate=true

### Interruption Tracking

`interruptionCount` field increments each time an activity is paused. This tracks:
- How many times user interrupted focus
- Useful metric alongside totalElapsedSeconds for understanding work patterns
- Displayed on task rows/cards

### Completion Notification

When an activity is started with allocatedMinutes set, schedule a notification to fire 1 minute before allocated time expires. No persistent background process required.

---

## 5. Offline & Sync Strategy

### Local Event Queue

SQLite table tracking pending mutations:

| Column | Notes |
|---|---|
| id | unique event identifier |
| aggregateId | entity being modified |
| aggregateType | type ("activity", "habit", etc.) |
| eventType | event class name |
| payload | JSON-encoded event data |
| enqueuedAt | when queued |
| confirmed | false until server accepted |
| retryCount | for exponential backoff |
| lastRetryAt | for retry scheduling |

**Lifecycle:**
1. Command issued → enqueue (confirmed=false)
2. Mutation fires
3. If success → mark confirmed=true
4. If error → retry or leave queued

### Full Sync (First Login / Long Offline Gap)

1. `GET /api/sync/snapshot?accountId={id}`
   - Returns: snapshotData, snapshotVersion (e.g., version 847)
   - ProjectionService applies snapshot → cache populated
2. `GET /api/sync/events?accountId={id}&afterVersion=847`
   - Returns: events since version 847
   - ProjectionService applies events → cache updated
3. Local DB: update lastSyncedAt, lastSnapshotVersion=847, lastEventVersion=<latest>
4. LocalEventQueue.flush()

### Incremental Sync (Reconnect / Periodic Background)

1. Read lastEventVersion from local sync metadata
2. `GET /api/sync/events?accountId={id}&afterVersion={lastEventVersion}`
3. ProjectionService applies events
4. Local DB: update lastEventVersion
5. LocalEventQueue.flush()

### Flush Local Event Queue

1. Read all unconfirmed events from queue (ordered by enqueuedAt)
2. `POST /api/sync/events { events: [...] }` (batches of up to 50)
3. Response: `{ accepted: [eventIds], conflicts: [conflictPayloads] }`
4. Accepted: mark confirmed=true in local DB
5. Conflicts: ConflictStore.add() → UI handles

### Background Sync

Platform-specific implementations:
- **iOS:** BGAppRefreshTask scheduled every 15 minutes
- **Android:** WorkManager periodic task every 15 minutes
- **Web:** Service Worker or polling (if enabled)
- **macOS/Windows:** Platform background task equivalent

---

## 6. Testing Strategy

All platforms follow similar test structure:

### Unit Tests

- **CommandService:** verify optimistic update shape, correct mutation fired, event enqueued
- **ProjectionService:** verify cache state after each event type applied
- **SyncEngine:** flush logic, 24h warning logic, reconnect flow
- **LocalEventQueue:** enqueue/confirm/retry semantics
- **Timer Calculation:** elapsed time computation when active, paused, backgrounded

### Integration Tests

Spin up in-process mock GraphQL server; exercise full round-trip:
- Sync → Command → Subscription → Cache Update → View Update

### E2E Tests

Real backend or test instance:
- Login with credentials
- Create task
- Start timer, pause, resume, complete
- Habit break from strip
- Offline mode: disable network, create task, verify queued, re-enable, verify flushed
- Offline banner: mock 24h offline, verify warning appears
- Conflict resolution: trigger concurrent mutation conflict, verify UI, resolve
- Logout: verify cache/tokens deleted

---

## 7. Observation-Mode Task Tracking

For delegated tasks where a supervisor tracks a child's work:

### Data Model

Activities can have `trackingMode = observation`:
- No timer for the child
- Supervisor records state snapshots (not_started → in_progress → paused → completed)
- Elapsed time estimated from snapshots

### Snapshot Recording

Supervisor calls `recordActivityObservation`:
- activityId
- observedState (not_started, in_progress, paused, completed)
- observedAt (may be backdated)
- recordedByPersonId (supervisor's person ID, may not have account)
- optional note

### Elapsed Time Estimation

Algorithm:
1. Sort observations by observedAt
2. For each consecutive pair (A, B):
   - If A.state == in_progress and B.state in (paused, completed):
     - elapsed += B.observedAt - A.observedAt
3. Result marked as approximate (display with "~")

### UI

- Observation-mode tasks display "~" prefix on elapsed time
- Detail view shows observations list (who recorded, when, state)
- No start/pause/complete buttons (supervisor-only interface)

---

## Summary

All frontends implement the same architecture (CQRS, optimistic updates, offline support, conflict resolution) while taking advantage of platform-specific capabilities:

- **Web:** broad reach, real-time in browser, Service Worker background sync
- **iOS/macOS:** native triggers (first login, location, Shortcuts), better background behavior
- **Android:** native Android features, Play Store distribution
- **Windows/Linux:** desktop-class features, advanced file integrations

Development order: Web → Native (as native triggers become necessary)
