---
layout: post
title: Ubuntu · Entering commands
description: Learn how to open Ubuntu's Terminal, understand the prompt, navigate directories, and run your first commands in this Ubuntu 12.04 guide.
date: 2015-07-25 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04 (Unity). The Terminal commands still apply, though the launcher UI and shortcut overlays differ on modern GNOME-based Ubuntu releases._

Similar to Windows or macOS, Ubuntu desktop gives you a launcher bar (on the left side of the screen by default in Unity). You can view frequently used Ubuntu shortcuts by holding down the **Super** key. On a standard Windows keyboard, this is the Windows key, usually located between **Ctrl** and **Alt** (or **Fn** and **Alt**), as shown below.

{:refdef: style="text-align: center;"}
![image](/images/posts/keyboard-windows.png)
*Windows Keyboard*
{: refdef}

If you're using a Mac keyboard, Ubuntu maps the **Command** key to Super by default (the **Option** key highlighted below acts as Alt unless you remap modifier keys in system settings).

{:refdef: style="text-align: center;"}
![image](/images/posts/keyboard-mac.png)
*Mac Keyboard*
{: refdef}

If you're using a keyboard built for Ubuntu, you'll have a dedicated Super key like the one below.

{:refdef: style="text-align: center;"}
![image](/images/posts/keyboard-ubuntu.png)
*Linux Keyboard*
{: refdef}

If you're connected to a remote server over SSH, you're already in a Terminal session and can start typing commands directly.

### Opening a Terminal window

To open Ubuntu's main Dash ("lens") menu, tap the Super key once and start typing. The icons filter as you type. Type **Terminal** and click the dark terminal icon.

A window will open showing a prompt with your username and machine name, e.g. **david@red-laptop**, followed by a blinking cursor. That's where you enter commands. Once typed, press _Enter_ (or _Return_) to run them.

#### Useful tips

  * A faster way to open Terminal from anywhere on Ubuntu is the shortcut **Ctrl + Alt + T**.

  * **Ctrl + C** interrupts and stops the currently running command, which is useful when something hangs or takes too long. Typing `exit` ends the Terminal session and closes the window.

  * Typing `clear` clears previous output from the Terminal screen.

  * Pressing the `Up` arrow key cycles through previously run commands so you can edit or re-run them by pressing _Enter_ / _Return_.

  * People often refer to Terminal as "Shell", "CMD", "Command Line", "Prompt", "Bash", or "Dash". Technically these name the shell or command-line interface rather than the Terminal application itself, though they're commonly used interchangeably.
