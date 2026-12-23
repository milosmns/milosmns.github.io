---
layout: post
title: Android · Website and Article Extraction
description: Ideas and solutions when trying to extract article content from a website
date: 2016-09-05 15:00:00 +0100
image: '/images/posts/whatsapp-empty.jpg'
tags: [dev, software, apps, android]
featured: false
---

## What's this about?

I was working on extracting article contents for our chat features in [Bria](https://www.counterpath.com/bria-enterprise), so I started researching the topic of website content extraction. A lot of chat interfaces show a small image preview and a short website description inside a chat bubble, and that's exactly what we wanted to build.

Given that our app is an enterprise product, the constraints can be difficult to manage. One common constraint in enterprise software is that there's no guarantee a website will have public access, so extraction won't be as simple as pulling [Open Graph](https://ogp.me) attributes from the page's header.

Luckily, [Gravity Labs](https://gravity.com) gave me a lot of inspiration, and much of the foundational work was already done in their backend implementation, so I was able to write the **Goose** article extractor for Android on top of their work.

Sources are here:

  - [GitHub repository](https://github.com/appifyhub/goose)

## How does this work?

It's a multi-step process:

  1. Look for Open Graph attributes, use if found
  1. If not found, look for the article through HTML
  1. Clean up the article text
  1. Find the best image that goes with the article
  1. Pack text attributes and the preview image together and return the result

On to the interesting part: the steps after #1, when a page has no Open Graph configuration.

#### Document cleaning

When you pass a URL to **Goose**, the first thing it does to the HTML is clean up the document and make it easier to parse. It goes through the whole document to remove comments and common social network elements, convert `em` and other tags to plain text DOM nodes, convert `div`s with text to paragraphs, and run a general cleanup sequence (removing excess spaces, newlines, quotes, encoding artifacts, and similar noise).

#### Content and image extraction

While the process might be imperfect, let's preface the next part with this: **Goose runs locally, on the user's phone.** It shares no data with any server, nor does it require any database or protocol beyond the given URL.

When dealing with arbitrary article links, you're bound to encounter messy HTML. Some sites even include two or more HTML documents per page, stacked one below the other. Goose handles this with a scoring system based on clustering of English "stop" words, among other factors, all of which you can inspect in the source code. Goose also applies descending scoring: the further down the page a DOM node appears (later in the DOM iteration), the lower its score becomes. The goal is to find the strongest cluster of text nodes inside the page and treat that cluster as the main body of content, since sections dense with stop words near the top of the page are typically the article itself.

Image extraction is the step that takes the longest to complete. Finding the most representative image on a page proved challenging. Doing it reliably requires downloading candidate images and inspecting them directly. Even then, not all images are considered: Goose checks each image's MIME type, dimensions, byte size, compression quality, and other attributes. Java's built-in image APIs were too unreliable and inaccurate, especially on Android where performance and precision need to go hand-in-hand. Goose uses Android's `BitmapFactory` class to analyze images; it is well documented, battle-tested, fast, and accurate.

Images are analyzed starting from the first DOM node where Goose finds the content (not the absolute top of the DOM). From there, it walks recursively outward through parent nodes to locate relevant images nearby, filtering out ads, banners, author logos, and low-quality assets.

#### Output

Once Goose identifies the DOM node where it expects the content to live, it reformats that node's text to produce the output. For example, for NLP-style applications, Goose's output formatter can simply extract the plain text and ignore everything else. You can also attach custom parsers and formatters to Goose, for instance to produce a Flipboard-style preview with more emphasis on titles and fewer descriptions.

Obviously, if Open Graph nodes are found, those will represent the results verbatim.
