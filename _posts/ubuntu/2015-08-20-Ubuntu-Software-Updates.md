---
layout: post
title: Ubuntu · Software Updates
description: Configure Ubuntu software updates, choose package sources and repositories, switch download mirrors, and refresh available packages from Terminal.
date: 2015-08-20 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04 in 2015. The core `apt-get` commands still work on modern Ubuntu (alongside the newer `apt` CLI), though GUI menu names and default source file paths have changed._

A fresh Ubuntu installation comes with pre-configured update settings built in, so it checks for and installs updates periodically without you touching anything. Most Ubuntu users eventually want more control, which you can get by opening the Update Manager (the system tool that manages updates) and adjusting its settings. Most importantly, you can choose which repository categories to enable (main, universe, multiverse, etc.) and which download mirrors to contact when checking for updates, typically under a separate tab in the Update Manager.

More interestingly, you can change the software sites from the Terminal too, and the configuration is located here:

```console
/etc/apt/sources.list
```

When you change the software sources list programmatically (for example, via `add-apt-repository`) or manually by editing that file, you must update the repository cache. It's a local index where Ubuntu tracks the packages and versions available from each configured repository.

Simply put, your system has information on what is currently updatable and what is currently available for installation, and this information is stored in a database somewhere on your machine.

When you run the `update` command, you actually update that database of "what is available". You are not updating any software package by running `update`.

So, the full command for updating the software list:

```bash
sudo apt-get update
```

The `apt-get` command comes from Debian/Ubuntu's package manager and won't be available on non-Debian Linux distributions. On newer Ubuntu versions, you can use the shorter `apt` command instead.

Anyway, when you have updated that availability database using `update`, you will be able to install and update any programs available in the repositories your system is monitoring. You can install a program using this command:

```bash
sudo apt-get install PROGRAM_NAME_HERE
```

If you need to upgrade **all** programs that are installed on your machine and are available in the repositories your system monitors, you can use this command:

```bash
sudo apt-get upgrade
```

This upgrades your installed software packages and downloads new versions of packages managed through `apt`. Once it finishes, you'll have the latest updates. If you also want core system and OS packages upgraded (including dependency changes), run:

```bash
sudo apt-get dist-upgrade
```

It goes without saying, but make sure everything is **backed up** before meddling with your system packages.

Once those updates finish, you can remove obsolete packages that are no longer needed with:

```bash
sudo apt-get autoremove
```

When everything your system doesn't need anymore is removed, there can still be some leftovers (like obsolete dependencies or old config files).

You can try to delete these using:

```bash
sudo apt-get autoclean
```

### To recap

Ubuntu gives you a small set of commands to update and clean up your system. To accept prompts automatically and skip the `y/n` confirmations, pass the `-y` flag to each command. You can also chain them with `&&` so the full update-and-cleanup sequence runs in one go:

```bash
sudo apt-get update && \
sudo apt-get upgrade -y && \
sudo apt-get dist-upgrade -y && \
sudo apt-get autoremove -y && \
sudo apt-get autoclean -y
```

You can eventually put this in a bash script and then configure the script to be runnable from the Terminal. You can do a quick search on the site here to see how to run scripts.

Just note what each command does: for example, you probably don't want to run `dist-upgrade` every time you execute this snippet.
