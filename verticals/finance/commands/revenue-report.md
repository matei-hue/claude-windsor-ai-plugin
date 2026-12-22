---
name: revenue-report
description: Weekly gross revenue, refunds and net revenue from Stripe, PayPal, Braintree, Chargebee, QuickBooks or Xero, against the previous period
---

# /revenue-report

1. Call `get_connectors` and list the connected payment (`stripe`, `paypal_transaction`, `braintree`, `chargebee`) and accounting (`quickbooks`, `xero`) sources. If both a payment and an accounting source are connected, ask which to use, since they record the same sales twice.
2. Read field ids with `get_fields` and call `get_data` by week for the last 90 days (or the user's range): `account_id`, `account_name`, the currency field, charges or invoices, gross revenue, refunds, fees and net revenue where available. PayPal (`paypal_transaction`) has no separate gross, fee or refund fields: amounts sit inside the nested `transactions__transaction_info` field, so read them from there or leave PayPal out of the fee and refund breakdown and say so. Call `get_data` again with the same fields for the 90 days before (or a previous period of the same length).
3. For top customers, read revenue by customer in a separate call for the current period: Stripe `customer_id` (transaction table), QuickBooks `invoices__customerref`, Xero `invoices__contact`, Chargebee `invoice__customer_id`, PayPal `transactions__payer_info` and Braintree `transaction_stream__customer_details`. Add the currency field to this read and rank customers within each currency. Confirm each id with `get_fields`. If a source has no customer field, leave the ranking out and say so.
4. Show the weekly trend, the period total against the previous period, the top customers by revenue, and refunds as a share of revenue.
5. Net revenue is gross revenue minus refunds minus fees. State the currency and whether amounts are gross or net of fees. Never add across currencies.

This command is read-only.
