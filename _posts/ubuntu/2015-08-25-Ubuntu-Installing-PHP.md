---
layout: post
title: Ubuntu · Installing PHP
description: Install PHP 5 on Ubuntu from Terminal with apt-get after refreshing system packages, with a note on selecting a different PHP version.
date: 2015-08-25 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04 in 2015. The `php5` package was removed in later Ubuntu releases, so modern Ubuntu installs the current release via `sudo apt install php`._

This installation is straightforward. First, make sure your system is up to date (you can find the update steps elsewhere on this site).

When this is done, type in the following command:

```bash
sudo apt-get install php5
```

That’s it. You should be able to use PHP 5 now.

_Note: For other versions, swap `5` with the version number you need._
