Do we support tracking land savings? TBH money is so important that I think we ought to integrate with finicity or plaid to track spending. "Don't eat out at restaurants too frequently" can be tracked this way I think. How should this integration work? I would like there to be a monthly recurring task for saving $1000 for buying land in the country. But what if I can only save $500 one month? What if I have a big tax refund and save most 



I wonder if there's value in splitting the concept of a task being scheduled into two concepts: the task is scheduled for today, and in the morning when I'm looking at my checklist, I press a button the task that says, "Yes, I plan to do this today." This could be layered--i.e. it could happen on a weekly and / or daily basis. I think I already have the ability to track how often I want to do something vs. how much I plan to do something, and track progress towards that goal, right? Could this blend in with that feature? The goal here is that usually people usually at some point look at their checklist and think about the next couple things to do and plan in their heads how they're going to do them. That point is a common time to realize you need to break up a task further, or there's an additional pre-req, or there are undocumented dependencies (e.g. Joe's wife had a baby, I shouldn't talk to him about X Y or Z right now, he's busy). I should be able to arbitrary reschedule / snooze tasks.



I like the idea of an inbox. Maybe the inbox should be a smart label that always shows all tasks that haven't been categorized yet? Or should it be a just a default checklist? I'm leaning towards it being a default checklist.



I like the idea of giving feedback about estimated vs. actual time spent. Let's go ahead and add this to the spec. Also, when a task is taking much longer than planned, the UI should start prompting the user about that task. Why is it taking longer? This will feed into metadata, which feeds into our estimation engine. When the user is estimating a task, we should prompt for "estimated metadata" for key variables so that we can suggest a more accurate estimate. And if, during estimation, the user says something like "No, I know you're suggesting it'll take X amount of time, but I don't think that's correct; it'll take Y amount of time" then we should prompt for why the user thinks that is the case. Their answer should feed additional estimated metadata which should be included in the estimation model for future estimates. The goal is over time to train the estimation model AND THE USER how long recurring or similar tasks take based on related factors. These related factors can be task-specific (e.g. rewiring this particular garage is going to take a lot longer than normal because there is a rat infestation) or state-based (e.g. rewiring this garage is going to take a lot longer because I'm having to stay on call because one of my tools broke and I'm having to do everything by hand). The first one is metadata that is specific to that task, and is something we should ask in the future every time we are estimating a garage rewiring project, the second one is a state that should be tracked by the user pressing a button saying that a tool is broken vs. it has been fixed / replaced.



Tools should be tracked and integrated with the trip planning feature. If I have to go on a trip to my mother's house to fix a leak, I want to be able to tell the system that I need my plumbing tools (or I need a specific plumbing tool, not just "all my plumbing tools"), and that should result in me having a checklist to pack my plumbing tools into the vehicle before I leave. In fact the app should see leak in the title, suggest the tag Plumbing, and tell me that due to the tag plumbing they recommend I pack my plumbing tools. This is the level of AI integration that should be built into the app. I should be able to enter my vehicles into the app and it should keep track of which tools are in which vehicles. I should be able to say that vehicles are supposed to have X, Y and Z tools, and I should be able to check off a vehicle periodically, which means I have verified that all the tools that are supposed to be in that vehicle are actually there.



Actually I really dislike the idea of changing the "downgraded habits" section to "habits on pause" or "taking a break from" in many cases. I want instead to have the app look at the data and find the most positive way to spin the data. E.g. if they've done the habit 20% of the time in the past week but 50% of the time in the past month, say "You did this habit 50% of the time in the last month" to make things be as positive as possible. I do like the idea of saying "habits on pause" or "taking a break from" if we're genuinely taking a break, i.e. if we're on vacation or sick (this is a separate feature which I talk about elsewhere). Also isn't there psychology that says that if you do something consistently for two weeks then it becomes a habit? If the streak is zero, and there's no positive way to spin recent data, then we should show a progress bar. This is a metric we should have on all habits, but it should be the primary metric if we can't display anything positive about the habit. The progress bar should consist of a few stages for the habit. The first should be something like "Planned" and the last should be "Locked in", maybe there are intermediate stages as well such as "Building Habit".

To address the part about "I fell behind and now coming back feels shameful"--can you make the coming back experience be like coming back from a vacation? We should just accept that pausing the usage of the app is normal and should result in a good experience and doesn't even mean that the user was lazy--they could have been sick, their mom could have had to go to the hospital. If I ask if Jimmy is available and someone tells me that his wife died, I do not expect him to be "available," if Jimmy's boss fires him that is seen as extremely bad behavior. Society expects that Jimmy would need space and time to deal with life. And these life events are sometimes planned (e.g. vacations) and sometimes not planned (e.g. medical emergencies). We need the ability to track partial / complete breaks from the app. Maybe the break consists of pausing most habits but keeping a few core ones. Maybe the break consists of not even opening the app for a long time. But when they come back, we should welcome them, present them with a clean slate with the ability to pull in old planned tasks. Maybe the old ones are archived? Maybe we use the "planned frequency" vs. "actual frequency" feature for recurring tasks? Maybe we blend these? I'm not sure to be honest.



I like the idea of, instead of displaying 15 items, we display a "Just one thing" or "Quick batch" mode to avoid decision fatigue. However, I would also like to create a shadow-task (a task that doesn't exist as a real task in the backend but does exist in the frontend) that says something like "Organize my tasks" and when you click it, it gets created and becomes in progress and you enter planning mode to triage / cancel the huge list of tasks due today. In other words, the appropriate way to respond to having a huge list is to organize it, and that itself is a task. But I don't want it that if there are three days in a row with a huge list and I never click the "Organize my tasks" button then there should be three incomplete "Organize my tasks" tasks. That's the purpose of a shadow task. Be sure to use this terminology when describing this feature.



When recording an anti-task, I like the idea of recording the trigger as metadata. Not sure how this would be useful or surfaced in the UI in the future? I guess it would be informative to know what your triggers are, but is there a way that can be actionable in the app?



We do indeed need a habit stack UI. I've been thinking of visualizing this as a hexagonal top-down video game like Battle for Wesnoth: the central habit is a single hexagon with an icon of it, and we stack other habits by putting them next to it. We don't need a map editor experience, but I like being able to visualize it in an interesting way, and people can do it linearly or not. This specific hexagonal UI for habit stacking is a separate decision and should be in a separate markdown file; but habit stacking should be a core concept in the spec, not just a separate decision file. Oh and also we need to support the flow of trying to create a habit, failing, then stacking it on another existing habit, trying that, failing again, then stacking it a different way, and it succeeding. That whole flow should be supported. Oh and also, we should make it really easy for the user to enter existing habits, since as people use the app more and more they'll get familiar with what constitutes a habit vs. what doesn't. E.g. they might start with their only habits being "waking up" but then they'll add mealtimes. Then they'll add using the bathroom. Then they'll had getting in the vehicle. Etc. We need to make it easy for the AI to prompt the user with suggestions for habits based on their recent activity (e.g. if they have multiple locations that would require driving between them, prompt the user to add a habit for getting in the vehicle and getting out of the vehicle; if they have no habits relating to eating, waking up, prompt them to add such habits).



I really like the idea of a daily review, weekly review of the checklist as described. After-action notes feeding metadata on the task should be supported regardless of whether we were early on completion, late, or just on time.



When it comes to the identity layer--I've often thought it would be cool if there was some sort of visualization of your progress specific to that identity. E.g. "I want to get ripped" might have a stable diffusion generative AI that takes a picture of the user and modifies it to show them ripped. And to visualize progress we show it like a coloring book and we progressively color it in, or something like that. This should be optional of course.



I like the idea of these physical integrations. The only one I would add is that if I don't have a smartpen I want the app to support scanning things in and doing OCR on them. It should detect checkboxes and create items for those. I like paper and pen because it's an immutable record that can't be hacked, and because of the tactile sensation of writing on it. 



S3 files will be immutable (although they can be deleted if bad content was uploaded like a dick pic). This makes it easy for graphql subscriptions to show that a file was updated.



It's important that the API of this app be easy to integrate with other apps. The GraphQL API should be the primary way this takes place.
