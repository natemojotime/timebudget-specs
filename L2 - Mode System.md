> **Spec Layer:** L2 — Clarification | [Spec Index](README.md)

# Mode System

Modes are named, time-bounded active states that modify how activities are scheduled, displayed, and tracked. A mode does not necessarily mean the user has stopped working — it defines a different operational context (e.g., during a hurricane with a generator running, the user may still be tracking time but certain home-maintenance tasks don't apply).

Each mode has a **type** (a template defining default behavior) and **instances** (specific time periods with optional per-activity overrides). Templates supply defaults; instances carry the concrete dates and any overrides for that occurrence.

---

## 1. Mode Types (Templates)

A mode type defines default behavior for a category of situation. Built-in templates:

| Template | Default Behavior | Notes |
|---|---|---|
| Vacation | Skip | Home-based activities skipped; bills continue |
| Sick | Pause | All activities paused by default; user explicitly marks critical ones as Continue |
| Power Outage | Skip | Electrical/device-dependent tasks skipped |
| Hurricane / Disaster | Pause | Extended emergency; most activities paused |

Users can create custom mode types with any name and default behavior.

---

## 2. Activity Behavior Options

Each activity has a configured behavior per mode type. Options:

| Behavior | Meaning |
|---|---|
| **Continue** | Scheduled and shown as normal |
| **Defer** | Due date pushed forward by the duration of the mode; no new instances created during the mode |
| **Skip** | Instances falling during the mode are marked "skipped" (not failed/missed); normal schedule resumes from the mode's end date with no catch-up accumulation |
| **Pause** | Hidden from all task lists; no new instances created; no streak or goal impact |

The mode type's default behavior applies to any activity not explicitly configured. Activities can override the default at the type level (applies to all future instances of that mode type) or at the instance level (applies only to this specific occurrence).

---

## 3. Stacking Semantics

Multiple modes can be active simultaneously. An activity is scheduled only if all active modes permit it. When modes conflict on the same activity, the most restrictive behavior wins:

```
Pause > Skip > Defer > Continue
```

Example: Hurricane mode says Skip for laundry; Sick mode says Continue for laundry → laundry is Skipped.

---

## 4. Configuration Levels

### Mode-Level Rules
A mode type can define broad rules applied before per-activity settings:
- By tag: "Skip all activities tagged `location:Home`"
- By metadata: "Pause all activities with a `requires_power` metadata key"

### Per-Activity Overrides
Any activity can have its mode behavior configured independently of mode-level rules. This configuration is accessible from two places:
- **From the activity itself:** a "Behavior in modes" section on the task/habit/anti-task detail view, showing how the activity behaves in each mode type with controls to change it
- **From the mode configuration screen:** a list of affected activities with override controls

Per-activity overrides on a mode instance (not the type) apply only to that specific occurrence — useful for one-off exceptions like "I'm on this vacation with my grandfather so the monthly grandfather call should still happen."

The AI chatbot is the primary interface for configuring overrides quickly (e.g., "pause everything in Vacation mode except bills and anything tagged Urgent").

---

## 5. Habit Streak Handling During Modes

While a mode is active:
- Habit streaks are frozen: no streak increment and no streak break recorded for habit instances that fall in the mode period
- Anti-habit tracking: occurrences can still be recorded but do not count against the anti-habit streak
- The mode period appears in habit history as a neutral "skipped" band, visually distinct from broken

On mode end:
- Streak resumes from its frozen value
- History correctly reflects the skipped band so the streak length remains meaningful

---

## 6. Auto-Mode Detection

If the user has not opened the app for 3 days, the app automatically creates an unnamed mode instance starting from the time of last app use. The 3-day threshold is configurable in user settings.

On next open, the Mode Configuration Screen is presented (see Section 7).

---

## 7. Mode Configuration Screen

The Mode Configuration Screen serves two purposes:

### Welcome-Back Flow (after absence or mode end)
Triggered automatically after an auto-detected absence or when the user explicitly ends a mode.

**Tone:** The welcome-back experience is warm and judgment-free. The app does not imply the user was lazy or irresponsible. Absences are treated as a normal part of life — the user may have been sick, on vacation, or dealing with a family emergency. The screen opens with a welcoming message, not a list of missed tasks.

Displays:
- A brief welcome-back message acknowledging the time away
- Duration of the absence / mode period
- Mode type selector: pick a template or name a custom type (pre-selected based on any type already set)
- Whether the mode is still ongoing (still sick, still traveling) or has ended now
- Per-activity behavior review: a list of activities affected during the period with their applied behavior and controls to adjust retroactively
- If the mode has ended: a **return summary** (see Section 8)

### Proactive Entry Flow (entering a known mode)
Triggered when the user explicitly says they are about to enter a mode.

Displays:
- Mode type selector
- Expected start/end dates (end date is optional; modes can be open-ended)
- Preview of which activities will be affected by the mode's default rules
- Per-activity override controls
- Confirm button to activate the mode

The AI chatbot is available within this screen to help configure behaviors quickly.

---

## 8. Return Summary

When a mode instance ends, the app displays a return summary before resuming normal operation. The framing is a clean slate, not a guilt trip. Old overdue tasks are not dumped on the user — they are surfaced gently with easy options to dismiss or defer.

Displays:
- Activities that were Skipped during the mode, with options to reschedule or dismiss each
- Activities that were Deferred, showing their new due dates with controls to adjust
- Tasks that were auto-scheduled during the absence but never confirmed: presented with a bulk "Archive all" option so the user is not buried in stale planned work
- Habits: streak value and sparkline showing the frozen period (neutral "skipped" band, not red)
- Recurring activity next-instances so the user can verify the resumed schedule looks correct
- Option to enter Planning Mode immediately to triage and reschedule in bulk

After the user acknowledges the return summary, the app resumes normal operation with a fresh state — the user is not confronted with a backlog of missed tasks on the Today screen.

---

## 9. Mode Entry/Exit Checklists

A mode type can define **entry task templates** and **exit task templates** — ordered lists of task blueprints that are materialized into real tasks when the mode transitions.

- **Entry templates** are instantiated when the mode instance starts (e.g., "Shut down computers", "Turn off UPS" when Power Outage begins).
- **Exit templates** are instantiated when the mode instance ends (e.g., "Restore computers", "Check clock resets" when Power Outage ends).

Materialized tasks are fully independent once created. They behave like any other task — they can be completed, cancelled, or modified without affecting the mode. If the mode ends before entry tasks are completed, those tasks remain in the user's task list and must be explicitly cancelled by the user.

The AI chatbot is the primary interface for configuring entry and exit templates on a mode type.

---

## 10. Mode Triggers

Modes can be activated and deactivated in four ways:

| Trigger Type | Description |
|---|---|
| **Manual** | User explicitly enters or exits a mode via the Mode Configuration Screen or AI chatbot |
| **Scheduled** | Mode has a configured start time and optional end time, with optional recurrence |
| **Location** | Mode activates when the device enters a geofence and deactivates on exit (or vice versa) |
| **Rules Engine** | Mode entry/exit is governed by conditions evaluated against data feeds (see [L2 - Data Feeds & Rules Engine.md](L2%20-%20Data%20Feeds%20%26%20Rules%20Engine.md)) |

### Platform Focus Mode Sync (iOS and macOS only)

A mode type can be linked to a platform Focus Mode. The sync is bidirectional:
- When the linked platform Focus activates, the timebudget mode activates.
- When the timebudget mode activates, the linked platform Focus activates.

The same applies on deactivation in both directions.

Android's Focus Mode (Digital Wellbeing) does not expose a public API for third-party integration. Windows and Linux have no equivalent system-wide Focus concept. Platform Focus sync is therefore only supported on iOS and macOS.
