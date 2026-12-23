---
layout: post
title: Android · Troubles with Doze Mode
description: Testing and investigating Android's Doze mode and its impact on background networking and push messaging
date: 2016-09-08 15:00:00 +0100
image: '/images/posts/doze-mode.jpg'
tags: [dev, software, apps, android]
featured: false
---

_Note: Written in 2016 for Android 6.0 (Marshmallow) and 7.0 (Nougat). Background execution limits, Doze behavior, and the Firebase Console UI have evolved significantly in later Android releases._

#### Inspiration

My day job involves a lot of work on a complex enterprise [Android VoIP app](https://www.counterpath.com/bria-enterprise), so I spend plenty of time tracking down why users experience missed incoming calls or delayed messages. After investigating several reports, most of the issues turned out to be tied to [Doze mode](https://developer.android.com/training/monitoring-device-state/doze-standby.html). With Android 7.0 (Nougat), Doze mode [became noticeably more aggressive](https://www.androidauthority.com/android-n-doze-678982/), cutting off background network connections much earlier and more frequently.

I prepared a sample app to verify some of the issues and check out what’s really going on.

#### Analysis

The app lives in its own [GitHub repository](https://github.com/milosmns/doze-test); check the README there for setup details. It's written in Kotlin, though that has no impact on Doze mode behavior.

You can test how Doze behaves without push by running the app on your device. The app spins up a background thread and logs its status to Logcat, reporting when the thread is delayed or when it loses network access completely. The worker pings `https://www.google.com/` every `INTERVAL` milliseconds (see `DozeLogger` for details) and loops continuously until interrupted. Exiting the Activity with the `back` button usually interrupts it, while exiting with the `home` button keeps the thread alive longer.

After doing this test, you should be able to see that Doze mode kills **all** network traffic instantly when your phone turns it on. You can use commands from the README to manually go into Doze mode.

##### Push messaging

What *should* wake the app from Doze mode is a direct push message. With Android push messaging moving to FCM ([Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)), I implemented the push flow using the Firebase SDK and recommend doing the same for your own tests.

To configure Firebase, open the [Firebase Console](https://console.firebase.google.com) and create a new project (you won't need hosting or other add-ons for this test). Once the project is set up, you can send test messages directly from the **Notifications** section in the console UI by following Firebase's setup guide.

To send messages to your device, you will need to access your device's `Token`, which you can acquire directly by running my test app and clicking on the **Copy FCM Token** button. When copied, you should paste that token into Firebase Console's token field.

You can also try using the signing config in the repository's `DozeTest/store/` directory, though you may run into certificate, keystore, or verification issues, so generating your own signing credentials is usually cleaner. That's straightforward to set up in Android Studio (see the [app signing docs](https://developer.android.com/studio/publish/app-signing.html) for details).

Either way, your messages should now arrive, letting you test Doze mode with and without push messaging. Even though Doze mode behaves slightly differently on Android 7.0 than on 6.0, the outcome is similar:

{:refdef: style="text-align: center;"}
![Doze mode results](/images/posts/doze-mode-results.png)
*Doze mode testing results*
{: refdef}

##### Additional notes

You can also look into [whitelisting your app](https://developer.android.com/training/monitoring-device-state/doze-standby.html#support_for_other_use_cases). **In theory**, this lets the app bypass Doze mode constraints in most cases, though Google's policies around battery-optimization exemptions have grown steadily stricter across Android releases, making it risky to depend on.

This was a tough one to crack. Happy testing.
