---
name: finance-insights
description: Report, rank, compare, and trend finance performance across QuickBooks, Xero, Stripe, PayPal, Chargebee, and Braintree through Windsor.ai. Use when the user asks about revenue, charges, refunds, payouts, fees, subscriptions and MRR, invoices, and balances. Do not use to change anything (finance-manage), to connect an account (finance-get-started), or to schedule exports (main Windsor.ai plugin).
---

# Finance insights

Read finance data from QuickBooks, Xero, Stripe, PayPal, Chargebee, and Braintree through Windsor.ai and turn it
into a clear report, ranking, comparison, or trend. The main connector ids for this area are quickbooks, xero, stripe, paypal_transaction (PayPal), chargebee, braintree. This plugin's server serves only these six payment and accounting sources; for others, point the user to the main Windsor.ai plugin or connector.

## Stay in scope
- Use this skill for metrics, rankings, comparisons, trends, and breakdowns of revenue, charges, refunds, payouts, fees, subscriptions and MRR, invoices, and balances, by account, charge or transaction, subscription, or invoice.
- If the user asks to connect, reconnect, or add an account, use /finance-get-started instead.
- If the user asks to create, change, void or delete something, use /finance-manage instead.
- If the user asks for a recurring, scheduled, or automated export, point them to the main Windsor.ai plugin or connector.

## Resolve scope and time
- Call get_connectors first to see which of the six sources have connected accounts. If several accounts match the request, ask which one.
- Read field ids from get_fields for the chosen connector, and get_options for date-filter columns and connector options. Never guess ids or field names.
- Use the date range the user gave. If none, use a sensible preset (last_30d, this_month, last_7d), and state which one you used. Append T to a preset to include today.

## Choose the smallest useful read
- Revenue and refunds -> fields [date, account, currency, gross revenue, refunds, fees] over the preset; report net as gross minus refunds minus fees (gross 1,000, refunds 100 and fees 30 is net 870). If a source has no fee field, say that net is before fees.
- Provider comparison -> the same fields per connector, compared in the answer with the caveat that fee and timing conventions differ. PayPal (`paypal_transaction`) has no separate gross, fee or refund fields; its amounts are inside the nested `transactions__transaction_info` field. Read them from there, or leave PayPal out of a fee and refund breakdown and say so.
- Outstanding invoices -> QuickBooks or Xero invoice fields filtered to unpaid or overdue status, over a date range that reaches the oldest open invoice (without dates, get_data reads only the last 3 days).
- Subscription health -> Chargebee or Stripe fields for active subscriptions, MRR, churn.
- Keep field sets small and request only the accounts you need. Check for truncated or paginated results before claiming complete coverage.

## Accuracy guardrails
- State the currency and whether amounts are gross or net of fees and refunds.
- Accounting periods (Xero, QuickBooks) and payment timestamps (Stripe, PayPal, Braintree) do not line up exactly; say so when reconciling.
- This skill is read-only. QuickBooks and Stripe have write actions; route any change to /finance-manage.
- If a field the user wants is not in get_fields, say so rather than substituting a different metric.
- If "best", "top", or "worst" lacks a metric, ask which metric should define the ranking.

## Answer with evidence
Lead with the requested result, then state the account or source, the time window, and the numbers behind the conclusion. Keep internal ids and raw JSON out of the answer unless the user asks for them.

## Hand-offs
- Changes in Stripe or QuickBooks -> /finance-manage
- Connecting an account -> /finance-get-started
- Multi-step reconciliation or a review across many entities -> finance-analyst agent
Never offer plans, upgrades, or pricing.
