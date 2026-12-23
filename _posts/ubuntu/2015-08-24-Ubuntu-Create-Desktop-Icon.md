---
layout: post
title: Ubuntu · Creating custom Desktop icons
description: Install GNOME Panel on Ubuntu and use its desktop item editor to create custom application shortcuts with names, commands, and icons.
date: 2015-08-24 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04 in 2015. `gnome-desktop-item-edit` was later removed from `gnome-panel`, so on modern Ubuntu custom launchers are created as `.desktop` files directly._

It's best to make sure you have the latest system updates first (just in case). You can search for steps to update your system on this site.

Once your system is updated and the latest software repositories are indexed, install the tool that creates desktop icons by running this in your Terminal:

```bash
sudo apt-get install --no-install-recommends gnome-panel
```

When you've installed the Gnome Panel, you can easily create icons on the desktop using the following command:

```bash
gnome-desktop-item-edit --create-new ~/Desktop
```

In the window that immediately opens from there, you can select the name, description, desktop icon, and other properties.
