---
name: product-performance
description: Spend, clicks, conversion value and ROAS per product for the last 30 days across Google Ads Shopping and Performance Max, Microsoft Ads Shopping and Meta Ads catalog ads, with free listing clicks from Merchant Center
---

# /product-performance

1. Call `get_connectors` and list the connected Google Ads (`google_ads`), Microsoft Ads (`bing`), Meta Ads (`facebook`) and Google Merchant Center (`google_merchant`) accounts. Use the last 30 days unless the user gives a range.
2. Follow the field map in the shopping-insights skill and confirm each field in `get_fields`. One performance read per platform, plus a separate goal read for Google Ads and Microsoft Ads, as below:
   - Google Ads: `account_id`, `currency_code`, `campaign_type`, `product_item_id`, `product_title`, `spend`, `clicks`, `all_conversions`, `all_conversions_value`, filtered on `product_item_id` notnull. `all_conversions` adds up every conversion action (`conversions` counts only the actions included in the Conversions column), so make a second read with `account_id`, `currency_code`, `product_item_id`, `conversion_action_category`, `all_conversions` and `all_conversions_value` (no spend: conversion-action segments do not support cost) and keep the `PURCHASE` category for ROAS.
   - Microsoft Ads: `account_id`, `currency_code`, `product_id`, `spend`, `clicks`, `all_conversions_qualified`, `all_revenue`, filtered on `product_id` notnull. These add up every conversion goal. Microsoft Ads has no purchase category field (`goal_type` is the tracking method, such as `Url` or `Event`), so make a second read with `account_id`, `currency_code`, `product_id`, `goal`, `goal_id`, `all_conversions_qualified` and `all_revenue`, list the goal names, and count a goal as purchases only when the user confirms it is one.
   - Meta Ads: `account_id`, `account_currency`, `product_id`, `spend`, `clicks`, `actions_purchase`, `action_values_purchase`. Only catalog ads return rows. `product_id` holds the product id and name together: split off the id before matching it to the feed.
   - Merchant Center: `product_id`, `product_title`, `product_clicks`, `product_impressions` by `marketing_method`, to show free listing (ORGANIC) clicks next to ad clicks.
3. Compute ROAS and cost per conversion per product from summed totals, per result type: purchases (Google Ads `PURCHASE` category, Microsoft Ads goals the user confirmed as purchases, Meta Ads `actions_purchase`). Join the goal rows to the performance rows on account, currency and product id. If a platform's goal read fails, returns no category, or (on Microsoft Ads) the user does not confirm purchase goals, label its figures "all conversion goals (mixed)" and keep them apart. Keep each platform, result type and currency separate, and do not add conversions across platforms or result types.
4. Show the top 20 products by spend with spend, clicks, conversions, conversion value and ROAS per platform, then the 10 products with the highest ROAS that have at least the account's average clicks per conversion (both for the same result type), and the products with free listing clicks but no ad spend.
5. Say which platforms had no product rows (for example no Shopping or catalog campaigns) instead of reporting zeros.

This command is read-only. For products that spend without sales, offer /wasted-product-spend.
