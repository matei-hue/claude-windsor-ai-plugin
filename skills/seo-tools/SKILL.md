---
name: seo-tools
description: Read SEO tool and webmaster data through Windsor.ai - Semrush, Ahrefs, SE Ranking and Serpstat rankings, keywords, backlinks and competitors, Bing Webmaster Tools search performance, and PageSpeed Insights Core Web Vitals. Use when the user asks about keyword rankings, ranking changes, backlinks and referring domains, domain authority or rating, competitor visibility, Bing organic clicks and impressions, or page speed. Read-only. Do not use for Google Search Console (use google-search-console) or GA4.
---

# SEO tools via Windsor.ai

These connectors are read-only: Semrush (`semrush`), Ahrefs (`ahrefs`), SE Ranking (`seranking`), Serpstat (`serpstat`), Bing Webmaster Tools (`bing_webmaster`) and PageSpeed Insights (`google_pagespeed`).

## How to read
- Call `get_connectors` for the connected projects, domains or sites, then `get_fields` for the connector. Field sets differ a lot between tools; never guess a field id, and never assume one tool's metric exists in another.
- Rank-tracking tools report a position per keyword, date and search engine or location. Say which engine, location and device the numbers are for.
- Backlink tools report their own authority scores (for example Ahrefs Domain Rating, Semrush Authority Score). Name the tool with the score; they are not comparable with each other.
- Bing Webmaster Tools reports clicks, impressions, CTR and position for Bing like Search Console does for Google; never add the two. Its position and page data are weekly and cover the top queries and pages only.
- PageSpeed Insights returns lab and field metrics per URL and strategy (mobile or desktop): LCP, INP, CLS, and a performance score. Say which strategy, and whether a value is lab or field data.

## Answer
Lead with the answer, then the tool, project or domain, the date range, and the numbers. For ranking changes, show keyword, old position, new position and the URL that ranks.

## Hand-offs
- Google organic search -> /google-search-console
- Reports across sources -> /web-analytics-insights
- Connecting a tool -> /windsor-connect
