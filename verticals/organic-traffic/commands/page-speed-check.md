---
name: page-speed-check
description: Core Web Vitals and performance score for the site's top organic landing pages from PageSpeed Insights
---

# /page-speed-check

1. Take the URLs the user gives, or the top ten pages by Search Console clicks for the last 28 days.
2. Read PageSpeed Insights (`google_pagespeed`) for each URL, mobile and desktop: performance score, LCP, INP and CLS, and whether each is lab or field data. Read field ids from `get_fields` first.
3. Show one table per strategy: URL | score | LCP | INP | CLS | status (good, needs improvement, poor by Google's thresholds).
4. Name the three pages to fix first, weighing poor metrics by their clicks.

This command is read-only.
