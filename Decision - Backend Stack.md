> **Spec Layer:** Decision | [Spec Index](README.md)

# Decision: Backend Stack

---

## C# with ASP.NET Core

The backend is implemented in C# using ASP.NET Core as the web framework.

**Why:** Strong type system, mature ecosystem for enterprise-grade apps, excellent async support, and native integration with HotChocolate.

---

## HotChocolate for GraphQL

The API layer is GraphQL, served via HotChocolate on ASP.NET Core.

GraphQL subscriptions are used wherever the frontend needs real-time push (e.g., activity state changes, conflict detection, sync events). REST is not used.

**Why:** GraphQL gives clients precise control over data fetching, which is important for a multi-platform app with varying screen layouts. HotChocolate is the most mature and actively maintained GraphQL server for .NET. Subscriptions over WebSocket eliminate polling.
