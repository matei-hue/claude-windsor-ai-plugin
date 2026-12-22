---
name: product-performance
description: Spend, clicks, conversion value and ROAS per product for the last 30 days across Google Ads Shopping and Performance Max, Microsoft Ads Shopping and Meta Ads catalog ads, with free listing clicks from Merchant Center
---

# /product-performance

1. Call `get_connectors` and list the connected Google Ads (`google_ads`), Microsoft Ads (`bing`), Meta Ads (`facebook`) and Google Merchant Center (`google_merchant`) accounts. Use the last 30 days unless the user gives a range.
2. Follow the field map in the shopping-insights skill and confirm each field in `get_fields`. One performance read per platform, plus a separate goal read on Google Ads and Microsoft Ads:
   - Google Ads: `account_id`, `currency_code`, `campaign_type`, `product_item_id`, `product_title`, `spend`, `clicks`, `conversions`, `conversions_value`, filtered on `product_item_id` notnull. `conversions` adds up every conversion action, so make a second read with `product_item_id`, `conversion_action_category`, `conversions` and `conversions_value` (no spend: conversion-action segments do not support cost) and keep the purchase category for ROAS.
   - Microsoft Ads: `account_id`, `currency_code`, `product_id`, `spend`, `clicks`, `conversions_qualified`, `revenue`, filtered on `product_id` notnull. These add up every conversion goal, so make a second read with `product_id`, `goal_type`, `conversions_qualified` and `revenue` and keep the purchase goals for ROAS.
   - Meta Ads: `account_id`, `account_currency`, `product_id`, `spend`, `clicks`, `actions_purchase`, `action_values_purchase`. Only catalog ads return rows. `product_id` holds the product id and name together: split off the id before matching it to the feed.
   - Merchant Center: `product_id`, `product_title`, `product_clicks`, `product_impressions` by `marketing_method`, to show free listing (ORGANIC) clicks next to ad clicks.
3. Compute ROAS and cost per conversion per product from summed totals, per result type: purchases (Google Ads purchase category, Microsoft Ads purchase goals, Meta Ads `actions_purchase`). If a platform's goal read fails or returns no category, label its figures "all conversion goals (mixed)" and keep them apart. Keep each platform, result type and currency separate, and do not add conversions across platforms or result types.
4. Show the top 20 products by spend with spend, clicks, conversions, conversion value and ROAS per platform, then the 10 products with the highest ROAS that have at least the account's average clicks per conversion (both for the same result type), and the products with free listing clicks but no ad spend.
5. Say which platforms had no product rows (for example no Shopping or catalog campaigns) instead of reporting zeros.

This command is read-only. For products that spend without sales, offer /wasted-product-spend.
