---
layout: page
title: AI Push-Up Counter
seo_title: "AI Push-Up Counter — Your Camera Counts the Reps | FitToll"
description: >-
  A push-up counter that uses on-device pose detection. Your strictness level
  sets how low a rep must go, no video is recorded, and counting works offline.
eyebrow: Guide
faq:
  - q: Does it count push-ups automatically?
    a: >-
      Yes. Prop the phone up so your upper body is in frame and start a session.
      Pose detection tracks your joints and counts each rep as you finish it.
      There's nothing to tap between reps.
  - q: What does the counter actually watch?
    a: >-
      Your body. In side view it reads the angle at your elbow; in front view
      it measures how far your shoulders drop. It doesn't count taps or read
      the phone's motion sensors.
  - q: How low does a rep have to go?
    a: >-
      That depends on the strictness level. Beginner, the default, accepts a
      shallower rep; Intermediate and Pro need you to go lower. Stop short of
      your level's bottom and the number doesn't move.
  - q: Is my camera footage uploaded anywhere?
    a: >-
      No. No video is recorded, and no camera frames leave your phone.
      Detection runs on the device, and counting works in airplane mode.
  - q: Do I need to block apps to use the counter?
    a: >-
      No. Tap Test Exercise on the home screen and you get a counting session on
      its own, without blocking anything.
  - q: Is the push-up counter free?
    a: >-
      FitToll is free to download and both exercises are included. Premium
      ($5.99/month or $29.99/year) lifts the one-app limit on blocking. It
      doesn't gate the counter.
---

Most push-up counters want you to tap a button, or they read the
accelerometer and count anything that jiggles. FitToll counts the way
someone watching you would — by looking at you.

## How the counter works

The camera feeds an on-device pose model — Apple Vision on iOS, ML Kit on
Android — which returns where your joints are, many times a second. From
that, FitToll follows the angle at your elbow in side view, or how far your
shoulders drop in front view.

A push-up is a shape the counter knows: the top, past a threshold on the way
down, the bottom your strictness level sets, then back through the top.
Complete that circuit and the number goes up. Readings are smoothed across
recent frames, so one bad reading can't nudge the count.

## What counts as a rep

A rep that stops short doesn't. Your strictness level sets where the bottom
is. Go partway there and come back up, and the counter has watched you leave
the top and return without reaching the bottom, so nothing lands.

In side view there's a form check at the bottom too: FitToll checks that
your hip angle stays above a minimum, which is the difference between a
push-up and a sag. Break form down there and FitToll says so. On
Intermediate and Pro that rep doesn't count; on Beginner it still does.
Front view counts reps only, with no form check.

## Three strictness levels

Your push-up and mine are probably not the same push-up. Beginner,
Intermediate and Pro move the thresholds — how far down counts as down,
how straight counts as straight — so the counter can be honest without
being discouraging. Pick the one that matches where you actually are.

## Camera frames stay on your phone

No video is recorded, and no camera frames leave your phone. The model runs
locally, so frames stay on the device and are thrown away as they're
processed. Counting works in airplane mode, because it doesn't need a server.

## Using it on its own

You don't have to block anything to use the counter. **Test Exercise** on
the home screen starts a session by itself — handy for checking your
framing, trying a strictness level, or just counting a set.

## Where the counter came from

FitToll is an app blocker first. You pick the apps you lose time to, and
when you open one, the exercise gate shows up instead. Reps are the toll.
That's why the counting had to be honest, and why it reads your body rather
than taps or the phone's motion sensors.

The same engine counts [squats](/squat-counter/), and the technical side is
in [AI rep counter](/ai-rep-counter/).

{% include faq.html %}

<p class="page-cta page-cta-duo"><a class="btn btn-primary" href="https://apps.apple.com/us/app/fittoll/id6761677416">Download on the App Store</a><a class="btn btn-primary" href="https://play.google.com/store/apps/details?id=com.scrollblocker.android">Get it on Google Play</a></p>
