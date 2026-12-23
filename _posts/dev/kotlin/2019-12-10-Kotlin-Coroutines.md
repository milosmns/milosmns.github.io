---
layout: post
title: A long introduction to Kotlin Coroutines
description: The basics of Coroutines, the major building blocks, and a simple overview of the framework
date: 2019-12-10 15:00:00 +0100
image: '/images/posts/tubes.jpg'
tags: [dev, software, apps, android, kotlin]
featured: false
---

_Note: Written in late 2019 during our Android migration at Blacklane. The core coroutine model still holds, though parts of `kotlinx-coroutines-test` (such as `runBlockingTest`) have since been replaced by newer APIs like `runTest`._

## Introduction

A few months ago, our Android team at [Blacklane](https://www.blacklane.com/en/) started evaluating Kotlin Coroutines for one of our apps. Like any architectural shift, it came with real trade-offs. Our codebase relied heavily on ReactiveX, especially in the network layer, and the sheer surface area of ReactiveX constructs across the project had become a growing maintenance concern. We decided to invest proper time into researching Coroutines, and I ran a series of experiments to see how they held up in practice. This post covers what I learned, how the core building blocks fit together, and where to go next if you're considering a similar migration.

We used ReactiveX **a lot** (specifically RxJava and RxKotlin on the JVM). So the fair question was: what's actually wrong with that, and do we really need *another* concurrency model? According to JetBrains, **yes**.

**Disclaimer**. I'm going to try and be unbiased here. I'm not saying that Coroutines are directly comparable to ReactiveX because they technically do different things (except for `Flow` and `Channel` extensions). Also, I'm not saying that either approach is **better** at doing network requests and request post-processing. It just happens that we have all of our Android "async" code wrapped in ReactiveX constructs at the moment, and this is probably the most common use-case to observe and "convert" to Coroutines. Therefore, most of my examples are from Android's presentation or network layers, and the related use-cases.

Let's start with a bit of history. 

## Historical data

In the old days of Android, in order to process long-running operations (like network requests) or schedule background work, people used AsyncTasks, plain threads, Android's looper (message queue), different callback approaches coming from SDKs, Loaders, background services, etc. There were a lot of solutions, and there was a lot of abuse of these constructs. Even though all of the mentioned approaches are still available in the platform (and still work!), all of them have some downsides.

{:refdef: style="text-align: center;"}
![Network calls](/images/posts/coroutines-network-calls.png)
*Network calls example*
{: refdef}

##### Solutions so far...

AsyncTasks are difficult to maintain due to frequent context destruction, and it's very easy to forget about [the cost of SAMs](https://jakewharton.com/exploring-java-hidden-costs/), memory leaks, parallelization, etc. AsyncTasks are also not easy to cancel/stop in a thread-safe way.

Similar issues arise from using Loaders, although there we had a bit of improvement in terms of cancellation and memory management. But they were still context-bound.

Plain old threads are considered heavy-weight in mobile operating systems, so we generally try to create as few of them as possible (2 per CPU at most). To work around the low-CPU and low-memory constraints, we used thread pools, which usually have to be managed manually.

The most popular callback approaches (not all though) tend to cause what is known as "[callback hell](https://stackoverflow.com/questions/25098066/what-is-callback-hell-and-how-and-why-does-rx-solve-it)". This problem is especially apparent in legacy and native SDKs. Often, callback-based SDKs just lead to a poor client implementation due to having poorly designed APIs in the first place. Maintenance of client usages becomes more complex when refactoring the SDK.

Using Android's loopers is prone to causing memory leaks, and is also cumbersome. Task cancellation using loopers is not straightforward and also requires thread and runner management.

Android services are slow to start compared to the approaches above, usually require explicit bind/unbind lifecycle management, can stay alive longer than necessary (draining battery in the background), and have strict access restrictions (no direct UI access). Across the codebases I've seen, most service misuse happens when teams use them for one-off tasks or app state management, which is a common trap when adjusting to Android's lifecycle model.

Finally, there's the cost of building your own concurrency abstraction: making it genuinely thread-safe and performant, and then trying to test that multi-threaded behavior reliably. I've built one before; it's rarely worth the maintenance burden.

##### But, what do we want?

Let's start with this: we definitely don't want too many possibilities for making a mistake. That's for sure. Too many tools means too many approaches. We want something easy to use, with a sensible default behavior, clean API and good documentation... and if the core platform won't help, the open-source community will come to the rescue.

{:refdef: style="text-align: center;"}
![ReactiveX Logo](/images/posts/coroutines-reactive-x.png)
*Project logo*
{: refdef}

[ReactiveX](https://github.com/ReactiveX) is a mature family of open-source reactive streaming libraries that let you push events into streams, transform them, and handle the results in one place through straightforward callbacks. One of its biggest strengths (at least in RxJava) is fine-grained control over execution threads, making it easy to switch between threads or thread pools. On Android, we've used (and sometimes overused) that capability for years, especially for network requests.

Here's a simple example of what ReactiveX network fetch looks like:

{:refdef: style="text-align: center;"}
![RxJava Fetching Profile](/images/posts/coroutines-rx-fetch.png)
*Fetching a profile*
{: refdef}

ReactiveX works. Why change that, right?

## Enter: Kotlin Coroutines

ReactiveX comes with clear trade-offs: it's a large dependency (even after shrinking with ProGuard/D8), carries a steep learning curve, and its broad API surface makes it easy to misuse. Kotlin Coroutines, by contrast, ship with a much smaller footprint, first-class language syntax, and sequential-looking code for asynchronous work. At least, that's the pitch from JetBrains.

How well does that pitch hold up in practice?

##### The basics

In simplest terms, a Coroutine is a **runnable task**: a block of code recognized by the Kotlin compiler that can execute immediately or be scheduled for later execution. Despite frequent comparisons, Coroutines **are not** threads. They run *on* threads, managed by structured event loops and dispatchers. Scheduling a Coroutine or switching which thread it executes on is called "dispatching".

Here's a sample of what that same code snippet from above looks like with Coroutines (the `launch` lambda is basically a Coroutine block):

{:refdef: style="text-align: center;"}
![Coroutine Fetching Profile](/images/posts/coroutines-coroutine-fetch.png)
*Fetching a profile*
{: refdef}

Looking back at that piece of code, one could argue that this approach is better because we eliminated callbacks completely, we can easily switch the thread for our network call, network code block looks like it's synchronous, and in case of an error we would get a clean stack trace pointing to the exact invocation site. In this example, I'm using `launch`, `withContext(IO)`, `job` and `cancel()` concepts from the Coroutine world, more on all of these later.

##### Important caveats

  1. This code snippet is actually **not** copy-paste-ready. To be able to run Coroutine blocks and switch threads using this framework, you need to set up a Coroutine environment around your Coroutine block. This is often misleading in online tutorials and marketing materials.

  1. Other than the environment setup, you also need to include an [additional core package](https://mvnrepository.com/artifact/org.jetbrains.kotlinx/kotlinx-coroutines-core) (very small) to be able to fully utilize the dispatching functions and new Coroutine builders.

  1. For Android, you'll need a [tiny Android package](https://mvnrepository.com/artifact/org.jetbrains.kotlinx/kotlinx-coroutines-android) to be able to use Android's `Main` looper as a Coroutine dispatcher.

## Coroutine Environment

Unlike threads, Coroutines can't just start from anywhere. They need to run in a very special environment that contains all of the necessary information about each Coroutine running inside of it, for example: which threads Coroutines run on, how they complete, how they cancel, whether some Coroutine blocks failed or not, and so on.

If you want to force a Coroutine to run in-place, outside of that kind of environment, you can use `runBlocking` to synchronously execute the Coroutine task on the current thread.

{:refdef: style="text-align: center;"}
![Running In Place](/images/posts/coroutines-run-blocking.png)
*Running in-place*
{: refdef}

Now, let's see how to launch Coroutines from a proper environment. Here are the core components:

  - `Element`: Specifies rules for the environment, such as which threads schedule Coroutines, how cancellation works, and how exceptions are handled. Elements can also hold metadata (such as a `CoroutineName`) or a controller for managing running Coroutines (called a `Job`).
  - `CoroutineContext`: A collection of one or more `Element`s holding the environment's constraints and rules. Every individual `Element` is itself a `CoroutineContext`, which lets you combine Elements with the `+` (`plus`) operator to compose a final `CoroutineContext`.
  - `CoroutineScope`: The formal name for the environment that launches Coroutines. Its main responsibility is holding a `CoroutineContext` and exposing it through the `coroutineContext` property.
  - **Coroutine Builders**: Helper functions for launching Coroutines. Most builders are extension functions on `CoroutineScope` rather than `CoroutineContext`, though people often use "Scope" and "Context" loosely because the two are tightly coupled.

Internally, `CoroutineContext` stores its Elements in a map-like structure, so you can look up individual Elements using built-in keys such as `Job` or `CoroutineName`.

##### Changing the Context

When you're already in a `CoroutineScope` (the environment), you can use Coroutine builders such as `launch` to dispatch new jobs into the environment. The jobs run using the set of rules (Elements) specified in the Scope's Context.

Let's look at this example again.

{:refdef: style="text-align: center;"}
![Coroutine Fetching Profile](/images/posts/coroutines-coroutine-fetch.png)
*Pay attention to **withContext***
{: refdef}

Launching new Coroutines from that same Scope also lets you specify additional or replacement Elements inline. Functions such as `withContext` allow you to override Elements already defined in the root Scope (for example, swapping only the dispatcher for the new block). The builder then **merges** the root Context with the new Elements, forming a **new Context** for that Coroutine.

Let's take another look.

{:refdef: style="text-align: center;"}
![Coroutine Fetching Profile](/images/posts/coroutines-coroutine-fetch.png)
*Pay attention to **withContext***
{: refdef}

This override mechanism is why you can switch contexts with a single argument in `withContext(IO)`. The rest of the configuration is inherited from the root Context. Here, `IO` is a dispatcher Element telling the Context to run work on the **IO thread pool**. You can also override multiple Elements at once by combining them with `+`, since every Element is a `CoroutineContext` subtype that builders know how to merge.

Therefore, the Scopes are structured in a hierarchy. Relationships inside the Coroutine-aware environments look something like this:

{:refdef: style="text-align: center;"}
![Scope vs. Context](/images/posts/coroutines-context-structure.png)
*Scope vs. Context*
{: refdef}

## Coroutine Hierarchy

As shown in the graphic above, a relation is created between the root Scope and any other Scope created from within. This connection is called a *parent-child relationship*, as expected. It allows for creating complex hierarchies of Coroutine Jobs.

Here is a very simple example of a parent Coroutine creating a child Coroutine:

{:refdef: style="text-align: center;"}
![A simple hierarchy](/images/posts/coroutines-parent-child.png)
*Parent and Child Coroutines*
{: refdef}

Similarly to most functions, a Coroutine has two outcomes: success and failure. Success is the path that returns a value or completes without exceptions, and failure is the path that throws an exception and doesn't return a value. Let's observe the failure path.

After a parent Coroutine creates a child Coroutine, their Scopes are bound together. We observe two types of failure:

**Parent Coroutine fails** (throws an exception)

  - All child Coroutines are canceled
  - Parent is canceled
  - No more Coroutines can launch from the parent


**Child Coroutine fails** (throws an exception)

  - Failed child Coroutine is canceled
  - No more coroutines can launch from the child
  - Parent is canceled (unexpected?)
  - No more Coroutines can launch from the parent (unexpected?)
  - All other children of the same parent are canceled (unexpected?)

##### Coroutine Jobs

Any Coroutine created using the `launch` function will immediately return its `Job`. A `Job` is an Element of the Context, and allows you to control the Coroutine's behavior. For example, you can cancel it using that Job.

{:refdef: style="text-align: center;"}
![A simple hierarchy](/images/posts/coroutines-parent-child.png)
*Parent and Child Coroutines*
{: refdef}

In the same scenario as above, if a parent Coroutine is creating a child Coroutine, we can observe two types of cancellation:

**Parent Job is canceled**

  - All child Coroutines are canceled
  - Parent becomes 'canceled'
  - No more Coroutines can launch from the parent

**Child Job is canceled**

  - Child Coroutine is canceled
  - Child becomes 'canceled'
  - No more Coroutines can launch from the child
  - Parent is **not** canceled and can launch new Coroutines

**Important to note**. I initially expected a failing child to leave its parent intact, but propagating failure upward is the default behavior. Fortunately, it is straightforward to change.

##### Supervisor Jobs

When setting up your Scope and Context, you'll usually create a `Job` Element manually so you can cancel Coroutines launched from that Scope. Instead of using the default `Job` for your root Scope, you can use a `SupervisorJob`. With a `SupervisorJob`, the parent **will not** get canceled when a child Coroutine fails. You can also cancel all child Jobs without canceling the parent itself by calling `SupervisorJob::cancelChildren()`.

This gives you a supervising parent for all child Coroutines within a Scope: the parent survives child failures and cancellations. A supervisor parent only fails if an exception is thrown directly from the parent itself, and only becomes canceled if you explicitly call `Job::cancel()` on it.

## Suspending Execution

Plain old threads can, of course, block execution. Because of how the Coroutines framework schedules running jobs, "suspending" in the Coroutine world means pausing the current Coroutine at a suspension point and letting other ready Coroutines use the thread. It is more of a pause than a block. If many jobs are running and several suspend mid-way, execution doesn't stall until they finish; other jobs can run on the available threads in the meantime.

Let's look at an example.

Normally, calling `launch` only gives you a `Job` reference and carries no return value. To pause execution and wait for that Job to complete before continuing, you can call `join()` on it. This suspends the current Coroutine until the joined Job finishes.

##### Coroutines carrying value

If you need a result value from a Coroutine (since `launch` won't return one), you can use `withContext()` or `async()`. Using `async()` is convenient for decomposing and parallelizing work because it returns a `Deferred` Job (similar to a [Future](https://www.baeldung.com/java-future)) on which you can call `await()`. Calling `Deferred::await()` behaves like `Job::join()`, suspending the current Coroutine until the result is ready. Kotlin's `withContext()` is a suspending function rather than a builder returning a handle, so there is no `join()` or `await()` to call; instead, it is marked directly as a suspension point with the `suspend` keyword.

##### Suspend keyword

Declaring a function `suspend fun` will instruct the compiler that the code in your function might have to suspend at some point. Where is suspension going to happen? Well, in the Coroutine that invokes your `suspend fun` function. So, not in the function itself, but outside of it.

There are 2 interesting consequences to this rule:

  1. A `suspend` function can only be invoked from another Coroutine, because only Coroutines know how to "suspend" (vs. "block")

  2. A `suspend` function's body always has access to the `CoroutineScope` that is running it, again, because only Coroutines know how to "suspend", and Coroutines only run in Scopes. This is important because you will be able to access your Job's `isActive` property directly from your `suspend` function. In case of `isActive` being `false`, you should stop working immediately, assuming that your host Coroutine has either failed or was canceled.

##### Under the hood

Take a look at this example:

{:refdef: style="text-align: center;"}
![Running async](/images/posts/coroutines-async-suspending.png)
*Suspending and running **async***
{: refdef}

In this case, the compiler will most likely decide to split the work into 4 or 5 smaller tasks, like so:

{:refdef: style="text-align: center;"}
![Splitting code](/images/posts/coroutines-code-split.png)
*Suspending and running **async***
{: refdef}

The code that Kotlin's compiler generates will have these 4-5 pieces separated by suspension points and ordered sequentially in a state machine. The whole launched Coroutine will get split and suspended in the correct order to have all the data available in the order required.

Under the hood, this kind of behavior is achieved at compile-time, by adding an extra `Continuation` function argument to all suspending functions... but that's a topic for another day.

## Real-world usage

Having in mind the hierarchical nature of Kotlin Coroutines, dispatching capabilities, and other `CoroutineContext` features, you can construct a smart Coroutine environment (Scope) with sensible defaults that work on any platform. Coming from the Android project most recently, I'll be able to give you examples from the Android side of things... but it's really very similar even if you're working for desktops or backend services ([see: Ktor](https://ktor.io) for native Coroutine support).

As a good rule of thumb, try **not to** enforce threads, dispatchers, or schedulers inside repository layers: doing so takes control away from the caller and makes testing harder. You still can, but my examples assume that repositories stay agnostic of threading.

Alright, so we know that a `CoroutineContext` is constructed out of one or several Context `Elements` (rules or meta-information). It is an essential part of the Scope. Let's look at how this would work in a Presenter component.

When I say that I want my environment to contain "sensible default" rules, in terms of Android this means:

**1. Explicit threading control**. My work should start on the `Main` thread, as I might touch the UI (to show a progress bar, for example). I will specifically go off the Main thread when I need to.

  - I can achieve this by using the `Dispatchers.Main` as my default dispatcher in the root Context

**2. Easy exception handling**. A default exception handler needs to be attached to all of my Coroutines, simply to avoid app crashes.

  - As it turns out, `CoroutineExceptionHandler` is a context `Element` as well! So, I can just add it to my root Context

**3. Act as supervisor**. I will definitely run multiple Coroutines in parallel, and I don't want to stop all other (unrelated) jobs if one of them fails.

  - As explained previously, I can use a `SupervisorJob` to get this behavior out of the box

Of course, you can create a `CoroutineScope` in any class. In these examples, it made sense to have a configured Scope in my Presenter's class directly.

{:refdef: style="text-align: center;"}
![Base Presenter](/images/posts/coroutines-configured-scope.png)
*A base Scope configuration*
{: refdef}

##### A real use-case

Because Context Elements live in a map-like structure, launching a child Coroutine merges the parent Context with any newly provided Elements. That lets us define these defaults once in the root Scope and inherit them consistently across child Coroutines.

For getting off the Main thread, we would be able to use `withContext` and replace only the dispatcher for those heavy tasks. In other cases, we could replace only the exception handler to intercept errors and handle them in a special way.

Assuming your UI's `onStop()` lifecycle callback will invoke your Presenter's `stop()` function, you would be able to call your supervisor Job and cancel all child Coroutines directly from it.

A more complete example of what a "real" Presenter would do is below.

{:refdef: style="text-align: center;"}
![Profile Presenter](/images/posts/coroutines-presenter-profile.png)
*A "real" Presenter*
{: refdef}

Now, because our base Scope has been configured to push new Coroutines onto the Main dispatcher (unless specified otherwise), Coroutines will start and finish on the Main thread. Our default exception handler will get exceptions also on the Main thread.

##### Error handling

In case you need special error handling for a certain use-case, you can override the exception handler for that Coroutine in a couple of ways.

Here's an example of replacing a handler to get all errors for a Scope:

{:refdef: style="text-align: center;"}
![Handler Replacement](/images/posts/coroutines-override-handler.png)
*Overriding an exception handler*
{: refdef}

Then, in case you want to handle only sub-Scope's errors:

{:refdef: style="text-align: center;"}
![Sub-Scope Handler Replacement](/images/posts/coroutines-override-sub-scope-handler.png)
*Overriding a sub-scope's exception handler*
{: refdef}

Another example, overriding both the dispatcher and the exception handler in the new Context:

{:refdef: style="text-align: center;"}
![Sub-Scope Handler Replacement](/images/posts/coroutines-override-thread-handler.png)
*Overriding threads and exception handler*
{: refdef}

Having no exception handler anywhere will crash your app.

## Testing

Don't be misled by the brevity of this section. Testing matters, and testing Coroutines turned out to be fairly straightforward for us.

Once we replaced our test dispatchers with `Dispatchers.Unconfined` and wrapped our tests in `runBlocking` (or `runBlockingTest`), Mockito, BDD helpers, Hamcrest matchers, and the rest of our test setup worked just as before.

As a side note, many people praise MockK for its Coroutine support, but Mockito worked without issues for us (especially after [this PR](https://github.com/mockito/mockito/pull/1032)), so I haven't needed to switch.

If you want to learn more about testing Coroutines, you can check out [this Google I/O talk](https://www.youtube.com/watch?v=BOHK_w09pVA) or [this thread](https://discuss.kotlinlang.org/t/unit-testing-coroutines/6453) on KotlinLang.

## Closing comments

Was this exploration of Coroutines valuable? **Yes.** Every experiment teaches you something, and it was worthwhile to work through a genuinely different concurrency model.

Are we migrating all of our layers to Coroutines? Yes, gradually. Retrofit supports Coroutines out of the box, and you can bridge simple ReactiveX calls using [the official conversion package](https://github.com/Kotlin/kotlinx.coroutines/tree/master/reactive), which lets you migrate incrementally while verifying critical behavior with tests.

**Update: our migration took a developer-month to complete across the guest app and its 21 screens.**

##### Personal thoughts

All things considered, getting started is approachable, though there is no reason to *force* a migration if your team has higher priorities. It felt unfamiliar at first not calling `subscribe` on chains or wiring explicit success and failure callbacks. After a few focused experiments backed by solid unit tests, the model clicks and starts to feel natural.

Many of the resources I found online at the time were harder to follow than they needed to be, which is why I put together this guide. If you decide to try Coroutines, I hope it gives you a clearer starting point.

##### More resources

I put together [a sample project](https://github.com/milosmns/talk-rx-coroutines-errors) that exercises Coroutines across different error-handling scenarios, if you want to explore the edge cases in code.

I also recommend [this talk](https://www.youtube.com/watch?v=_hfBv0a09Jc) by the Coroutines author, though I personally found his written posts on [structured concurrency](https://medium.com/@elizarov/structured-concurrency-722d765aa952), [context and scope](https://medium.com/@elizarov/coroutine-context-and-scope-c8b255d59055), and [blocking vs. suspension](https://medium.com/@elizarov/blocking-threads-suspending-coroutines-d33e11bf4761) easier to follow.
