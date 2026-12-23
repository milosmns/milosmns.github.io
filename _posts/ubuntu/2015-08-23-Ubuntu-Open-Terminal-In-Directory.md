---
layout: post
title: Ubuntu · Opening Terminal at current directory
description: Add the Nautilus Open Terminal extension on Ubuntu so you can launch Terminal directly in the directory currently open in the file manager.
date: 2015-08-23 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04 (Unity). The `nautilus-open-terminal` package has since been retired because modern Ubuntu includes "Open in Terminal" built into the file manager by default._

On Ubuntu 12.04, the easiest way to open a Terminal in the current folder path is to install a plugin for Nautilus (the default file manager). Open **Ubuntu Software Center** from the Dash ("Lens") menu, click the search field in the upper-right corner, and type:

```
nautilus-open-terminal
```

Install the plugin from the search results. Afterward, log out and back in (or restart `nautilus` from the Terminal) so the extension loads.

Once installed, open any directory and right-click on an empty area inside the window (not on a folder icon, file icon, or label).

You should have an additional option now: `Open Terminal here`.
