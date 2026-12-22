---
name: seo-report
description: Organic search report from Google Search Console - top queries and pages, movers, and pages with high impressions and low CTR
---

# /seo-report

1. Call `get_connectors` and pick the Search Console site. Ask if several are connected.
2. Search Console data lags about 2 to 3 days, so treat today and yesterday as incomplete and find the latest date that has data. End the current window on that date and make the earlier window the same length and on the same weekdays. For the last 28 complete days and the 28 days before (or the periods given), read query and page with clicks, impressions, CTR and position. Say the dates you used.
3. Show the top 20 queries and the top 20 pages by clicks, with the change in clicks and position.
4. List pages with many impressions and a CTR well below the site average, as candidates for better titles and descriptions.
5. If GA4 is connected, add engagement rate and key events for the top organic landing pages, for the same dates.
6. State that Search Console data lags about 2 to 3 days and that average position is an average of averages.

This command is read-only.
