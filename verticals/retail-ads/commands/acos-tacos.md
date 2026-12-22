---
name: acos-tacos
description: ACoS and TACoS by marketplace and week, joining Amazon or Walmart ad spend with Seller Central, Vendor Central or Walmart Marketplace sales
---

# /acos-tacos

ACoS and TACoS for the last 30 days (or the range the user gives), per marketplace, by week.

1. Call `get_connectors`. Pair each ad account with the sales account of the same marketplace: `amazon_ads` with `amazon_sp` or `amazon_vendor`, and `walmart_ads` with `walmart`. If a pair is missing its sales side, report ACoS only for it and say TACoS needs that sales account connected (/retail-ads-get-started).
2. Follow the TACoS recipe in the retail-ads-insights skill: read daily ad spend and ad sales from each ad report the account uses (one `get_data` call per report), and daily total sales from the sales connector. Confirm every field id with `get_fields` first.
3. Group by week (`year_week_iso` or by summing the daily rows) and output one table per marketplace: week | ad spend (all ad reports) | total sales | TACoS. Then one table per ad report and sales window: week | ad spend | ad sales | ACoS | ad share of sales (that report's ad sales / total sales). Never add ad sales across ad reports, since they overlap and use different windows. Compute each ratio from the summed raw fields.
4. Below the table, two or three sentences on the direction of TACoS and whether ad spend or total sales moved it.
5. State the ad sales window, which ad reports are included in ad spend (Sponsored Products, Sponsored Brands, Sponsored Display, DSP), and the currency. Never add amounts across currencies.

This command is read-only.
