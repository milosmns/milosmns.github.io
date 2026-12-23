---
layout: post
title: Ubuntu · Running Runnable files (.run)
description: Make a .run installer executable and launch it from Ubuntu's Terminal, with practical guidance for permissions, sudo, and common failures.
date: 2015-07-31 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04. The `chmod` and `./` steps remain the same on modern Ubuntu, though the display-manager commands at the end use older init syntax (modern Ubuntu uses `systemd` / `systemctl`)._

Running `.run` files works essentially the same way as running `.sh` files.

Open the Terminal, navigate to the directory containing the `.run` file, and mark it as executable:

```bash
chmod +x file-name.run
```

Now run it directly:

```bash
./file-name.run
```

Because a `.run` file is typically a pre-built installer or binary, try running it without administrator privileges first, and only re-run it with `sudo` if it fails due to missing permissions.

### More tips

Occasionally a `.run` installer (such as a graphics driver) can fail to open its UI or freeze the Terminal while the desktop environment is running. On older Ubuntu releases, you could stop the X server first with:

```bash
sudo /etc/init.d/gdm stop
```

Or on Ubuntu 12.04 LTS and similar Upstart-based releases:

```bash
service gdm stop
```
