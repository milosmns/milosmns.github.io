---
layout: post
title: Ubuntu · Enabling custom status bar icons
description: Enable application icons in Ubuntu's top status bar using Unsettings, including the panel whitelist configuration needed for custom indicators.
date: 2015-08-28 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04 (Unity) in 2015. Ubuntu removed the Unity systray whitelist in 13.04 and later moved to GNOME Shell._

By default, not all programs are allowed to show their icons in the top status bar (also sometimes called menu bar). We can fix that.

First of all, make sure you have the latest system updates, just in case. You can find how to do that by doing a quick search for system updates right here on the site.

When done, go to [Florian's site](https://www.florian-diesch.de/software/unsettings/) to install **Unsettings**. You might be able to find it in the **Software Center** too.

When installed, you can open the Lens menu, and look for **Unsettings**. Open it, and go to the **Panel** menu. You will see an editable list of items there.

At the top of that list, add the following line:

```bash
all
```

To apply the changes, click the cogwheel icon. I know, it makes no sense that a cogwheel icon means “save”.

Finally, close the program, and try opening a program that uses the status bar (for example, _Skype_ does it). Skype’s icon should now appear near the clock and date.
