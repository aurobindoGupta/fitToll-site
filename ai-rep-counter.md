---
layout: page
title: AI Rep Counter
seo_title: "AI Rep Counter — On-Device Rep Counting | FitToll"
description: >-
  How FitToll counts push-ups and squats: on-device pose detection reads your
  body, not taps or motion sensors. Counting works offline, and no video is
  recorded.
eyebrow: Guide
faq:
  - q: What does the AI actually do?
    a: >-
      It finds where your joints are in each camera frame. In side view FitToll
      turns those positions into angles — your elbow for push-ups, your knees
      for squats. In front view it measures how far your shoulders (push-ups)
      or hips (squats) drop. Either way, it counts a rep when you go down as far
      as your strictness level requires and come back up.
  - q: Which AI does it use?
    a: >-
      Apple Vision on iOS and Google's ML Kit pose detection on Android. Both
      run on the device itself. There's no server in the loop.
  - q: Does it work without internet?
    a: >-
      Yes. Counting is entirely on-device, so it works in airplane mode.
  - q: Does it use taps or the phone's motion sensors?
    a: >-
      No. Counting comes only from pose detection of your body in the camera
      feed, so the camera has to see you move.
  - q: Which exercises can it count?
    a: >-
      Push-ups and squats. Both are included free.
  - q: Is my camera footage stored?
    a: >-
      No. No video is recorded, and no camera frames leave your phone. Frames
      are processed and discarded on the device.
---

"AI rep counter" covers a lot of things. Some count taps. Some watch the
accelerometer and take your word for it. FitToll's reads your body.

## Your body, not the phone

Each camera frame goes to an on-device pose model, which returns the
positions of your joints — shoulders, elbows, hips, knees. In side view
FitToll turns those into angles and watches the angles move. In front view
it watches how far your shoulders (push-ups) or hips (squats) drop.

That distinction is the whole design. A counter reading acceleration can't
tell a push-up from a phone bouncing in a pocket, because both are just motion.
FitToll doesn't read the phone's motion sensors or count taps. It counts
from your body, so the camera has to see you move.

## A rep is a full circuit

The counter follows the movement through a circuit: top, past a threshold
going down, the bottom your strictness level sets, then back through the
top. Only the complete trip counts. Stop short of that bottom and the number
stays put.

Readings are smoothed across recent frames, so one glitchy frame can't
invent a rep or drop one.

## It measures you, not a template

In front view, squats calibrate at the start of every session — the counter
looks at you standing where you actually are, at whatever distance the phone
happens to be, and scales to that. Heights and room sizes differ; a fixed
threshold would work for one body and fail for the next.

On top of that sit three strictness levels. Beginner, Intermediate and Pro
move how far counts as far, so the count stays honest without being
useless to whoever is doing it.

## Side view checks form, too

In side view, push-ups also get a hip check at the bottom of the movement,
which tells a push-up apart from a sag. On Intermediate and Pro a sagging
rep doesn't count; on Beginner FitToll says so and still counts it. For
squats, the form check comes from the side view, where forward lean is
visible.

## On-device, and that's the point

Apple Vision on iOS. ML Kit on Android. Both run locally. No video is
recorded, and no camera frames leave your phone: they're discarded as
they're processed. Counting works in airplane mode, because it doesn't need
a server.

## Where to start

[Push-up counter](/push-up-counter/) and [squat counter](/squat-counter/)
cover camera placement and what counts for each.

You don't need to block anything to use it: **Test Exercise** on the home
screen runs a session on its own. But the counter exists because FitToll is
an app blocker — you pick the apps you lose time to, and reps are the toll
to open one. A counter that counted taps or read the phone's motion sensors
would make the whole thing pointless, which is why FitToll counts from your
body instead.

{% include faq.html %}

<p class="page-cta page-cta-duo"><a class="btn btn-primary" href="https://apps.apple.com/us/app/fittoll/id6761677416">Download on the App Store</a><a class="btn btn-primary" href="https://play.google.com/store/apps/details?id=com.scrollblocker.android">Get it on Google Play</a></p>
