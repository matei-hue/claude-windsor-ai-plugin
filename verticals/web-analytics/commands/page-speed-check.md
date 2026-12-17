---
name: page-speed-check
description: Core Web Vitals and performance score for the site's top landing pages from PageSpeed Insights
---

# /page-speed-check

1. Take the URLs the user gives, or the top ten landing pages by sessions from GA4 for the last 30 days.
2. Read PageSpeed Insights (`google_pagespeed`) for each URL, mobile and desktop: performance score, LCP, INP and CLS, and whether each is lab or field data.
3. Show one table per strategy: URL | score | LCP | INP | CLS | status (good, needs improvement, poor by Google's thresholds).
4. Name the three pages to fix first, weighing poor metrics by their sessions.

This command is read-only.
