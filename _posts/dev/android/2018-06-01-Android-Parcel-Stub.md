---
layout: post
title: Android · Parcel stub
description: How to stub the android.os.Parcel class
date: 2018-06-01 15:00:00 +0100
image: '/images/posts/package.jpg'
tags: [dev, software, apps, android]
featured: false
---

If you've ever tried to unit-test a `Parcelable` class on the JVM, whether a state object or saved state inside a custom Android View, you may have been tempted to skip testing it altogether. `Parcel` is notoriously awkward to mock properly, and the boilerplate looks simple enough that it feels safe to trust by inspection.

That's a risky assumption. Whenever you **add or edit** fields in a `Parcelable` class, it's easy to forget to update every place where fields are written and read back. While researching workarounds, I came across a few bare-bones approaches like [this one](https://gist.github.com/Sloy/d59a36e6c51214d0b131), and eventually put together a slightly more complete fake.

### My version

```kotlin
// Mockito is required for this to work
class ParcelFake {

  companion object {
    @JvmStatic fun obtain(): Parcel {
      return ParcelFake().mock
    }
  }

  private var position = 0
  private var store = mutableListOf<Any>()
  private var mock = mock<Parcel>()

  init {
    setupWrites()
    setupReads()
    setupOthers()
  }

  // uncomment when needed for the first time
  private fun setupWrites() {
    val answer = { i: InvocationOnMock ->
      with(store) {
        add(i.arguments[0])
        get(lastIndex)
      }
    }
    whenever(mock.writeByte(anyByte())).thenAnswer(answer)
    whenever(mock.writeInt(anyInt())).thenAnswer(answer)
    whenever(mock.writeString(anyString())).thenAnswer(answer)
    // whenever(mock.writeLong(anyLong())).thenAnswer(answer)
    // whenever(mock.writeFloat(anyFloat())).thenAnswer(answer)
    // whenever(mock.writeDouble(anyDouble())).thenAnswer(answer)
  }

  // uncomment when needed for the first time
  private fun setupReads() {
    val answer = { _: InvocationOnMock -> store[position++] }
    whenever(mock.readByte()).thenAnswer(answer)
    whenever(mock.readInt()).thenAnswer(answer)
    whenever(mock.readString()).thenAnswer(answer)
    // whenever(mock.readLong()).thenAnswer(answer)
    // whenever(mock.readFloat()).thenAnswer(answer)
    // whenever(mock.readDouble()).thenAnswer(answer)
  }

  private fun setupOthers() {
    val answer = { i: InvocationOnMock ->
      position = i.arguments[0] as Int
      null
    }
    whenever(mock.setDataPosition(anyInt()))
      .thenAnswer(answer)
  }
}
```

You use it just like a standard `Parcel`: get an instance by calling `ParcelFake.obtain()`, then write and read values using the usual `Parcel` methods.
