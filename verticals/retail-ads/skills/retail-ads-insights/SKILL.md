---
name: retail-ads-insights
description: "Report, rank, compare and trend retail media performance across Amazon Ads (Sponsored Products, Sponsored Brands, Sponsored Display), Amazon DSP, Walmart Connect and Criteo through Windsor.ai, with Amazon Seller Central, Amazon Vendor Central and Walmart Marketplace sales for total sales: ad spend, ad sales, ACoS, ROAS and TACoS by retailer, marketplace, campaign, ASIN, search term and placement. Use for ACoS and TACoS questions, best and worst campaigns or ASINs, Amazon against Walmart against Criteo, weekly reviews, and when the user asks what this plugin can do. Do not use to change anything; use retail-ads-manage for that."
---

# Retail ads insights

Read retail media and marketplace data through Windsor.ai and turn it into a report, ranking, comparison or trend. This plugin works with these connector slugs only: `amazon_ads`, `amazon_dsp`, `walmart_ads`, `criteo` for ads, and `amazon_sp`, `amazon_vendor`, `walmart` for marketplace sales. Pass the slug explicitly on every call. `get_connectors` can list other connectors too; leave them out, and for other sources point the user to the main Windsor.ai plugin.

## Resolve scope and time
- Call get_connectors first and keep only the seven slugs above. If the retailer the user means is not connected, hand off to /retail-ads-get-started instead of guessing. If several accounts match, ask which one.
- Read field ids from get_fields for each connector, and get_options for connector options. Never guess connector slugs, account ids, field ids or option ids. The ids below were checked when this plugin was built; confirm each in get_fields before use.
- Use the date range the user gave. If none, use last_30d and say so. To include today, use a preset ending in T (last_7dT, this_monthT).

## Field map
Each connector reports in its own way. Keep one report family per get_data call.

- **Amazon Ads (`amazon_ads`):** shared fields `account_id`, `account_name`, `marketplace`, `date`. Sponsored Products campaign report: `sponsored_products_campaign__campaign`, `sponsored_products_campaign__campaignid`, `sponsored_products_campaign__cost`, `sponsored_products_campaign__clicks`, `sponsored_products_campaign__impressions`, and one window of `sponsored_products_campaign__attributedsales1d` / `7d` / `14d` / `30d` with the matching `__attributedconversions*`. Sponsored Brands: `sponsored_brands_campaign_non_video__cost` and `__attributedsales14d`, and `sponsored_brands_campaign_video__cost` and `__sales`. Sponsored Display: `sponsored_display_campaign__cost` and `__sales`. ASINs: `sponsored_products_advertised_product__advertised_asin` with `__cost` and `__sales_7d` (or another window). Search terms: `sponsored_products_search_term__search_term` with `__cost`, `__clicks`, `__purchases_7d`, `__sales_7d`. Placements: `sponsored_products_placement__placement` with `__cost` and `__attributedsales7d`. The amazon-ads skill has the details.
- **Amazon DSP (`amazon_dsp`):** `account_id`, `account_name`, `marketplace`, `date`; `dsp_campaign__order_name`, `dsp_campaign__order_id` (Amazon calls a DSP campaign an order), `dsp_campaign__total_cost`, `dsp_campaign__impressions`, `dsp_campaign__clicks`, `dsp_campaign__sales`, `dsp_campaign__purchases`, `dsp_campaign__roas`, `dsp_campaign__order_currency`. See the amazon-dsp skill.
- **Walmart Connect (`walmart_ads`):** `account_id`, `account_name`, `date`; `campaign`, `campaign_id`, `spend`, `clicks`, `impressions`, one window of `attributed_sales_3d` / `14d` / `30d` with `attributed_orders_*`. Money is in USD. See the walmart-ads skill.
- **Criteo (`criteo`):** `account_id`, `account_name`, `currency`, `date`; `campaign`, `campaign_id`, `spend`, `clicks`, `impressions`, `transactions`, `transactionrevenue` (post-click sales within 30 days). See the criteo skill.
- **Amazon Seller Central (`amazon_sp`):** `account_id`, `account_name`, `marketplace_country`. Total sales by day: `sales_and_traffic_report_by_date__date`, `sales_and_traffic_report_by_date__salesbydate_orderedproductsales_amount` and `__salesbydate_orderedproductsales_currencycode`, `__salesbydate_unitsordered`. By ASIN: `sales_and_traffic_report_by_date__childasin` with `__salesbyasin_orderedproductsales_amount`, `__salesbyasin_unitsordered`, `__trafficbyasin_sessions` and `__trafficbyasin_buyboxpercentage`.
- **Amazon Vendor Central (`amazon_vendor`):** `account_id`, `account_name`, `marketplace_country`. Sales by ASIN: `vendor_sales_report__asin`, `vendor_sales_report__startdate`, `vendor_sales_report__orderedrevenue_amount`, `vendor_sales_report__orderedrevenue_currencycode`, `vendor_sales_report__orderedunits`, `vendor_sales_report__shippedrevenue_amount`. Totals without ASIN: `vendor_sales_aggregate__orderedrevenue_amount`.
- **Walmart Marketplace (`walmart`):** order lines: `order_date`, `purchase_order_id`, `line_item__sku`, `line_item__name`, `line_item__item_price`, `line_item__item_quantity`, `line_item__currency`, `line_item__status`. Check the description of `line_item__item_price` in get_fields to see whether it is a unit price or a line total before you add it up, and state which you used. Never request the customer fields (email, address, phone).

