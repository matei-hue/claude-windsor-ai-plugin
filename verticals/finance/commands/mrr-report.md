---
name: mrr-report
description: Monthly recurring revenue, new, expansion, contraction and churned MRR, and active subscriptions from Stripe or Chargebee
---

# /mrr-report

1. Call `get_connectors` and pick Stripe or Chargebee. Ask if both are connected.
2. Read subscription fields with `get_fields` (customer, status, plan or price, amount, interval, created, cancelled) and call `get_data` for subscriptions active at any point in the last 6 months (or the user's range). For Chargebee, also read `subscription__mrr` (and `customer__mrr` per customer) and say if it differs from your normalised amount. Braintree is not in this report, but its `subscription_stream__*` fields (status, price, plan_id) can answer a question about Braintree subscriptions.
3. Normalise each subscription to a monthly amount (yearly / 12, weekly x 52 / 12). Compute MRR at each month end, and new, expansion, contraction and churned MRR per month.
4. Show one table by month: MRR | new | expansion | contraction | churned | active subscriptions | churn rate. Keep currencies separate.
5. Say how you normalised intervals and treated trials, discounts and paused subscriptions.

This command is read-only.
