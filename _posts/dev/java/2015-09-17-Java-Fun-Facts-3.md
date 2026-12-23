---
layout: post
title: Java Fun Facts · Performance (Part 3 of 4)
description: Compare Java object equality strategies across inherited and unrelated classes, including equals, hashCode, and baseline reference checks.
date: 2015-09-17 15:00:00 +0100
image: '/images/posts/java.jpg'
tags: [dev, software, jvm]
featured: false
---

### Idea phase

This experiment is a bit more complex than the previous two experiments in this series. It consists of looping through 2 different lists and comparing the objects inside them using different equality methods to see which of them work, which don’t, which ones are slow and which are fast. 

The basic pseudo-code would be:

```python
for j in size(lists) {
  compare listA[j] to listB[j]
}
```

The source for this test is more involved, so I couldn't run it on IDE One like before, though I'm still [sharing the source](https://github.com/milosmns/java-tests/blob/master/src/comparison/InheritanceObjectsComparisonTest.java) so you can run it locally.

### Investigation

I'll test two scenarios: one uses class inheritance and the other doesn't.

##### Setup

In the first example, the base class extends `java.lang.Object` (a standard POJO) and implements `Comparable`. The second class simply extends the first.

I decided to call them `LevelOneClass` and `LevelTwoClass`.  
`LevelOneClass` is basically bundling 2 Strings, while `LevelTwoClass` is an extended version of the previous class, adding one more String to the bundle.

##### Comparison methods

Now to the interesting part, the comparison. I came up with 5 comparison methods, some of them reliable and some serving as the baseline:

  - **Plain old equals**: Comparing using `equals()` on both objects
  - **Plain old hash-code**: Comparing using `hashCode()` on both objects
  - **Super's equality**: Instead of comparing the object content itself, this one calls `super.equals()` to check
  - **Super's hashing**: Analogous to super's equality, this calls `super.hashCode()` to check
  - **Reflection**: This one is more involved. It fetches all fields in the class, makes them accessible, and compares them against the other object using `equals()` on each field. If any field fails, the comparison returns `false`. This should be the most thorough version, since it inspects the full object structure and data, though likely the slowest

On to the results. The test output was too long to include directly in the post, so I've linked both runs below:

  - [500000 objects per list](https://pastebin.com/3SsMj8VJ)
  - [1 million objects per list](https://pastebin.com/kvwKdNPF)

### Results

In these runs, manual comparison with `equals()` came out ahead of the `hashCode()` variant. `super.equals()` was much faster, of course, but it's functionally incorrect here and serves only as a baseline.

As expected, the reflective comparison was the slowest.
