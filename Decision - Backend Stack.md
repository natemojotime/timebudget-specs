> **Spec Layer:** Decision | [Spec Index](README.md)

# Decision: Backend Stack

---

## C# with ASP.NET Core

The backend is implemented in C# using ASP.NET Core as the web framework.

**Why:** Strong type system, mature ecosystem for enterprise-grade apps, excellent async support, and native integration with HotChocolate.

---

## HotChocolate for GraphQL

The backend implements the GraphQL API (defined in [L2 - Backend Architecture](L2%20-%20Backend%20Architecture.md)) using HotChocolate on ASP.NET Core. Subscriptions are delivered over WebSocket. REST is not used.

**Why:** GraphQL gives clients precise control over data fetching, which is important for a multi-platform app with varying screen layouts. HotChocolate is the most mature and actively maintained GraphQL server for .NET, with first-class subscription and code-first schema support.
