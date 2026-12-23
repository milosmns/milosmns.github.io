---
layout: post
title: Ubuntu · About SuperUser (sudo)
description: Understand Ubuntu's root user and sudo command, when elevated permissions are needed, and how administrator access affects Terminal operations.
date: 2015-07-29 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: This was tested on 12.04, but should work for later versions as well._

When you log into Ubuntu, clicking the folder icon opens your Home folder by default. Every user on the machine has their own private Home folder.

Multi-user support keeps each person's files and settings isolated. Alongside regular user accounts, there is one built-in system administrator account that isn't meant to be removed: the `SuperUser`, usually called `root`. In the Terminal, your current username appears at the start of the prompt:

```console
username@pc-name $
```

When you open the Terminal from the desktop, it runs as your regular user account by default. If you need administrator privileges (such as installing software or modifying protected system files), you have to request them explicitly. Even if you're _the only user_ on your machine, this separation still applies; that's how Unix-based systems protect the OS.

To assume administrator rights on your Unix system, type the command:

```bash
su
```

On Ubuntu, direct login to `root` is disabled by default, so you switch to it with:

```bash
sudo su
```

Here, `sudo` runs the `su` command with administrator privileges using your own account's password.

The Terminal will immediately prompt for your password. Characters won't appear on screen as you type, which is normal for security. In practice, rather than staying in a root shell, it's safer to prefix individual commands that need administrator rights with `sudo`.
