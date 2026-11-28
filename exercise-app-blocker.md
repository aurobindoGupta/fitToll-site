---
layout: page
title: Exercise App Blocker
seo_title: "Exercise App Blocker for iPhone and Android | FitToll"
description: >-
  An app blocker that asks for push-ups or squats before a blocked app unlocks.
  Your camera counts the reps on-device. Free on iPhone and Android.
eyebrow: Guide
faq:
  - q: What is an exercise app blocker?
    a: >-
      An app blocker that puts a physical task between you and a distracting
      app. Instead of tapping past a reminder, you do reps. FitToll counts them
      with your camera, and the app unlocks when the work is done.
  - q: Does it work on Android as well as iPhone?
    a: >-
      Yes, both. FitToll runs on iOS 16.0 or later and Android 8.0 or later.
  - q: Which exercises can it count?
    a: >-
      Push-ups and squats. Both are included free, at every difficulty level.
  - q: Do I have to pay to use it?
    a: >-
      No. The free tier blocks one app and includes both exercises at all three
      strictness levels. Premium ($5.99/month or $29.99/year) lifts the one-app
      limit and allows longer unlock durations.
  - q: Does it need an internet connection?
    a: >-
      Not for rep counting or blocking. Pose detection runs on your phone, so
      counting works in airplane mode. Signing in needs a connection, and so
      does checking a Premium subscription.
  - q: What stops me from just deleting the app?
    a: >-
      Nothing — you own your phone. FitToll is built to beat the reflex to open
      an app, not to beat a determined decision to stop using it.
---

An exercise app blocker puts a physical cost between you and the app you
open without thinking. FitToll's cost is push-ups or squats, counted by
your camera before the blocked app unlocks.

## How the gate works

You pick the apps you want blocked. When you open one, FitToll's gate covers
it.

On iPhone, FitToll blocks apps through Apple's Screen Time system, so it asks
for Screen Time access. On Android, it uses the Usage Access permission to
see when a blocked app opens.

It isn't a screen time app in the usual sense: there are no daily time limits
or schedules. Each unlock costs reps instead.

The camera watches you through an on-device pose model — Apple Vision on
iOS, Google ML Kit on Android. It tracks your joints and counts a rep when
you go down as far as your strictness level requires and come back up. When you reach your rep target, the blocked app unlocks.

There is no button that skips this.

## Why it reads your body, not the accelerometer

A counter that reads the accelerometer counts anything that shakes, so it
cannot tell a push-up from a phone bouncing in a pocket.

FitToll reads the geometry of your body instead. In side view, push-ups are
counted from your elbow angle, with a hip-angle check at the bottom that
flags a sag (on Intermediate and Pro a sagging rep does not count), and
squats from your knee angle. In front view, reps count from how far your
shoulders (push-ups) or hips (squats) drop, and squats calibrate to your
body and your distance from the camera at the start of every session.

Two consequences follow. Taps produce no reps: the camera has to see you move. And a rep lands when you go down as far as your
strictness level requires and come back up.

## Three strictness levels

Beginner, Intermediate and Pro change how much range the counter demands
before it accepts a rep. All three are available on the free tier. Strictness
is about what counts as a rep, not about how many reps you owe — that number
is yours to set.

Building a New Year habit around it? See
[swap scrolling for push-ups](/blog/swap-scrolling-for-push-ups/).

## The clock does not pause

FitToll's unlock window runs on real time. Earn fifteen minutes and you get
fifteen minutes from the moment the app unlocks; close the app and the clock
keeps running.

That is deliberate. A window that paused whenever you looked away could stay
open indefinitely for someone who only dips in.

## When you genuinely cannot do reps

There are two emergency bypasses a day. They exist because sometimes you
need an app now and a floor is not available.

They are not free. Each one doubles the reps for every blocked app, up to four
times the usual number, and the extra reps clear after one finished exercise
unlock at the higher price. A third is refused, so getting in without exercise
means turning blocking off in FitToll yourself.

The design goal is that a bypass is there for a real emergency and never
comfortable.

## What runs on your phone and what does not

Camera frames are processed on the device and discarded. No image, no video,
and no pose data is recorded or uploaded. Counting works with the phone in
airplane mode, because it doesn't need a server.

Exercise sessions are stored on the device and deleted after 90 days on both
the free and paid tiers.

## What it costs

FitToll is free to download. The free tier blocks one app, includes push-ups
and squats at all three strictness levels, and shows the last 7 days of your
exercise history.

Premium is $5.99/month or $29.99/year. It lifts the one-app limit, allows
longer unlock durations, and keeps the full 90 days of stored history. Prices
are shown in USD; local pricing applies at checkout in your store's currency.

{% include faq.html %}

## Getting it

FitToll is on the [App Store](https://apps.apple.com/us/app/fittoll/id6761677416)
for iOS 16.0 or later, and on
[Google Play](https://play.google.com/store/apps/details?id=com.scrollblocker.android)
for Android 8.0 or later.

If you want the detail on how counting works, there are separate write-ups on
the [AI rep counter]({{ '/ai-rep-counter/' | relative_url }}), the
[push-up counter]({{ '/push-up-counter/' | relative_url }}) and the
[squat counter]({{ '/squat-counter/' | relative_url }}).
