> **Spec Layer:** L1 — Core Specification | [Spec Index](README.md)

# Time Budget

This is a todo app that lets you track time against tasks.

- Some tasks are time blocked; e.g. put in 8 hours a day every workday.
- Some tasks are time blocked with iterative milestones; e.g. put in 40 hours every week, with 8 hours a day recommended.
- Tasks can be recurring (see examples above).
- Tasks can get upgraded to habits, which means you no longer have to check them off when you do them; you have to check them off when you *don't* do that. If you don't do something then it gets downgraded from a habit to a task.
- Habits should have a "days since last time we broke the habit" counter. That's the core metric for habits.
- Tasks can be started. When they're started, the timer starts ticking for that task. Then the task can be paused; that means the timer stops ticking but doesn't reset of course. Tasks can be resumed, which means the timer starts ticking again. When you complete the task it marks it as done and permanently ends the timer. In this sense, tasks are like videos; you can play, pause, resume and stop them. When they're done you can't go back and redo them; that requires you to create a follow-up task.
- Tasks support two tracking modes: **timer-based** (active tracking with start/pause/resume/complete) and **observation-based** (for delegated tasks where a supervisor records state snapshots). Observation mode is useful for monitoring children's chores or other delegated work where the supervisor doesn't have a timer running; instead, they record the observed state (started, in-progress, paused, completed) retroactively. Elapsed time is estimated from observations.
- I want to know how long it takes me to do the dishes. I have to do the dishes regularly, but not on a set schedule. There are tasks like this, where you click a button and that makes a new instance of the task.
- Tasks can have sub-tasks. When a recurring task has sub-tasks, those recur also at the same frequency, but the recurrence is owned by the parent task.
- There are anti-tasks; these are things I *don't* want to do. Anti-tasks do not have timer-based tracking. Instead, the user records an occurrence when they catch themselves doing the thing. Anti-tasks can be upgraded to habits (an "anti-habit": a thing you consistently avoid) / downgraded if you lose focus and do them. Examples of anti-tasks are:
  - Don't eat too much
  - Don't open the Facebook app on my phone between 9am and 5pm.
- The app supports planning trips. These trips are to specific locations. The planning phase lets us see what we're going to need to do at each location. A trip has an ordered list of locations; tasks can be attached to specific locations. Prerequisites across trip tasks (e.g., "buy supplies before packing") should be visible in trip planning view.
- The app should have a built-in AI chatbot with all the capabilities of the apps.
- Tasks support pre-requisites. Prerequisites are advisory, not hard-stops: the dependent task is visually marked as blocked, but the user is not prevented from starting it. For example, there may be a task that says "Return the light bulbs to Lowe's" which has a pre-requisite "Put light bulbs in the vehicle I'm using on the trip."
- The app should support tags to organize the tasks.
- Tasks should support arbitrary key/value metadata. Key/value metadata can be added before or after the task is started and even completed.
- Tasks have triggers more complex than just time. Examples include:
  - If it's likely to rain today, that can trigger a task.
  - If it's going to freeze in the next 24 hours, that can trigger a task.
  - If a habit got downgraded, that can trigger a task.
  - If I'm in a specific location, that can trigger a task.
  - Four weeks before any holiday, that can trigger a task such as planning family get togethers.
  - The first time I open the app on my Mac in the morning, that is a trigger to do things like check my calendar.
- The app should sync with my calendar on each device. Calendar events become time-blocked tasks. This feature is optional of course.
- The app should sync with my Reminders app. Each Reminder becomes a task. This feature is optional.
- There should be a way to create a task that is time-blocked and has a filter on it. The filter says which tasks should be done during that time block. E.g. I can have a time blocked task that is for doing various vehicle maintenance tasks; whatever tasks are tagged vehicle maintenance show up in a checklist when that time blocked thing starts.
- Scheduled tasks can have mobile notifications or even (using new iOS support for this) alarms that have to be snoozed or maybe even can't be snoozed. These are useful to make sure you don't miss a meeting. There are two notification types: **reminders** (can be dismissed or snoozed) and **alarms** (must be explicitly dismissed; cannot be snoozed; uses iOS Critical Alerts on iOS). The notification type is configured per task.
- All tasks exist inside task lists. Task lists can be shared with other accounts. Shared task lists can be shared with read or read-write access. A read-only account can see all data but cannot make any changes.
- A person can be logged into the app on their work device and see work-related tasks, logged into their personal device and see personal-related tasks, logged into their school device and see school-related tasks; and at the same time rest assured that they cannot double-book anything. And if someone tries to book something in their calendar, then that shows up as a conflict, front and center in the UI. These logins should be separate accounts and the accounts should be linked to the same person, so that the person can avoid double-booking things.
- If the person's employer fires them, it needs to be the case that when the employer gets the computer back, the employer will be unable to see non work-related tasks, even if the employee does nothing extra.
- The user needs to be able to assign tasks to their children, who may or may not have accounts, train the child in the task, monitor the amount of time it takes the child to complete the task, monitor the quality of the workmanship, and monitor interruptions / focus. If the task is taking too long, the user should be able to add metadata about the task explaining what went wrong and how to improve in the future; these future improvement suggestions should be visible in planning mode. It's important that we track children as separate people who may not have accounts.
- People and accounts are many-to-many; one person can have multiple accounts (work, school, personal), and one account can have multiple people (e.g. if the device is a shared family device). When changes are made on the shared device, we record the list of people who could have performed that change — we do not require the user to select who is acting. Accounts can also have read-only access to the model, which is useful if you have a shared device that shouldn't be able to make changes.
- We should support highly complex recurring triggers for tasks, such as "Every Saturday of the first full weekend of the month", "the week before Christmas," or even track arbitrary events that we can click a button to indicate the event happened, such as "The power went out" triggers tasks to turn off the computers and then turn off the UPS's.
- The app should be able to enter planning mode, in which you schedule future tasks of various kinds to various levels of "future."
- There should be goals like "I want to check the vehicle oil every weekend," and we should see those goals and how we are progressing towards them in planning mode. I.e. are we doing it every month? Every three weeks? I want to see a graph of it improving vs. the goal. Goals capture the difference between what we *want* the recurrence / trigger to be for a task vs. when it actually *happened*. A goal is linked to an activity template and defines a desired recurrence; progress is measured as actual completion frequency vs. desired frequency over a rolling window.
- The app must not lose historical data. All state changes must be auditable and the system must be able to recover from bad code being shipped. See [Decision - Data Architecture.md](Decision%20-%20Data%20Architecture.md).
- Offline editing is supported. When two devices diverge, the conflict is a first-class object with full UI support and AI-generated resolution suggestions. See [Decision - Data Architecture.md](Decision%20-%20Data%20Architecture.md).
- Login is supported via social providers, email/password, and MFA. See [Decision - Authentication.md](Decision%20-%20Authentication.md).
- There should be multiple frontends targeting web, iOS/macOS, Android, and Windows/Linux. Each frontend implements the same backend-agnostic architecture (optimistic updates, local event queue, offline support) while taking advantage of platform-specific capabilities such as native triggers, background sync, and platform notifications. See [Decision - Frontend Stacks.md](Decision%20-%20Frontend%20Stacks.md).
- See [Decision - Backend Stack.md](Decision%20-%20Backend%20Stack.md), [Decision - Cloud Hosting.md](Decision%20-%20Cloud%20Hosting.md), and [Decision - ID Format.md](Decision%20-%20ID%20Format.md) for infrastructure and implementation choices.
