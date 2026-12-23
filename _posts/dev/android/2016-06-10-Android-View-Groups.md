---
layout: post
title: Android · Visibility handling in ViewGroup
description: How Android ViewGroups handle visibility changes for their child Views, and the catch when overriding setVisibility().
date: 2016-06-10 15:00:00 +0100
image: '/images/posts/hiding.jpg'
tags: [dev, software, apps, android]
featured: false
---

If you've worked with custom Android Views before, here's an interesting question:

> Does changing visibility on a ViewGroup set the same visibility to all of its children?

The short answer: at the time of writing this post, **no**.

### The long answer

Let's imagine that you have a View container, e.g. a `LinearLayout`, `RelativeLayout`, `FrameLayout`. And now you have a View inside, doesn’t matter which one. You want to hide the container from the screen. That’s easy, right? Just call `setVisibility(GONE)` on it and you’re done.

Now imagine you have a custom-built View that reacts to visibility changes. In this custom View, you simply override the `setVisibility()` method and you’re done. Now you're able to react to visibility changes, and do whatever you need to do at that point (for example: stop an animation).

Next, your custom view is inside the View container from above. Setting visibility on the container **will not** trigger a visibility change on its children, so your animation keeps running. The final effect on the UI may be the same (the container and its child Views are no longer visible to the user), but technically speaking, no visibility change was made on the child views, so your override never ran.

This happens both from Java and XML.

#### Examples

To illustrate the behavior, I built a [demo app](https://github.com/milosmns/demo-child-view-visibility). You can also [download the APK](https://raw.githubusercontent.com/milosmns/demo-child-view-visibility/refs/heads/master/resources/Visibility-Demo.apk) directly if you wish.

People have already asked about this behavior [here](https://stackoverflow.com/questions/19775407/effect-of-setting-parent-view-visiblity-on-its-children), and there are some explanations offered, so the link may be worth checking out.

To go deeper, you can check out the [LayoutInflater's source](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/java/android/view/LayoutInflater.java#L796) and follow the recursive child inflation sequence. You can then check out the interesting [“_snapshot_” method on the ViewGroup class](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/java/android/view/ViewGroup.java#L3160), or take a look at the original [visibility implementation on the View class](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/java/android/view/View.java#L7430). All of this confirms my earlier statement.

This catch is especially noticeable if you're stopping animations on `setVisibility(GONE)`, because animations tend to reset visibility to `VISIBLE` when an animation loop restarts.

#### Conclusions

To conclude, **this behavior is intentional**. You can work around it by overriding ViewGroup's behavior and propagating visibility to children manually in your custom View containers.

Watch out for the performance hit this introduces during the measure/layout sequence though.
