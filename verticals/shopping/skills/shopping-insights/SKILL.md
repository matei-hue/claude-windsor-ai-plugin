---
name: shopping-insights
description: "Report on product feeds and Shopping ads through Windsor.ai: Google Merchant Center product status, disapprovals and issues, free listing and Shopping clicks by product, price benchmarks; spend, conversion value and ROAS per product in Google Ads Shopping and Performance Max, Microsoft Ads Shopping and Meta Ads catalog ads; landing page sessions and revenue from Google Analytics 4; organic clicks by page from Google Search Console; product data from Shopify and WooCommerce. Use for feed health checks, best and worst products, products that spend without sales, and when the user asks what this plugin can do. Do not use to change anything; use shopping-manage for that."
---

# Shopping insights

Read product feed, Shopping ads and store data through Windsor.ai and turn it into a clear report. This plugin's server serves eight connectors: Google Merchant Center (`google_merchant`), Google Ads (`google_ads`), Meta Ads (`facebook`), Microsoft Ads (`bing`), Google Analytics 4 (`googleanalytics4`), Google Search Console (`searchconsole`), Shopify (`shopify`) and WooCommerce (`woocommerce`). Every data and action tool takes one of these connector slugs.

## Resolve scope and time
- Call `get_connectors` first. If the source the question needs is not connected, hand off to /shopping-get-started instead of guessing. If several accounts match, ask which one.
- Read field ids from `get_fields` for the chosen connector, and `get_options` for options such as the Merchant Center competitive visibility country and category. Never guess connector slugs, account ids, field ids or option ids. The ids below are the ones to look for; confirm each in `get_fields`.
- Use the date range the user gave. If none, use last_30d and say so. Merchant Center status, issue and attribute fields describe the feed as it is now, not over the date range.

## Field map
- **Merchant Center feed health** (`google_merchant`): status counts `product_status_active_count`, `product_status_disapproved_count`, `product_status_pending_count`, `product_status_expiring_count` by `product_status_reporting_context` (for example SHOPPING_ADS or FREE_LISTINGS) and `product_status_country`. Account issue summary: `product_status_issue_code`, `product_status_issue_description`, `product_status_issue_severity`, `product_status_issue_product_count`, read on its own, not with the count fields. Issues per product: `product_id`, `product_title`, `product_issue_code`, `product_issue_severity`, `product_issue_attribute`, `product_issue_disapproved_countries`, `product_issue_demoted_countries`, `product_issue_detail`, `product_issue_documentation_link`. Overall status per product: `product_aggregated_status`.
- **Merchant Center performance** (`google_merchant`): `product_id`, `product_title`, `product_clicks`, `product_impressions`, `product_ctr`, split by `marketing_method` (ADS for Shopping ads, ORGANIC for free listings). `product_conversions` and `product_conversion_value` cover free listings only. Prices: `product_price`, `product_benchmark_price`, `product_price_gap`, `product_suggested_price`, `product_click_uplift`.
- **Google Ads per product** (`google_ads`): `account_id`, `currency_code`, `campaign`, `campaign_id`, `campaign_type`, `product_item_id`, `product_title`, `product_brand`, `product_type_l1`, `product_category_level1`, `product_custom_attribute0`; metrics `spend`, `clicks`, `impressions`, `all_conversions`, `all_conversions_value` (every conversion action; `conversions` counts only the actions in the Conversions column). Purchases: a separate goal read with `account_id`, `currency_code`, `product_item_id`, `conversion_action_category`, `all_conversions` and `all_conversions_value`, no spend (conversion-action segments do not support cost), keeping the `PURCHASE` category. Rows from campaigns that show no products come back with an empty `product_item_id`: filter on `product_item_id` notnull. `campaign_type` tells Shopping and Performance Max apart.
- **Microsoft Ads per product** (`bing`): `account_id`, `currency_code`, `campaign`, `campaign_type`, `product_id`, `product_brand`, `product_type_1`, `product_category_1`, `product_custom_label_0`; metrics `spend`, `clicks`, `impressions`, `all_conversions_qualified`, `all_revenue` (every conversion goal; `conversions` is deprecated). Microsoft Ads has no purchase category field (`goal_type` is the tracking method, such as `Url` or `Event`): for purchases, make a separate goal read with `account_id`, `currency_code`, `product_id`, `goal`, `goal_id`, `all_conversions_qualified` and `all_revenue`, list the goal names, and count a goal as purchases only when the user confirms it is one.
- **Meta Ads per catalog product** (`facebook`): `account_id`, `account_currency`, `campaign`, `product_id` (product id and name), `spend`, `clicks`, `impressions`, `actions_purchase`, `action_values_purchase`. Only catalog ads (Advantage+ catalog ads and other catalog ads) return product rows; other ads return none. `product_url` adds the product's website link.
- **Landing pages** (`googleanalytics4`): `landing_page`, `session_default_channel_group`, `session_source_medium`, `sessions`, `engaged_sessions`, `ecommerce_purchases`, `purchase_revenue`. Per item: `item_id`, `item_name`, `items_viewed`, `item_revenue`.
- **Organic search** (`searchconsole`): `page`, `query`, `clicks`, `impressions`, `ctr`, `position`. `search_appearance` is in its own table: read it without `page` or `query`.
- **Store products** (`shopify`, `woocommerce`): see the shopify and woocommerce skills.

