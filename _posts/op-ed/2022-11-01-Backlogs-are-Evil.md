---
layout: post
title: Backlogs are Evil
description: Are you getting things done? Or are you getting stuck trying to get things done? Maybe you're jumping back and forth between topics? Maybe we had the same problem
date: 2022-11-01 15:00:00 +0100
image: '/images/posts/car-jam-queue.jpg'
tags: [op-ed, time, management, organization]
featured: false
---

### The <font color="#F88">Time Management</font> Series

This post is just one part of my [Time Management](/2022/11/01/Time-is-of-the-Essence) series. I really recommend you read the whole series if you have time, but I'll do my best to make this part self-contained.  
**Important disclaimers** are also included there.

-----

## The Black Hole Backlog

To start on the same page: I define a **backlog** here as a **large collection of pending, uncompleted work**, whether it lives in a personal list, an individual work queue, or a team tracker.

For context, I keep zero TODO lists and don't use TODO software at all. I rely on other habits and mechanisms to stay organized, and most of my system comes down to avoiding unbounded lists in the first place.

#### 🎯 &nbsp; The Core Issues

You've probably heard it before: _"Just put that in the backlog."_ Treating a backlog as a catch-all quickly turns it into a black hole. A **black hole backlog** is hard to search, low in signal, impossible to skim, and gives no clear view of priorities. Morale drops as items pile up, until eventually you reach for a heavy tool just to manage the mess – enter [TODO software of your choice], stage right.

#### 🧽 &nbsp; Refinement Issues

I assume that in engineering you go through (at least) a three-tier refinement and prioritization process: product, engineering, stakeholders. Once a backlog turns into a black hole, that refinement loop becomes much longer and more complex. Heavy backlog refinement and prioritization are a common cause of stalled workflows.

#### 📉 &nbsp; Quality of Work Items

