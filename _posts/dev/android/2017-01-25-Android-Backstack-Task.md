---
layout: post
title: Android · Tasks and Back Stack
description: A deeper look into Android's handling of fragments, activities and its internal backstack and task managers used in navigation
date: 2017-01-25 15:00:00 +0100
image: '/images/posts/tea-cup-stack.jpg'
tags: [dev, software, apps, android]
featured: false
---

### Inspiration

If you've ever created an app with more than two activities, you've probably needed to change the [launch mode](https://developer.android.com/guide/topics/manifest/activity-element.html#lmode) for some of them. I'll admit the behavior can still be tricky to reason about. Normally, I need to visualize a system to fully understand what happens, and I wanted to do the same for the navigation back stack. There was already plenty of information online (some of it outdated or contradictory), so I decided to build a simple app to observe how activity stacking actually works under the hood.

### Experiment setup

The app binary can be [found here](https://github.com/milosmns/android-task-stack-example/releases/tag/v1.2), and the source [is here](https://github.com/milosmns/android-task-stack-example). I wrote it in Kotlin, but you’ll get the idea of how things work even if you don’t have any experience with Kotlin.

On to the main point.

The app shows the activity title on top of each screen, describing what kind of activity you’re currently looking at. It also displays that activity’s Intent origin (where it was started from). Next to it, each screen also shows the current activity’s task ID, and the corresponding task ID from the origin activity.

Below all of that, there's a list of currently active tasks from the OS (at least the tasks exposed through Android's task API), so you can see exactly what happens when you switch to another activity. Focus on the launcher task and your app's tasks and ignore the rest.

To launch another type of activity, use one of the buttons at the bottom: `default`, `singleTop`, `singleTask`, or `singleInstance`. You can read more about tasks and the back stack in the [official docs](https://developer.android.com/guide/components/activities/tasks-and-back-stack.html), or watch this [explanation video](https://www.youtube.com/watch?v=MvIlVsXxXmY) from Google's team.

### Results

To illustrate what I observed during this experiment, I recorded a walkthrough running through various launch-mode scenarios in the app. **Note:** the video has background music baked into the track, so you may want to mute it.

<p><iframe
  src="https://player.vimeo.com/video/201011854"
  title="Experiment results"
  width="640"
  height="360"
  frameborder="0"
  allowfullscreen
></iframe></p>