## Choose the smallest useful read
- Feed health -> the status counts, then the issue summary, then the item-level issues for the top issues only.
- Product ROAS -> follow /product-performance: one performance read per ad platform plus the goal reads above on Google Ads and Microsoft Ads, joined on account, currency and product id. ROAS = conversion value / spend and cost per purchase, computed from summed totals per result type: purchases (Google Ads `PURCHASE`, Microsoft Ads goals the user confirmed, Meta Ads `actions_purchase`). If a goal read fails or the Microsoft purchase goals are not confirmed, label that platform's figures "all conversion goals (mixed)" and never call them purchases. Say when spend or conversions are zero.
- Products that spend without sales -> follow /wasted-product-spend: the per-product reads, sorted by spend, with purchases at zero, comparing only the same result type. Mark products with fewer clicks than the account needs on average for one conversion of that result type as "too little data".
- Join products across sources by id. Merchant Center `product_id` is the offer id, and Google Ads `product_item_id` is the same offer id but can differ in case: compare without case. Microsoft Ads `product_id` is the offer id in the Microsoft Merchant Center catalog. GA4 `item_id` is whatever the site sends, so check that it matches before joining.
- Keep field sets small, request only the accounts you need, and check for truncated results before claiming complete coverage.

## Accuracy guardrails
- Money fields are in the account currency; state it. Never add amounts across currencies.
- Each ad platform counts conversions with its own window and model. Do not add platform-reported conversions together, and do not add ad platform revenue to store revenue for the same orders.
- Merchant Center conversions cover free listings only; ad conversions come from the ad platforms.
- If a field the user wants is not in `get_fields`, say so rather than substituting a different metric.

## Answering "what can you do"
Call `get_connectors` with include_not_yet_connected=True and answer from it: which of the eight connectors are connected, which can be connected, and per connector which write actions exist. Google Analytics 4 has no write actions; Google Search Console has only `inspect_url` and `list_sitemaps`, which read. Do not list capabilities the tool result does not show. For other sources, point the user to the main Windsor.ai plugin.

## Answer with evidence
Lead with the result, then the source and account, the period, and the numbers behind the conclusion. Keep internal ids and raw JSON out of the answer unless the user asks for them or a fix needs them.

## Hand-offs
- Confirmed changes (product attributes, pausing products, product groups, negatives, budgets, pausing campaigns) -> /shopping-manage
- Connecting, reconnecting or adding an account -> /shopping-get-started
After a report that surfaces a disapproved product or a product that spends without sales, offer once to open /shopping-manage for it. Never offer plans, upgrades or pricing.
