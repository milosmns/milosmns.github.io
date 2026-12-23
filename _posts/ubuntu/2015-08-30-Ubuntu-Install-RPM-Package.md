---
layout: post
title: Ubuntu · Installing RPM packages
description: Convert an RPM package to Debian format with Alien, install the required Ubuntu build tools, and install the resulting DEB package.
date: 2015-08-30 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: This was tested on 12.04, but should work for later versions as well._

If you have an `.rpm` package and need to convert it to `.deb` format to install it on Ubuntu, there's a straightforward way to do it using `alien`.

First, install the required conversion and build packages: `alien`, `dpkg-dev`, `debhelper`, and `build-essential`.

Open your Terminal and type:

```bash
sudo apt-get update
```

This refreshes your local package index with the latest repository metadata. Next, install the required packages:

```bash
sudo apt-get install alien dpkg-dev debhelper build-essential
```

Now you're ready to convert the package. In the same Terminal window, navigate to `Downloads` (or wherever you saved the `.rpm` file) and run:

```bash
sudo alien YOUR_INSTALLATION_NAME.rpm
```

When that finishes, you'll have a `.deb` file with the same name. You can either double-click it in the file manager or install it from the Terminal:

```bash
sudo dpkg -i YOUR_INSTALLATION_NAME.deb
```
