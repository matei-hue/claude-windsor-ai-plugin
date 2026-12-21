---
name: index-check
description: Check how Google indexes a list of URLs, and the state of the property's sitemaps, with Search Console URL inspection
---

# /index-check

1. Call `get_connectors` and pick the Search Console property. Ask if several are connected.
2. Take the URLs the user gives, or the 10 pages that lost the most clicks over the last 28 days against the 28 before. Every URL must belong to the property. Keep it to at most 50 URLs: Google allows 2,000 inspections a day per property.
3. Call `execute_action` with `inspect_url` for each URL. Show one table: URL | verdict | coverage | last crawl | Google canonical | declared canonical | rich results. Flag pages that are not indexed or whose Google-selected canonical differs from the declared one.
4. Call `execute_action` with `list_sitemaps` and list each sitemap with last submitted and downloaded dates, pending state, errors and warnings.
5. Say what to fix first. Requesting indexing and submitting sitemaps happen in Search Console itself; this plugin cannot do either.

This command is read-only: `inspect_url` and `list_sitemaps` change nothing.
