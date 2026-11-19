---
layout: page
title: Blog
seo_title: "FitToll Blog: Doomscrolling, Screen Time and Phone Habits"
description: >-
  Articles on doomscrolling, screen time and phone habits, from the maker of
  FitToll, the app blocker you unlock with push-ups or squats.
---

{% for post in site.posts %}
## [{{ post.title }}]({{ post.url | relative_url }})

<p class="doc-meta"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%B %-d, %Y' }}</time></p>

{{ post.description }}
{% endfor %}
