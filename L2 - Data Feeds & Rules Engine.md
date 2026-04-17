> **Spec Layer:** L2 — Clarification | [Spec Index](README.md)

# Data Feeds & Rules Engine

The rules engine is the unified evaluation layer for both task triggers and mode activation/deactivation. A **data feed** is a named source of external state that the rules engine can read. A **rule** is a condition over feed values that executes an action when the condition becomes true.

---

## 1. Available Data Feeds

| Feed | Description | Notes |
|---|---|---|
| `weather` | Precipitation probability, temperature, freeze risk, severe weather warnings | Location defaults to device GPS; overridden by task or trip location (see Section 4) |
| `location` | Device GPS geofence entry/exit | |
| `calendar` | Calendar event start/end, free/busy state | Optional; requires calendar sync to be enabled |
| `time` | Scheduled times, day of week, relative offsets, holiday proximity | |
| `app_open` | First app open of the day, first open after an absence | |
| `platform_focus` | iOS/macOS platform Focus Mode state | iOS and macOS only; no equivalent on Android, Windows, or Linux |
| `manual_event` | User-defined named states toggled by button press (e.g., "Power went out", "Circular saw broken") | See Section 3 |

---

## 2. Rules Engine

A rule has two parts:

- **Condition**: a boolean expression over one or more feed values, combinable with AND/OR logic
- **Action**: enter a mode, exit a mode, or activate a task trigger

Rules are authored primarily via the AI chatbot. Users can also inspect and edit rules directly.

**Example rules:**

| Condition | Action |
|---|---|
| `weather.rain_probability_24h > 0.50` | Enter "Rainy Day" mode |
| `weather.rain_probability_24h < 0.10` | Exit "Rainy Day" mode |
| `weather.freeze_warning = true` | Trigger task "Cover outdoor plants" |
| `location.enters("home")` | Enter "Home" mode |
| `platform_focus.mode = "Work"` | Enter "Work" mode |
| `manual_event["Circular Saw Broken"].active = true` | Enter "Circular Saw Broken" mode |

A single feed value can appear in both a mode rule and a task trigger rule simultaneously — for example, `weather.rain_probability_24h` could trigger "enter Rainy Day mode" and also directly activate a task "Reschedule outdoor painting."

---

## 3. Manual Events

A manual event is a named state with two positions: **active** and **inactive**. The user creates a named event and presses a button to toggle it on or off. External apps registered with the integration API can also set and clear manual events programmatically (e.g., a trip planning app sets `Trip Active = true` when a trip starts, and users can write rules that respond to that state such as entering Travel mode).

Manual events have an optional **estimated duration** — a hint displayed to the user suggesting when the state might resolve (e.g., "tools are usually repaired within a week"). The estimated duration is advisory; the user must manually confirm the state has ended. The app will surface a reminder when the estimated duration has elapsed.

---

## 4. Weather Location Resolution

When a weather feed condition is evaluated, the location used is resolved in this order:

1. The task's explicit location, if the rule is associated with a specific task that has a location set
2. The trip's current stop location, if the task is part of an active trip
3. The device's current GPS location (default)

When a weather rule is associated with a mode (not a specific task), the device's current GPS location is always used.

---

## 5. Relationship to Task Triggers and Mode Triggers

The same rules engine evaluates both:

- **Task triggers** (L1): conditions that make a specific task become active or visible in the user's task list
- **Mode triggers** (Mode System §10): conditions that enter or exit a mode

This means the same feed and condition expression syntax is used regardless of whether the target is a task or a mode. The distinction is only in the action: "activate task X" vs. "enter mode Y."
