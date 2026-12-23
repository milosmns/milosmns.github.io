---
layout: post
title: Android · Blinker View
description: A small library with a View component that simply blinks
date: 2018-05-11 15:00:00 +0100
image: '/images/posts/traffic-light.jpg'
tags: [dev, software, apps, android]
featured: false
---

#### Inspiration

I finally carved out some time to write code and built a small standalone Android library called [BlinkerView](https://github.com/appifyhub/blinking-image-view). The name says it all: it continuously blinks whichever source image you give it.

I built it because most online answers to "how to blink an Android View" recommend using `Animation` to oscillate the entire View's alpha between 0% and 100%. The catch is that animating the View's alpha also fades its background `Drawable`.

#### Details on the approach

Suppose you have a blinking `ImageView` with a static background (say, a bordered ring) and a red dot on top as its source image. Because both are drawn on the same View, running an alpha animation on the View makes the ring blink right alongside the red dot.

The usual workaround is wrapping the `ImageView` in a `wrap_content` `FrameLayout` (or placing a separate static View behind it) and moving the background ring to the container. It works, visually, but adding a dummy container to the view hierarchy just to blink an icon is extra layout overhead you shouldn't need.

With `BlinkerView`, the background stays static and only the source image blinks, so you can attach any background directly to the View without extra wrappers.

#### Source

You can find the sources:

  - [GitHub Repository](https://github.com/appifyhub/blinking-image-view)
