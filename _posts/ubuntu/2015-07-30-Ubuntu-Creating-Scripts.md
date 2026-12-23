---
layout: post
title: Ubuntu · Creating [Shell] Scripts
description: Learn the basics of Bash scripts on Ubuntu, create an executable .sh file, add Terminal commands, and run the script from the command line.
date: 2015-07-30 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: This was tested on 12.04, but should work for later versions as well._

_Note: I'm using [Sublime Text](https://www.sublimetext.com/) as my text editor on Ubuntu desktop, but you can use [gedit](https://wiki.gnome.org/Apps/Gedit) or any other editor. For editing directly inside the Terminal, [nano](https://www.nano-editor.org/) is a simple alternative._

## What is a bash script?

A **bash** script is a plain text file containing a series of Terminal commands, executed top to bottom, line by line. People often use "bash" and "shell" interchangeably; technically Bash is one specific shell implementation, though for this guide the distinction doesn't matter.

To create a new script, start by opening a new file. For beginners, a desktop editor like Sublime Text is usually the easiest option.

In the Terminal, type:

```bash
sublime-text myscript.sh
```

If you have a different version of Sublime Text, your command line tool might be called `subl` instead of `sublime-text`, so just replace it if needed.

It's common for shell scripts to end with `.sh`, though you can name the file whatever you want. Once the empty file is open, add this as the first line (the "shebang" that tells the system which shell should run the script):

```bash
#!/bin/bash
```

This line specifies the path to your Bash executable. It's almost always at `/bin/bash`, and you can verify it with:

```bash
which bash
```

## Adding commands

Now that the first line declares the interpreter, you can add any commands below it, one per line. For example, to print "Hello World" to the screen:

```bash
#!/bin/bash 
echo Hello\ World
```

Notice the `\` before the space in `Hello\ World`: escaping a space tells the shell to treat it as part of the same argument. A cleaner alternative for text with spaces is wrapping the whole string in double quotes (`"Hello World"`).

Save the file and close the editor if you'd like. Before you can run the script directly, you need to mark it as executable, since Ubuntu doesn't allow newly created files to run by default.

In the file manager, you can right-click the file, open **Properties** → **Permissions**, and enable **Allow executing file as program**. A faster way is directly from the Terminal:

```bash
chmod +x myscript.sh
```

Your script is now executable. You can run it with the `sh` command, or directly via its relative path from the current directory:

```bash
./myscript.sh
```
