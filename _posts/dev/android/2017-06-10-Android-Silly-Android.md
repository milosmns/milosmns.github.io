---
layout: post
title: Silly Android
description: A utility library for Android that helps with automating the same, repetitive, day-to-day tasks when building Android apps
date: 2017-06-10 15:00:00 +0100
image: '/images/posts/repair-man.jpg'
tags: [dev, software, apps, android]
featured: false
---

_Note: Written in 2017 for Java-based Android development, before Kotlin and Android Jetpack made many of these helpers unnecessary._

### The initial release

If we talked in recent months, you've probably heard me grumbling about the same repetitive Android boilerplate. That work is finally packaged up, and my utility library **Silly Android** is ready for release.

The goal is to sand down the most common rough edges in the Android APIs so we can spin up new projects faster and keep older ones easier to maintain.

Why "Silly"? Because some of the workarounds Android's platform APIs force on you feel a little silly, so the name stuck.

Contributions are welcome:

  - [GitHub repository](https://github.com/appifyhub/silly-android)

### Updates

Following a request from **mori-honest** ([issue #4](https://github.com/appifyhub/silly-android/issues/4)), Silly Android also includes software keyboard helpers.

To detect when the soft keyboard is shown:

```java
@Override
public void onKeyboardShown(int size) {
  Log.d(TAG, "Current keyboard size is: " + size);
}
```

To detect when the soft keyboard is hidden:

```java
@Override
public void onKeyboardHidden() {
  Log.d(TAG, "Current keyboard is hidden!");
}
```

To hide the keyboard on command, e.g. after a click event:

```java
hideKeyboard(); 
```

All of these are directly available in Silly Android’s `Easy` components, i.e. `EasyActivity`, `EasyFragment`, `EasyDialog`, and transitively available in all `Parsable` components.

#### Looking ahead

My hope is that as Kotlin matures on Android, we won't need Java utility libraries like Silly Android anymore.  
Until then, it takes the edge off a lot of repetitive platform boilerplate.
