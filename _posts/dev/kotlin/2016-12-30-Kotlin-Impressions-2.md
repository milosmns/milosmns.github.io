---
layout: post
title: Learning Kotlin! Adventure, part 2 of 2
description: Playing around and getting to know Kotlin, a relatively new programming language for the JVM and Android
date: 2016-12-30 15:00:00 +0100
image: '/images/posts/kotlin-island.jpg'
tags: [dev, software, apps, android, kotlin]
featured: false
---

_Note: Written in late 2016 using Kotlin 1.0.6 and early Android tooling (including Kotlin Android Extensions, which were later deprecated in favor of View Binding). Kept as a historical walkthrough._

### Previous work

If you haven't read the first part of this series yet, start there for the language overview. This follow-up is a hands-on walkthrough of building an Android app using Kotlin and the standard Android SDK.

If you're considering Kotlin as a primary language on Android or the JVM, [this talk](https://www.youtube.com/watch?v=R0J_Jl7bKY8) by [Hadi Hariri](https://twitter.com/hhariri) is worth watching for a clear overview of where Kotlin and JetBrains stand at this point.

As of writing, Kotlin is at [version 1.0.6](https://blog.jetbrains.com/kotlin/2016/12/kotlin-1-0-6-is-here/), bringing new language improvements alongside stability and bug fixes. Even though JetBrains considers it production-ready, many teams are still cautious about shipping Kotlin in customer-facing apps, and that's completely reasonable. A common low-risk approach is starting with unit and integration tests in Kotlin, learning the language while keeping production code unchanged. After experimenting on smaller pieces in my spare time, I decided to build an entire app, both tests and application code, in Kotlin.

### Running with it

Most developers have a side project where they test new tools and ideas. Mine was **Timecrypt** (since deprecated), a free, open-source messaging API for sending, scheduling, reading, and self-destructing encrypted text messages. It encrypts a message (optionally with a custom passphrase) and stores it on a server until it hits a view count limit or expiration date; only the recipient can decrypt it. You bring your own server following the API specification (or use the demo server), and you're ready to run it. I had been meaning to build a Timecrypt Android client, so it was an obvious testbed for Kotlin.

A few weeks after Kotlin 1.0.3 came out, I started building it.

#### The first phases

I began the same way many teams ease into Kotlin: by writing tests. To add Kotlin to an Android project, you include Kotlin's standard library (`stdlib`) and configure Gradle to compile Kotlin sources. Here is a [helpful tutorial](https://kotlinlang.org/docs/tutorials/kotlin-android.html) for getting that setup in place.

After Kotlin is configured, you can start writing tests. What should I test first? Since I already had the API defined, my first step was to build an HTTP module that would directly use my REST API. I did that using [Retrofit](https://lysine.dev/retrofit/), of course, and it was a good and simple choice that allowed me to focus on other, more important stuff. The networking module, Retrofit, and my custom-built controller are in the `v2/api/` package (in case you want to see the source later).

The three simple Kotlin classes I created for my HTTP **responses** were:

```kotlin
// Comes from the ‘/create’ endpoint
class CreateResponse(
  val id: String?,
  @Json(name = "status_code") val statusCode: Int
) : TimecryptResponse

// Comes from the ‘/read’ endpoint
class ReadResponse(
  val text: String?,
  val title: String?,
  val views: Int?,
  @Json(name = "lifetime") val destructDate: String?,
  @Json(name = "status_code") val statusCode: Int
) : TimecryptResponse

// Comes from the ‘/is-locked’ endpoint
class IsLockedResponse(
  @Json(name = "locked") val isLocked: Boolean?,
  @Json(name = "status_code") val statusCode: Int
) : TimecryptResponse
```

All three implement a common `TimecryptResponse` marker interface so I can reference them uniformly in `TimecryptController`. (Sealed classes are a natural fit for this pattern, though at the time of writing their support for hierarchies across files is still limited.)

Each of these is simply a typed Kotlin model for a JSON response from the server. Unlike JavaScript, where JSON objects are accessible natively, on the JVM we rely on Retrofit and a converter to deserialize them automatically. Next, we need a **message** class to hold data when creating or reading a message, following the same pattern.

What I came up with is:

```kotlin
class TimecryptMessage(
  var text: String,
  var views: Int = 1,
  @Json(name = "lifetime") var destructDate: Date? = null,
  @Json(name = "email_to") var emailTo: String? = null,
  @Json(name = "email_from") var emailFrom: String? = null,
  var title: String? = null,
  var password: String? = null
) : Parcelable
```

Using `data` classes here and in the response models would likely be cleaner, which is something I plan to revisit.

With the request and response models declared, the remaining piece is the interface that actually defines the HTTP calls. With Kotlin and Retrofit, that stays remarkably concise:

```kotlin
interface TimecryptRestApi {

  @POST("create")
  fun create(
    @QueryMap values: Map<String, String>
  ): Call<CreateResponse>

  @GET("is-locked")
  fun isLocked(
    @Query("id") id: String
  ): Call<IsLockedResponse>

  @GET("read")
  fun read(
    @Query("id") id: String,
    @Query("password") password: String? = null
  ): Call<ReadResponse>

}
```

If you read the Retrofit docs, you’ll see that HTTP URL params are passed in using `@QueryMap`, so that’s why I used it. To convert a message to this format, I used a simple utility method from my `Utils` class, located in the same package. Yes, I could have done it differently (using `Moshi` or `GSON`, for example) but this was much faster for me personally and I didn’t want to waste any more time on the networking module.

So there you have it. With only several lines of code and a few simple structures, I have a fully working HTTP REST client ready to go. Now I can test it!

One more technical thing I had to do is create a developer-friendly API, open to the UI layer. Like a domain-level component.

I could have done one of these things I thought of at the time:

  1. Create the Retrofit instance inside each Activity (or inject a singleton) and use RxJava or a similar library for asynchronous work against `TimecryptRestApi`. That couples networking concerns directly to the UI layer and breaks separation of concerns.
  2. Manage a single Retrofit instance and encapsulate asynchronous calls inside a dedicated `TimecryptController` (effectively a repository).

I went with the second option: it keeps the responsibilities cleaner and is easier to follow for readers who haven't worked with RxJava. Naming it "Controller" when it behaves more like a repository isn't ideal, but it was enough to keep the experiment moving.

#### The UI layer

With the networking layer in place, it's time to look at the UI. I intentionally skipped presenters and view models here to keep the demo focused, especially since Google doesn't yet provide an official architecture pattern for Android.

Timecrypt for Android has several UI states:

  1. **No message**: the user hasn't entered any text yet
  1. **Creating message**: the user is typing and configuring the message
  1. **Message created**: the message is stored on the server
  1. **Reading message**: the user opened the app to read a message
  1. **Unlocking message**: awaiting a password to decrypt the message

I decided to merge the first two states into one, and also the last two states into one as well, creating the following structure:

**CreateMessage activity (states 1 and 2)**

This activity is responsible for creating new messages. It uses a `ViewPager` to display the two pages side by side. It displays the “No message” UI initially, then it displays the full “Prepare message” UI when any text is entered into the text field. Fragments for the pager are all located in the `pages` package.

The **Create** button shows a “please wait” UI while we create the message on the server. When done, the app will show the `LinkDisplay` activity with the message information so that users can share it further.

**LinkDisplay activity (state 3)**

This activity is responsible only for displaying information about the message that has just been created by the Timecrypt server. Users can copy, share or view the message from here. The **Create** button moves the user back to `CreateMessage` activity.

**ReadMessage activity (states 4 and 5)**

This activity is responsible for loading and displaying a message from another source, e.g. when someone sends you a link to the Timecrypt message they created. It also handles the password entry flow if the message received was locked by a password. The **Create** button here moves the user back to `CreateMessage` activity. It's shown only when the message is properly unlocked. The **Unlock** button sends the entered password to the Timecrypt server to unlock the message. Users won't know if they entered a wrong password; they will just see garbled output. This page is shown only if the message is not yet unlocked.

The layouts themselves are simple enough that they don't need a detailed walkthrough.

One useful Kotlin feature stood out here: I wanted to automatically notify all listeners whenever the `message` property changed from any fragment. Here is how that looks with a custom setter:

```kotlin
// a Kotlin property with an overridden setter so that I can notify listeners
// also, the ‘message’ property here has a backing field
private var _message: TimecryptMessage = TimecryptMessage("")
override var message: TimecryptMessage
  get() = _message
  set(value) {
    _message = value
    // notify only if there are listeners
    if (listeners.size > 0) {
      onMessageUpdated()
    }
  }
```

Having custom property setters built right into the language keeps state-change notifications clean and self-contained.

For dispatching those notifications, the emitter stores the listener list and exposes a single higher-order function:

```kotlin
// ‘event’ is a function taking a listener and returning Unit (void in Java)
// then we do the ‘forEach’ loop, invoking that function on each listener
fun notifyListener(event: (OnMessageChangedListener) -> Unit) =
  listeners.forEach(event)
```

Because Kotlin treats functions as first-class values, you can pass a lambda directly at the call site when the message changes:

```kotlin
notifyListener { it.onTextInvalidated(true) }
```

Given the state of Java support on Android right now, replicating this cleanly isn't realistic. Even with Retrolambda or similar tools, you still end up juggling extra interfaces and callback boilerplate, to the point where most teams just reach for a third-party event bus instead.

Another handy example is a small extension function for toggling View visibility:

```kotlin
protected fun View.toggleVisibility() = 
  if (visibility == View.VISIBLE) visibility = View.GONE
  else visibility = View.VISIBLE
```

With those three lines, `toggleVisibility()` is available on any `View` directly, without a static utility class.

#### Final touches

What about page/fragment management? Well, since I use an overridden variant of the `ViewPager` to be able to toggle touch handling, it’s only a few lines of code. I won’t write anything more about it.

My `SwipeAdapter` is also an emitter, and it handles a bit more than it probably should in a production app: relaying events between the activity and child pages, controlling event propagation, and managing page caching and destruction. I kept it all in one class here to test how cleanly Kotlin handles multiple responsibilities and default constructor parameters.

Here is everything the adapter implements and takes in its constructor:

```kotlin
class SwipeAdapter(
  listener: OnMessageChangedListener,
  message: TimecryptMessage,
  val manager: FragmentManager,
  override var listeners: MutableList<OnMessageChangedListener> = mutableListOf()
) : FragmentPagerAdapter(manager), OnMessageChangedListener, OnMessageChangedEmitter
```

Because `listeners` has a default value, constructing the adapter from an activity or DI container stays compact:

```kotlin
val swipeAdapter = SwipeAdapter(this, message, supportFragmentManager)
```

Kotlin Android Extensions also provide synthetic View imports:

```kotlin
import kotlinx.android.synthetic.main.activity_create_message.*
```

That single import exposes your layout's View IDs as properties and resolves `findViewById()` lazily on first access, removing the usual View lookup boilerplate. You can read more in the [Android Extensions documentation](https://kotlinlang.org/docs/tutorials/android-plugin.html).

One minor wart I ran into was defining a logger tag string:

```kotlin
private val TAG = ReadMessageActivity::class.simpleName!!
```

That `!!` isn't pretty, though it's a small trade-off.

### To recap

Kotlin delivers a strong combination of conciseness and expressiveness. It made this app noticeably smaller and easier to read, adds a minimal runtime footprint, has a gentle learning curve for Java developers, and interoperates cleanly with existing Java code. It genuinely makes Android development enjoyable again.

Even at 1.0, it feels ready for real projects, and worth adopting incrementally.
