---
name: criteo
description: Analyze Criteo campaigns through Windsor.ai. Use when the user asks about Criteo spend, displays (impressions), clicks, visits, orders, revenue, ROAS, cost of sale (COS), cost per order or video completion by campaign, ad set, ad, category or device. Read-only. Do not use for Amazon or Walmart ads.
---

# Criteo via Windsor.ai

The connector slug is `criteo`. Pass it on every tool call. Never guess field or account ids; read them from `get_connectors` and `get_fields`.

These are Criteo ads that send shoppers to the advertiser's own website, and their sales are orders on that website, not on Amazon or Walmart.

## Reading
- Structure: `account_id`, `account_name`, `currency`, `campaign`, `campaign_id`, `ad_set`, `adset_id`, `ad`, `ad_id`, `category`, `device`, `date`.
- Delivery: `spend`, `impressions` (displays), `clicks`, `cpc`, `click_through_rate`, `visits`, `reach`, `frequency`.
- Sales after a click within 30 days: `transactions`, `transactionrevenue`, `roas`, `ecos` (cost of sale), `cost_per_order`, `conversion_rate`, `average_cart`. The `_all` versions (`transactions_all`, `transactionrevenue_all`, `roas_all`) add cross-device sales; post-view versions (`transactions_postview`, `transactionrevenue_postview`) count sales within 24 hours of a display.

Notes:
- Money is in `currency`. Never add advertisers with different currencies.
- `ecos` is cost divided by revenue, the same idea as ACoS. Compute it from `spend` and the revenue field you report, and say whether it is post-click, cross-device or post-view.
- Compare Criteo with Amazon or Walmart only with each retailer's sales window named, because each counts sales differently.

## Changes
`list_actions` for `criteo` returned no actions when this plugin was built. Call it again before saying no change is possible. If it is still empty, give the read that supports the decision and the dashboard link from `get_windsor_login_url`.

## Hand-offs
- Criteo against Amazon or Walmart -> /retail-ads-insights
- Connecting a Criteo advertiser -> /retail-ads-get-started
