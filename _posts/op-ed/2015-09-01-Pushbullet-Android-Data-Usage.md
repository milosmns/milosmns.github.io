---
layout: post
title: Pushbullet on Android · Data Usage Alert
description: How Pushbullet was abusing my device and my network to send and receive ridiculous amounts of data
date: 2015-09-01 15:00:00 +0100
image: '/images/posts/server-rack.jpg'
tags: [op-ed, android, apps, ux]
featured: false
---

**[Pushbullet](https://www.pushbullet.com)** is an Internet service that allows you to sync your phone’s notifications to your desktop computer (and even to other mobile devices), send SMS messages from your desktop, and share links/text/images from one device to another. It has been one of my favorite apps.

I’ve been using Pushbullet for months, and I recently noticed how much cellular data it uses on my phone. Here is the screenshot from my app:

{:refdef: style="text-align: center;"}
![App Config](/images/posts/pushbullet-app-config.png)
*Pushbullet App Configuration*
{: refdef}

And here's the main app:

{:refdef: style="text-align: center;"}
![Main App](/images/posts/pushbullet-main-app.png)
*Pushbullet Main App*
{: refdef}

As you can see, there's nothing unusual in that setup. I got concerned when I checked Android's data usage screen after a system warning and found Pushbullet sitting at the top of the list, having burned through 51 MB of cellular data in just 15 days. For an app mostly syncing small notifications, that's hard to justify.

{:refdef: style="text-align: center;"}
![Shock](/images/posts/reaction-shock.gif)
*My reaction, more or less*
{: refdef}

Here's the screenshot from the cellular usage panel:

{:refdef: style="text-align: center;"}
![Cellular Usage](/images/posts/pushbullet-cellular.png)
*Cellular usage*
{: refdef}

Wi-Fi usage is even worse:

{:refdef: style="text-align: center;"}
![Wi-Fi Usage](/images/posts/pushbullet-wifi.png)
*Wi-Fi usage*
{: refdef}

#### Next steps

I’ve written to their team to ask what’s going on. I could inspect the traffic myself to see what it’s transmitting and where, but I’d rather wait for an official explanation from the developers first.

Synchronizing a few lines of text across three devices shouldn’t add up to roughly 220 MB of data. Something is clearly off here, and if I don’t hear back soon, I’ll capture the traffic and share what I find in a follow-up.

Good luck to the team digging into this.
