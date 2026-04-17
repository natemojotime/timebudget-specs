> **Spec Layer:** Decision | [Spec Index](README.md)

# Decision — Habit Stacking UI

**Decision:** Visualize habit stacks as a hexagonal grid, inspired by top-down hex-based strategy games (e.g., Battle for Wesnoth).

**Why:** Linear lists don't convey the spatial and relational nature of habit stacks. A hexagonal grid lets users see at a glance which habits anchor which others, supports non-linear stacking arrangements, and makes the structure feel tangible and personal rather than administrative.

---

## Layout

Each habit is represented as a hexagon with an icon and short label. The central or "anchor" habit occupies the center hexagon; stacked habits are placed in adjacent hexagons.

Stacks are not constrained to a linear chain — a single anchor can have multiple habits stacked onto it, and a stacked habit can itself become an anchor for further habits.

Example:

```
        [Drink Water]
       /
[Wake Up] — [Stretch]
       \
        [Review Today]
```

In hex form, Wake Up occupies the center; Drink Water, Stretch, and Review Today each occupy an adjacent hex.

---

## Interaction

- **Adding a habit to a stack**: Drag an existing habit onto an anchor habit's hex to stack it. Or tap an empty adjacent hex to create a new habit directly in that position.
- **Re-stacking**: A habit can be detached from one anchor and attached to another by dragging it to a different hex. This supports the try-fail-restack flow (see below).
- **Viewing a standalone habit**: Habits not yet stacked appear in a separate "unanchored" panel. They can be promoted into a stack at any time.

The UI does not require a full map-editor experience. Users are not expected to design elaborate topologies. The hex grid simply provides a more intuitive and visually interesting canvas than a flat list.

---

## Try-Fail-Restack Flow

The app explicitly supports this sequence:

1. User creates a habit and tries to establish it alone → fails
2. User stacks it onto an existing anchor habit → tries again → may fail again
3. User detaches and re-stacks onto a different anchor → tries again → succeeds

Each attempt is recorded in the habit's history. The AI chatbot can suggest alternative anchors based on which habits have strong streaks and are temporally close to the failing habit.

---

## AI Habit Suggestions

The AI chatbot proactively suggests habits based on recorded activity patterns:

- If multiple tasks require driving between locations → suggest "Get in vehicle" and "Arrive at destination" habits
- If no eating-related habits exist → prompt to add meal habits
- If no morning habits exist → prompt to add a waking habit
- If a new location appears frequently in tasks → suggest a location-arrival habit

Suggestions are presented as gentle prompts, not mandatory onboarding steps. Users can dismiss suggestions permanently.

---

## Implementation Note

This hex visualization is a decision about *how* to display habit stacks in the UI. It does not affect the underlying data model. The data model only needs to represent: habit A is anchored to habit B (a directed graph of habit → anchor relationships). The hex layout is a frontend rendering concern.
