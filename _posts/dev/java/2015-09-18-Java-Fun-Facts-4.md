---
layout: post
title: Java Fun Facts · Performance (Part 4 of 4)
description: Benchmark Java class-comparison techniques, including reference equality, equals, class names, instanceof, and assignable-from checks.
date: 2015-09-18 15:00:00 +0100
image: '/images/posts/java.jpg'
tags: [dev, software, jvm]
featured: false
---

In this final part of the series, I'm looking into how fast it is to compare objects' classes. The source is again too long to include directly in this post, so [here's a link to it](https://github.com/milosmns/java-tests/blob/master/src/comparison/ClassComparisonTest.java) if you want to check it out.

### Investigation

Similarly to the last experiment, let's start with 2 classes:

  - `LevelOneClass`: a POJO extending `Object` and implementing `Cloneable`
  - `LevelTwoClass`: a subclass extending `LevelOneClass`

I created a large collection of instances of these two classes, stored as `Object` references and shuffled, alongside a second collection containing the same objects in a different order.

By looping through both collections, we can measure how quickly the JVM compares the objects' classes (the classes themselves, not the instances).

I could think of 5 different methods for comparison, some valid and some serving as a baseline:

  - **Reference comparison**: using the `==` operator
  - **Equality check**: using the `equals()` method
  - **Class name**: comparing the Strings returned by `getName()` on each object's `Class`
  - **Instance of**: using the `instanceof` operator
  - **Assignable from**: using `Class::isAssignableFrom()` on the object's `Class`

### Results

The output is too long to include directly in this post, so here are the numbers [from the first test](https://gist.github.com/anonymous/1064b5e1c516a3c0a491) and [from the second test](https://gist.github.com/anonymous/4843d046026bde7c325d).

##### Analysis

I ran two tests on the same machine with 500,000 items per list, repeating each test 3 times. Because JVM performance is sensitive to system load and runtime state, a single pass rarely produces consistent numbers, though a clear pattern still emerged.

**Reference comparison** was very fast in most runs, as expected. There were occasional slow outliers, likely caused by background activity on the machine or JVM warmup noise.

**Equality check** was also much faster than I expected; I assumed it would carry noticeable overhead compared to `==`.

**Instance of** and **Assignable from** landed roughly in the middle overall, though when measured individually they ran nearly twice as fast as the other methods. There's an obvious catch: neither actually tests exact class equality, only inheritance relationships. Still, both operations were very fast in these runs.

**Class name** was, as expected, the slowest of them all. It's literally comparing Strings, character by character. I did get an accurate result with this comparison though.

That wraps up this four-part series. Even small experiments like these are a good reminder to measure JVM assumptions rather than guess.