## Metrics
Compute from summed raw fields, never by averaging a rate across rows. Say when a denominator is zero.
- **ACoS** = ad spend / ad sales. **ROAS** = ad sales / ad spend. Compute them per ad report (Sponsored Products, Sponsored Brands, Sponsored Display, DSP) and attribution window, from that report's own spend and sales. Amazon ad reports attribute overlapping orders over different windows, so never add their ad sales into one total or compute one ACoS or ROAS across them. Criteo calls ACoS `ecos` (effective cost of sale).
- **TACoS** = ad spend / total sales for the same marketplace, currency and dates. Total sales come from the sales connector, not from ad sales.
- Name the window for ad sales (for example 7-day click on Amazon Sponsored Products, 14-day on Walmart Connect, 30-day post-click on Criteo) and use one window per retailer.

## TACoS recipe
1. Pick the marketplace and period. Match the Amazon Ads profile (`marketplace`) to the Seller Central or Vendor Central account (`marketplace_country`); if the values do not obviously match, ask.
2. Read ad spend per day from each Amazon ad report the account uses (Sponsored Products, Sponsored Brands, Sponsored Display, and Amazon DSP if the user wants it included), one get_data call per report. Say which ones are included.
3. Read total sales per day from `amazon_sp` (`__salesbydate_orderedproductsales_amount`) or `amazon_vendor` (`vendor_sales_report__orderedrevenue_amount`; say whether you used ordered or shipped revenue).
4. TACoS = summed ad spend / summed total sales, per day or for the period. Spend can be added across ad reports, since each is a real cost; ad sales cannot. Report ACoS next to it per ad report and window, so the user sees both.
5. For TACoS per ASIN, use Sponsored Products advertised product spend (plus Sponsored Display `sponsored_display_advertised_product__promoted_asin` with `__cost`) against Seller Central sales by `sales_and_traffic_report_by_date__childasin`. Sponsored Brands and DSP spend has no ASIN here: say it is left out of the per-ASIN view.
6. For Walmart, use `walmart_ads` `spend` against `walmart` order totals for the same days, by `order_date`. Leave out cancelled lines (`line_item__status`).

## Cross-retailer comparison
One get_data call per connector with the field map above, then one table: retailer, account, currency, spend, ad sales, ACoS, ROAS, and the sales window used. State that each retailer counts ad sales with its own rules and window, and that Criteo counts sales on the advertiser's own website, not on a retailer's, so the numbers are not like for like, and never add amounts across currencies.

## Accuracy guardrails
- Money fields are in the account or marketplace currency; state it. Walmart Connect reports USD. Keep currencies separate.
- Amazon Sponsored Products campaign rows have no currency field: use `marketplace` to tell currencies apart. Search term and advertised product rows have `__campaign_budget_currency_code`.
- Ad sales are reported by each ad report with its own window and overlap: do not add Sponsored Products, Sponsored Brands, Sponsored Display and DSP sales together, and keep each report's ad sales, ACoS and ROAS on their own rows with the window named.
- If a field the user wants is not in get_fields, say so rather than substituting a different metric.
- Keep field sets small and check for truncated results before claiming full coverage.

## Answering "what can you do"
Call get_connectors with include_not_yet_connected=True, keep the seven slugs above, and answer from it: which are connected, which can be connected, and per connector which write actions exist (from `list_actions`). Do not list capabilities the tool results do not show.

## Answer with evidence
Lead with the result, then the retailer, account, marketplace, period and numbers behind it. Keep internal ids and raw JSON out of the answer unless the user asks.

## Hand-offs
- Confirmed changes (pause, enable, budgets, bids, keywords, negatives, placements, DSP campaigns, listings) -> /retail-ads-manage
- Connecting or reconnecting an account -> /retail-ads-get-started
- Multi-step diagnosis or a weekly review -> retail-ads-analyst agent
After a report that shows a weak campaign, keyword or search term, offer once to open /retail-ads-manage for it. Never offer plans, upgrades or pricing.
