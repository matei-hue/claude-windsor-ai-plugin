---
name: amazon-dsp
description: Analyze Amazon DSP campaigns (orders), line items and creatives through Windsor.ai, and create, rename or switch on and off Amazon DSP campaigns. Use when the user asks about Amazon DSP spend, impressions, reach, frequency, detail page views, purchases, sales, ROAS, new-to-brand results, viewability or video completion, or wants to create a DSP campaign or change its state. Do not use for Amazon Sponsored Products, Sponsored Brands or Sponsored Display (use amazon-ads).
---

# Amazon DSP via Windsor.ai

The connector slug is `amazon_dsp`. Pass it on every tool call. Never guess field, account or action ids: read them from `get_connectors`, `get_fields` and `list_actions`.

## Reading
Fields are grouped by report, and each id starts with its report prefix. Keep one report per `get_data` call; add shared fields such as `date`, `account_name` and `marketplace`.

- `dsp_campaign__*`: one row per order. Amazon DSP calls a campaign an order: `dsp_campaign__order_id`, `dsp_campaign__order_name`, `dsp_campaign__order_budget`, `dsp_campaign__order_currency`. Metrics include `__total_cost` (supply cost plus fees), `__supply_cost`, `__impressions`, `__clicks`, `__reach`, `__detail_page_views`, `__purchases`, `__sales`, `__roas`, `__total_sales` and `__total_roas` (these include brand halo products), and new-to-brand fields such as `__new_to_brand_purchases`.
- `dsp_line_item__*`: line items with `__line_item_id`, `__line_item_name`, `__line_item_status`, `__line_item_budget`, `__total_cost`, `__impressions`, `__purchases`, `__sales`, `__roas`.
- `dsp_creative__*`: creatives with `__creative_id`, `__creative_name`, `__creative_type`, `__impressions`, `__clicks`, `__total_cost`, `__sales`.
- `dsp_reach_frequency__reach` and `__frequency_average`: deduplicated reach for a period; read the field description for the period it covers instead of adding daily rows.

Notes:
- Use `__total_cost` as spend unless the user asks for supply cost only, and say which one you used.
- `__sales` counts promoted products; `__total_sales` adds brand halo products. Name the one you report.
- Money is in `dsp_campaign__order_currency`. Never add orders with different currencies.
- Do not add DSP sales to Sponsored Products or Sponsored Brands sales as if they were separate orders.

## Write actions
Call `list_actions` for `amazon_dsp` for the exact schemas. When this plugin was built it returned:

- `create_campaign`: one flight with `name`, `start_date_time`, `end_date_time`, `budget_amount` (major unit of the advertiser currency) and `kpi`, plus optional `bid_strategy` and `target_kpi`. The campaign is created **inactive**. It delivers only after ad groups with creatives are added in Amazon DSP, which no action here does, and after it is switched on.
- `update_campaign`: `campaign_id` plus a new `name` and/or `state` (`ACTIVE` or `INACTIVE`). `ACTIVE` starts delivery and spend; it can come back first as a preview with a `confirmation_token`.

There are no actions for line items, creatives, budgets or bids. If the user asks for one, say so.

Before any change, read the campaign to get its id and current state, show the exact change, and wait for an explicit yes. If the read's `dsp_campaign__order_id` is not accepted as `campaign_id`, report the error as returned and offer the dashboard link from `get_windsor_login_url`.

## Hand-offs
- DSP spend in TACoS or next to Sponsored ads -> /retail-ads-insights
- Confirmed changes on several sources -> /retail-ads-manage
- Connecting an Amazon DSP advertiser -> /retail-ads-get-started
