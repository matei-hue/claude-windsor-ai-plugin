---
name: seo-report
description: Organic search report from Google Search Console - top queries and pages, movers, branded share, and pages with high impressions and low CTR
---

# /seo-report

1. Call `get_connectors` and pick the Search Console property. Ask if several are connected.
2. Unless the user gives periods, end the current window 3 days before today, because Search Console's newest 2 to 3 days are often incomplete: the 28 days to that date and the 28 days before. Use these explicit `date_from` and `date_to` for every read below, GA4 included.
3. Read Search Console for both windows in separate reads, each with `clicks`, `impressions`, `ctr` and `position`: one by `query`, one by `page`, and one by `branded_classification`. If `branded_classification` comes back empty (Google classifies only some properties), read `branded_vs_nonbranded` instead.
4. Show the top 20 queries and the top 20 pages by clicks, with the change in clicks and position. Compute CTR from summed clicks and impressions.
5. Give the branded share of clicks from the branded read, and say which field it uses.
6. From the page read, list pages with many impressions and a CTR well below the site average, as candidates for better titles and descriptions.
7. If GA4 is connected, read `landing_page` with `sessions`, `engaged_sessions` and `conversions` (key events), filtered to `session_default_channel_group` = Organic Search, for the current window. Add engagement rate (engaged sessions / sessions) and key events for the top organic landing pages. GA4 landing pages are paths, so match them to the path of each Search Console page.
8. State that Search Console data lags two to three days and that average position is an average of averages.

This command is read-only.
