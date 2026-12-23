---
layout: post
title: Ubuntu · Installing Sublime Text
description: Install Sublime Text 2 on Ubuntu 12.04 through the WebUpd8 repository using add-apt-repository, apt-get update, and apt-get install.
date: 2015-08-01 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04 in 2015. Sublime Text 2 and the WebUpd8 PPA are no longer maintained; modern installs use Sublime HQ's official apt repository._

If you're just starting with Ubuntu or Linux, installing new software in the Terminal can feel painful at first. That's normal.

Fortunately, Sublime Text 2 is available in a repository from the web update team ([webupd8team](http://www.webupd8.org/)), which makes installation much easier. To add that repository to your local software sources list, run this command from the Terminal:

```bash
sudo add-apt-repository ppa:webupd8team/sublime-text-2
```

Now you have to update your available software list by running the following command:

```bash
sudo apt-get update
```

Now you have access to Sublime Text in its repository, and you can install it like so:

```bash
sudo apt-get install sublime-text
```

You can run Sublime Text from the Ubuntu menu (just type “Sublime” in the **Lens** menu). You can also run it from the Terminal using the `sublime-text` command, which then requires the file name after its call. 

So, an example of that:

```bash
sublime-text myfile.txt
```

or, if you need admin privileges:

```bash
sudo sublime-text myfile.txt
```

#### Later versions

You might be interested in Sublime Text 3 instead. You should be aware that ST3's command line tool has been renamed to `subl` (instead of `sublime-text`).
