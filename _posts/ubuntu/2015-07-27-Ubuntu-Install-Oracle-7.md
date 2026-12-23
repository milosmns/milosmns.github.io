---
layout: post
title: Ubuntu · Installing Oracle's Java 7
description: Install Oracle Java 7 on Ubuntu from the WebUpd8 PPA, update package sources, and verify the java and javac versions from Terminal.
date: 2015-07-27 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: Written for Ubuntu 12.04 in 2015. The WebUpd8 Java PPA has since been discontinued and Oracle Java 7 is end-of-life._

#### Add the repository so that you have somewhere to pull JDK 7 from

```bash
sudo add-apt-repository ppa:webupd8team/java
```

#### Update your machine's information about available software

```bash
sudo apt-get update
```

#### Finally install Java

```bash
sudo apt-get install oracle-java7-installer
```

Of course, if you need **Java 6**, **Java 8**, etc, just change the number in that last command. You can restart your machine if you want, but usually it's not necessary.

To test if it’s working, run this command:

```bash
java -version
```

To see if compiling would work, run:

```bash
javac -version
```
