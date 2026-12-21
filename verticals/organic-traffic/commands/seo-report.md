---
name: seo-report
description: Organic search report from Google Search Console - top queries and pages, movers, branded share, and pages with high impressions and low CTR
---

# /seo-report

1. Call `get_connectors` and pick the Search Console property. Ask if several are connected.
2. For the last 28 days and the 28 days before (or the periods given), read `query` and `page` with `clicks`, `impressions`, `ctr` and `position`.
3. Show the top 20 queries and the top 20 pages by clicks, with the change in clicks and position.
4. Give the branded share of clicks, from `branded_classification` where the property has it, otherwise `branded_vs_nonbranded`, and say which.
5. List pages with many impressions and a CTR well below the site average, as candidates for better titles and descriptions.
6. If GA4 is connected, add engagement rate and key events for the top organic landing pages.
7. State that Search Console data lags two to three days and that average position is an average of averages.

This command is read-only.
