---
layout: post
title: Learning Kotlin! Adventure, part 1 of 2
description: Playing around and getting to know Kotlin, a relatively new programming language for the JVM and Android
date: 2016-12-20 15:00:00 +0100
image: '/images/posts/kotlin-island.jpg'
tags: [dev, software, apps, android, kotlin]
featured: false
---

_Note: Written in late 2016 around Kotlin 1.0, before Google announced official Android support. Kept as a snapshot of adopting Kotlin early on the JVM._

### Where I'm coming from

If you’re an Android developer today, you’re probably doing something like this:

  1. Create a layout for an Activity in your `activity.xml`
  1. Create a Java file for your activity, like `MyActivity.java`
  1. Declare the activity in your `AndroidManifest.xml`

Inside `MyActivity`, the boilerplate keeps piling up:

  1. Add a lot of boilerplate around `findViewById()` to map your Views from `activity.xml`'s layout to the class' fields
  1. Add a lot of code to assign, reassign and remove various listeners
  1. Add a lot of code to structure your events and app architecture
  1. Add a lot of utility methods and classes for seemingly simple tasks, often duplicating code because of how the Android APIs are built
  1. Pull in a lot of libraries with Gradle to ease your development process for Android apps
  1. Pull in a lot of libraries with Gradle to help you reduce the amount of Java code needed to accomplish other (again, seemingly simple) tasks

It's repetitive, and the ceremony gets tiring even for experienced Android developers. Worse, much of that friction shows up across almost every Java-based platform on the JVM.

### Welcome, Kotlin

