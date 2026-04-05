> **Spec Layer:** Decision | [Spec Index](README.md)

# Decision: Data Architecture

---

## Event Sourcing + CQRS

All state changes are immutable events appended to an event store. No state is mutated in place. The system can reconstruct any past state by replaying events from the beginning.

CQRS separates the write path (commands → events) from the read path (queries → projections). These two paths are independently scalable and testable.

**Why:** The product requires a full audit trail and the ability to recover from bad code by replaying history. Event sourcing is the natural fit for these constraints. CQRS makes it practical at scale by keeping read models fast and independent.

---

## Read Model Projections (PostgreSQL)

Events are projected asynchronously into a PostgreSQL read model. GraphQL queries always read from the projection, never from the raw event log.

Projections are updated every 100–500ms. They can be rebuilt at any time by replaying the event log.

**Why:** PostgreSQL is the primary operational store and gives the query layer a fast, indexed, relational read model without requiring the raw event log for every query.

---

## Cold Event Storage (Not PostgreSQL)

Raw events are **not** stored in PostgreSQL. They live in cost-efficient cold storage (e.g., S3 + Parquet, or equivalent append-only store). Audit queries are performed out-of-band using Python + DuckDB or equivalent tooling.

Audit access is not part of the normal API surface. It is a manual, developer-level operation.

**Why:** Keeping old events in PostgreSQL indefinitely becomes expensive. Audit data is accessed rarely, so cold storage with offline tooling is the right cost/access trade-off.

---

## Local State: SQLite in Every Frontend

Each frontend device maintains a local SQLite database that holds:
- The local event queue (pending mutations not yet confirmed by the server)
- A normalized read model cache (populated from server projections and subscription events)

SQLite is used on all platforms: web (via WASM or native SQLite binding), iOS/macOS (GRDB), Android (Room), Windows/Linux (sqlite-net).

**Why:** A single local database gives all platforms offline capability and a consistent caching model, without introducing platform-specific sync complexity.

---

## Offline Conflict Strategy: No CRDTs

The app does not use CRDTs or automatic conflict merging. When two devices diverge, the conflict is surfaced explicitly as a first-class object in the UI.

The backend detects conflicts on sync and returns structured conflict payloads. The frontend presents both sides of the divergence, provides up to three LLM-generated resolution suggestions (with confidence and reasoning), and allows manual merge as a fallback.

**Why:** CRDTs impose significant data model and infrastructure complexity and can silently merge data in ways the user does not expect. Explicit conflict resolution is more transparent and appropriate for a task management tool where user intent matters.
