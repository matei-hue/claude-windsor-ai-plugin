---
name: walmart-ads
description: Analyze Walmart Connect (Walmart sponsored ads) through Windsor.ai. Use when the user asks about Walmart Connect spend, impressions, clicks, CPC, ad sales, orders, units, ROAS or ACoS by campaign, ad group, item, keyword or search term, online against in-store sales, or new-to-brand results. Read-only. Do not use for Walmart Marketplace orders or for Amazon.
---

# Walmart Connect via Windsor.ai

The connector slug is `walmart_ads`. Pass it on every tool call. Never guess field or account ids; read them from `get_connectors` and `get_fields`.

## Reading
Fields have no report prefix. The table a field belongs to decides the row level, so request fields of one level per call:
- Campaigns: `campaign`, `campaign_id`, `campaign_type` (sponsoredProducts, sba for Sponsored Brands, or video), `campaign_status`, `campaign_daily_budget`, `campaign_total_budget`, `campaign_targeting_type`.
- Ad groups: `ad_group`, `ad_group_id`, `ad_group_status`.
- Items: `item_id`, `item_name`.
- Keywords and search terms: `keyword`, `keyword_id`, `keyword_match_type`, `search_term`.
- Metrics: `spend`, `impressions`, `clicks`, `cpc`, `ctr`.
- Sales after an ad click in 3, 14 or 30 days: online `attributed_sales_*`, `attributed_orders_*`, `attributed_units_*`, `roas_*`; split by the advertised item (`advertised_sku_sales_*`) and other items (`other_sku_sales_*`); in store `in_store_advertised_sales_*`, `in_store_other_sales_*`, `in_store_orders_*`; new to brand `ntb_orders_*`, `ntb_revenue_*`.

Notes:
- Money fields are in USD.
- Pick one window (3, 14 or 30 days), name it, and keep it across campaigns. ACoS = `spend` / `attributed_sales_<window>`.
- Say whether in-store sales are included. Online and in-store are separate fields.
- `search_term` can be a shopper query or the item id of the item page that showed the ad.

## Changes
`list_actions` for `walmart_ads` returned no actions when this plugin was built. Call it again before saying no change is possible. If it is still empty, give the read that supports the decision and the dashboard link from `get_windsor_login_url`.

## Hand-offs
- Walmart TACoS with Walmart Marketplace sales, or Walmart against Amazon -> /retail-ads-insights
- Connecting a Walmart Connect advertiser -> /retail-ads-get-started