[Kotlin](https://kotlinlang.org), a relatively new, statically-typed language developed for the [JVM](https://en.wikipedia.org/wiki/Java_virtual_machine) by [JetBrains](https://www.jetbrains.com), sets out to address these exact pain points. From what I've seen so far, it does a compelling job.

This multi-part post contains my thoughts on the matter, some real-world examples, and of course a simple demo you can test and analyze with the source code provided.

### The first steps

My journey with Kotlin started several months ago when I read a blog post about using Kotlin in a production environment for a client, and the writer was surprised when his customer was OK with him using Kotlin. Naturally, I was interested in finding out what Kotlin is exactly in the first place, but also why using it would be a problem for clients.

My first impression was that Kotlin was "just another language". I was skeptical about introducing yet another JVM language when companies like Oracle, Google, Microsoft, and Apple already held so much influence over platform ecosystems. At the time, it felt like unnecessary fragmentation, and Kotlin wasn't even at `1.0` yet, which I immediately saw as a tough sell for clients. I closed the tab and didn't come back for months.

A few months later, I was reading a detailed post about an Android Doze mode issue, and the code examples were written in Kotlin. Looking closely at the snippets, something immediately caught me off guard.

The source contained something like this:

```kotlin
val people = getPeople() // this returns a ‘People’ object
val women = people.getWomen() // this also returns a ‘People’ object
val men = people - women // ‘men’ is also a ‘People’-type object
println(Calculation(men)) // no ‘new’ keyword?
```

Subtracting one `Object` from another? Coming from Java (rather than C#), that looked completely unfamiliar. I had seen plenty of quirks across PHP, JavaScript, Shell, and ActionScript, yet this stood out for a JVM language. Groovy offers something similar with its DSL extensions, but Kotlin was my first real encounter with [operator overloading](https://kotlinlang.org/docs/reference/operator-overloading.html) built straight into the compiler rather than bolted on through a plugin. (You can also [try Kotlin live](https://play.kotlinlang.org/) right in the browser, which made experimenting effortless.)

The next thing that stood out was how concise the syntax was compared to Java. It kept familiar conventions (Pascal-cased class names, camel-cased variables, curly braces for blocks), yet what usually takes 3 to 4 lines in Java collapsed into one. That pulled me further in, and I started exploring `inline`, `infix`, `extension`, and higher-order functions.

Here's another example:

```kotlin
val list = mutableListOf(1, 2, 3) // where's this import coming from?
list.swap(0, 2) // how is this possible? where is swap() defined?
println(list) // output is [3, 2, 1]. toString() is automatic?
```

A few interesting things are happening here. `mutableListOf()` comes straight from Kotlin's `stdlib` with no enclosing utility class needed. Functions and properties are **first-class citizens** in Kotlin, which means you can declare top-level functions directly in a `.kt` file, much like in Python.

Next is `swap()`. Here is how it's defined:

```kotlin
// Swapping is an "extension" function
fun <T> MutableList<T>.swap(index1: Int, index2: Int) {
  val tmp = this[index1] // 'this' is a MutableList instance
  this[index1] = this[index2]
  this[index2] = tmp
}
```

An [extension function](https://kotlinlang.org/docs/reference/extensions.html) lets you add behavior to an existing class without inheriting from it, similar to what C# offers.

Finally, `println(list)` formats the collection automatically via `toString()`, and Kotlin's `stdlib` adds helpful utilities like `joinToString()` on collections when you want custom delimiters or formatting. Kotlin also supports [smart casts](https://kotlinlang.org/docs/reference/typecasts.html), which cut down on redundant explicit casting elsewhere.

### Into the rabbit hole

After using Kotlin in a few side projects, I was genuinely impressed by how pleasant it was to write. Getting started is straightforward via the setup instructions on the official site, and the IntelliJ IDEA plugin includes an automated Java-to-Kotlin converter directly in the IDE (with built-in IDE support on JetBrains's roadmap at the time of writing).

Before going further, here are the trade-offs and rough edges I ran into early on:

  * A still-small community at this stage
  * First-class IDE support limited primarily to JetBrains products
  * Classes are `final` by default (which nudges you toward composition over inheritance, though it takes adjustment)
  * No implicit conversion between `Int` and `Long`
  * Not all third-party Java libraries expose Kotlin-friendly APIs out of the box

Most of the ecosystem gaps are actively being worked on by JetBrains, while the language design choices like `final` by default are intentional.

On the positive side, a lot already works remarkably well:

  * **Compilation speed using Gradle**. Recently introduced incremental compilation works well and keeps build times fast
  * **Kotlin IDEA plugin performance**. Responsive and convenient in day-to-day work
  * **Annotations**. No issues in my projects so far; everything worked out of the box
  * **Tests**. Writing tests in Kotlin is straightforward and makes a low-risk entry point
  * **Interoperability with Java**. You can call Kotlin from Java and Java from Kotlin, which means you can keep production code in Java while writing tests in Kotlin, or migrate gradually
  * **Compile output**. Kotlin compiles to JVM bytecode compatible with standard and Android JVMs, and can also target JavaScript for browser environments
  * **Functional programming**. Kotlin doesn't force a functional style, but gives you higher-order functions and lambdas whenever they fit the problem
  * **Java versions**. Kotlin currently targets Java 6 bytecode, which keeps Android compatibility straightforward
  * **Documentation and tutorials**. JetBrains maintains clear reference documentation with examples, and the language is open-source on GitHub
  * **Data classes**. _(personal favorite)_ A concise way to generate `hashCode()`, `equals()`, `copy()`, and `toString()`, removing getters, setters, and overloaded constructors
  * **Learning curve**. Manageable for any Java developer, and rewarding to pick up

One last feature worth highlighting: Kotlin builds [null-safety](https://kotlinlang.org/docs/reference/null-safety.html) directly into its type system **at compile-time**.

```kotlin
var a: String = "abc"
a = null // compilation error, ‘String’ is a non-null type

var b: String? = "abc"
b = null // this is ok, because ‘String?’ is a nullable type

val len = a.length // compiles fine, no way to cause an NPE
len = b.length // compilation error: variable 'b' can be null
len = b?.length // this is ok, ‘?.’ checks for nullability first
```

### Conclusion of part 1

These were just a few interesting examples of how Kotlin works, what it looks like, and what it offers (there’s **a lot more** on the [official website](https://kotlinlang.org/)). If you prefer books, here's [a good read](https://www.manning.com/books/kotlin-in-action#downloads) by one of the authors of the Kotlin language.

In my future posts I’ll focus on real-world applications and the hobby project I have been working on using Kotlin.
