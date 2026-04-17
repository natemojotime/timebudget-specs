> **Spec Layer:** L2 — Clarification | [Spec Index](README.md)

# Time Estimation Engine

The estimation engine helps users produce more accurate time estimates over time by learning from historical task data and prompting for the factors that most influence duration.

---

## 1. Estimated vs. Actual Feedback

Every task with an `estimatedMinutes` value is compared against `totalElapsedSeconds` on completion. The system records the ratio (actual / estimated) as part of the task's completion metadata.

When a running task's elapsed time exceeds its estimate by a configurable threshold (default: 20% over), the UI surfaces a prompt:

> "This is taking longer than planned. What's going on?"

The user can:
- Add a note explaining the delay (free text, stored as task metadata)
- Record a specific factor from the estimation factor list (see Section 3)
- Dismiss without explanation

Explanations and factors recorded here become training signal for future estimates.

---

## 2. Estimation Prompt (Pre-Task)

When the user sets an `estimatedMinutes` value, the AI suggests an estimate based on:

- Historical elapsed time for the same activity template (if recurring)
- Historical elapsed time for similar tasks (matched by title keywords, tags, and metadata)
- Active state-based factors (manual events currently active; see Section 3)

The prompt displays:

> "Based on similar tasks, this usually takes about X minutes. Does that sound right?"

If the user disagrees:
1. They enter their own estimate
2. They are asked: "Why do you think it will take a different amount of time?"
3. Their explanation is stored as estimated metadata and used as an additional signal in future estimates for similar tasks

This creates a feedback loop: over time the model learns both from outcomes and from the user's own reasoning about exceptions.

---

## 3. Estimation Factors

Two categories of factors affect estimates:

### Task-Specific Metadata

Conditions that are particular to this instance of the task and that the user should be prompted about every time a similar task is estimated. Examples:

- "This garage has a rat infestation" → future garage tasks prompt: "Any unusual conditions?"
- "The drywall here is thicker than standard"
- "This client is unusually thorough in reviews"

When a factor is recorded on a completed task, the system tags it to the task template and surfaces it as a suggested question when similar tasks are estimated in the future.

### State-Based Metadata

Conditions that reflect the user's current operational context, tracked via **manual events** in the Data Feeds & Rules Engine. Examples:

- "Circular saw is broken" → tasks requiring the saw will have this factor active
- "On call this week" → tasks requiring focus will carry an on-call penalty
- "Operating with reduced crew"

State-based factors are automatically included in the estimation context when the relevant manual event is active. The user does not need to re-enter them for each task.

---

## 4. Estimation Model

The estimation model is a per-user, per-task-category model that combines:

- Historical median elapsed time for the activity template
- Adjustment factors learned from past task-specific metadata
- Adjustment factors from currently active state-based manual events
- Recency weighting (recent completions carry more weight than older ones)

The model outputs a suggested estimate with a confidence range. It does not replace the user's judgment — it informs it.

---

## 5. Training the User

Beyond training the model, the estimation engine trains the user's intuition. Over time, the AI chatbot can surface observations like:

> "Tasks tagged 'electrical' typically take you 40% longer than your initial estimate. Consider padding your estimates for this category."

> "When 'On Call' is active, your focus tasks take about 2x longer. I've adjusted the suggestion accordingly."

These observations are surfaced proactively during estimation, not buried in a report.
