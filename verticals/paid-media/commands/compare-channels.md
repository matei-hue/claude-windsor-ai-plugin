---
name: compare-channels
description: Compare spend, conversions, cost per conversion and ROAS by ad platform for this period against the previous one
---

# /compare-channels

Compare paid channels side by side for the last 30 days against the 30 days before (or the periods the user gives).

1. Call `get_connectors` and list the connected ad platforms and accounts. Include all of them unless the user named a subset.
2. For each connector, call `get_fields`, then `get_data` twice (current period and previous period) with date or account fields plus spend, clicks, impressions, conversions and conversion value. For Amazon Ads use the Sponsored Products campaign report and one attribution window.
3. Output one table: platform | account | currency | spend | change % | conversions | change % | cost per conversion | ROAS. Compute the ratios from the raw fields.
4. Below the table, two or three sentences on what moved most and whether volume, rate or price drove it.
5. State that each platform counts conversions with its own attribution window, so the platforms are not directly comparable, and never add amounts across currencies.

This command is read-only. Offer /paid-media-manage once if the user wants to act on the result.
