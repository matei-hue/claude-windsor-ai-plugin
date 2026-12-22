---
name: mrr-report
description: Monthly recurring revenue, new, expansion, contraction and churned MRR, and active subscriptions from Stripe or Chargebee
---

# /mrr-report

1. Call `get_connectors` and pick Stripe or Chargebee. Ask if both are connected.
2. Read subscription fields with `get_fields` and call `get_data` for subscriptions active at any point in the last 6 months (or the user's range). Use a date range from the account's first subscription to today, since a subscription created years ago can still be active and `get_data` without dates reads only the last 3 days. Then keep the subscriptions that were not cancelled or ended before the period starts. You need customer, status, currency, created and cancelled dates, the price, the billing interval, the interval count and the quantity. Amounts can be in minor units (cents): check the field descriptions in `get_fields` and convert before comparing.
   - Stripe keeps one table per call. Read the subscription table (`subscription__id`, `subscription__customer`, `subscription__status`, `subscription__currency`, `subscription__created`, `subscription__canceled_at`, `subscription__ended_at`). Then read the subscription_item table (`subscription_item__subscription`, `subscription_item__price__unit_amount`, `subscription_item__price__recurring__interval`, `subscription_item__price__recurring__interval_count`, `subscription_item__price__recurring__usage_type`, `subscription_item__quantity`) and join on the subscription id. `unit_amount` is in cents. Leave metered items (`usage_type` metered) out of MRR and say so.
   - Chargebee: `subscription__id`, `subscription__customer_id`, `subscription__status`, `subscription__currency_code`, `subscription__created_at`, `subscription__cancelled_at`, `subscription__plan_unit_price`, `subscription__plan_quantity`, `subscription__billing_period` and `subscription__billing_period_unit`. Chargebee also returns `subscription__mrr` (and `customer__mrr` per customer); use them to check the current month and say if they differ from your amount, and use `subscription__mrr` for current MRR if the plan fields are empty (sites that bill by items), saying so.
3. Monthly amount = unit price x quantity / the interval in months, where the interval in months is the interval count for month, 12 x the count for year, the count x 12 / 52 for week and the count x 12 / 365 for day. For example, $120 every 3 months is $40 MRR. Compute MRR at each month end, and new and churned MRR per month.
4. Expansion and contraction: compare each subscription's monthly amount at consecutive month ends. A higher amount is expansion and a lower one is contraction. These reads return only each subscription's current price and quantity, not its history. So a past price or quantity change cannot be seen, and expansion and contraction stay at zero unless the user gives an earlier export to compare. Say this in the report.
5. Show one table by month: MRR | new | expansion | contraction | churned | active subscriptions | churn rate. Keep currencies separate.
6. Say how you normalised intervals and treated trials, discounts and paused subscriptions.

Braintree is not in this report, but its `subscription_stream__*` fields (status, price, plan_id) can answer a question about Braintree subscriptions.

This command is read-only.