In general, I find that [Scrum](https://www.atlassian.com/agile/scrum) works better for newer teams and products, while [Kanban](https://www.atlassian.com/agile/kanban) works well for more stable ones. With both approaches, however, the backlog needs to stay lean, with tasks well-sized and clearly defined. A black hole backlog hinders delivery performance in either case because it becomes a dumping ground where ideas and requests disappear.

#### ✨ &nbsp; Innovation Cannot be Planned

To keep motivation high and avoid losing momentum on strong ideas, it helps to act on promising concepts while the context is fresh rather than 4–6 months down the road. Huge backlogs and rigid roadmaps force teams to defer innovation indefinitely. Once an idea lands in a black hole backlog, it almost certainly won't be implemented. Worse, your team is smart and quickly recognizes a black hole for what it is – so when someone has a good idea, they stop bringing it up under the familiar false assumption that there's never enough time.

#### 🐢 &nbsp; Always Starting, Never Finishing

With black hole backlogs, we often can't focus enough on what's important. An abundance of pending, uncompleted work makes blocked work items a low priority. In this way, new work can be constantly started while the blocked work isn't completed. Ideally, a blocked task should be completed (or discarded) as soon as possible… after all, blockers are a big reason why we do daily standups in the first place. Black hole backlogs give the impression that there's always something else important to do, so blockers go unaddressed for a long time.

{:refdef: style="text-align: center;"}
![Black Hole](/images/posts/time-management-black-hole.png)
{: refdef}

-----

## Let's fix that!

#### 🧠 &nbsp; The Solution: Change your Work Style

An obvious goal, though not an obvious one to pull off. It's a hard problem, and in my experience it comes down to prioritization, scheduling, communication, and delegation – primarily prioritization. It's almost never just about the sheer number of things on your plate.

> Backlog management issues don't scale linearly with the number of items in the backlog.

I've written about all kinds of tweaks in the other parts of this series, so be sure to check them out.  
If you don't have time to read through the rest of the series, I can offer you some mitigation strategies that will have an almost immediate impact.

#### 1️⃣ &nbsp; Delivery Improvements

If you're working in a Kanban environment, you're in luck, because **[Work-In-Progress limits](https://www.atlassian.com/agile/kanban/wip-limits)** are really helpful. But WIP limits only address the consequence here, not the cause, so treat them as such. On the other hand, if you're using Scrum, you might try focusing on limiting or removing changes to the Sprint Backlog during a Sprint. In most Scrum implementations, the engineers are the Sprint Owners and they're **[the only ones allowed to change the Sprint](https://scrumguides.org/scrum-guide.html#artifacts-sprintbacklog)** while it's still running.

Tracking **[cycle time](https://www.lean.org/lexicon-terms/cycle-time/)** and **[lead time](https://pm.stackexchange.com/questions/15620/what-is-lead-time/15622#15622)** is also helpful because it identifies areas where work in progress can be done more efficiently. The most basic idea is to try to _work on as few issues in parallel as possible_. A colleague recently pointed me to improvement strategies in this area (thanks [Leandro](https://www.linkedin.com/in/leandrolages)), so now I can recommend some resources:

  - 👀 &nbsp; [Avoid the Resource Utilization Trap](https://www.youtube.com/watch?v=CostXs2p6r0)
  - 👀 &nbsp; [Multiple WIP articles vs. single-part flow](https://www.youtube.com/watch?v=Yqi9Gwt-OEA)
  - 📊 &nbsp; [Google's report on DORA metrics](https://cloud.google.com/blog/products/devops-sre/take-the-2022-state-of-devops-survey)
    - _Reminder: deployment frequency, lead time, change failure rate, time to restore_
  - 🎧📱📚 &nbsp; [Accelerate: Building Performing Tech Organizations](https://www.amazon.com/Accelerate-Building-Performing-Technology-Organizations/dp/B07BMBYHXL)

It's important to keep in mind that both lead time and cycle time are easy to manipulate (think: small pull requests, dependabot, lint auto-fixes, etc). [KPIs](https://en.wikipedia.org/wiki/Performance_indicator) like these two are only useful if they are not manipulated, so watch out for that.

> When a measure becomes a target, it ceases to be a good measure
>
> <cite>[Goodhart's Law](https://en.wikipedia.org/wiki/Goodhart%27s_law)</cite>

#### 2️⃣ &nbsp; Distributed Backlogs

This might be my favorite. It's about replacing your huge backlog with several small, highly specialized, and highly focused task lists. You're already doing this when you open [20 StackOverflow tabs](https://stackoverflow.blog/2022/07/27/always-learning) while developing a feature, try them all until one works, and then close them all when you find a solution. I apply the same principles in my personal and work life.

In my case, I rely heavily on simple tools and careful scheduling to spread out my backlog, while applying the **zero-inbox policy** all the time, everywhere. I've written about this in other parts of this series, but again, without prioritization, sizing and proper scheduling, you're only addressing the consequences, not the cause.

Here are some examples of what I mean:

  - I use [Chrome Tab Groups](https://blog.google/products-and-platforms/products/chrome/manage-tabs-with-google-chrome/) to organize tasks. I have a **maximum of 3 groups**, at least one of which needs to be active. Remember: limit the WIP items.
  - I treat regular Chrome tabs as work tasks. When a tab is open, I need to do something in it and close it. I can have a **maximum of 10 tabs** open (which is probably a lot). I put the urgent ones on the right, while the rest are sorted by priority from right to left.
  - [Slack reminders](https://slack.com/resources/using-slack/how-to-use-reminders-in-slack), which I also write about in other parts of this series.
  - At work, I like to have a separate tracking board for **Discovery** (things we're researching or preparing) and not pollute the main, Engineering board. That way we have a good overview of upcoming initiatives without polluting the main workspace and backlogs.

There are very few things more satisfying than actually finishing something.  
Working this way also builds confidence and makes it much easier to handle a heavy workload calmly.

#### 3️⃣ &nbsp; Remove Ideas from the Backlog

This is only about long-term ideas, not flashes of inspiration that come now and then. The rule is simple: rather than throwing long-term ideas and concepts into the same black hole backlog, I prefer to move them to the [Tech Radar](https://www.thoughtworks.com/radar). The radar can look like this, for example:

{:refdef: style="text-align: center;"}
![Tech Radar](/images/posts/time-management-tech-radar.png)
*A fancy version of a Tech Radar*
{: refdef}

I think it's important to meet with the team from time to time and review the radar. It doesn't have to follow this format, but it should be a list of ideas and suggestions that don't require urgent resolution. Initiatives and ideas that get a high priority (after team discussions) can be moved to the Discovery Board where they'll be studied and prepared for engineering. Rejecting requests is a whole other story, which I write about in the **Prioritization** section of this series.

#### 👨‍👩‍👦 &nbsp; Personal life

On a personal level, I see black hole backlogs in my chore lists, such as: pick up this item from there, clean up this area, have this item delivered, buy this item, etc. I believe the same principles of backlog management should apply to personal items, provided you're willing to put in the effort necessary to streamline your workflow. I just don't apply the Radar concept. For that "backlog", I try to divide the work into sprints that last **no longer than 2 hours** – long enough to make real progress without losing a whole day to chores. I break this rule as much as anyone, but it's a good one to keep.

{:refdef: style="text-align: center;"}
![Solutions](/images/posts/time-management-idea.png)
{: refdef}

-----

## In conclusion…

The title is deliberately provocative, of course. I don't have anything against the concept of a backlog itself, only against the way backlogs tend to be managed in practice.

Keeping a massive backlog clean takes an unreasonable amount of ongoing discipline, and no healthy system should depend on every person maintaining that level of discipline all the time.

That's why I find it more useful to treat unbounded **<font color="#F88">backlogs as evil</font>** and design workflows that **get rid of them** wherever possible. When we fix the system instead of blaming the people working inside it, everyone ships better work with less stress. You're not the problem – the backlog is.

{:refdef: style="text-align: center;"}
![Thank you](/images/posts/time-management-pray.png)
{: refdef}
