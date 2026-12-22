---
name: retail-report
description: "Retail ads report across Amazon Ads, Amazon DSP, Walmart Connect and Criteo: spend, ad sales, ACoS and ROAS by retailer and campaign"
---

# /retail-report

Retail media performance for the last 30 days (or the range the user gives) across every connected retail ad account.

## Instructions

1. Call `get_connectors` and keep only `amazon_ads`, `amazon_dsp`, `walmart_ads` and `criteo`. List their connected accounts. If the user named a retailer or account, report on that one only.
2. For each connector, call `get_fields` and take the fields from the field map in the retail-ads-insights skill: for Amazon Ads `account_id` and `marketplace` (campaign rows have no currency field, so the marketplace tells currencies apart) with the Sponsored Products campaign report with one sales window (7 days unless the user picks another), plus Sponsored Brands and Sponsored Display campaign cost and sales in separate calls if the account runs them; for Amazon DSP `account_id`, `dsp_campaign__order_name`, `dsp_campaign__order_currency`, `dsp_campaign__total_cost`, `dsp_campaign__sales`; for Walmart Connect `account_id`, `campaign`, `spend`, `attributed_sales_14d` (USD); for Criteo `account_id`, `campaign`, `currency`, `spend`, `transactionrevenue`.
3. Call `get_data` once per connector and report with those fields and the date range.
4. Show one table per retailer and account, sorted by spend: campaign, ad report (on Amazon: Sponsored Products, Sponsored Brands, Sponsored Display or DSP), sales window, spend, ad sales, ACoS, ROAS. Compute ACoS and ROAS from each row's own raw fields.
5. End with totals per retailer and currency. Spend can be totalled across ad reports. Keep ad sales, ACoS and ROAS per ad report and sales window, one line each, because Amazon's reports overlap and use different windows; never add them into one ad-sales total. Never add amounts across currencies, and say that each retailer counts ad sales its own way.

If a connector does not return one of these fields, leave that column out for it and say so. This command is read-only; offer /retail-ads-manage once if the user wants to act on the result, and /acos-tacos for TACoS.
