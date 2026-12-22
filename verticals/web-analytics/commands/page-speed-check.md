---
name: page-speed-check
description: Core Web Vitals and performance score for the site's top landing pages from PageSpeed Insights
---

# /page-speed-check

1. Take the absolute URLs the user gives. Otherwise read GA4 for the last 30 days by `hostname` and `landing_page` with sessions, take the top ten landing pages, and build each URL from the scheme, hostname and path (for example `https://example.com/checkout` from `example.com` and `/checkout`). GA4 landing pages are paths, and PageSpeed needs absolute URLs. Skip `(not set)` rows.
2. In `get_connectors`, each PageSpeed Insights (`google_pagespeed`) account is one page URL. Match each URL to an account id, ignoring a trailing slash. List the URLs with no account and hand off to /web-analytics-get-started to add them, then continue with the ones that match.
3. Read field ids with `get_fields`, then read PageSpeed for the matched accounts, mobile and desktop: performance score, LCP and CLS from the lab test, and INP from real-user (CrUX) data. Say which values are lab and which are field data.
4. Show one table per strategy: URL | score | LCP | INP | CLS | status (good, needs improvement, poor by Google's thresholds).
5. Name the three pages to fix first, weighing poor metrics by their sessions.

This command is read-only.
