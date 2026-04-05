> **Spec Layer:** Decision | [Spec Index](README.md)

# Decision: ID Format

---

## ULIDs

All entity IDs use ULID format (Universally Unique Lexicographically Sortable Identifier).

**Why:** ULIDs are time-sortable, URL-safe, and globally unique without coordination. Time-sortability makes them useful as default sort keys and simplifies event ordering. They are more debugger-friendly than random UUIDs because timestamps are visible in the prefix.

---

## Entity-Type Prefixes

Every ID is prefixed with the entity type it identifies. Examples:

- `activity-01H...` — an Activity
- `person-01H...` — a Person
- `account-01H...` — an Account
- `habit-01H...` — a Habit
- `conflict-01H...` — a Conflict
- `tag-01H...` — a Tag

The prefix is part of the stored ID value, not added at display time.

**Why:** Prefixed IDs are self-documenting in logs, debuggers, and database queries. They prevent accidental type confusion (e.g., passing an `account-` ID where an `activity-` ID is expected) and allow client-side validation before any API call is made.
