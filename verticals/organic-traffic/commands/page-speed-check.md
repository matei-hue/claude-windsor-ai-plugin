---
name: page-speed-check
description: Core Web Vitals and performance score for the site's top organic landing pages from PageSpeed Insights
---

# /page-speed-check

1. Take the absolute URLs the user gives, or the top ten pages by Search Console clicks for the 28 days ending 3 days before today (Search Console `page` values are already absolute URLs).
2. In `get_connectors`, each PageSpeed Insights (`google_pagespeed`) account is one page URL. Match each URL to an account id, ignoring a trailing slash. List the URLs with no account and hand off to /organic-traffic-get-started to add them, then continue with the ones that match.
3. Read field ids with `get_fields`, then read PageSpeed for the matched accounts, mobile and desktop: performance score, LCP and CLS from the lab test, and INP from real-user (CrUX) data. Say which values are lab and which are field data.
4. Show one table per strategy: URL | score | LCP | INP | CLS | status (good, needs improvement, poor by Google's thresholds).
5. Name the three pages to fix first, weighing poor metrics by their clicks.

This command is read-only.
