---
name: compare-channels
description: Compare spend, reach, conversions, cost per conversion and ROAS by social ad platform for this period against the previous one
---

# /compare-channels

Compare paid social platforms side by side for the last 30 days against the 30 days before (or the periods the user gives).

1. Call `get_connectors` and list the connected ad platforms and accounts. Include all of them unless the user named a subset.
2. For each connector, call `get_fields`, then `get_data` twice (current period and previous period) with account fields plus spend, impressions, clicks, conversions and conversion value.
3. Output one table: platform | account | currency | spend | change % | conversions | change % | cost per conversion | CPM | ROAS. Compute the ratios from the raw fields.
4. Below the table, two or three sentences on what moved most and whether volume, rate or price drove it (impressions, CTR, conversion rate, CPM or CPC).
5. State that each platform counts conversions with its own attribution window, so the platforms are not directly comparable, and never add amounts across currencies.

This command is read-only. Offer /social-ads-manage once if the user wants to act on the result.
