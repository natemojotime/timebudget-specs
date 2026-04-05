> **Spec Layer:** Decision | [Spec Index](README.md)

# Decision: Frontend Stacks

All four platforms implement the same backend-agnostic CQRS architecture (optimistic updates, local event queue, offline support, conflict resolution) and differ only where platform capabilities require it.

---

## Web: React + TypeScript

The primary implementation. Targets desktop and mobile browsers.

- React with hooks (functional components only)
- TypeScript for static type safety
- Apollo Client for GraphQL + normalized cache
- Vite for bundling
- Playwright for E2E test automation

**Why:** Broadest reach. Stable, well-understood ecosystem. Apollo's normalized cache integrates cleanly with the CQRS data flow. Playwright provides reliable automated testing.

---

## iOS / macOS: SwiftUI

Targets iOS 16+ and macOS 13+.

- SwiftUI for UI
- Apollo Client (Swift) for GraphQL
- GRDB for local SQLite
- Combine or async/await for reactive state

**Why:** SwiftUI enables native platform triggers (location, first-launch-of-day, Shortcuts integration) that are not available in a browser context. Native Keychain access and BGAppRefreshTask provide better background behavior than web alternatives.

---

## Android: Jetpack Compose

Targets Android (Compose 1.0+).

- Jetpack Compose for UI
- Kotlin Coroutines for async
- Apollo Client (Kotlin) for GraphQL
- Room for local SQLite

**Why:** Jetpack Compose is the modern Android-native UI toolkit. Room provides a reliable SQLite abstraction with Android lifecycle integration. AndroidX WorkManager handles background sync correctly across Android's OEM battery restrictions.

---

## Windows / Linux: AvaloniaUI

Targets Windows and Linux desktops.

- AvaloniaUI for cross-platform native UI
- C# or F# for logic
- Apollo Client (C#) for GraphQL
- sqlite-net for local SQLite

**Why:** AvaloniaUI is the most mature cross-platform .NET UI framework, sharing a language and toolchain with the backend. Allows code sharing of domain logic and GraphQL client code across backend and desktop client.

---

## Development Order

Web → iOS/macOS → Android → Windows/Linux.

Native platforms are built after the web vertical slice is stable. Native is prioritized when users require platform-specific triggers (location, first-launch, native notifications) that cannot be delivered from a browser.
