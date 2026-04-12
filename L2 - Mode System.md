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

Displays:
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

When a mode instance ends, the app displays a return summary before resuming normal operation:

- Activities that were Skipped during the mode, with options to reschedule or dismiss each
- Activities that were Deferred, showing their new due dates with controls to adjust
- Habits: streak value and sparkline showing the frozen period
- Recurring activity next-instances so the user can verify the resumed schedule looks correct
- Option to enter Planning Mode immediately to triage and reschedule in bulk

After the user acknowledges the return summary, the app resumes normal operation.
