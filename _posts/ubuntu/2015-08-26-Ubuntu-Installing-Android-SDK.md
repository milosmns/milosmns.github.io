---
layout: post
title: Ubuntu · Installing Android SDK and SDK Tools
description: Configure Android SDK and platform-tools paths on Ubuntu, add them to your shell profile, and verify the setup from Terminal.
date: 2015-08-26 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04 and Android SDKs 8–22 in 2015. The standalone `/tools` layout and Eclipse ADT plugin have since been replaced by Android Studio's SDK Manager and `cmdline-tools`, though adding SDK directories to `PATH` in your shell profile follows the same pattern._

## Prerequisites

First of all, make sure you have updated your system to the latest version (just in case). You can search this site to see how to perform a system update.

You will also need the latest Android SDK with tools and platform tools. If you already downloaded the Android Studio or Eclipse bundle, the SDK will be inside the bundle. You can also download it directly from Google, though it requires more manual maintenance.

## Setup

The goal here is to make the Android SDK tools accessible from any directory in the Terminal, and ensure scripts running under your user account can find them.

If you downloaded the standalone SDK from Google, extract the archive first (_Right Click_ → _Extract Here_, or from the command line). I put mine in `/home/uname/dev/android/sdk`. If you downloaded an Eclipse or Android Studio bundle, look for the `sdk` folder inside the extracted directory.

Whatever the case, remember the location of your SDK because it is extremely important for the next steps.

## Adding to current user’s path

If you are using Sublime Text as your primary editor (I am), you should be able to paste the commands below without any change. If you are using other editors (such as GEdit, Nano, Vim, etc) you need to replace `sublime-text` in all commands with your editor command.

Open your Terminal. Let's edit your profile config file:

```bash
sublime-text ~/.bashrc
```

If you're using `zsh`, edit your profile config in `~/.zshrc` instead.

At the end of the file, add the SDK directories to your `PATH` by appending your SDK location twice, once with `/tools` and once with `/platform-tools`:

```
export PATH=$PATH:/home/uname/dev/android/sdk/tools:/home/uname/dev/android/sdk/platform-tools
```

Remember, my SDK was extracted to `/home/uname/dev/android/sdk`; replace that path with your own location.

Save and close. Note that you could define some variables in your profile config and use those instead, but that’s a bit more complex and we’ll skip it for now.

## Applying the changes

There is one more step: you need to reload your Terminal session to apply the changes. You can log out and log back in, but it's easier to re-source the profile script directly.

This is how you can re-initialize:

```bash
source ~/.bashrc
```

or shorter:

```bash
. ~/.bashrc
```

You can optionally reboot the machine, but it's almost never necessary.

In case you want to, you can quickly reboot from the Terminal:

```bash
sudo reboot now
```
