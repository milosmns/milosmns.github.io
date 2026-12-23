---
layout: post
title: Ubuntu · Setting up JAVA_HOME environment variable
description: Configure JAVA_HOME and PATH for Oracle Java on Ubuntu in Bash or Zsh by updating the appropriate shell profile and reloading it.
date: 2015-08-22 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04 and Oracle Java 7 in 2015. Setting `JAVA_HOME` in your shell profile works the same way on modern Ubuntu, though the JVM path will differ depending on the JDK version and distribution you install._

### Installation for Bash

First, edit your user's shell configuration file where environment variables and your `PATH` are defined. I use Sublime Text (installation steps are elsewhere on this site), though any editor you can launch from the command line works just as well (such as gedit, nano, or vim).

By default, your Ubuntu comes with `bash`. Open a file called `.bashrc` in your Home directory:

```bash
sudo sublime-text ~/.bashrc
```

Then, add the following lines to the end of your config file:

```bash
JAVA_HOME=/usr/lib/jvm/java-7-oracle
export JAVA_HOME
```

A shorter version is:

```bash
export JAVA_HOME=/usr/lib/jvm/java-7-oracle
```

but this doesn't work on all versions of Bash. When done editing, save the file and re-source the config file:

```bash
source ~/.bashrc
```

or shorter: 

```bash
. ~/.bashrc
```

Optionally (almost never necessary), you can restart the machine:

```
sudo reboot now
```

#### Z-Shell

If you're using `zsh` instead of `bash`, edit `~/.zshrc` instead (though if you're running Zsh, you probably already know that).
