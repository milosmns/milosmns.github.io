---
layout: post
title: Android · Effortless Dialog Management
description: Reducing boilerplate code for dialog management on Android
date: 2018-06-02 15:00:00 +0100
image: '/images/posts/dialog.jpg'
tags: [dev, software, apps, android]
featured: false
---

_Note: Written in 2018 for classic Android `Activity`/`Fragment` dialog lifecycles, prior to modern Jetpack `ViewModel` and Compose patterns._

**Boilerplate.** Few words come up more often in Android development.

Managing Android dialogs cleanly tends to accumulate a surprising amount of repetitive lifecycle code. To cut down on that maintenance overhead, I built a small helper called `DialogManager`. Here's what it solves and how it works.

### Inspiration

Showing a standard Android or `appcompat` dialog takes a builder, configuration, instantiation, and a `show()` call, yet the resulting dialog isn't explicitly tied to an `Activity` or `Fragment` lifecycle in a predictable way.

When the host `Activity` is recreated on a configuration change (such as screen rotation), you have to handle saving and restoring dialog state, avoiding memory leaks from lingering `Activity` references, dismissing the dialog cleanly before teardown, and persisting its initial arguments so it can be recreated identically afterward.

That's a lot of ceremony to get right, especially when a single screen can display several different dialogs. Some would even say Android's Dialog API is a bit [silly](https://github.com/appifyhub/silly-android). `DialogManager` handles this lifecycle plumbing in one place so you don't have to repeat it.

### The implementation

`DialogManager` wraps Android's default dialog and `DialogFragment` lifecycle in a small, predictable API. Using static dialog IDs and configuration `Bundle`s, it lets you show, hide, dismiss, and persist dialogs without cluttering your `Activity` or `Fragment` code, keeping everything easy to maintain.

##### Usage rules

  1. You create dialog instances by implementing the `DialogManagerCallback` interface, and `DialogManager` handles showing them. Your main entry point is `DialogManager::show()`. Be prepared for `DialogManager` to invoke your callback again at any point after the initial `show()` call (for example, after a configuration change).
  1. `DialogManager` owns all dialog instances and their visibility internally. Never hold references to dialog instances in your Activities or Fragments; always interact with them through `DialogManager`.
  1. You assign a static, unique ID to each dialog managed by `DialogManager`. Simple integer constants are enough.
  1. Pass all dialog configuration (data, styling, and so on) in a `Bundle` via `DialogManager::show()`. `DialogManager` persists that `Bundle` for subsequent recreations and passes it back to your `DialogManagerCallback`.
  1. Across configuration changes such as rotation, use the `Parcelable` save and restore methods directly on `DialogManager` to persist its state with the host Activity or Fragment.

### Sources

`DialogManager` is included in the [SillyAndroid library](https://github.com/appifyhub/silly-android). You can also jump straight to the [DialogManager Wiki page](https://github.com/appifyhub/silly-android/wiki/DialogManager-Wiki) for usage details.
