---
layout: post
title: Ubuntu · Installing Themes
description: Install Ubuntu desktop themes from a PPA, add GNOME Tweak Tool, and apply GTK and Metacity themes from the UI or Terminal.
date: 2015-08-27 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04 in 2015. The `upubuntu-com/gtk3` PPA, `gnome-tweak-tool` package name, and `gconftool-2`/Metacity commands are obsolete on modern Ubuntu releases._

Customizing desktop themes is a slightly more involved topic, so it helps to be comfortable with Ubuntu before diving in. You can find plenty of Ubuntu themes around the web, though quality varies widely; the ones below are some of my favorites.

Take a look at this snapshot of the Boomerang theme.

{:refdef: style="text-align: center;"}
![Boomerang Theme](/images/posts/linux-theme.png)
*Boomerang Theme*
{: refdef}

## Themes repository and tweak tools

By running these commands in your Terminal, you will be adding the software repository for theme updates to your system and updating the software availability list from it. It will also install the Gnome Tweak Tool, a multi-purpose settings panel with a UI tweaks plugin.

```bash
sudo add-apt-repository ppa:upubuntu-com/gtk3
sudo apt-get update
sudo apt-get install gnome-tweak-tool
```

## Theme installation

With your repositories updated, you can proceed to theme installation. To install the Boomerang theme, run this:

```bash
sudo apt-get install boomerang
```

Now you need to set it as your current theme.

Open **Gnome Tweak Tool** (from the Lens menu), go to **Advanced settings**, and select the theme there. Alternatively, you can apply the theme from the Terminal:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Boomerang'> gconftool-2 --set --type string /apps/metacity/general/theme 'Boomerang'
```

To set a different variant (Boomerang-Deux), run this:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Boomerang-Deux'> gconftool-2 --set --type string /apps/metacity/general/theme 'Boomerang-Deux'
```

Here are some other themes I also liked:

  - [Mediterranean Day and Night](http://www.webupd8.org/2013/01/beautiful-mediterraneannight-gtk-36.html)
  - [Some other favorites](http://www.webupd8.org/2012/11/8-gtk-36-compatible-themes-available-in.html)
